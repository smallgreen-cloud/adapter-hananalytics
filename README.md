# adapter-hananalytics

> [HanAnalytics](https://github.com/uxiaohan/HanAnalytics)（自架輕量網站流量分析，276★）的 SmallGreen 適配 repo（Path C）。

[![conformance](https://github.com/smallgreen-cloud/adapter-hananalytics/actions/workflows/conformance.yml/badge.svg)](https://github.com/smallgreen-cloud/adapter-hananalytics/actions/workflows/conformance.yml)

**驗證等級：Discovered**（收錄 ≠ 驗證）

上游程式碼不在本 repo：[UPSTREAM.md](UPSTREAM.md) 鎖定 commit、[.smallgreen/](.smallgreen/) 契約三檔、[patches/](patches/)（wrangler.toml IaC 化——上游零 IaC、README 純 dashboard 點擊流程）、[AGENTS.md](AGENTS.md) 非互動 wrangler 直部署路徑。

## 資料流向（信任揭露）

訪客事件寫入部署者自己帳號的 Analytics Engine（90 天滾動保留），不落地第三方。Pages Functions 唯一外連＝自己帳號的 Cloudflare API（儀表板統計查詢）。無遙測。密碼保護與站點白名單為選配——都不設時儀表板公開、任何站點可回報，部署時需明確確認。

License：MIT（隨上游）。
