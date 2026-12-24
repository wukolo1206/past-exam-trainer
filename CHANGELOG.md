# CHANGELOG — past-exam-trainer

## @6（GAS）2026-12-24 — 後台恢復

- `gas/appsscript.json` 補回 `webapp` 設定，以原部署 ID 更新，網址不變
- 線上實測：作答→成績儲存→個人紀錄→教師看板皆可用（測試紀錄已清除）

## @2026-12-24 — 課綱代碼與單元對照更正

- 28 題（皆三年級）的錯誤代碼改正：m-II-2、m-II-3 → n-II-9；s-II-4、s-II-5 → s-II-3。題庫試算表與 `data/questions.json` 同步，只改 indicators
- `data/units_map.json` 依知識地圖最新資料更新，只留學習內容（大寫代碼）；9 個單元的「按單元」題目因此改變（例：4下數量規律 9→0、6下柱體體積與表面積 27→12）
- `scripts/prepare_data.py` 同步只取大寫代碼
- 未處理：試算表 indicator_unit 欄約 358 題與現行單元不符（網頁沒有使用）

## @2026-05-27 — 110年六年級題目補完

- 從 `110_六年級_題本.pdf` 以 PyMuPDF 2x 縮放自動裁切，產出 25 道題目圖片
- 新增 18 道缺漏題目（q01-q09, q12-q17, q20, q21, q25），補入官方答案與課綱指標
- 修正 7 筆既有條目（q10, q11, q18-19, q22-24）的答案與評量向度欄位
- Google Sheets 同步：7 筆更新 + 18 筆新增
- 全資料庫共 702 題

## @2026-05-26 — 子專案文件初始化

- 新增本子專案自己的 `CLAUDE.md`、`AGENTS.md`、`CHANGELOG.md`、`PITFALLS.md`、`DECISIONS.md`、`handoff.md`
- 將部署方式、不能動的地方、驗證清單與目前交接狀態收斂到 `00全年級_學力檢測考古題_past-exam-trainer/` 內

## @2026-05-26 — 寬版介面調整

- 放寬首頁、測驗、結果、紀錄與教師頁的桌機版內容寬度，減少畫面集中在中間的問題
- 首頁在桌機版改成兩欄設定卡，手機版維持原本單欄操作
- 測驗頁加大題幹、選項、導覽按鈕與卡片內距，提升投影與大螢幕可讀性
- 已 push commit `4d050b8` 到 GitHub `main`

## @2026-05-26 — 出卷工具與評量向度資料

- 新增 `exam-builder.html` 出卷工具，支援篩選題目、勾選題目、列印、Word、PDF 輸出
- `teacher.html` 新增出卷入口
- 題庫資料補入 `assessment_domain` 與 `assessment_type`，供出卷與分析使用
