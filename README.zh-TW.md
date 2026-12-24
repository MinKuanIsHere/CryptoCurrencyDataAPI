[English](README.md) | 繁體中文

# CryptoCurrencyDataAPI
本專案是示範專案，展示如何透過 Bitfinex 公開 API（免金鑰）取得加密貨幣的歷史與即時價格，並用純前端的互動式 `dashboard.html` 呈現。

`DataAPI.ipynb` 另有 CoinAPI 和 CryptoCompare 的範例，這兩者需要自備金鑰。

## 免責聲明（Disclaimer）
- 本專案僅供技術示範與教育用途，不構成投資建議。
- 所有價格資料來自第三方 API（Bitfinex 等），不保證即時性、準確性或完整性。
- 使用者須自行承擔依據本專案資訊做出任何決策的風險。
- 專案維護者不對資料錯誤、API 中斷或任何損失負責。

## Dashboard
用瀏覽器直接開啟 `dashboard.html` 即可，不需要金鑰或伺服器，但需要網路連線。

## 金鑰設定（DataAPI.ipynb）
執行 `pip install python-dotenv`，並在專案根目錄建立 `.env`（已被 gitignore 排除，請勿提交）：

```
COINAPI_KEY=你的金鑰
CRYPTOCOMPARE_API_KEY=你的金鑰
```
