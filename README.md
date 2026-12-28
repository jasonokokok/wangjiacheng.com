# wangjiacheng.com

Jiacheng Wang 的个人网站。一个没有构建步骤的静态单页，直接由 GitHub Pages 发布。

## 本地预览

```bash
python3 -m http.server 4173
```

打开 <http://localhost:4173>。

## 文件

- `index.html`：页面内容、SEO 与结构化数据
- `styles.css`：设计样式与响应式布局
- `assets/apps/`：两款上架 App 的图标与 App Store 截图
- `assets/fonts/`：自托管字体及对应的 OFL 授权文件
- `assets/og-image.png`：分享到社交平台时的预览图
- `404.html`：GitHub Pages 自定义 404 页面
- `CNAME`：自定义域名，GitHub Pages 会读取

字体为 Bricolage Grotesque 与 Noto Serif SC，均按 SIL Open Font License 使用；授权原文位于 `assets/fonts/`。App 图标与截图来自两款 App 的 App Store 页面，仅用于展示对应作品。

## 更新内容

所有文字都在 `index.html` 里。App 信息、按钮链接和说明直接改对应的 HTML；配色、间距和字号在 `styles.css` 顶部的 `:root` 与对应的区块中。

如果加入了新的中文衬线标题，需要重新生成 `assets/fonts/noto-serif-sc-headings.woff2`，让新增文字继续用 Noto Serif SC。也可以把新文字发给我来处理。

替换截图时，保持 `assets/apps/<app>/screen-1.webp`、`screen-2.webp` 的文件名即可；页面已经写入宽高，替换时建议同步更新 `index.html` 中的 `width`、`height` 与 `alt`。

## 发布

把修改提交并推送到 `main`，GitHub Pages 会自动更新；`CNAME` 保持为 `wangjiacheng.com`。

## 域名

- 线上地址：<https://wangjiacheng.com/>
- GitHub 仓库：<https://github.com/jasonokokok/wangjiacheng.com>
- 阿里云 DNS 里的 `wangjiacheng.com` 与 `www.wangjiacheng.com` 都通过 CNAME 指向 `jasonokokok.github.io`；`www` 由 GitHub Pages 301 跳转到主域名。
- `_github-pages-challenge-jasonokokok.wangjiacheng.com` 的 TXT 记录用于保留域名所有权验证，请不要删除。
- 仓库 Pages 设置中已绑定自定义域名并启用 HTTPS。
