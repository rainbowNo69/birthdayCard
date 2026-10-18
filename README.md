# 小橘子生日快乐

一个包含 3D 生日蛋糕、`18 → 19` 粒子转场、麦克风吹蜡烛、信封祝福和星空烟花交互的单页生日网站。

线上地址：<https://xiaojuzi-birthday-19.pages.dev>

## 本地预览

麦克风需要安全来源，建议通过本地服务器打开：

```powershell
python -m http.server 8765
```

然后访问 `http://localhost:8765/`。

## Cloudflare Pages 部署

```powershell
npx wrangler pages deploy --project-name=xiaojuzi-birthday-19 --branch=main --commit-dirty=true
```

部署目录只需包含 `index.html`、`music/`、`vendor/` 和 `_headers`。
