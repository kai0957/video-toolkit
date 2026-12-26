# Concat（2026-12-20 Kai 餵 X @0xGky 8 套技能包第 6 項，只讀未裝）
- repo：jub0t/Concat，開源 CapCut 替代，28,614 星（2026-12-20 查），AGPL-3.0-or-later（年營收 US$100k 以下另有 Free Licence，商用前查 LICENSING.md），beta。
- 能力（README 宣稱，未實跑）：全本地離線、自動字幕、聲音隔離、TTS＋聲音克隆、去背／色鍵／遮罩、關鍵影格曲線、速度曲線、修復至 2K＋防抖、多軌多時間軸、4K60 10-bit 匯出、proxy 剪 4K、繁中介面。
- 對 agent：內建 MCP server（concat --mcp）＋ JSON-RPC API，AI 可直接剪；.claude/skills/run-concat。
- 與我們比對：editing-plan 計畫表＋EditKin 引擎（免費閉源 0.16+、未簽安裝約 1.4GB）已有剪輯路線；Concat 真增量是開源可審、MCP 原生、字幕／去背／聲音隔離一體本地，補 EditKin 閉源與 SmartSub／WhisperX 分散的缺口。貼文「約 50 工具一鍵成片」為行銷說法，README 未證實，不取。
- 捨：整包安裝（Kai PC 舊、未批准）、聲音克隆（需授權邊界）、未簽 Windows build 直接跑（SmartScreen 警告，裝前驗 checksum）。
- 套用：列為剪輯引擎候選，與 EditKin 二選一實測——同一支短片計畫表餵兩邊比字幕準度／繁中／速度，贏的當主力。未實跑前不升標準、不裝本體。
- 2026-12-26 週檢：12-23 字幕修正「無空格文字在詞間切分」（#1095），正對繁中字幕斷句，列入與 EditKin 二選一實測的比項（繁中斷句準度）；同日新增 Android 編輯器。授權 AGPL-3.0 未變（GitHub 查證），29,721 星。未實跑、未批准不裝。
