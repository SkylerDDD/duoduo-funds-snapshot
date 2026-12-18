# 资金页静态快照（只读分享）

**公开链接：** https://skylerddd.github.io/duoduo-funds-snapshot/  
**仓库：** https://github.com/SkylerDDD/duoduo-funds-snapshot

> 仓库和页面为公开只读，任何拿到链接的人都能查看。

## 文件

- `funds-latest.html`：最新一份单文件快照（CSS/SVG/数据都在文件里，无 JS、无 API 请求）
- `index.html`：同 latest，方便直接当站点首页上传
- `funds-YYYYMMDD-HHMM.html`：历史时间戳副本
- `funds-YYYYMMDD-HHMM.json`：生成时的原始数据快照

页面只含资金页数据：4 张资金卡、沪深主力/指数大图、5/15/30 分钟速度、成交量对比、行业 TOP15（流入/流出）、个股 TOP10。
不含侧栏、自选股、策略、AI 点评、用户名、账户或任何写接口。

## 怎么放上网

任选其一把 **`share/` 文件夹**上传/拖入：

- Cloudflare Pages：Workers & Pages → Create → Pages → Direct Upload → 拖入 `share/`（根 index.html 会自动打开）
- GitHub Pages：新建公开仓库 → 上传 `share/index.html`（或整个 share 文件夹）→ Settings → Pages → 选择 main/root
- Netlify Drop / Vercel 等静态托管同理

上传后得到一个静态链接（只读）。不要上传整个 market-app，也不要暴露 8520 端口。

## 更新快照

在市场数据服务运行时：

```
cd /Users/dddmac/Documents/deepseek-harness/default-workspace/market-app
.venv/bin/python scripts/export_funds_share.py
```

每次运行会重写 `funds-latest.html` 和 `index.html`，再加一份时间戳副本 + JSON。
**静态快照不会自动更新；需要再次上传/部署新文件。**

## 备注

- 生成时间 2026-12-18 14:38，数据日 2026-12-18，资金数据截至 14:33，成交量数据截至 14:37（两个源刷新时点不同）。
- 页面无外部依赖（无 CDN、无 Google Fonts、无外部图片）。
- 含行情数据，仅适合朋友间小范围只读分享；不构成投资建议。
