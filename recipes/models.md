# Colab 模型分流參考

2026-12-17 整理。每次實跑前重新驗證版本、檔名、授權；這是分流輔助，不取代官方 repo。

## 生圖：MiniMax H3-Image（官方 ComfyUI 量化路線）

- 主模型 `Comfy-Org/MiniMax-H3-Image`、文字編碼器 `Comfy-Org/MiniMax-H3`、框架 `Comfy-Org/ComfyUI`（GPL-3.0，2026-12-26 週檢查證；只跑工具不抄碼進自家 repo）。
- 2026-12-26 週檢：ComfyUI 12-25 新增 RAVU 為標準放大方法之一（commit 標題查證，效果未實跑）；草稿放大候選，實測前不當標準。
- L4 24GB 已驗證（2026-12-16）：W4A8 主模型＋NVFP4 文字編碼器，2048×2048 單張與 Batch4 成功，zip 約 20MB；runtime 已刪，當時餘額 198.45 單位（舊快照，非現況）。
- A100 可用更高精度量化，檔案更大，下載前確認值得。

## 無聲影片預設：Wan 2.2 TI2V-5B

- 文生／圖生影片、快速測試、整批。720p 級、24fps、每支約 5 秒。
- Apache 2.0，無地區檢查。L4 夠、A100 求快。
- 官方：github.com/Wan-Video/Wan2.2、huggingface.co/Wan-AI/Wan2.2-TI2V-5B、docs.comfy.org/tutorials/video/wan/wan2_2
- 安琪實跑筆記（2026-12-17）：diffusers 路線 `WanImageToVideoPipeline`＋VAE float32＋cpu offload；pip 清單必須含 `ftfy`；A100 每段 121 格 50 steps 約 6 分鐘；起始格鎖畫面不鎖走路／轉場／手部細互動，動作寫越小越穩。

## 高品質無聲：Wan 2.2 A14B FP8

- 動態／細節更強，下載與採樣時間值得時用。Apache 2.0。偏好 A100，L4 先跑測試片。

## 同步聲音：LTX-2.5

- 同步影音、對白／環境音、較長片段。權重 LTX-2.x Community License，年營收低於 US$10M 免費；程式 Apache 2.0。
- 下載大，偏好 A100；建 notebook 前驗證當下 FP8／NVFP4 檔案集與文字編碼器授權。
- 官方：github.com/Lightricks/LTX-2、github.com/Lightricks/ComfyUI-LTXVideo

## 參考圖＋立體聲：MiniMax H3

- 首尾幀或參考圖驅動＋立體聲，Wan／LTX 不夠時才用。768px 短邊、24fps、4-15 秒。
- MiniMax H3 Community License 排除美國、歐盟、英國、韓國，另有營收與標註條件；下載前查 runtime 國家。
- Comfy-Org INT8 路線約 42GB，偏好 A100；只下載需要的 FL2VA 或 Ref2VA，不抓整包。
- 官方：huggingface.co/MiniMaxAI/MiniMax-H3、huggingface.co/Comfy-Org/MiniMax-H3

## 選擇原則

除非 Kai 需要同步聲音、參考控制，或品質跳升值得更大模型，否則從 Wan 2.2 TI2V-5B 開始。小支完成的片，勝過整場都在下載的大模型。
