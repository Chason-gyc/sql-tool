# SQL Tool

一个独立于 `json-tool` 的静态前端工具，用于 MySQL 与达梦数据库 SQL 语句互转。

## 本地开发

```bash
npm install
npm run dev
```

## 生产构建

```bash
npm run build
```

构建产物位于 `dist/`，可直接部署到静态托管平台。

## 部署建议

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel

项目已配置 `base: './'`，适合使用子路径或静态文件目录直接发布。
