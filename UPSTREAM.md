# UPSTREAM

| 欄位 | 值 |
|---|---|
| 上游 | [uxiaohan/HanAnalytics](https://github.com/uxiaohan/HanAnalytics) |
| 鎖定 commit | `531c3edfce19a3ab31e5571ddf02b1ef6f2bef78` |
| License | MIT（註：上游 LICENSE 版權行沿用了 Counterscale 的「Copyright 2023 Ben Vinegar」——疑為建檔時複製殘留；GitHub API 判定 MIT） |
| 鎖定日期 | 2026-08-02 |

## patches 對照

| patch | 內容 | 為什麼 |
|---|---|---|
| 0001-provision-wrangler-config.patch | 新增 wrangler.toml（Pages 專案名＋dist 輸出目錄＋AE binding AnalyticsBinding→dataset AnalyticsDataset） | 上游零 IaC——README 純 dashboard 點擊流程（fork＋Pages Git 整合＋網頁設 binding），CLI/headless 部署所需的 binding/輸出目錄全靠讀原始碼推導（B run E47）。IaC 化後非互動路徑一次到位 |

## 已知上游特性（不以 patch 修改，記錄供部署者判斷）

- `.gitignore` 刻意忽略 `pnpm-lock.yaml`——安裝不可重現，冷 registry 下依賴解析可近 9 分鐘零輸出（B run E46）
- AE dataset 名寫死 `AnalyticsDataset`（SQL 查詢字串內），不可經設定改名

## 同步程序

1. `gh api repos/uxiaohan/HanAnalytics/commits/main --jq .sha` 取新 commit，與鎖定值 diff 審閱（重點：functions/ 的 env 引用、dataset 名、build 輸出目錄）
2. 對新 commit `git apply --check patches/*.patch`
3. 更新本檔與 profile.yaml 的 `upstream.commit`（兩處一致，CON-6 驗證）
