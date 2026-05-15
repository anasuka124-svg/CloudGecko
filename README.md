# CloudGecko（云养睫角守宫）

静态网页：打开 `index.html` 或使用本地静态服务器（如 `npx serve`）访问。

## 推送到 GitHub 供他人访问

1. 在 GitHub 新建空仓库（不要勾选添加 README）。
2. 在本项目目录执行（把地址换成你的仓库）：

```bash
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

3. **可选：用 GitHub Pages 免费托管**  
   仓库 → **Settings** → **Pages** → **Build and deployment** → Source 选 **Deploy from a branch** → Branch 选 **main**，文件夹选 **/ (root)**，保存后约 1～2 分钟会得到形如 `https://你的用户名.github.io/仓库名/` 的网址。

## 资源说明

- `index.html`：主页面  
- `shougong.png`、`bg.jpg`：守宫与背景图（体积较大，首次推送可能稍慢）
