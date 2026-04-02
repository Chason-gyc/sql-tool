<template>
  <div class="page-shell">
    <header class="hero">
      <div class="hero-copy">
        <p class="eyebrow">SQL Dialect Converter</p>
        <h1>MySQL 与达梦 SQL 互转工具</h1>
        <p>
          面向浏览器使用场景的静态页面，适合部署到 GitHub Pages、Cloudflare Pages 或其他静态托管平台。
        </p>
      </div>

      <div class="hero-actions">
        <button class="secondary-btn" @click="swapDirection">切换方向</button>
        <button class="secondary-btn" @click="loadExample">填充示例</button>
      </div>
    </header>

    <section class="toolbar">
      <label class="field">
        <span>转换方向</span>
        <select v-model="direction">
          <option value="mysql-to-dm">MySQL -> 达梦</option>
          <option value="dm-to-mysql">达梦 -> MySQL</option>
        </select>
      </label>

      <div class="toolbar-actions">
        <button class="primary-btn" @click="convertSql">开始转换</button>
        <button class="secondary-btn" @click="copyOutput">复制结果</button>
        <button class="secondary-btn" @click="clearAll">清空</button>
      </div>
    </section>

    <main class="workspace">
      <section class="panel">
        <div class="panel-header">
          <h2>输入 SQL</h2>
          <span>{{ sourceLabel }}</span>
        </div>
        <textarea
          v-model="sourceSql"
          class="editor"
          placeholder="在这里粘贴需要转换的 SQL 语句"
          spellcheck="false"
        />
      </section>

      <section class="panel">
        <div class="panel-header">
          <h2>转换结果</h2>
          <span>{{ targetLabel }}</span>
        </div>
        <textarea
          v-model="resultSql"
          class="editor output"
          readonly
          placeholder="点击开始转换后，在这里查看结果"
          spellcheck="false"
        />
      </section>
    </main>

    <section class="info-grid">
      <article class="info-card" :class="statusClass">
        <h3>状态</h3>
        <p>{{ statusMessage }}</p>
      </article>

      <article class="info-card">
        <h3>已处理规则</h3>
        <ul>
          <li>标识符引号转换：反引号与双引号互转。</li>
          <li>常见类型映射：`AUTO_INCREMENT`、`IDENTITY`、`JSON`、`CLOB`、`DATETIME`、`BIT` 等。</li>
          <li>分页语法转换：`LIMIT offset, size` 与 `LIMIT size OFFSET offset`。</li>
          <li>表注释与字段注释的基础提取和回填。</li>
        </ul>
      </article>

      <article class="info-card">
        <h3>人工复核项</h3>
        <ul v-if="notes.length">
          <li v-for="note in notes" :key="note">{{ note }}</li>
        </ul>
        <p v-else>当前语句没有识别到高风险差异。</p>
      </article>
    </section>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'

const MYSQL_EXAMPLE = `CREATE TABLE \`user_account\` (
  \`id\` bigint NOT NULL AUTO_INCREMENT COMMENT '主键',
  \`user_name\` varchar(120) NOT NULL COMMENT '用户名',
  \`is_enabled\` tinyint(1) DEFAULT 1,
  \`payload\` json,
  \`created_at\` datetime DEFAULT CURRENT_TIMESTAMP,
  \`updated_at\` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (\`id\`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='账号表';

SELECT \`id\`, \`user_name\`
FROM \`user_account\`
LIMIT 0, 20;`

const DM_EXAMPLE = `CREATE TABLE "USER_ACCOUNT" (
  "ID" BIGINT IDENTITY(1,1) NOT NULL,
  "USER_NAME" VARCHAR(120) NOT NULL,
  "IS_ENABLED" BIT DEFAULT 1,
  "PAYLOAD" CLOB,
  "CREATED_AT" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  "UPDATED_AT" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY ("ID")
);

COMMENT ON TABLE "USER_ACCOUNT" IS '账号表';
COMMENT ON COLUMN "USER_ACCOUNT"."USER_NAME" IS '用户名';

SELECT "ID", "USER_NAME"
FROM "USER_ACCOUNT"
LIMIT 20 OFFSET 0;`

const direction = ref('mysql-to-dm')
const sourceSql = ref(MYSQL_EXAMPLE)
const resultSql = ref('')
const statusMessage = ref('等待转换')
const statusClass = ref('idle')
const notes = ref([])

const sourceLabel = computed(() =>
  direction.value === 'mysql-to-dm' ? 'MySQL' : '达梦',
)

const targetLabel = computed(() =>
  direction.value === 'mysql-to-dm' ? '达梦' : 'MySQL',
)

const pushNote = (bucket, text) => {
  if (!bucket.includes(text)) {
    bucket.push(text)
  }
}

const normalizeWhitespace = (sql) =>
  sql
    .replace(/\r\n/g, '\n')
    .replace(/[ \t]+\n/g, '\n')
    .replace(/\n{3,}/g, '\n\n')
    .trim()

const escapeRegExp = (value) => value.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')

const getQuotedTableName = (input, quote) => {
  const escaped = quote === '`' ? '`' : '"'
  const regex = new RegExp(
    `CREATE\\s+TABLE\\s+${escaped}?([A-Za-z0-9_]+)${escaped}?`,
    'i',
  )
  return input.match(regex)?.[1] || ''
}

const convertMysqlToDm = (input) => {
  const localNotes = []
  let output = input

  if (/ON\s+UPDATE\s+CURRENT_TIMESTAMP/i.test(input)) {
    pushNote(localNotes, '达梦对 ON UPDATE CURRENT_TIMESTAMP 的兼容策略需人工确认。')
  }

  if (/\bENUM\s*\(/i.test(input)) {
    pushNote(localNotes, 'MySQL ENUM 未做精确映射，建议改成字符类型后人工校验。')
  }

  output = output.replace(/`([^`]+)`/g, '"$1"')
  output = output.replace(/\bAUTO_INCREMENT\b/gi, 'IDENTITY(1,1)')
  output = output.replace(/\bTINYINT\s*\(\s*1\s*\)/gi, 'BIT')
  output = output.replace(/\bINT\s*\(\s*\d+\s*\)/gi, 'INTEGER')
  output = output.replace(/\bDATETIME\b/gi, 'TIMESTAMP')
  output = output.replace(/\bLONGTEXT\b/gi, 'CLOB')
  output = output.replace(/\bMEDIUMTEXT\b/gi, 'CLOB')
  output = output.replace(/\bTEXT\b/gi, 'CLOB')
  output = output.replace(/\bJSON\b/gi, 'CLOB')
  output = output.replace(/\bDOUBLE\b/gi, 'DOUBLE PRECISION')
  output = output.replace(/\bUNSIGNED\b/gi, '')
  output = output.replace(/\s+DEFAULT\s+CHARSET\s*=\s*[\w\d_]+/gi, '')
  output = output.replace(/\s+CHARACTER\s+SET\s+[\w\d_]+/gi, '')
  output = output.replace(/\s+COLLATE\s+[^\s,;]+/gi, '')
  output = output.replace(/\s+ENGINE\s*=\s*[\w\d_]+/gi, '')
  output = output.replace(/\)\s*COMMENT\s*=\s*'([^']*)'/gi, ')')
  output = output.replace(
    /LIMIT\s+(\d+)\s*,\s*(\d+)/gi,
    (_, offset, size) => `LIMIT ${size} OFFSET ${offset}`,
  )

  const tableName = getQuotedTableName(input, '`')
  const tableCommentMatch = input.match(/COMMENT\s*=\s*'([^']*)'/i)
  if (tableName && tableCommentMatch) {
    output += `\n\nCOMMENT ON TABLE "${tableName}" IS '${tableCommentMatch[1]}';`
  }

  const columnCommentRegex = /`([A-Za-z0-9_]+)`[^,\n]*?\bCOMMENT\s+'([^']*)'/gi
  let columnMatch = columnCommentRegex.exec(input)
  while (columnMatch) {
    if (tableName) {
      output += `\nCOMMENT ON COLUMN "${tableName}"."${columnMatch[1]}" IS '${columnMatch[2]}';`
    }
    columnMatch = columnCommentRegex.exec(input)
  }

  return {
    output: normalizeWhitespace(output),
    notes: localNotes,
  }
}

const convertDmToMysql = (input) => {
  const localNotes = []
  let output = input

  if (/\bNUMBER\b/i.test(input)) {
    pushNote(localNotes, '达梦 NUMBER 类型可能需要按精度人工映射到 MySQL INT 或 DECIMAL。')
  }

  output = output.replace(/"([^"]+)"/g, '`$1`')
  output = output.replace(/\bIDENTITY\s*\(\s*\d+\s*,\s*\d+\s*\)/gi, 'AUTO_INCREMENT')
  output = output.replace(/\bBIT\b/gi, 'TINYINT(1)')
  output = output.replace(/\bTIMESTAMP\b/gi, 'DATETIME')
  output = output.replace(/\bCLOB\b/gi, 'LONGTEXT')
  output = output.replace(/\bDOUBLE\s+PRECISION\b/gi, 'DOUBLE')
  output = output.replace(
    /LIMIT\s+(\d+)\s+OFFSET\s+(\d+)/gi,
    (_, size, offset) => `LIMIT ${offset}, ${size}`,
  )

  const tableComments = []
  const tableCommentRegex = /COMMENT ON TABLE `([^`]+)` IS '([^']*)';?/gi
  let tableCommentMatch = tableCommentRegex.exec(output)
  while (tableCommentMatch) {
    tableComments.push({
      table: tableCommentMatch[1],
      comment: tableCommentMatch[2],
    })
    tableCommentMatch = tableCommentRegex.exec(output)
  }

  const columnComments = new Map()
  const columnCommentRegex = /COMMENT ON COLUMN `([^`]+)`\.`([^`]+)` IS '([^']*)';?/gi
  let columnCommentMatch = columnCommentRegex.exec(output)
  while (columnCommentMatch) {
    columnComments.set(
      `${columnCommentMatch[1]}.${columnCommentMatch[2]}`,
      columnCommentMatch[3],
    )
    columnCommentMatch = columnCommentRegex.exec(output)
  }

  output = output.replace(/^\s*COMMENT ON (TABLE|COLUMN)[^\n]*\n?/gim, '')

  output = output.replace(
    /CREATE\s+TABLE\s+`([^`]+)`\s*\(([\s\S]*?)\)\s*;/gi,
    (_, tableName, body) => {
      let nextBody = body

      columnComments.forEach((comment, key) => {
        const [commentTable, columnName] = key.split('.')
        if (commentTable !== tableName) {
          return
        }

        const columnRegex = new RegExp(
          `(^\\s*\`${escapeRegExp(columnName)}\`[^\\n,]*)(,?)`,
          'im',
        )
        nextBody = nextBody.replace(columnRegex, `$1 COMMENT '${comment}'$2`)
      })

      const tableComment = tableComments.find((item) => item.table === tableName)
      const suffix = tableComment
        ? ` ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='${tableComment.comment}';`
        : ' ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;'

      return `CREATE TABLE \`${tableName}\` (${nextBody})${suffix}`
    },
  )

  if (/COMMENT ON COLUMN/i.test(input) || /COMMENT ON TABLE/i.test(input)) {
    pushNote(localNotes, '已尝试将达梦注释语句合并回 MySQL 建表语句，请人工确认位置。')
  }

  return {
    output: normalizeWhitespace(output),
    notes: localNotes,
  }
}

const convertSql = () => {
  if (!sourceSql.value.trim()) {
    resultSql.value = ''
    notes.value = []
    statusClass.value = 'error'
    statusMessage.value = '请输入 SQL 内容后再执行转换'
    return
  }

  const handler =
    direction.value === 'mysql-to-dm' ? convertMysqlToDm : convertDmToMysql
  const { output, notes: nextNotes } = handler(sourceSql.value)
  resultSql.value = output
  notes.value = nextNotes
  statusClass.value = 'success'
  statusMessage.value = `转换完成，输出 ${output.length} 个字符`
}

const copyOutput = async () => {
  if (!resultSql.value) {
    statusClass.value = 'error'
    statusMessage.value = '当前没有可复制的转换结果'
    return
  }

  try {
    await navigator.clipboard.writeText(resultSql.value)
    statusClass.value = 'success'
    statusMessage.value = '转换结果已复制到剪贴板'
  } catch {
    statusClass.value = 'error'
    statusMessage.value = '浏览器未允许访问剪贴板，请手动复制'
  }
}

const clearAll = () => {
  sourceSql.value = ''
  resultSql.value = ''
  notes.value = []
  statusClass.value = 'idle'
  statusMessage.value = '内容已清空'
}

const loadExample = () => {
  sourceSql.value = direction.value === 'mysql-to-dm' ? MYSQL_EXAMPLE : DM_EXAMPLE
  resultSql.value = ''
  notes.value = []
  statusClass.value = 'idle'
  statusMessage.value = '示例已载入'
}

const swapDirection = () => {
  direction.value = direction.value === 'mysql-to-dm' ? 'dm-to-mysql' : 'mysql-to-dm'
  loadExample()
  statusMessage.value = '方向已切换'
}
</script>
