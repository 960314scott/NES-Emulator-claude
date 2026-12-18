# NES 模擬器（逐週期架構）＋ TAS 工具

> 一個用 JavaScript 寫成的任天堂 FC／NES 模擬器，單一 HTML 檔即可在瀏覽器執行，也能用 Electron 打包成 Windows 程式。內建 TAS（工具輔助速通）功能，並以 AccuracyCoin 測試 ROM 量化準確度。

## 課程與作業資訊

| 項目 | 內容 |
|---|---|
| **課號** | 1151-BA5077 |
| **課程名稱** | AI人工智慧導論 |
| **學號** | 114303547 |
| **姓名** | 陳新澔 |
| **指導老師** | 劉書銘 |
| **Repository** | https://github.com/960314scott/NES-Emulator-claude |

---

## 1. 作品說明

### 做了什麼
- 從零開始寫一個 NES 模擬器：6502 CPU（逐「匯流排存取」推進）、PPU（逐點 dot 推進）、APU（2 個方波、三角波、雜訊、DMC）、Mapper 0／1／2／3／4／7／66、鍵盤與觸控操作。
- 以 [AccuracyCoin](https://github.com/100thCoin/AccuracyCoin)（147 項硬體行為測試 ROM）當作客觀的評分標準，一項一項對照原始碼修正，**通過數從 92 提升到 142／147**。
- 內建 TAS 工具：錄製／播放、單幀前進、倒帶、10 個存檔位、輸入表（piano roll）編輯、`.fm2`／`.bk2`（BizHawk）／`.nestas` 電影檔匯入匯出。
- 研究並重現 100thCoin 的《超級瑪利歐兄弟 3》bug 速通 TAS（BizHawk SubNESHawk 格式），實作「手把被讀取才消耗一行輸入」的輪詢式播放。

### 主要成果
| 項目 | 結果 |
|---|---|
| AccuracyCoin 通過數 | **142 / 147**（見下方截圖） |
| 與 BizHawk 零頁（`$00–$FF`）比對 | **256 位元組完全相同**（見 [docs/bizhawk_zeropage_check.md](docs/bizhawk_zeropage_check.md)） |
| SMB3 TAS 結構還原 | 126 行輸入＝13 個影格邊界＋113 次手把輪詢，其中 104 次輪詢與作者說明一致 |
| 自動化回歸測試 | AccuracyCoin 全項目；TAS 錄製／重播／改過去幀／倒帶／存讀檔／檔案往返；輪詢模式的存讀檔與倒帶 |

---

## 2. 執行方式

> 本專案**不附帶任何遊戲 ROM**。請使用自己合法取得的 `.nes` 檔案。

### 方式 A：直接用瀏覽器（最簡單）
1. 下載或 clone 此 repository，用 Chrome／Edge／Firefox 開啟 `index.html`。
2. 按「選擇 ROM」，或把 `.nes` 檔拖進頁面。
3. 操作：方向鍵＝十字鍵、`X`＝A、`Z`＝B、`Shift`＝Select、`Enter`＝Start。

### 方式 B：Windows 執行檔
到 [Releases](https://github.com/960314scott/NES-Emulator-claude/releases) 下載 `NES-Emulator-*.exe`（免安裝）。

### 方式 C：從原始碼執行（需要 Node.js 18+）
```bash
npm install
npm start          # 開啟 Electron 視窗
npm run dist       # 打包成 dist/*.exe
```
推送 `v*` 形式的 tag（例如 `v1.0.5`）會觸發 GitHub Actions，自動打包並上傳到 Releases。

### TAS 快速鍵
`P` 暫停、`.` 單幀、`Backspace`（按住）倒帶、`F5`／`F7` 存讀檔、`0–9` 選存檔位。

---

## 3. 如何重現成果證據

### 3-1 AccuracyCoin（準確度測試）
1. 從官方 repository 下載 `AccuracyCoin.nes`：https://github.com/100thCoin/AccuracyCoin
2. 在模擬器載入，主選單按 `Enter`（Start）執行全部測試。
3. 約 70 秒後畫面下方會顯示 `TESTS PASSED: 142 / 147`。

![AccuracyCoin 結果：142 / 147](docs/images/accuracycoin_142_147.png)

目前未通過的 5 項：`Implicit DMA Abort`、`Delta Modulation Channel`、`$2007 Stress Test`、`ALE + Read`、`Hybrid Addresses`（都是 DMC／PPU 位址匯流排層級的細節）。

### 3-2 TAS 電影檔（SMB3 bug 速通）
1. 載入 `Super Mario Bros. 3 (Japan) (Rev 1)` ROM。
2. TAS 面板按「匯入電影」，選擇 `smb3-j-prg1-13f_100th_Coin.bk2`。
3. 訊息列會顯示：`SubNESHawk 輪詢模式……共 13 個影格，已把 CPU/PPU 對齊設為 1`。
4. 按「播放電影」。HUD 會顯示「輪詢 目前行／126」。

### 3-3 與 BizHawk 的逐位元組比對
見 [docs/bizhawk_zeropage_check.md](docs/bizhawk_zeropage_check.md)：同一部電影在 BizHawk 與本模擬器播放到最後一行輸入時，零頁 256 位元組完全一致。

---

## 4. 與課程內容的關聯

本作品把課程中的觀念用在「開發過程」與「作品本身」兩個層面：

| 課程概念 | 在本作品中的對應 |
|---|---|
| **智慧型代理（感知―決策―行動）** | 開發採「提出假設 → 寫程式實驗 → 觀察結果 → 修正」的循環；AI 代理負責產生程式與實驗，我負責設定目標、判斷與驗證。 |
| **搜尋與問題求解** | 逐項掃描參數空間：例如掃描 MMC3 IRQ 延遲（0–1400 個 PPU 點）、CPU/PPU 起始對齊（0–2）、零頁變數的 256 種值，以「作者列出的成功條件」當目標測試。 |
| **限制滿足問題（CSP）** | SMB3 速通要同時滿足：PRG 銀行＝`0x18`／`0x19`、`$FF=0xA8`、NMI 模式＝`0x20`、SP＞`0x30`，我用這些條件反推環境差異。 |
| **知識表示／規則系統** | CPU、PPU、APU 都是有限狀態機；指令表與硬體時序是明確的規則。 |
| **規劃（動作序列）** | TAS 就是為遊戲預先規劃好的一串輸入動作；本專案實作其錄製、重播與編輯。 |
| **評估與基準測試** | 以 AccuracyCoin 147 項測試作為客觀指標，每次修改都要整套回歸，不退步才採用。 |
| **可信度與限制** | 我用可重現的測試驗證 AI 產生的程式，並誠實記錄尚未解決的問題（見下節）。 |

---

## 5. AI 協作聲明

本專案的程式碼與文件由我與 AI 助理 **Claude（Anthropic）** 協作完成：
- 我負責設定目標（準確度、TAS 功能、BK2 支援）、提供測試資料（如 BizHawk 的零頁輸出）、決定取捨與發佈。
- AI 負責撰寫與修改程式、設計實驗、閱讀測試 ROM 的原始碼與作者說明。
- 所有成果數字（142／147、零頁相同、輪詢結構）都是實際跑出來的；無法確認的部分，在下一節明確標示。

---

## 6. 已知限制

- AccuracyCoin 尚有 5 項未通過。
- SMB3 bug 速通 TAS 在本模擬器中**尚未完整走到結局**：到 `$B85A` 時銀行與 NMI 模式都正確，但 `$FF` 為 `0x71`（作者的條件為 `0xA8`）。播放結束瞬間的零頁已與 BizHawk 完全相同，差異出現在之後的執行過程，仍在調查。
- 輪詢模式的電影目前只能播放，不能逐格編輯。
- 打包用的 Electron 為 33.x 版。

## 7. 授權與致謝
- 本專案以 MIT 授權釋出（見 [LICENSE](LICENSE)）。
- 準確度測試使用 [AccuracyCoin](https://github.com/100thCoin/AccuracyCoin)（100thCoin，MIT）；本專案不隨附該 ROM。
- SMB3 TAS 由 100thCoin 製作，說明見 https://tasvideos.org/7273S 。
- 遊戲 ROM 不隨附；`*.nes` 已列入 `.gitignore`。
