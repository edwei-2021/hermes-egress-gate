# 出口閘道 MVP 工作步驟檔（v2，待專家審查＋Ed 確認）
日期：2026-12-14 ｜ 提案：H ｜ 狀態：**未動工**，本檔為唯一交付物

## 0. Repo 與分支位置
- Repo（private）：`https://github.com/edwei-2021/hermes-egress-gate`
- 本檔正本：`main` 分支 `docs/WORKPLAN.md`
- 分支/節點規範：`main`＝已合併正本（**合併由 Ed 決定**；直推僅限 repo 種子提交）；實作走 `feat/egressd-mvp` → PR；每步驟驗收通過打 repo tag `step0`～`step7`＝回滾節點（§3）
- 本機工作目錄：`~/EgressGate/`（與 repo 同步）；PR 守則：未合併 PR 不得累積達 2（Ed 12-13）
- ⚠ 「本機目錄消失」異常已調查結案：證據指向**首版很可能從未落盤（幽靈執行）**而非被刪除，全文見 `docs/ANOMALY-20261214.md`；動工前一律先 `git fetch` 校驗

## 1. 背景說明（為什麼做這件事）
- **事故脈絡**：12/10–12/12 三天內 housedb 回填被 591 五次連續封鎖（consecutive_blocks 5、自動冷卻最長 24 小時），單日增量從 +1,700 掉到 +2；根因＝**同一站點被多條鏈併行且互不知情**（回填雙 worker＋每日擷取＋任務查詢腳本各自為政），各腳本自帶 delay/冷卻參數，無跨鏈協調點。
- **面上問題**：房地產/加密/公共資料等多任務都要打外部站（591、信義、新竹 ODWS、內政部…），429 與黑名單風險隨任務數持續上升。
- **本機出口實查**（決定方案邊界）：
  1. Hermes `web_search`/`web_extract` 走第三方後端（firecrawl/tavily 等），**不佔我方 IP** → 不在治理範圍；
  2. 自有 playwright chromium（housedb `fetch.py`，launch 目前未帶 proxy 參數）→ 痛點源，可掛 `--proxy-server`；
  3. browser-harness CDP chromium → 可掛程序級參數（MVP 不接，見 §7-U2）；
  4. 腳本裸 HTTP（requests/curl，591 scanner 屬之）→ 吃 `HTTP(S)_PROXY` 環境變數。
- **選型結論**（比較全文見 egress-rate-control skill）：429 由「時間窗內請求數」觸發 → 控制點必須在**請求層的共用出口**。kernel tc/netem 與 Squid delay pool 均為位元組制＝錯層；客戶端事前 token bucket 比事後指數退避最多可降 97% 429（arXiv 2510.04516 ATB）。故採「本地單出口轉發代理」（方案 B）；mitmproxy 留作除錯工具，Squid 快取留作二期。
- **合規基線**：只做「遵守式」整形（限速、退避、冷卻）；IP 輪換/指紋偽裝等「繞過式」手段屬 ToS 灰色地帶，不在本計畫任何階段（Ed 合規規則）。

## 2. 範圍（MVP）
**做**：本機轉發代理 `egressd`（127.0.0.1:8899）；per-domain token bucket＋併發閘＋斷路器；保護域名 fail-closed；政策檔 only-591；接線兩點（playwright＋環境變數）；跨鏈共用狀態；結構化出口日誌。
**不做**（二期）：TLS 攔截（讀不到 Retry-After／429 狀態碼，用「客戶端上報＋既有冷卻階梯收編」過渡）、Squid 快取、browser-harness 接線、其他域名、systemd 常駐化、任何 IP 輪換。

## 3. 步驟（每步含驗收＋回滾節點）
> 回滾節點＝每步驗收通過時打 git tag `stepN`，且改動只允許一種形態（新增檔 / 加 env / 帶 `.bak-` 的替換），保證可單步回退。

- **S0 建 repo**：`hermes-egress-gate`（private）＋骨架，種子 commit→main、打 tag `step0`（此後走 PR）。驗收：repo 可見、main 有本檔。回滾：本機未觸 anything。
- **S1 egressd 最小實作**：新檔（repo 內），不碰既有系統。政策檔 `policy.yaml` 附推導（§4）。驗收（本機自測，不經真站）：(a) 50 請求打 httpbin 驗證 591 桶速率與全域併發=1；(b) kill egressd → 591 域請求被拒、非保護域可過；(c) 重啟後冷卻剩餘時間從狀態檔讀回。回滾：`git rm` 即可，系統零殘留。
- **S2 fetch.py 接線**（housedb 正本）：launch 前插 4 行（`HB_EGRESS=1` 才生效＝預設關）。驗收：跑單顆種子，出口日誌出現 591 桶計數、页面正常入庫。回滾：刪 4 行；節點 tag `step2`。
- **S3 scanner 接線**：只加環境變數宣告，不改碼。驗收同上。回滾：移除該行。
- **S4 排程環境**：`~/.hermes/scripts/env/egress.env`（`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY=localhost,127.0.0.1`/`HB_EGRESS=1`）＋每日擷取與 resume 腳本各加 1 行 source（`.bak-` 備份）。cron 排程登記（改排程先告知 Ed）。驗收：夜態 8 小時觀察日誌。回滾：刪 source 行→還原 `.bak`。
- **S5 冷卻收編（只接狀態，不拆舊閘）**：egressd 斷路器 open 時同步寫入 housedb `cooldown_until`；舊 consecutive_blocks 閘保留＝雙保險，跑兩週無衝突才提拆除議（另開 PR）。
- **S6 觀察期**：591 零非自願封鎖＋回填吞吐不低於現行 80% 連續 7 天＝MVP 成立，出結案報告＋下一步提案。
- **S7（可選二期提案）**：Squid 快取層、多域、常駐化、Retry-After 可讀方案（mitmproxy 評估）。
- 每個 Sx 完成→回報 Ed＋附出口日誌摘要一則。

## 4. 回滾機制（設計，不只節點）
1. **git 層**：repo 每步 tag `stepN`；單步回退 `git revert` 或 checkout 到 tag；全退 `git checkout step0`。合併由 Ed 決定。
2. **檔案層**：被改腳本一律同目錄留 `.bak-egress-YYYYmmddHHMM`＋repo 內 `manifest.json`（原檔→備份對應表）；`rollback.sh [--to stepN]` 依 manifest 還原，**不碰其他檔**。
3. **環境層**：MVP 以腳本內 source env 為主，回滾＝移除 source 行（12-10 教訓：全域 env 傳導不可靠且不熱改執行中腳本）。
4. **程序層**：egressd 掛掉＝保護域名立刻停摆（fail-closed 設計使然，開機看門狗加一行健康檢查，只報不重啟）；`--grace` 旗標：啟動後 30 分鐘 fail-open（灰度上線用）。
5. **回滾演練**：S4 完成後、觀察期前，實演一次 rollback.sh 單檔還原＋確認 cron 下一輪未經閘道仍舊模式跑通——回滾機制本身要驗过才算存在。
6. 全程 **不合併 main、不重啟 gateway**。

## 5. 參數與推導（政策檔初值）
| 參數 | 值 | 推導 |
|---|---|---|
| 591 全域桶 | 12 req/min、burst 4 | 現行 delay 4–6s 單鏈≈12/分；12/11 此節奏連續 40 輪零封鎖 |
| 跨鏈全域併發 | 1 | 五連封鎖根因＝雙鏈併行；併發 1 使總請求率與單鏈同形 |
| 抖動 | 0.5–2s 均勻 | 消除規律間距（機器特徵） |
| 斷路器 | 10 分鐘內 429/驗證碼 ≥3 → open 30 分鐘 → 半開 1 次探測 | 591 實作冷卻約 30–60 分階梯，取下緣保探測靈敏 |
| 狀態持久化 | JSON，每事件 fsync | 崩潰路徑也要收尾（Ed 12-09 標準） |

**已知盲點（誠實列）**：無 TLS 攔截 → egressd 讀不到 591 回 429；MVP 以「客戶端上報＋既有冷卻階梯收編」補。

## 6. 失敗模式與對策
- 環境變數沒傳到某支腳本 → 該鏈裸連＝閘形同虛設：驗收用出口日誌對帳（S4 起每晨查「591 桶計數 vs 當日 591 請求總數」）；殘餘風險＝未接線的新腳本（政策：新腳本一律先查 egress.env 有無 source，寫進 skill）
- egressd bug 吃資源拖垮爬蟲 → 自測＋观察期＋頂層 try/except 記錄後放行（fail-open-on-crash，保護域名除外）
- 桶設太慢吞吐崩 → 參數政策檔一改即生效（不重啟進程）；吞吐閘 S6 80% 為退出條件

## 7. 開放決策（要專家/Ed 先拍）
- U1：MVP 只 591，同意？
- U2：browser-harness（互動查價類）MVP 不接，同意？
- U3：1212 新竹型臨時查詢腳本走「手動帶 proxy 參數」過渡，還是一併收編？
- U4：日請求預算——591 對我方帳號/IP 的「合理日量」無官方數字；推導基準建議用 12/11 實績（零封鎖日 ≈1,700 頁）的 80% 起步，可接受？
- U5：成果檔（egressd 程式本體）走 PR、觀察期結案報告也進 repo，同意？

## 8. 影響面清單（给專家審查重點）
- 被動程式碼：housedb `fetch.py`（+4 行，flag 控）、`housedb_union_backfill.sh`／`housedb_daily_crawl.sh`（各 +1 行 source）
- 新增檔：egressd 本體、policy.yaml、env 檔、rollback.sh、manifest.json
- 外部依賴：零（纯 Python stdlib＋PyYAML；不裝 mitmproxy/squid）
- 不動的：gateway、排程定義、DB、冷卻階梯本體、其他任務腳本、browser-harness
