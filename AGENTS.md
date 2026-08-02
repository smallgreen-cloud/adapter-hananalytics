# AGENTS.md — HanAnalytics 部署引導（跨 CLI）

你是導遊不是裁判：每一關綠燈由機械驗證判定。同一步驟失敗 3 次即停，記錄卡點。使用者確認不超過 3 次。

## 前置

- node 20+、pnpm；`CLOUDFLARE_API_TOKEN`＋`CLOUDFLARE_ACCOUNT_ID` 環境變數（Pages Edit 權限）
- 帳號需已啟用 Analytics Engine（dashboard 一次性動作；未啟用部署會 error 10089）
- 上游官方路徑是 dashboard 點擊流程（fork＋Pages Git 整合）；本 adapter 提供非互動 wrangler 直部署路徑

## 步驟

### 1. 說明與同意（確認 1）

讀 `.smallgreen/profile.yaml` 向使用者說明：這是輕量網站流量分析（GA 替代）；訪客事件存自己帳號的 Analytics Engine（90 天保留）；儀表板查詢需兩個 secret（帳號 id＋Analytics Read token）；密碼保護與站點白名單為選配（都不設＝儀表板公開、任何站可回報——要明確確認使用者接受或設定）。唯一外連是自己帳號的 Cloudflare API。

### 2. 組裝

```bash
git clone https://github.com/uxiaohan/HanAnalytics.git hananalytics && cd hananalytics
git checkout 531c3edfce19a3ab31e5571ddf02b1ef6f2bef78   # 與 UPSTREAM.md 一致
git apply <本repo>/patches/0001-provision-wrangler-config.patch
pnpm install
```

注意：上游 .gitignore 刻意排除 lockfile，安裝解析在冷 registry 下可近 9 分鐘且零輸出（B run E46）——先用 `ps`/`lsof` 確認進程活著再等，不要誤判卡死重跑。

### 3. 建置＋部署（確認 2）

```bash
pnpm run build-only     # 純 vite build 產出 dist/。不要跑 pnpm run build——上游刻意無 lockfile，vue/vue-tsc 版本漂移會讓 type-check 掛掉（TS2589/TS2742，C run 1 三輪實測不收斂）；type-check 是 dev gate 不影響產物
npx wrangler pages project create hananalytics --production-branch main
npx wrangler pages deploy dist --project-name hananalytics --branch main --commit-dirty=true
```

deploy 必帶 `--branch main`：鎖定 commit 的 checkout 是 detached HEAD，wrangler 會推斷 branch=head 落成 preview、production URL 404（Pages 類 adapter 通用雷，C run 實測 100% 觸發）。`--commit-dirty=true` 因 patch 使 working tree dirty。

Pages 專案名必須與 wrangler.toml `name` 一致（hananalytics）——名稱不一致是 8000007 錯誤的已知來源。

### 4. 設 secrets

```bash
printf "%s" "<你的 account id>" | npx wrangler pages secret put CLOUDFLARE_ACCOUNT_ID --project-name hananalytics
printf "%s" "<Analytics Read token>" | npx wrangler pages secret put CLOUDFLARE_API_TOKEN --project-name hananalytics
# 選配：儀表板密碼與站點白名單
printf "%s" "<密碼>" | npx wrangler pages secret put CLOUDFLARE_WEBSITE_PWD --project-name hananalytics
```

設定後重新部署一次生效（Pages secret 綁部署版本）。

### 5. 驗收（確認 3）

照 `.smallgreen/acceptance.yaml`：

1. 儀表板 `GET /` → 200
2. `POST /send` 送 ≥3 筆事件（JSON 欄位見上游 functions/send.js）→ success true
3. 等 AE ingestion（約 2-2.5 分鐘）→ `POST /api` type=visit → views ≥ 送出筆數
4. 設密碼時：錯誤 session 打 /api → 401

全過才算完成（Build 成功不算）。

## 維護與移除

照 `.smallgreen/maintenance.yaml`。無狀態服務：移除＝刪 Pages 專案＋repo 副本；AE 資料 90 天自動過期。
