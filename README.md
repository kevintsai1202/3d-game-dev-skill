# 3D 遊戲開發技能（3d-game-dev）

一套給 AI Agent 用的 3D 遊戲開發技能：把「畫面更逼真、手感更好」這種
形容詞，翻譯成 20 個遊戲工業概念並實作——使用者不用先學術語，
AI 自己對症下藥。

## 五層 24 個概念

1. **光影與質感**（消除塑膠感）：HDRI/IBL、Contact Shadows、
   Triplanar Mapping、Exponential Height Fog、ACES＋LUT 調色
2. **遊戲手感**：Hitstop 打擊頓幀、Coyote Time 土狼時間、
   Input Buffering 輸入緩衝、Spring-Damper 彈簧阻尼、
   Non-Linear Easing、Anticipation & Follow-Through
3. **鏡頭與沉浸感**：Trauma-Based Screen Shake、Damped Look-Ahead
   Camera、Dynamic FOV、Diegetic UI
4. **底層與效能**：Fixed Timestep、GPU Instancing、Object Pooling、
   Spatial Partitioning、Procedural Audio Synthesis
5. **角色資產生產**：動漫角色轉 3D——參考圖先行、分件建模與墨線、
   品質門檻提示、長跑 Agent 管理

## 內容

- `SKILL.md` — 技能主文件：核心原則、症狀診斷表、24 個概念的
  用途／做法／參數／坑、標準工作流程、萬用升級 Prompt、驗收清單

## 使用方式

把整個資料夾放進你的 Agent 技能目錄（例如 Muse 的 custom skills），
或直接把 `SKILL.md` 貼給任何能寫程式的 AI，說「用這個技能升級我的
3D 遊戲」即可。適用 Three.js／WebGL，也適用 Unity／Godot／Unreal
的概念對照。

## 經驗筆記

- 一次改一層：20 個全上會互相干擾，出問題不知道是哪個
- 參數集中 CONFIG：強度、時間、距離都留常數，用感覺微調
- 驗收看證據：前後截圖、FPS 數字、實際按鍵，沒跑過就說沒跑過

## 來源

前 20 個概念整理自 @prompt_case 2026-12-25 的 Threads 貼文：
https://www.threads.com/@prompt_case/post/DhXpj52penh
第五層整理自 Ryan Tsai（@rt2026mech）的貼文與免費指南：
https://ryantsai.gumroad.com/l/anime-character-to-3d
診斷表、工作流程與參數建議為凱文大叔依實作經驗補充。
