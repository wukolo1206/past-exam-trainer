# PITFALLS — past-exam-trainer

## ⚠️ 已知風險（尚未修復）

- **錯題查詢與看板只用「年份＋題號」認題，沒看年級，會顯示別年級的題目（2026-12-24 發現，未修）**：`record.html` 的 qMap 與 `Code.gs` 的 qLookup／qMap 都用 `year_qno`；答題紀錄有年級欄可用來修正。
- **不要直接重跑 `scripts/prepare_data.py`**：它會用知識地圖的考題檔整份覆蓋 `questions.json`，兩檔的答案格式（`[1, 2]` 與 `1或2`）、圖片欄位不同。只更新單元對照時，只改 `units_map.json`。
- GitHub Pages 可能比 GitHub raw 慢同步；push 後若線上頁面仍是舊版，先用 cache-buster 等待確認。
- 子 repo 內可能有未追蹤 `.bak` 或工具檔；commit 前不要直接 `git add -A`。

---

## 已踩到的坑（新坑加在底部）

## GitHub Pages 同步慢於 raw 檔案

**現象**：push 後 GitHub raw 已看到新版 HTML class，但 `https://wukolo1206.github.io/past-exam-trainer/` 仍回傳舊內容。
**原因**：GitHub Pages 發佈或 CDN 快取尚未同步。
**解法**：先確認 remote `main` 與 raw 檔案，再用 cache-buster 多等幾輪檢查 Pages。
**未來避免**：部署後同時檢查 raw 與 Pages，不要只看其中一邊就判斷完成。

---

## 用 clasp 更新後，GAS 網址變成 404

**現象**：`/exec` 回「找不到網頁」，網站退回本地題目，成績不能存。
**原因**：`appsscript.json` 沒有 `webapp` 區塊，`clasp deploy` 更新部署時就不再是網頁應用程式。
**解法**：補上 `"webapp": {"executeAs": "USER_DEPLOYING", "access": "ANYONE_ANONYMOUS"}`，再 `clasp push`、`clasp deploy --deploymentId <原 ID>`，網址不變。
**未來避免**：部署後立刻用 curl 確認 `?action=questions` 回 200 與 JSON。
