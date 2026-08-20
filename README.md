# ZeroPointSix

个人博客，基于 Jekyll 与 Minima，托管在 GitHub Pages。

## 本地预览

1. 安装 Ruby 和 Bundler。
2. 运行 `bundle install`。
3. 运行 `bundle exec jekyll serve`。
4. 打开 `http://127.0.0.1:4000/`。

## 发布方式

站点使用 GitHub Pages 的分支构建方式。`main` 分支根目录是发布源。合并内容后，GitHub Pages 自动运行 Jekyll 构建。

## HTTPS 修复检查表

1. 在仓库的 `Settings > Pages` 中确认自定义域名是 `mailultra.me`。
2. 确认根域名只有以下 GitHub Pages A 记录：
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. 建议增加 `www` CNAME，值为 `zeropointsix.github.io`。
4. 删除冲突的 A、AAAA、ALIAS、ANAME 或通配符记录。
5. 如果存在 CAA 记录，确认它允许 `letsencrypt.org`。
6. DNS 检查通过后，在 Pages 设置中重新保存自定义域名。证书生成后启用 `Enforce HTTPS`。

DNS 传播最多可能需要 24 小时。GitHub Pages 证书通常还需要额外等待。
