# video-shot-breakdown（拆鏡管線）
- 來源：Openclaw-Metis/video-shot-breakdown，MIT（Oberon Hsiao），繁中，2026-12-19 查
- 2026-12-19 才建立，5 星 1 fork，一天出到 version 2026.12.19.3，活躍但全新未經社群驗證，evals 為自報
- 做什麼：把既有動畫／電影片段拆成可復刻分鏡腳本；Prompt A 全片總表＋Prompt B 逐批拆解，或 agent 抽格拆；明說不寫生成提示詞、不生成影片
- 取了什麼：六條精華進 recipes/shot-breakdown.md（時間碼燒錄、0.3 秒採樣分批、三級證據、資產佔位符、長鏡頭邊界幀、音訊分析表），未實測
- 沒取什麼：本體不裝（26KB SKILL 與 ai-short-drama 觸發打架）、references 內嵌 ffmpeg 指令未逐行審不執行
- 風險：repo 無 .py/.sh/.js，純 Markdown／YAML／JSON；裝 scenedetect、下載轉錄模型它規定先詢問，與安全憲章合
- 檢查紀錄：2026-12-19 首查；週檢看是否活過一個月、或實跑拆一支參考片驗證
