# KCASA Vault

這是 KCASA 的知識庫，供 AI Agent（Sol）讀取使用。

---

## 資料夾結構

```
/
  README.md              ← 你正在讀的這份
  agent-persona.md       ← Sol 的人格設定與協作方式（已完成）
  memory-summary.md      ← 長期記憶摘要

  /identity              ← 你是誰、價值觀、決策風格（已建立 decision-style.md）
  /context               ← KCASA 的背景、產品現況、策略方向（已建立 company-overview.md）
  /memory                ← 重要決策紀錄、會議結論 → INDEX.md（累積到約 10 筆時建立）
  /sop                   ← 操作流程（收官 after-action、索引體檢 vault-audit、Git 日常 git-workflow）
  /projects              ← 各項目的狀態 → INDEX.md（收官的搬 archive/）
  /people                ← 重要聯絡人背景
  /skills                ← Agent 的技能檔案（只放自己寫的）
```

會堆疊的資料夾（`memory/`、`projects/`）各自維護一份 `INDEX.md` 放完整清單；這份 README 只留一行入口。進資料夾前先讀它的 `INDEX.md`（若尚未建立則直接讀資料夾內容）。

## vault 外層：`~/Desktop/vina_cc/`

所有 Claude Code 產出集中在 `vina_cc/`，依用途分類（vault 是其中一個子資料夾）：

```
vina_cc/
  vault/          ← 這個知識庫
  code/           ← 程式專案（kcasa-quote-admin、kcasa-faq-bot、kcasa-line-attendance、ezpage-clone、my-first-website）
  backups/        ← 資料庫等備份
  screenshots/    ← 截圖（ERP系統/、未分類/）
```

新專案一律建在 `code/` 底下，不要放桌面。（`kcasa-quote-admin` 在 `code/`，其 backups 在 `backups/`。）

## Agent 閱讀順序

1. 讀這份 README（了解整體結構）
2. 讀 `agent-persona.md`（了解自己的角色與協作方式）
3. 讀 `memory-summary.md`（掌握近期重要事項）
4. 依任務需要，讀對應資料夾的內容

## 命名規則

- 檔名即索引：用描述性檔名，避免泛稱（`corp-setup.md`，不要 `entity.md`）
- 同分類用 `主題-子項` 格式，主題在前（`product-roadmap.md`、`product-pricing.md`）
- `memory/` 檔名：`YYYY-MM-DD_主題.md` · `projects/` 資料夾：`YYYY-MM-主題/`

## 🚨 強制規則（不是建議）

### #1 — 索引同步
- **新增 / 刪除檔案** → 當次 response 內同步對應資料夾的 `INDEX.md`（有 INDEX 的資料夾）
- **新增 / 刪除「資料夾」或其他結構性變動** → 改這份 README（資料夾描述 + 底部更新 log）

### #2 — 對外文稿規則
只要這段文字**會被 KCASA 共同創辦人以外的人看到**（FB/IG 貼文、LinkedIn、GitHub README、Release notes、媒體稿、pitch、公開 issue / PR 等），撰寫前必須讀 `identity/voice-and-tone.md`。不確定時視為對外。

兩條都是完成任務的必要條件。

## 維護原則

- 一個事實只寫在一個地方（Single Source of Truth）
- 建新檔案前先搜尋有沒有現有的
- 每份文件開頭標注最後更新日期
- 敏感資訊（API key、密碼等）不進這個 repo

---

*最後更新：2026/12/01（sop/ 補上 after-action、vault-audit、git-workflow，對照 Vault for Founders v2）*
*前次更新：2026/11/11（vina_cc 外層分類：code/、backups/、screenshots/）*

*📏 更新 log 規則：只留這兩條。新增一條時，把被擠掉的那條搬進 `sop/vault-changelog.md`。*
