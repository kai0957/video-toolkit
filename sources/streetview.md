# Google Street View（實景參考圖）
- 用途：抓真實地點全景/街景圖，裁角度當參考圖重生起始幀，解決實景不像、發明入口
- 路線：官方 API 為主。Static Street View 每月免費 10,000 次；Street View Tiles 每月免費 100,000 次（2026-12-18 查 Google 定價頁）。需 Google Cloud 專案綁計費帳戶，申請時設每日配額上限防爆帳
- 工具：stiles/streetview-dl（官方 Map Tiles API 拼全景，MIT）；sk-zk/streetlevel（免 Key 走內部接口，可能壞，備援）；robolyst/streetview（歷史年份街景）
- 流程：經緯度 → 抓全景 → 裁目標角度 → 參考圖重生起始幀（保留建築結構、改光線、清車牌路人）→ Wan 圖生影片
- 邊界：街景圖直接放進影片有 Google 授權問題，營利用途當參考圖重生；Key 走安全存放，不進 repo/聊天
- 驗證：未實跑；待 Kai 申請 API Key 後抓一個地點小測
## 月檢
- 2026-12-18 建檔
