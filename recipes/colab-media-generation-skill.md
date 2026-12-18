---
name: colab-media-generation
description: 用 Google Colab 開源模型幫 Kai 生圖／生影片。當 Kai 說丟 Colab、生圖、圖生影片、文生影片、MiniMax H3-Image、Wan、LTX、MiniMax H3、首尾幀或參考圖影片時使用。做可直接跑的 notebook、先跑短測試、整批輸出 zip、下載後刪 runtime；操作瀏覽器與燒 Colab 額度前先取得 Kai 同意。
---

# Colab 生圖／影片

Kai 丟圖片或一句想法，照這套走，不重新找 repo、不讓他自己組流程。

## 先抓工具箱
動手前先讀 `kai0957/video-toolkit` repo：README 看來源清單與驗證狀態，sources/ 看對應來源頁（優點、授權、硬體、坑），recipes/ 拿實跑驗證過的配方。工具箱有的不重新搜尋評估；沒有的新來源評估後補進 sources/（推 repo 前經 Kai 批准）。每月第一個週三月檢自動追來源更新。

## 模型分流（簡單記：圖用 MiniMax H3-Image，影片用 Wan 2.2）

- **生圖預設 MiniMax H3-Image**：官方 ComfyUI 量化路線，三個 repo——主模型 `Comfy-Org/MiniMax-H3-Image`、文字編碼器 `Comfy-Org/MiniMax-H3`、框架 `Comfy-Org/ComfyUI`。不是越獄版。L4 跑 W4A8 主模型＋NVFP4 文字編碼器；已驗證 2048×2048、4 張成功（2026-12-16）。細節見 `references/models.md`。
- **無聲影片預設 Wan 2.2 TI2V-5B**：Apache 2.0、720p、24fps、圖生影片文生影片都行，不用查 Colab 機器國家。L4 夠、A100 求快。安琪 2026-12-17 實跑六段成功（notebook 範本在 `workspace/proactivity/taichung-video-continuation/`，Cell 2 安裝清單記得含 `ftfy`，缺了會在生成第一段 NameError）。
- **要同步聲音改 LTX-2.5**：年營收低於 US$10M 權重免費。
- **要首尾幀、參考圖加立體聲才用 MiniMax H3**：授權排除美國、歐盟、英國、韓國，開機先查 runtime 區域，合規才下載。

## 流程

1. 只確認會實質改變結果的創作選擇：輸入圖或純文字、時長、比例、鏡頭運動、要不要聲音、單支測試還是整批。不問 Kai 模型管線問題。
2. 做一本自包含 notebook：設定集中第一格；先印 GPU／顯存／RAM／硬碟／runtime 國家再下載模型；授權有地區限制且國家不合格或未知時，下載前停。
3. 只裝官方 repo 的釘版依賴，只下載該流程需要的檔案。每次實跑前重新驗證模型檔名與 workflow 節點名對官方 repo，不用記憶裡的舊檔名。
4. 先跑一張圖或短／低步數測試片，再跑整批。
5. 產出存 PNG／MP4＋JSON 報告（模型、workflow、prompt、seed、尺寸、fps／時長、runtime、hash），zip 後一次下載。
6. 操作 Kai 的瀏覽器或開 Colab runtime 燒額度前先取得同意，說明預期 GPU 與會消耗單位；一次同意不延續到下次。
7. 跑的過程盯下載、顯存、節點錯誤，自己修 notebook，不叫 Kai debug cell。GPU 分不到就降解析度／時長／模型再試。
8. 下載確認後斷線並刪除 runtime。Colab 剩餘單位只報實際看到的。
9. 交付 notebook＋簡短執行摘要。沒實際看過產出不宣稱畫質；zip-only 敏感作業只報檔案數、尺寸、時長、hash。

## 提示詞

影片 prompt 寫成鏡頭不是海報：主體＋起始狀態＋一個主要動作＋鏡頭運動＋環境＋光線＋結束狀態＋時長／比例。每支 4-6 秒只放一個主要動作。圖生影片寫清什麼要變、什麼要鎖（臉、衣服、背景、構圖）。Kai 的分鏡規則（六段式、口播 ≤30 字、人物設定圖鎖衣服道具、接上一支最後一格、實景照實不誇大）見記憶與 `~/memory/topics/creative-craft.md`。
整批時場景、鏡頭、動作、seed 明顯變化，不生近重複，除非 Kai 要變體。

## 邊界

- Colab 是 Google 服務：不用於露骨輸出、真人性化／深偽、未成年。虛構成人擦邊仍有帳號政策風險，保持非露骨、zip-only。
- 不下載不明「越獄」權重或來路不明 notebook；只用官方模型 repo、Comfy-Org repack，或已檢查過的 repo。
- Kai 的 Google 憑證、cookie、token 不存進 notebook、skill、記憶、交接。
- 授權跟 runtime 所在地走的模型，先查區域再下載。
