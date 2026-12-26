# 人臉/主體一致性核心
- 問題：Wan2.2 TI2V-5B 480p 無臉部一致性機制，表情變化（微笑）時五官飄移（2026-12-18 勤美段 v1-v3 實測）
- Phantom（ByteDance, Wan-14B 底）：Subject-to-Video 參考圖鎖主體，ID 一致性指標勝 ConsisID/Hailuo；repo Phantom-video/Phantom 1538 stars，授權待查，需大顯存
- ConsisID（CogVideoX-5B 底，CVPR2025）：頻率分解鎖臉，PKU-YuanGroup/ConsisID 867 stars；弱點動態模糊、文字響應弱
- Wan2.2-Animate：骨架引導角色一致性，適合動作替換；官方權重路線待查
- AnyID（Wan-5B 底，720p）：多參考圖身份保存，論文指標最高，開源權重待查
- HunyuanVideo-Avatar：音訊驅動真人動畫，2239 stars，偏對嘴型/說話
- 實務排序：先小測 Phantom（一致性最對症），ConsisID 備援；剪接迴避+720p 為低成本方案
- 驗證：2026-12-18 已實跑 Phantom s2v-1.3B（非 14B，Colab L4 22GB 可跑）：832×480、81 幀、50 步約 22 分鐘，兩張參考圖（臉部特寫+全身）鎖臉成功，乾淨臉/眼鏡在頭上/辮子襯衫綠裙三格一致沒變形；產出 `phantom-seg2.mp4`（Drive MyDrive/qinmei-out/）。注意：flash_attn 需排除、改 SDPA patch；逐 cell 執行不要 Run-all
