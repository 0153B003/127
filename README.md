# NBA 球員體測數據與選秀順位及生涯表現之關係

## 研究問題
在 NBA 選秀中，球員的**靜態體測數據**（如身高、臂展、站立摸高）與**動態體能數據**（如最大垂直起跳、衝刺），哪一項更能預測其**選秀順位（Draft Pick）**與**生涯場均得分（Career PPG）**？

## 資料來源
- **體測數據**：Kaggle 公開資料集 *NBA Draft Combine Data (2000–2023)*
- **生涯表現數據**：NBA Stats 官方公開數據（透過 Python `nba_api` 彙整常規賽總得分與場次計算生涯場均得分）

## 核心結論
1. **預測選秀順位**：靜態體測數據（特別是臂展與站立摸高）與選秀順位的關聯性比單一動態體能更穩健；缺乏技術支撐的爆發力型新秀順位波動較大。
2. **預測生涯場均得分**：單靠靜態或動態體測指標對生涯場均得分的預測力都有限，長期得分表現高度仰賴投籃技巧、持球創造力與角色定位。

## 檔案說明
- `index.html`：GitHub Pages 網頁主檔（內建互動式散佈圖，且支援自動讀取 `nba_combine_clean.csv`）。
- `README.md`：專案說明文件。

## 如何開啟 GitHub Pages
1. 將 `index.html`（以及從 Colab 匯出的 `nba_combine_clean.csv`）上傳至 GitHub Repository 根目錄。
2. 進入儲存庫的 **Settings → Pages**。
3. 在 **Branch** 選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save** 即可取得線上網頁網址。
