# video-toolkit

Kai 的影片工具箱：整合開源影片相關 repo 的優點，只取需要的部分，不全套安裝。
要用直接拉這裡的配方跑，不重新找 repo、不重新評估。

## 原則
- 取精華補短板：每個來源一頁，寫優點、適用場景、怎麼呼叫、授權、驗證狀態。
- 配方可執行：recipes/ 放實跑驗證過的 notebook / 腳本，標明硬體需求和額度成本。
- 真實感優先：起始幀鎖畫面不鎖動作、實景照實不誇大、人物設定圖鎖衣服道具。
- 授權先查：MIT / Apache 可複製程式碼；GPL 只寫配方不抄碼；地區限制授權先查 runtime 國家。

## 來源清單
| 來源 | 用途 | 授權 | 驗證 |
|---|---|---|---|
| Wan 2.2 TI2V-5B | 無聲圖生影片主力 | Apache 2.0 | 2026-12-17 Colab 六段實跑 |
| LTX-2.5 | 同步聲音影片 | 年營收 <US$10M 免費 | 未實跑 |
| MiniMax H3 / H3-Image | 生圖、首尾幀立體聲 | 地區限制（排除美歐英韓） | 生圖 2026-12-16 驗證 |
| HyperFrames | 網頁動畫合成 MP4 | Apache-2.0 | 未實跑，安全區＋知識短片門檻已取，本體不裝 |
| WhisperX | 轉錄＋逐字時間戳 | BSD-2-Clause（模型另查） | 未實跑，精華已收知識短片配方，本體不裝 |
| Kokoro | 輕量 TTS 草稿／批次旁白備援 | Apache-2.0 | 未實跑，不取代 BreezyVoice，本體不裝 |
| Open Artifacts | 逐格批註／備選剪法審片迴圈 | Apache-2.0 | 未實跑，精華已收剪輯計畫，本體不裝 |
| Popost | 參考複刻專案模型／圖文輪播 | Apache-2.0 加附加條款（SaaS／販售需商業授權） | 未實跑，精華已收知識短片配方，本體不裝 |

| InfiniteTalk | 無限長對嘴影片 | Apache-2.0 | 未實跑，對嘴備援主力候選 |
| LatentSync | 對嘴同步 | Apache-2.0 | 未實跑 |
| Wav2Lip | 輕量對嘴備援 | 無授權檔，商用禁用 | 未實跑 |
| CogVideoX | 文生/圖生影片第二主力 | Apache-2.0 | 未實跑 |
| HunyuanVideo | 大型影片框架 | NOASSERTION，條款待細查 | 未實跑 |
| ViMax | Agentic 分鏡流程 | MIT | 未實跑，1.5.0 Adaptive Mode 觀察中（2026-12-26 週檢） |
| OpenMontage | AI 剪輯後製 | AGPL-3.0，只寫配方不抄碼 | 未實跑 |
| video-shotcraft | 電影感鏡頭 skill | Apache-2.0 | 未實跑，取鏡頭精華 |
| SmartSub | 字幕配音後製 | MIT | 未實跑 |

| Street View | 實景參考圖抓取 | 官方 API 免費額度內 | 2026-12-18 實跑通過 |

| Phantom/ConsisID | 人臉主體一致性 | Phantom 授權待查；ConsisID 備援 | Phantom s2v-1.3B 2026-12-18 Colab L4 實跑鎖臉成功 |
| BreezyVoice | 台灣腔旁白／配音上游 | 上游 Apache-2.0 已查證，瀏覽器 fork 商用前查原文 | 安琪 2026-12-13 已測：唸得好、台味偏重；瀏覽器版未驗 |
| Higgsfield MCP | 付費額度補充、Seedance/Kling 對照 | 業配文數字未驗證 | 未實跑，免費 2 次先驗一鏡 |
| EditKin | 本地剪輯引擎、效果字典 | 免費閉源可商用（0.16+） | 未實跑，計畫表先行 |
| Concat | 開源本地剪輯引擎、MCP 原生 | AGPL-3.0（低營收另有 Free Licence） | 未實跑，引擎候選與 EditKin 二選一實測 |
| Motion Prompt | 運鏡詞彙表 48 個 | MIT | 未實跑，詞彙已收配方 |
| video-shot-breakdown | 拆既有影片成可復刻分鏡 | MIT | 未實跑，六條精華已收配方，本體不裝 |
| Google Vids | 免費額度空鏡／氛圍試概念 | 條款與商用下載待查 | 未實跑，2027-01-31 前額度到期 |

## 問題處理原則
遇到問題先找 GitHub 開源是否有解決的 repo，有就引用回本 repo（來源頁記 repo、星數、授權、實測結果），讓之後的操作更容易；沒有才自己 patch，patch 方法也寫回來。

每週檢查只看之前引用的來源有沒有更新版：沒更新就不比對、不補強、不優化，省算力；有更新才評估要不要跟進。

## 週檢（拾予專職，2026-12-19 Kai 定）
每週六 07:30（拾予重置後、Kai 醒來時）檢查引用 repo 是否有更新版，有就擇優補強取精華，再推上自家 repo 並讀回驗證；沒變動安靜。安琪取消定期更新，避免重複掃描與限流；遇到 429 立刻停下回報 Kai，不重試不繞道。
檢查紀錄寫在 sources/ 各頁的檢查段。

## 週檢紀錄
- 2026-12-26：查 sources 清單與核心／週邊配方引用 repo。有更新取精華：ViMax 1.5.0、Concat 繁中字幕切分、SmartSub 本地翻譯、WhisperX pyannote 可選、ComfyUI RAVU 放大候選、open-artifacts CJK 混排；授權查清 CogVideo/InfiniteTalk/LatentSync/ViMax/SmartSub/video-shotcraft/BreezyVoice 上游，OpenMontage 為 AGPL-3.0、Wav2Lip 無授權檔、HunyuanVideo NOASSERTION。無新 commit：Wan2.2、LTX-2、Kokoro、motion-prompt、Phantom、ConsisID、SkyReels、Jellyfish、streetview 工具、AI-drama-pound 等；週邊引用僅 docs／3D 觀察更新，無取用。細節見 sources 各頁週檢段。
