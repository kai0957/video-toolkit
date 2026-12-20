# 分鏡運鏡提示詞法（2026-12-19 三 repo 取精華）

只取提示詞寫法與運作方式，本體不裝不執行。對照 storyboard-workflow／kai-video-requirements／ai-short-drama，重複不寫，只補短板。

## 來源與授權
- sirioberati/ai-filmmaking-camera-control-seedance-2-5：MIT（rig CC0、Remotion 另授權）。137 運鏡模板，生成走 Tein 付費。
- makesupday/Awesome-Seedance-2.0-Prompt-and-Examples：MIT。社群彙整，範例未逐一驗證。
- zhaojinze86-code/Zhao-LibTV-Prompt：MIT。分鏡 skill 格式。
以下數字（字數、秒數、百分比）皆為來源宣稱、我們未實測，實跑一鏡定值，未驗證不當標準。

## 一、運鏡不靠文字猜：替身參考法（sirioberati 補強最大）
原理：參考影片同時帶「鏡頭往哪走」與「身體怎麼動」，模型兩樣都抄。給它鏡頭可跟、卻沒有身體可抄，運鏡才聽話。
- 替身：與真人同高條紋膠囊，白點標視線方向；只給位置、大小、面向、走位時間，無四肢可模仿。
- 提示詞三件事：①逐一點名每個替身是誰，明說成品不得出現替身；②用文字重建場景，不寫模型會把灰色幾何體抄進畫面；③台詞獨立成段放提示詞前段，逐字寫。
- 兩路線：影片路線剪接點準；素描分鏡表路線便宜、動作自然，但無時間軸剪接漂移約半秒（來源宣稱）。
- 硬規則：每支送出影片都要有鏡頭移動；每個鏡頭與特效至少維持 2 秒；固定機位模板只當鏡頭研究不送生成；草稿沒對不 finalize，先低解析驗運鏡再出正式版。
- 我們怎麼用：不裝 three.js/Remotion、不開 Tein。概念移植——運鏡難控的鏡頭，先做低成本預演參考（灰階替身/素描表/既有參考影片）鎖鏡頭路徑，提示詞只負責「替身是誰＋場景長相＋台詞」。Colab 模型是否吃參考影片逐模型實測，未驗證不假設。

## 二、提示詞公式（makesupday 補強）
- 公式：主體＋動作＋場景＋鏡頭＋風格。圖生影片拆三動：主體動、背景動、鏡頭動，分開寫不混。
- 鏡頭欄格式：景別＋運動＋鏡頭感（焦段）＋秒數。例：中近景、85mm 感、4 秒緩推。
- 複合運鏡分拍寫：Start: dolly-in. Then: pan right. 不擠同一句（與我們「每段一個主要運動」一致，補的是寫法）。
- 速度寫具體：不用「動態移動」，寫「快速衝刺／0.5 倍速」；混亂時把 fast-paced 換 smooth pacing；晃動寫 gimbal-smooth。
- 一景一主體，多主體互相衝突是臉漂主因；身分漂移先減場景種類，一次生成一環境。
- 參考分工標籤：@圖=臉/風格、@影片=運鏡/動作、@音訊=節奏，提示詞明說每份參考管什麼（對應我們鎖定卡，補標籤寫法）。
- 台詞括號逐字：[Dialogue: "…"]，對嘴才準。
- 負面清單補：模糊、臉變形、服裝不一致、不自然動作、閃爍、多風格衝突（併入我們常駐負面清單）。
- 字數 30–100 英文詞為來源宣稱，未驗證，僅當過長警戒。

## 三、分鏡卡格式補強（Zhao 補強）
我們卡已有幕名/金句/劇情/起始幀/狀態，缺的是時間與聲音量化欄：
- 卡頭加時間範圍＋段名（例 20–30 秒｜情感轉折），全片先排時間軸再拆鏡。
- 景別/機位/運鏡三欄分開寫，景別寫遞進（近景→特寫），不只寫單一景別。
- 景別遞進當情緒工具：張力 遠→全→中→近→特；釋放反向。戲劇揭露 特寫眼→拉中景→全景環境；情緒拍 靜止長鏡→緩推→微表情特寫→拉遠留白。
- 每句台詞聲音要求五欄：情緒強度%、語速、音色、狀態、停頓點（精確到秒、標哪個詞後停）。補我們聲音欄缺的量化寫法；百分比未驗證，當相對刻度用。
- 音效欄獨立（我們原缺）：每段列環境音/動作音。
- 全片先寫整體基調：色調/影調/節奏/總時長，固定提示詞與負向提示詞、旁白反向提示詞分開常駐（對應鎖定卡）。
- 情緒弧線先排再拆鏡：開場低中、上升中高、高潮最高、收尾中低（百分比來源宣稱）。

## 捨棄不取
- 三 repo 本體、安裝、CLI、Tein/LibTV/Seedance 平台綁定、付費金鑰流程。
- 137 模板整包、範例提示詞照抄（豪門/武俠病毒範例與我們因果細節標準不合）。
- 平台規格宣稱（2K、成功率、參考上限）未驗證不引用。
- Zhao 象徵構圖/平行敘事等通用編劇常識，ai-short-drama 已涵蓋。
- 固定機位送生成、無蓄力無因果的快切堆疊，違反 kai-video-requirements。

## 驗收
下次實跑一鏡驗三件事：替身/預演參考是否真鎖運鏡、複合運鏡分拍寫法、聲音五欄對配音的實際效果。驗過才升為標準。

## 四、運鏡詞彙表（showheyohtaki/motion-prompt，MIT，2026-12-19 取）
240 種是全站總數（artstyle/diagram/lp/motion/photo/ui 等包），運鏡相關只有 camera＋camera2 共 48 個，下表全收。寫法原則（來源）：找到名稱直接告訴 AI，再加「幾秒、多強、什麼在動」。情緒欄為我們對照 kai-video-requirements 的歸納，未實測；秒數角度為來源範例值。
用法：鏡頭欄 = 名稱（英文）＋方向/幅度＋秒數＋主體保持方式。例：Orbit 120 degrees over 7s, subject centered.

### 鏡頭運動
| 名稱 | 畫面效果 | 提示詞寫法 | 適用情緒 |
|---|---|---|---|
| Pan 橫搖 | 原地左右轉 | fixed position, pan left to right over 5s | 交代環境、尋找 |
| Tilt 直搖 | 原地上下轉 | tilt up from feet to top | 揭露高度、敬畏 |
| Dolly in | 機身前進（非變焦） | dolly in toward face, real camera move not zoom | 逼近、情緒浮現 |
| Zoom in | 機身不動鏡頭放大 | zoom in over 3s, camera locked | 強調、偷窺感 |
| Tracking 跟拍 | 並排同速移動 | side tracking, same speed as subject | 陪伴、行進 |
| Orbit 環繞 | 繞主體轉、主體置中 | orbit half circle, subject centered | 英雄時刻、對峙 |
| Crane up 升鏡 | 垂直升起拉開視野 | crane up from eye level to town wide | 釋放、結尾 |
| Dolly zoom 希區考克 | 主體不變背景拉扯 | dolly zoom, subject size constant, background pulls away | 頓悟、驚嚇 |
| Pedestal 升降 | 整台垂直平移方向不變 | pedestal up 3m, direction unchanged | 平穩揭露 |
| Barrel roll 翻轉 | 沿軸翻一圈 | barrel roll 360 over 3s | 失重、炫技（慎用） |
| Hyperlapse 移動縮時 | 邊移動邊縮時 | hyperlapse walk station to park | 時間流逝、旅程 |
| Long take 一鏡到底 | 不剪接跟到底 | one long take, no cuts, follow subject | 連貫、真實（我們主力） |
| Steadicam | 平順不晃移動 | steadicam behind subject, gimbal-smooth | 沉浸跟隨 |
| Follow 背後跟拍 | 落後跟在後方 | follow shot from behind, slight distance | 代入、懸念 |
| Locked-off 固定 | 機不動只有主體動 | locked-off tripod, only people move | 觀察、對比（生成慎用） |
| Fly-through 穿越 | 穿窗門進空間 | fly through window toward desk | 穿越、開場（仙俠穿越） |

### 角度構圖與時間效果
| 名稱 | 畫面效果 | 提示詞寫法 | 適用情緒 |
|---|---|---|---|
| Low angle 仰角 | 低處往上 | low angle near ground looking up | 英雄登場、霸氣 |
| High angle 俯角 | 高處往下、主體渺小 | high angle, subject looks small | 無助、迷失 |
| POV 主觀 | 角色眼睛看 | POV shot opening door | 代入 |
| Over-the-shoulder 過肩 | 越肩拍對方、肩微糊 | OTS dialogue, foreground shoulder soft | 對話關係 |
| Bird's-eye 鳥瞰 | 正上方往下 | bird's-eye top-down | 圖案、陣勢（太極圖） |
| Deep focus 深焦 | 前後景都清 | deep focus foreground to background | 資訊同框 |
| Establishing 定場 | 開場遠景交代地點 | establishing wide of town | 開場定位 |
| Extreme close-up 大特寫 | 局部滿畫面 | ECU on eyes only | 情緒錨點 |
| Rack focus 焦點轉移 | 焦點前後移 | rack focus cup to person over 1s | 注意力轉移 |
| Handheld 手持 | 輕微晃動 | handheld slight shake, from behind | 真實、緊張 |
| FPV 穿越機 | 高速穿梭 | FPV through forest to river | 速度、衝擊 |
| Dutch angle 荷蘭角 | 畫面歪斜約15度 | dutch angle 15 degrees | 不安、失衡 |
| Slow motion 慢動作 | 動作放慢 | slow motion water splash | 細節欣賞 |
| Speed ramp 速度漸變 | 同鏡中途變速 | normal, slow at jump peak, back | 爆發點強調 |
| Time-lapse 縮時 | 小時壓秒 | time-lapse dusk to night lights | 時間 |
| Freeze frame 定格 | 停住一拍 | freeze on turn, hold 1s | 記憶點 |
| Bullet time 子彈時間 | 時間停機繞轉 | bullet time orbit at jump peak | 高潮定格環繞 |

### 轉場剪接
| 名稱 | 畫面效果 | 提示詞寫法 | 適用情緒 |
|---|---|---|---|
| Jump cut 跳接 | 同構圖時間跳 | jump cuts same framing, prep process | 節奏、省略 |
| Match cut 匹配 | 同形狀/動作接下鏡 | match cut cup circle to full moon same position | 詩意連接（Match Cut 獨立欄） |
| Whip pan 甩鏡 | 快速橫搖模糊接 | whip pan right into next location | 速度換場 |
| Cross dissolve 溶解 | 疊化 | 1s cross dissolve morning to night same room | 時間流逝 |
| Wipe 擦除 | 邊界移動換畫面 | wipe left to right | 明快換場 |
| Smash cut | 突切反差場景 | smash cut quiet bedroom to noisy street | 衝擊 |
| J-cut | 下場聲音先進 | J-cut waves sound before sea shot | 預告、連貫 |
| L-cut | 上場聲音延續 | L-cut to listener, voice continues | 情緒延續 |
| Insert 插入 | 細節特寫再回 | insert hand turning key, back to scene | 因果細節 |
| Morph cut | 同構圖平順接 | morph cut remove retake invisibly | 修剪 |
| Fade to black | 漸暗全黑 | fade to black 1s, fade in next | 段落結束 |
| Iris out 圓形收合 | 圓窗縮小變黑 | iris out centered on subject | 老電影結尾 |
| Cutaway 切出 | 切反應再回 | cutaway to audience reaction, back | 反應、掩護剪點 |
| Cross-cutting 交叉 | 兩場交替越剪越短 | cross-cut chase, shots shorten | 追逐張力 |
| Montage 蒙太奇 | 短鏡壓時間 | montage 7 short shots one month practice | 成長壓縮 |

捨棄：其餘 192 個非運鏡包（artstyle/diagram/lp/photo/ui/motion 圖形動效）、畫廊本體與 skill 本體不裝、範例秒數不當標準。來源 https://github.com/showheyohtaki/motion-prompt MIT（Copyright Shohei Ohtaki）。

## 五、2026-12-20 比對補強（運鏡 9 招對照）
- Truck 橫移獨立詞條：鏡頭橫向平移、主體可不跟著同速走，前景產生視差。寫法：truck left/right, foreground parallax, subject not locked to camera speed。與 Tracking（並排同速跟主體）不是同一件事。
- 起訖構圖必寫：運鏡寫「從什麼景別/距離，到什麼景別/距離」加秒數與主體保持方式，沒有終點容易亂漂。例：slow dolly in from medium shot to close-up over 4s。
- 一線簡版（臨時貼給 Gemini 用）：Camera: slow dolly in from medium shot to close-up over 4s, real camera movement not zoom, subject stays centered, natural background parallax, subtle handheld breathing, no face distortion。
- Handheld 劑量：subtle handheld breathing, stable framing, no jitter。呼吸般輕微漂移，不是左右抖，抖是廉價 AI 晃動感。
- 失敗模式先防：Orbit 太快臉漂背景融化；Pan/Tilt 主體跟著滑走；Dolly in 太近臉透視變形、皮膚細節過量；只寫名稱沒秒數距離，模型常把 dolly 做成 zoom。
