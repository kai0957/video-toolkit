# 知識短片配方（HyperFrames＋WhisperX 精華，2026-12-20）

來源：導演 13 工具清單（X @lwssfxhj，2026-12-20 Kai 餵）逐項比對後，只有這兩個是增量；其餘 Wan2.2／ComfyUI／FFmpeg 已在 Colab 流程、剪輯走 EditKin 配方、語音 BreezyVoice 已定案，不重複收。
本體不裝、不燒額度；以下只取方法，數字為上游宣稱未實跑，真做第一支知識短片時驗證再升標準。

## 何時走這條（決策門檻）
- 走 HTML 合成：知識／教學／榜單／數據型短片，畫面是文字、圖表、卡片、數字動畫，要改字改數重出不重生。
- 不走：真人、劍客、場景連貫那類生成影片，仍走 Colab＋Phantom 鎖臉；HTML 合成救不了臉與運鏡。
- 批次才值得：單支用剪輯計畫表手剪即可；同版型要出多支（每日榜單、系列知識）才上 HTML 模板，一次寫版型、換資料重渲。

## HyperFrames 精華（heygen-com/hyperframes，Apache-2.0）
- 機制：HTML/CSS/JS 寫畫面＋可 seek 的動畫時間軸，headless Chrome 逐格擷取、FFmpeg 編碼成確定性 MP4；改一個數字重渲結果可預期，不像生成模型每次漂移。
- 取用方式：只學「版型即程式」——安全區（重要元素避平台按鈕與說明區，已取）、字級與留白用 CSS 變數鎖、每段起訖秒數寫在標記上、資料與版型分離（JSON 餵內容）。
- 成本警告（既有紀錄）：社群實測裝官方 Skill 後 token 從 53 萬飆到 129 萬；不裝 skill、不整包載入，真要跑先小樣本一支量 token 再決定。
- 驗收：逐格截圖查文字溢出、安全區、數字對齊（tabular numbers）；與 editing-plan.md 同一套驗收，不另立標準。

## WhisperX 精華（m-bain/whisperX，BSD-2-Clause）
- 補的缺口：現有 SmartSub 是字幕一站式候選但未實跑、無逐字時間；Whisper 原生時間戳是句級、可差數秒，逐字跳字幕／卡拉 OK 式高亮會飄。
- 機制：VAD 切段→Whisper 轉錄→wav2vec2 強制對齊給每字起訖時間；說話者分離（pyannote）需 Hugging Face token，單人口播不用開，少一個授權面。
- 取用方式：知識短片口播先出逐字時間軸 JSON，字幕斷句與高亮跟時間軸走，不手key秒數；繁中對齊模型品質未驗，第一支先拿 30 秒口播驗對齊誤差與錯字率，不合格退回 SmartSub／手動斷句。
- 授權注意：本體 BSD-2-Clause，但對齊與分離模型各有授權，商用前查該語言模型卡；不克隆他人聲音（同 SmartSub 邊界）。

## 串法（真做時）
口播稿→BreezyVoice 或真人錄→WhisperX 逐字時間軸→HTML 版型吃時間軸排字幕與圖表進場→渲染 MP4→editing-plan 驗收。任一環未驗證先標未驗證，不宣稱成品。

## 補強（2026-12-20 X @cc777ai 27 skill 清單逐項比對）
來源貼文挑 7 個，本體全不裝；以下只取兩個真缺口，其餘重複捨棄（見下）。
- 逐字稿驅動剪輯（herk-edit-kit 概念，授權未明 NOASSERTION 只學方法不複製）：口播先轉逐字時間軸，刪靜音／口誤／重講先出剪輯清單（EDL）附理由、人核准才渲染，剪完產重計時逐字稿讓字幕跟上；切點看波形平坦段不只看逐字時間，免切掉字尾。我們 editing-plan 只有計畫表、WhisperX 只有時間軸，缺這段「文字即時間軸」閉環，真剪口播時照此串。
- 純程式確定性動畫（stickman／explainer-video 概念，MIT）：無真人知識片可用程式逐格畫（白板逐筆、線條角色、Three.js 場景）本機渲染，零生成額度、角色不漂移；與 HyperFrames 同屬確定性路線，差在畫面是繪製動畫不是圖文卡。適合命理／中醫講解這類不露臉內容，列為知識短片第二種畫面來源，真做先 20 秒預覽核准再全片。
- 捨棄：ffmpeg-skill（FFmpeg 已在流程）、anything2explainer（本配方串法已涵蓋，黑箱一鍵不取）、bang-motion（HyperFrames 動態字幕重複）、china-city-promo（城市宣傳結構與台中文青短片重複且中國城市取向）、explainer 複刻爆款頻道風格（只學拆解方法走 shot-breakdown，不複製他人視覺識別）。

## 封面／標題卡 Style×Layout（2026-12-20 X @half_of_snow 清單比對補強）
來源 JimLiu/baoyu-skills（MIT，28.5k 星）本體不裝（20+ skill 整包上下文太重，作者亦警告只裝需要的）；只取封面與圖文卡的拆法，補我們 HyperFrames 版型缺的選型步驟：
- 風格（Style，美學）與版式（Layout，資訊密度）分開選再組合，不綁死一套模板；封面用 sparse（1–2 個重點：標題＋一個視覺錨），知識卡 balanced（3–4 點），清單／榜單 list，教學流程 flow；密度超標先砍內容不縮字級。
- 先選組合給 Kai 看預覽方向再產全套，避免整套做完才發現風格不對；同系列固定一組 Style×Layout＋色盤，換資料不換版（同 HyperFrames 資料版型分離）。
- awesome-nano-banana-pro-prompts 同理只作預覽選方向：看圖挑構圖／質感方向後用 visual-prompt 自寫提示詞，不複製上萬條提示詞庫進 toolkit。

## Motion designer 20 repos（2026-12-20 X @0xCarnagee 清單逐項比對）
Kai 說有些很可以用；本體全不裝，只補真缺口。已有的不重收：HyperFrames（本配方主力）、explainer-video（上段已取）、Manim／Blender MCP（導演清單與 Bob 比對已判：知識動畫與 3D 管線目前無需求，觀察）。
- 動效時間尺（LottieFiles/motion-design-skill，MIT）：我們有版型與運鏡詞彙，缺確定性動畫的 timing／easing／choreography 尺。補規則：進場先定誰先誰後與間隔（stagger），同一支片只用一組 easing 家族，重要元素慢、次要快；寫版型前先列表（元素／開始／持續／easing）再寫程式，不邊寫邊猜感覺。數字尺真做第一支時實測校準，不抄上游宣稱。
- 逐格驗證迴圈（NiazMorshed2007/reanimate，MIT）：補 shot-breakdown 與審片迴圈缺的量化驗收——參考與成品同 viewport／fps 錄製逐格比，時序誤差、活動曲線、差異圖量化，迭代上限先定（上游五輪、80ms 為其宣稱目標未實測）；學方法不複製他人動畫資產，字體圖像程式換自己的。適用複刻運鏡節奏與版型動效回歸檢查。
- 等角解說物件（wheresryan22/anatomy，MIT）：把抽象概念做成可運作的等角 SVG 物件（四階陰影、即時讀數、緩動），是知識片第三種畫面來源，也對 onworks 解剖／穴位互動方向；3D 模式 beta 未驗。注意其 publish 腳本會推 GitHub 開 PR，未經 Kai 同意不跑。
- 轉場詞彙（Jakubantalik/transitions.dev，自有授權商用免費宣稱待查原文）：43+ CSS 轉場配方與 reduced-motion 版本、transitions-polish 統一速度尺；只作查表挑轉場與校速度，不整包貼入，授權查清前不複製程式碼。
- 時間軸引擎選型（greensock/gsap-skills MIT／GSAP 本體自有授權免費宣稱；juliangarnier/anime MIT；motiondivision/motion MIT）：HyperFrames 之下需要 JS 時間軸時優先 MIT 的 anime／motion，GSAP 授權非開源、條款可變，只在需要其插件時評估；不三套一起上。
- 3D 場景技能路由（CloudAI-X/threejs-skills MIT、scottstts/Threejs-Awesome-Graphics-Agent-Skills MIT、gokayfem/shader-skills MIT、mrdoob/three.js 本體）：真要 Three.js 場景才用，依 router 只拉當下需要的一支（相機／材質／後製／視覺驗證），不整包載入；shader 除錯弱是已知限制，黑畫面先查 uniforms 與色彩空間。
- 備援渲染器（remotion-dev/skills 無授權檔、Remotion 本體 3 人以上公司需付費授權；motion-canvas/motion-canvas MIT 有預覽編輯器）：與 HyperFrames 重複，HyperFrames Apache-2.0 為主力；Remotion 只在需要 React 生態或其字幕工具時再評估授權，Motion Canvas 列確定性動畫備援。
- 3D 資產觀察（sparkjsdev/spark 高斯潑濺渲染、microsoft/TRELLIS.2 圖生 3D、ahujasid/blender-mcp、EL4CTEO/blender-skills）：小孩臥室／產品展示真要 3D 時再評估，模型授權與硬體需求未查，不先裝。

## 參考複刻專案模型（PopostAI/popost 方法，2026-12-20）

本體不裝（npm 全域＋背景自動更新、託管模型/API key、平台抓取未審，見 sources/popost.md）；只取三個方法補圖文輪播缺口：

- 影片與輪播同一專案模型：先列元素清單（每頁/每鏡的文字、圖、圖層順序、時間軸、轉場）當規格，生成只是填元素；改文案換圖只改元素不整支重生（同 HyperFrames 資料版型分離，延伸到輪播）。
- 靈感到 brief 標準欄位：參考連結、學什麼（結構/節奏/hook 三選一寫明）、不學什麼（他人視覺識別與內容不複製）、自家素材、目標平台與尺寸。沒有這五欄不開工，避免複刻變抄襲。
- 模板先選型再產：依目的選類（知識解說/產品/帶貨/品牌短片/輪播清單），同系列固定一組版型換資料不換版；模板本體不複製，只用分類當檢查清單。

## 自媒體 6 skill（2026-12-20 X @kkkm2238 清單逐項比對）
本體全不裝；星數與播放數據為貼文宣稱未驗證。已有捨棄：simon-skills 不露臉成片（白板／確定性動畫＋HyperFrames 已涵蓋）、Auto-Redbook 小紅書出圖（輪播專案模型＋Style×Layout 已涵蓋，平台非主力）、Humanizer-zh（正是 humanizer-zh-tw 上游，今日兩批補強待 Kai 點頭未擅併）。
真缺口補兩條：
- 開頭鉤子與封面字階（social-media-skills hook 概念＋xiaohongshu-ops 封面大字小字概念，只學方法）：每支知識／品牌片開工先寫前 3 秒一句鉤子（問題／反差／結果先行三選一，不釣魚不誇大，內容兌現得了才用）；封面字分三階，大字只放結論或衝突、小字補對象或條件、角標放系列名，手機縮圖尺寸下大字可讀才過。我們原有封面 sparse 選型，缺鉤子句式與字階檢查。
- 切片選段標準（weiyu-vibevideo 切片概念，只學選段方法不複製版式）：長片切短先逐字稿標候選段，每段要有獨立起承轉合（鉤子→論點→收尾句），無前後文也能懂；關係／人物圖只在講多人關係時用圓窗輔助，不當裝飾。我們有逐字稿驅動剪輯，缺「哪段值得切」的判斷尺。

## 實跑驗收（2026-12-20 第一支，合谷穴 20 秒）
- 成品 `~/workspace/video-projects/knowledge-short-20261220/hegu-20s-v2.mp4`：1080×1920、24fps、20.000 秒、約 0.6MB；本地逐格繪製 480 格約 38 秒、零生成額度。
- 此環境 headless Chrome 被政策擋，HyperFrames 本體未跑，改 PIL 確定性逐格驗同一原理（資料版型分離、安全區、動效時間表、單一 easing、轉場 0.3s）；逐格截圖無空白溢出、blackdetect 無黑段。
- 教訓：淡入必須透明疊層 alpha 合成，整圖 blend 會洗掉先進元素。
- 仍未驗：語音＋WhisperX 繁中逐字對齊（本支靜音）、HTML 渲染器本體、示意圖換真素材。
