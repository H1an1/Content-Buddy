# Content-Buddy
This plugin supports image searching via Google and Bing. Since acquiring these keys can be tricky, please follow the step-by-step guide below to configure them correctly.
# 🔑 API Key Setup Guide

This plugin supports image searching via **Google** and **Bing**. Since acquiring these keys can be tricky, please follow the step-by-step guide below to configure them correctly.

---

## 🟢 Google Search API
You will need two values: an `API Key` and a `Search Engine ID (CX)`.

### 1. Get the API Key
1. Go to the **[Google Cloud Console](https://console.cloud.google.com/)**.
2. Create a new project.
3. In the search bar at the top, type **"Custom Search API"**, select it, and click **Enable**.
4. Go to **Credentials** in the left sidebar.
5. Click **+ CREATE CREDENTIALS** > Select **API key**.
6. Copy the key starting with `AIza`. This is your **Google API Key**.

### 2. Get the Search Engine ID (CX)
1. Go to the **[Google Programmable Search Engine](https://programmablesearchengine.google.com/controlpanel/all)** dashboard.
2. Click **Add** to create a new search engine.
3. **⚠️ Crucial Settings (Must follow):**
   * **What to search?**: Select **"Search the entire web"**.
   * **Image search**: Toggle **"Image search"** to **ON**.
   * *Note: If "Search the entire web" is not selected, you will get zero results.*
4. Once created, find the **Search engine ID** on the **Overview** page (format: `xxxxxxxx:yyyyyyy`).

---

## 🔵 Bing Image Search API (Azure)
Bing provides high-quality image results, but choosing the correct Azure resource is critical.

### 1. Create the Correct Azure Resource
1. Log in to the **[Azure Portal](https://portal.azure.com/)**.
2. Click **Create a resource**.
3. Search for **"Bing Search"**.
   * ✅ **CORRECT**: Select **"Bing Search"** by Microsoft (usually a blue magnifying glass icon).
   * ❌ **DO NOT SELECT**: "Bing Custom Search" (Restricted scope, returns 0 results for general web).
   * ❌ **DO NOT SELECT**: "Grounding with Bing..." (For AI agents only).
4. Click **Create**.
5. **Pricing Tier**: Select **S1 (Standard)**.
   * *Note: The F1 (Free) tier may be unavailable in some regions. S1 is a paid tier (approx. $15-$25 USD per 1,000 transactions).*

### 2. Get the API Key
1. Once the deployment is complete, click **Go to resource**.
2. Navigate to **Keys and Endpoint** in the left sidebar.
3. Copy **Key 1**.

---

## ⚙️ Configuration Example
Enter the keys into the plugin's settings panel:

* **Google API Key**: `AIzaSyD...`
* **Google CX**: `0123456789:abcdefg`
* **Bing API Key**: `a1b2c3d4e5...`

> ⚠️ **Security Note**: Your API Keys are like passwords. Never commit them directly to public GitHub repositories or share them in screenshots.
>
> # Content-Buddy
A Figna Plugin help users insert images directly from serach engine
# 🔑 API Key 申請與設定指南

本插件支援使用 **Google** 或 **Bing** 進行圖片搜尋。由於兩個平台的申請流程較為繁瑣，請參考以下步驟獲取必要的金鑰 (Keys)。

---

## 🟢 Google Search API 設定
Google 搜尋需要兩個參數：`API Key` 與 `Search Engine ID`。

### 1. 獲取 API Key
1. 前往 **[Google Cloud Console](https://console.cloud.google.com/)**。
2. 建立一個新專案 (Create Project)。
3. 在頂部搜尋欄輸入 **"Custom Search API"**，點擊進入並按下 **啟用 (Enable)**。
4. 前往左側選單的 **憑證 (Credentials)**。
5. 點擊 **+ 建立憑證 (+ CREATE CREDENTIALS)** > 選擇 **API 金鑰 (API key)**。
6. 複製這串以 `AIza` 開頭的文字，這就是你的 **Google API Key**。

### 2. 獲取 Search Engine ID (CX)
1. 前往 **[Google Programmable Search Engine](https://programmablesearchengine.google.com/controlpanel/all)** 控制台。
2. 點擊 **新增 (Add)** 來建立搜尋引擎。
3. **⚠️ 關鍵設定（必選）：**
   * **搜尋內容**：選擇「搜尋整個網路 (Search the entire web)」。
   * **圖片搜尋**：將「圖片搜尋 (Image search)」開啟。
   * *注意：若未開啟搜尋全網，結果將會是空的。*
4. 建立完成後，在 **概覽 (Overview)** 頁面找到 **搜尋引擎 ID (Search engine ID)**，格式通常為 `xxxxxxxx:yyyyyyy`。

---

## 🔵 Bing Image Search API 設定 (Azure)
Bing 的搜圖品質極佳，但 Azure 上的服務名稱極易混淆。請務必依照以下步驟選擇正確的資源類型。

### 1. 建立正確的 Azure 資源
1. 登入 **[Azure Portal](https://portal.azure.com/)**。
2. 點擊 **建立資源 (Create a resource)**。
3. 在搜尋框輸入 **"Bing Search"**。
   * ✅ **正確選擇**：由 Microsoft 發布的 **"Bing Search"** (圖示通常為藍色放大鏡)。
   * ❌ **請勿選擇**："Bing Custom Search" (這是限制範圍搜尋，無法搜全網)。
   * ❌ **請勿選擇**："Grounding with Bing..." (這是 AI 專用服務)。
4. 點擊 **Create**。
5. **定價層級 (Pricing Tier)**：建議選擇 **S1 (Standard)**。
   * *注意：F1 (免費版) 在部分區域可能無法申請，S1 為付費層級 (約 $15-$25 USD / 1000 次請求)。*

### 2. 獲取 API Key
1. 資源部署完成後，點擊 **前往資源 (Go to resource)**。
2. 在左側選單中找到 **金鑰與端點 (Keys and Endpoint)**。
3. 複製 **Key 1** 即可。

---

## ⚙️ 插件填寫範例
請將獲取的金鑰填入插件的設定面板：

* **Google API Key**: `AIzaSyD...`
* **Google CX**: `0123456789:abcdefg`
* **Bing API Key**: `a1b2c3d4e5...`

> ⚠️ **安全提醒**：API Key 等同於你的密碼，請勿將其直接發布在公開的 GitHub 代碼庫或截圖分享給他人。
