# NES 模擬器（逐週期架構）＋ TAS 工具

> 一個用 JavaScript 寫成的任天堂 FC／NES 模擬器，單一 HTML 檔即可在瀏覽器執行，也能用 Electron 打包成 Windows 程式。內建 TAS（工具輔助速通）功能，並以 AccuracyCoin 測試 ROM 量化準確度。

---

## 相關榮譽與認證

<table>
  <tr>
    <td align="center" width="50%">
      <strong>NVIDIA DLI 證書</strong><br />
      <sub>快速開發基於大型語言模型(LLM)的應用程式 (Certificate of Competency)</sub><br /><br />
      <img src="docs/images/nvidia_dli_certificate.png" alt="NVIDIA DLI 證書" width="100%" />
    </td>
    <td align="center" width="50%">
      <strong>2026 AI 創意設計大賽 - 佳作證明</strong><br />
      <sub>榮獲 2026 AI 創意設計大賽「佳作」以上成績</sub><br /><br />
      <img src="docs/images/ai_contest_award.png" alt="2026 AI 創意設計大賽 佳作證明" width="100%" />
    </td>
  </tr>
</table>

---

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
