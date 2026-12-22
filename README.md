# OL Daily Briefing — YouTube 自動上傳工具

**葉初晴的股市氣象台** 每日晨報影片的私人 YouTube 自動上傳工具。

## 用途

本倉庫僅提供 YouTube Data API 審查所需的公開首頁、隱私權政策與服務條款頁面。
工具本身為操作者個人自用，不對外提供服務。

## 頁面

- **首頁**: [index.html](index.html)
- **隱私權政策**: [privacy.html](privacy.html)
- **服務條款**: [terms.html](terms.html)

## 頻道

- 名稱：葉初晴的股市氣象台
- ID：`UCAt_9DV4Vykpl4CzdRnr6yg`
- 網址：https://www.youtube.com/channel/UCAt_9DV4Vykpl4CzdRnr6yg

## API 權限

| Scope | 用途 |
|-------|------|
| `youtube.upload` | 上傳影片 |
| `youtube.readonly` | 回讀頻道與影片狀態（驗證） |
| `youtube.force-ssl` | 播放清單管理（選配） |

## 資料處理

- OAuth Token 僅存於操作者本機（權限 600），不上傳、不分享。
- 無伺服器、無資料庫、無 Analytics。
- 詳細說明見 [privacy.html](privacy.html)。
