# 長影片/多鏡頭開源（Kling 4.5 替代路線，2026-12-18 查）
- SkyworkAI/SkyReels-V2（7879 stars）：Infinite-length Film Generative model，開源無限長影片，最接近 Kling 45 秒一氣呵成
- SkyworkAI/SkyReels-V3（618）：多模態影片生成
- Forget-C/Jellyfish（7706）：開源 AI 短劇工作台，劇本拆解/分鏡/角色一致性管理/影片生成
- 串法：Jellyfish 分鏡+一致性管理 → SkyReels-V2 長生成 / Wan+Phantom 分段 → ffmpeg 接續；480 草稿定節奏再正式版
- 狀態：未實跑，授權待查；小測順序 SkyReels-V2 先（長度是短板）
- Kai 定案（2026-12-18）：長度用接的補，一次太長 Colab 也處理不來。分段生成+尾幀接續為主路線，SkyReels 只當參考不追無限長。
