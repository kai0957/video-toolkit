# WhisperX（m-bain/whisperX）
- 用途：語音轉錄＋逐字時間戳（wav2vec2 強制對齊）＋可選說話者分離；知識短片字幕時間軸
- 授權：BSD-2-Clause（對齊/分離模型各有授權，商用前查模型卡；分離需 HF token，單人口播不開）
- 驗證：未實跑；精華已收 recipes/knowledge-short-video.md，本體不裝。繁中對齊品質待 30 秒口播實測
- 來源：導演 13 工具清單（X @lwssfxhj，2026-12-20）比對增量；與 SmartSub 分工：SmartSub 一站式候選、WhisperX 補逐字對齊
## 月檢
- 2026-12-20 建檔
- 2026-12-26 週檢：12-24 pyannote-audio 改為 runtime 可選（說話者分離不用時不安裝），與我們單人口播不開分離的用法一致，安裝更輕；授權 BSD-2-Clause 未變。未實跑。
