# nimbus

**状态：已上线**（https 200，证书 approved，https_enforced 已开）

## 是什么
`nimbus.loc.cc` 个人门户 PWA，纯静态托管于 GitHub Pages（仓库 `zyqchanel-06/nimbus`，main 分支；最近提交 `a723bcd`）。
本地源目录即本目录（`CNAME` = `nimbus.loc.cc`）。

## 入口
- `README.md`（路由与功能说明）、`index.html`（门户首页，10,142 B）、`404.html`
- PWA：`manifest.webmanifest`、`sw.js`、`icons/`（apple-touch-icon.png、favicon.svg、icon-192.png、icon-32.png、icon-512.png、maskable-512.png）
- 短链目录：`gh/`、`freefall/`、`dsh/`、`music/`、`mail/`（`index.html` 各一份）
- 页面：`/` 门户首页 + 短链 + 安装到桌面；`/manifest.webmanifest`、`/sw.js`；`/mail` 写信页 hi@nimbus.loc.cc
- 部署：reverse 根 `..\push-nimbus.js`（gh auth token + GitHub API 推送本目录文件）
- 配置记录：`..\yunamo-notes.md`（DNS A 185.199.108–111.153、CNAME www→zyqchanel-06.github.io、DNSSEC、证书、ImprovMX 邮箱别名 `*`→QQ）
- 域名/证书：`watch-pages-cert.ps1`（已结束）、证书 CN=nimbus.loc.cc，2027-03-16 到期

## 上次改动
2026-12-16 15:42–15:43（README.md 与各页面同期更新）。

## 已知问题
- 域名验证 TXT `_github-pages-challenge-zyqchanel-06.nimbus.loc.cc` 未加（防接管，可选加固）
- 从 shell 直连 `github.com` 网页会被 reset；必须走 `gh` API
- tailscale serve 暴露 DSH GUI 的尝试被 DSH host fence 403，已撤销（`/dsh` 短链现指本机/tailnet 地址）
- `.nojekyll` 存在，注意别漏 CVDD

## 下一步建议
1. 改站点：编辑本目录 → `node ..\push-nimbus.js`
2. 可选补域名验证 TXT（token 需 GitHub 网页站取）
3. 定期核对证书到期（2027-03-16）
