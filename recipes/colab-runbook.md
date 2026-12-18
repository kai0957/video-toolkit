# Colab 實跑手冊（2026-12-18 勤美段三版實測）
## 任務下法
- 逐 cell 執行不 Run all 放著；安裝/載模型/生成分開確認，每階段要有完成證據（GPU 型號、載入完成、output 存在+大小）
- 產出立刻存 Drive，斷線先查 Drive 再決定重跑；頁面無回應等 5 分鐘再整理不關分頁
- A100 連不上直接 L4 備案；L4 22GB 跑 Wan2.2 TI2V-5B 480x832 30steps 生成約 6 分鐘
## Notebook 預檢（生成前）
- SEGMENTS 欄位齊全 n/title/file/prompt；NEGATIVE/DRIVE_OUT 已定義；/content/output 目錄先建
- pip 清單含 ftfy
## 臉部一致性
- Wan 5B 480p 無臉鎖：起始幀臉要夠大、動作小、橫向不往鏡頭；微笑等表情變化最易飄
- 根治用一致性核心：Phantom 先測、ConsisID 備援（見 sources/identity-consistency.md）
- 低成本：720p + 剪接迴避（變形前切段）
## 街景鏈
- 官方 API 抓全景（先查 metadata 日期，偏座標會抓舊用戶圖）→ 裁角度 → 參考圖重生起始幀 → 圖生影片
