---
name: 3d-game-dev
description: |
  Build and upgrade 3D games with AI coding agents (Three.js / WebGL /
  Unity / Godot / Unreal) by translating vague requests like「畫面更逼真」
  「手感更好」into the game-industry techniques that actually produce
  them: HDRI/IBL, contact shadows, triplanar mapping, height fog, ACES
  tone mapping + LUT grading, hitstop, coyote time, input buffering,
  spring-damper motion, non-linear easing, anticipation/follow-through,
  trauma-based screen shake, damped look-ahead camera, dynamic FOV,
  diegetic UI, fixed-timestep physics, GPU instancing, object pooling,
  spatial partitioning, procedural audio. Use when Tsai asks to 做 3D
  遊戲、升級 3D 畫面、消除塑膠感、改善遊戲手感／打擊感、鏡頭震動／
  跟隨、效能卡頓／幀率、Three.js 場景優化，或貼上一個 3D demo 要
  變得像正式作品。也涵蓋動漫角色轉 3D 資產生產：參考圖、
  clay head、hair sheet、turnaround、墨線、品質門檻提示、
  長跑 Agent 管理。
metadata:
  trigger: 3D 遊戲、Three.js、WebGL、遊戲手感、打擊感、塑膠感、HDRI、接觸陰影、土狼時間、輸入緩衝、鏡頭震動、固定物理步長、InstancedMesh、物件池、幀率優化、動漫角色轉3D、turnaround、墨線
  source: "第五層整理自 @rt2026mech 2026-12-25 Threads 貼文與其免費指南（Gumroad）；前四層整理自 @prompt_case 2026-12-25 Threads 貼文「20 個遊戲工業專有概念」與其留言串（含萬用升級 Prompt），由 Tsai 要求整理成技能；留言中「AI 應該自己預測我要什麼，而不是要我找專業名詞」的反對意見已納入核心原則"
  revision: "2026-12-25"
---

# 3D 遊戲開發技能（3d-game-dev）

## 核心原則

1. **翻譯，不要反問名詞。** 使用者說「更逼真、手感更好、不要塑膠感」時，
   你的工作是自己把形容詞翻譯成下面 20 個工業概念並實作，不要要求使用者
   先學會術語——用 AI 就是要它預測你要什麼。回報時用白話講做了什麼、
   效果是什麼，術語只當附註。
2. **一次一層，不要 20 個全上。** 全上會互相干擾（霧＋調色＋FOV 同時改，
   出問題不知道是哪個），效能也爆。先診斷症狀屬於哪一層，只改那一層，
   驗收通過再進下一層。
3. **參數先給可調的預設值。** 每個技術都要留出常數（強度、時間、距離），
   集中放在一個 CONFIG 物件，讓使用者用感覺微調，而不是改程式邏輯。
4. **驗收看證據。** 改完要實際跑：截圖看畫面、量 FPS 與 frame time、
   實際按鍵測手感。沒跑過就說沒跑過，不要宣稱「已升級完成」。
5. **效能預算先行。** 目標先講清楚（例如桌機 60 FPS、手機 30 FPS），
   新增效果前先估成本；掉幀時先砍裝飾效果，不要砍玩法。

## 症狀診斷表（先對症，再下藥）

| 症狀 | 先查哪一層 | 優先技術 |
| --- | --- | --- |
| 塑膠感、廉價、像玩具 | 光影質感 | HDRI/IBL、Contact Shadows、ACES＋LUT |
| 物件飄在空中、不接地 | 光影質感 | Contact Shadows、AO |
| 地形／山壁紋理被拉長 | 光影質感 | Triplanar Mapping |
| 場景平面、沒深度 | 光影質感＋鏡頭 | Exponential Height Fog、Dynamic FOV |
| 打擊軟弱、沒拳拳到肉 | 手感 | Hitstop、Trauma Shake、Procedural Audio |
| 操作卡、跳躍常失敗、按鍵被吃 | 手感 | Coyote Time、Input Buffering |
| 移動僵硬、像機器人 | 手感 | Spring-Damper、Non-Linear Easing、Anticipation |
| 鏡頭晃到頭暈、跟不上 | 鏡頭 | Damped Look-Ahead、Trauma Shake（衰減） |
| 速度感不足 | 鏡頭 | Dynamic FOV |
| 高刷螢幕跑太快、低幀穿牆 | 底層 | Fixed Timestep |
| 物件一多就卡 | 底層 | GPU Instancing、Spatial Partitioning |
| 偶發頓一下（GC） | 底層 | Object Pooling |
| 沒音效素材、聲音單調 | 底層 | Procedural Audio Synthesis |

## 第一層：光影與質感（消除塑膠感）

### 01. HDRI / IBL（環境貼圖照明）
- 用途：用一張環境圖同時提供照明與反射，金屬、玻璃、水面立刻有重量感；
  取代「一盞方向光＋環境光」的死板打光。
- 做法（Three.js）：`RGBELoader` 載入 `.hdr` → `PMREMGenerator` →
  `scene.environment`；背景可另外用純色或模糊版，不要直接把 HDRI 當背景
  除非場景需要。
- 參數：`environmentIntensity` 先 0.6–1.0；材質 `roughness` 拉開差距
  （金屬 0.2–0.4、塑膠 0.6–0.8、布料 0.9+），全場景同 roughness 是塑膠感主因。
- 坑：HDRI 太亮會洗掉陰影層次；室內場景用室內 HDRI，戶外用天空 HDRI，
  不要混用。

### 02. Contact Shadows（接觸陰影）
- 用途：補物體與地面交界的微暗影，解決「飄在空中」。
- 做法：Three.js 用 `@react-three/drei` 的 ContactShadows 或自製
  shadow-catcher 平面＋模糊；一般引擎開 SSAO/GTAO 也有效。
- 參數：模糊半徑與不透明度寧小勿大（opacity 0.3–0.5），太黑像貼了黑膠帶。
- 坑：即時 shadow map 解析度不足時邊緣會抖；靜態場景優先烘焙。

### 03. Triplanar Mapping（三平面貼圖）
- 用途：地形、岩壁、程序化幾何不用拆 UV，依世界座標三軸投影混貼圖，
  消除斜坡拉伸。
- 做法：自訂 shader 以法線權重混合 X/Y/Z 三個投影；Three.js 可用
  `onBeforeCompile` 注入，或找現成 triplanar shader chunk。
- 參數：混合銳利度（blend sharpness）先 4–8，太低會糊、太高有接縫。
- 坑：三倍貼圖取樣成本，行動裝置慎用在大面積。

### 04. Exponential Height Fog（指數高度霧）
- 用途：霧隨距離與高度衰減，拉出遠中近層次與空間壓迫感。
- 做法：Three.js `scene.fog = new THREE.FogExp2(color, density)` 是距離版；
  高度版要自訂 shader 或用引擎內建（Unreal 直接有）。
- 參數：density 先 0.008–0.02 依場景尺度調；霧色要跟天空／背景同色系，
  不然遠景會浮出一塊色差。
- 坑：霧太濃會吃掉玩法資訊（看不到敵人／目標），先確保遊戲距離內清晰。

### 05. ACES Tone Mapping ＋ Color Grading / LUT（電影調色）
- 用途：把來源不一的模型黏進同一個世界觀；ACES 讓高光自然滾降，
  不再死白爆掉。
- 做法：Three.js `renderer.toneMapping = THREE.ACESFilmicToneMapping`、
  `toneMappingExposure` 先 1.0–1.2；LUT 用後處理 pass 疊上，
  強度可調（先 0.5 混和，不要全吃）。
- 參數：先定曝光再上 LUT；LUT 是風格選擇（冷青、暖黃、褪色），
  一個遊戲只選一種主色調。
- 坑：UI 不要被 LUT 染色，UI 層分開渲染或最後疊加。

## 第二層：遊戲手感 Game Feel

### 06. Hitstop / Hit-Freeze（打擊頓幀）
- 用途：擊中瞬間凍結 30–60ms，碰撞立刻有重量。
- 做法：命中時把 `timeScale` 降到 0.05 持續 hitstop 時間後恢復；
  用不受 timeScale 影響的真實時鐘計時，避免凍結把自己也凍住。
- 參數：輕擊 30ms、重擊 60–90ms；連段遊戲要能被下一個輸入取消，
  不然會覺得卡。
- 坑：頓幀期間鏡頭震動與音效要照常播，全部凍住反而像當機。

### 07. Coyote Time（土狼時間）
- 用途：走離平台邊緣後保留約 0.1 秒起跳容錯，大幅降挫敗感。
- 做法：離地後記錄 `lastGroundedTime`，跳躍判定改為
  `now - lastGroundedTime <= coyoteTime`。
- 參數：0.08–0.12 秒；平台跳躍遊戲可到 0.15 秒。
- 坑：跟二段跳同時存在時要分開計數，別讓土狼時間吃掉二段跳。

### 08. Input Buffering（輸入緩衝）
- 用途：提前記住落地／動作結束前的按鍵，時機一到立刻觸發，操作絲滑。
- 做法：按鍵事件寫入 buffer 帶時間戳，角色進入可行動狀態時檢查
  buffer 內未過期的指令並執行。
- 參數：緩衝窗 0.1–0.15 秒；跳躍、攻擊、閃避都適用。
- 坑：緩衝太長會「自己動起來」，玩家覺得失控；每個動作獨立緩衝。

### 09. Spring-Damper Physics（彈簧阻尼）
- 用途：角色、鏡頭、懸吊、UI 的移動帶彈性回彈，取代等速直線。
- 做法：每幀用彈簧公式更新速度與位置（stiffness／damping 兩參數），
  或用 `damp` 指數趨近（Three.js `MathUtils.damp`）做簡化版。
- 參數：damping ratio 0.7–1.0（略欠阻尼有生命感、過阻尼像泡水）；
  鏡頭用高 damping、UI 彈跳用低 damping。
- 坑：彈簧在變動 frame time 下不穩定，要跟固定步長（16）一起用。

### 10. Non-Linear Easing（非線性緩動）
- 用途：位移、縮放、淡入淡出「快出慢收」，抹除機械感。
- 做法：所有 tween 預設 Ease-Out（Cubic／Expo）；進場 Ease-Out、
  退場 Ease-In、來回 Ease-In-Out。
- 參數：UI 動畫 150–300ms；超過 400ms 玩家會覺得拖。
- 坑：遊戲核心移動（走路、瞄準）不要套 easing，那是手感層 07–09 的事。

### 11. Anticipation & Follow-Through（預備動作與慣性跟隨）
- 用途：發力前微蓄力、急停時微過衝，專業動畫與 AI 預設動作的分水嶺。
- 做法：攻擊／跳躍前加 80–150ms 反向小位移；停止時讓身體／武器
  多滑 2–5% 距離再回正；布料、頭髮、尾巴用延遲跟隨（lag）。
- 參數：蓄力幅度小到「感覺得到、看不太出來」；過衝跟速度成正比。
- 坑：預備動作會增加輸入延遲感，競技／反應型遊戲要縮到最短或只做視覺層。

## 第三層：鏡頭語言與沉浸感

### 12. Trauma-Based Screen Shake（創傷值鏡頭震動）
- 用途：用 Perlin noise＋指數衰減取代隨機亂晃，震得有力又不頭暈。
- 做法：維護 `trauma` 值（0–1），受擊／爆炸時加值，每幀衰減；
  實際偏移 = noise(t) × trauma²（平方讓小震動更輕、大震動才爆發），
  套在鏡頭位置與旋轉（roll 最有感）。
- 參數：衰減速度先 1.2–1.6/秒；最大角度偏移 2–4 度。
- 坑：震動不要動到準星／UI；提供關閉或減弱選項（暈眩友善）。

### 13. Damped Look-Ahead Camera（阻尼預判鏡頭）
- 用途：跟隨帶微延遲並提前偏向移動方向，高速移動視野依然穩定。
- 做法：目標點 = 角色位置 ＋ 速度方向 × lookAhead 距離，
  鏡頭以 damp 趨近目標點；瞄準時 look-ahead 改偏向準星方向。
- 參數：lookAhead 先 1.5–3 公尺（依場景尺度）；damp lambda 先 4–6。
- 坑：方向快速反轉時鏡頭會甩，look-ahead 要平滑過渡不要瞬跳；
  鏡頭碰撞（穿牆）要另外做 raycast 拉近。

### 14. Dynamic FOV（動態視野縮放）
- 用途：衝刺／加速／俯衝時微拉寬視角，不改速度數值就引爆速度感。
- 做法：FOV 依速度在 base 與 base+boost 間 damp 插值；
  同步加輕微鏡頭後拉或速度線效果更完整。
- 參數：boost 先 +6–10 度；變化速度要慢於速度變化，不然像呼吸。
- 坑：FOV 變化太頻繁會暈；只在明確加速狀態觸發，不要跟走路速度綁死。

### 15. Diegetic UI（敘事性介面）
- 用途：血條、計速、導航做進 3D 裝備與場景，沉浸感拉滿。
- 做法：Three.js 用 Sprite／CSS2DRenderer／貼圖平面掛在物件上；
  關鍵資訊仍保留一份螢幕 UI 備援，不要為了沉浸犧牲可讀性。
- 參數：世界內 UI 要面向鏡頭（billboard）並隨距離縮放補償。
- 坑：距離遠就看不清；只放「氛圍資訊」，生死資訊（血量低警告）放螢幕層。

## 第四層：底層系統與效能

### 16. Fixed Timestep Physics（固定物理步長）
- 用途：物理與幀率解耦，根治高刷跑太快、低幀穿牆。
- 做法：accumulator 累積真實時間，以固定 dt（1/60）跑物理步，
  渲染時在前後兩物理狀態間插值；單幀最多補跑步數設上限防螺旋死亡。
- 參數：dt 1/60 一般夠用，高速碰撞（賽車、射擊）用 1/120 子步。
- 坑：插值沒做會看到抖動；物理物件位置不要直接綁渲染物件。

### 17. GPU Instancing / InstancedMesh（實例化渲染）
- 用途：上萬棵樹、草、碎片一次 draw call 畫完。
- 做法：Three.js `InstancedMesh`＋每實例 matrix；需要個別顏色用
  `instanceColor`；會動的實例每幀更新 matrix 並標記 needsUpdate。
- 參數：同 geometry＋material 超過約 50 個就考慮 instancing；
  靜態實例設 `instanceMatrix.setUsage(StaticDrawUsage)`。
- 坑：不同材質／貼圖不能併；陰影與剔除以整批為單位，
  分散全地圖的實例要分區分批。

### 18. Object Pooling（物件池）
- 用途：子彈、粒子、敵人重複回收，消滅 GC 突發卡頓。
- 做法：預先建立池，取用時 reset 狀態啟用、不用時停用回收；
  禁止在遊戲迴圈內 new 物件／陣列／向量（重用暫存物件）。
- 參數：池大小依峰值同時存在數 ×1.2；池空時擴容或回收最舊的，
  策略先講清楚。
- 坑：回收時事件監聽、物理 body、材質狀態要清乾淨，不然殭屍狀態串場。

### 19. Spatial Partitioning（空間分割）
- 用途：碰撞／鄰近查詢只算附近物體，大場景效能翻倍。
- 做法：均勻分佈用 Spatial Hash Grid；靜態場景用 BVH
  （Three.js `three-mesh-bvh`）；2D 平面玩法用 Quadtree。
- 參數：格子大小 ≈ 最大物件直徑的 1–2 倍；物件移動跨格要更新索引。
- 坑：物件數少（<200）直接暴力檢測更簡單，不要為了用而用。

### 20. Procedural Audio Synthesis（程序化音效）
- 用途：依撞擊速度、距離、材質即時合成音高與濾波，零素材也有聽覺回饋。
- 做法：Web Audio API：noise buffer＋bandpass filter 做撞擊、
  oscillator＋pitch envelope 做 UI／拾取；參數由事件強度驅動。
- 參數：音高隨機浮動 ±5–10% 避免機關槍感；同時發聲數設上限並做
  voice stealing。
- 坑：瀏覽器要使用者互動後才能啟動 AudioContext；音量先壓低，
  合成音效很容易刺耳。

## 第五層：角色資產生產（動漫角色轉 3D）

前面四層管遊戲本體，這層管「角色從哪來」：把一張動漫角色圖做成
每個角度都像原畫的 3D 模型，再進引擎。流程概念整理自 Ryan Tsai
（@rt2026mech）的免費指南，提示詞原文請下載指南（見來源），
這裡只記流程與判斷原則。

### 21. 參考圖先行（Reference Sheets）

- **用途**：3D 建模最大的坑是角度一轉就不像。先用生圖模型產出
  一整套參考圖，建模時才有依據，不靠想像補背面。
- **做法**：依序準備——高畫質原畫（自己畫或生圖）→ clay head
  （無材質的素模頭，先定頭型比例）→ hair sheet（頭髮分束與走向）
  → turnaround（三視圖／多角度轉台）→ 表情圖。Agent 能直接呼叫
  生圖／生影片工具自動產參考圖時，效果最好。
- **坑**：參考圖彼此不一致（髮型、配色、比例漂移）時，後面全錯。
  先鎖定一張主參考，其餘圖都要對齊它，不一致就重生，不要將就。

### 22. 分件建模與墨線（Head / Hair / Body / Ink Lines）

- **用途**：動漫風格的辨識度在輪廓與墨線，不在寫實材質。
- **做法**：頭、頭髮、身體分開建、分開驗收；墨線（ink lines）
  當獨立系統處理（描邊 shader 或幾何線條），不要畫死在貼圖裡，
  轉角度才不會糊。工具鏈以 Python＋Blender 為主，360° 轉台影片
  可用 ComfyUI workflow 產出驗收。
- **坑**：一次建完整身再回頭修臉，成本最高。頭型不對就停在頭，
  臉過關了才往下做身體。

### 23. 品質門檻提示（Quality Bar / GODPROMPT）

- **用途**：長任務裡 Agent 會敷衍、跳過品質問題，看起來做完其實
  不能用。開工前先把品質標準講死，是這條流程最關鍵的一步。
- **做法**：在同一個 session 裡，先給 Agent 一段「品質門檻」
  提示：不准跳過檢查、每個階段要附證據（截圖／轉台）、發現
  問題要修到過關才准往下。指南附的版本叫 GODPROMPT（源自
  Alex Albert），下載指南取得原文，不要憑印象仿寫。
- **坑**：品質門檻要在開工前、同一個對話裡給；中途換 session
  或做一半才補，約束力大打折扣。

### 24. 長跑 Agent 管理（Long-Run Supervision）

- **用途**：角色轉 3D 通常要跑 8 小時以上，管理方式跟短任務
  完全不同。
- **做法**：
  - 前 2–3 小時不用看，中間產物本來就是崩壞的，看了只會誤判
  - 之後定期抽查進度，發現問題立刻叫它修，不要累積
  - 回饋用「標註過的截圖」圈出問題位置，純文字描述很容易誤解
  - Agent 開始死磕無關細節（例如一根頭髮角度差 2 度）時，
    直接喊停，叫它專注修你指出的問題
- **坑**：用短任務的節奏盯長任務，會在崩壞期下錯誤指令；
  不盯又會讓它在錯誤方向跑一整夜。抽查點要事先約好。

### 角色資產驗收

- [ ] turnaround 每個角度都像原畫，沒有角度一轉就換人
- [ ] clay 階段頭型比例正確，才上頭髮與材質
- [ ] 墨線轉角度不糊、不消失
- [ ] 表情圖與原畫神韻一致
- [ ] 360° 轉台影片檢查過背面與側面，不只看正面截圖

## 標準工作流程

1. **先跑起來看現況。** 截圖＋FPS＋實際操作一遍，記錄症狀對照診斷表。
2. **選一層、挑 2–4 個技術。** 講清楚為什麼挑這些、預期改善什麼。
3. **參數集中 CONFIG。** 所有強度／時間／距離常數放一起，附預設值與單位。
4. **實作後驗收。** 同場景同角度前後截圖對比、FPS／frame time 數字、
   手感類要實際按（或寫自動化輸入腳本重播）。
5. **不對就回滾單一技術。** 一次只撤一個，不要整層推翻重來。
6. **回報用白話。** 「物件不再飄、打擊有頓點、60 FPS 穩住」在前，
   術語與參數表在後，使用者想深挖再展開。

## 萬用升級 Prompt（給其他 AI 用時）

使用者想把需求丟給別的 AI 時，給這段並依專案刪減，不要整包無腦貼：

> 請用以下具體技術升級這款 3D 遊戲的畫面、手感與底層架構，
> 參數集中成 CONFIG 方便我微調，一次改一層並回報驗收結果：
> 1. 畫面：HDRI/IBL 環境照明、接觸陰影、指數高度霧、
>    ACES 色調映射＋電影調色 LUT
> 2. 手感：彈簧阻尼、非線性緩動、打擊頓幀（30–60ms）、
>    土狼時間（0.1s）、輸入緩衝（0.12s）
> 3. 鏡頭：阻尼預判跟隨、創傷值震動（noise＋衰減）、
>    加速時動態 FOV（+8 度）
> 4. 底層：固定物理步長（1/60＋渲染插值）、重複幾何用
>    InstancedMesh、粒子與投射物用物件池

## 驗收清單

- [ ] 同角度前後截圖，塑膠感／飄浮／平面感有可見改善
- [ ] 目標裝置 FPS 達標，frame time 無週期性尖峰（GC／載入）
- [ ] 跳躍、攻擊、閃避實測：土狼時間與輸入緩衝有感但不過頭
- [ ] 鏡頭：高速移動不甩、震動不暈、可關閉
- [ ] 高刷（120Hz+）與低幀（30 FPS）下物理速度一致、不穿牆
- [ ] 所有新參數都在 CONFIG，有預設值與單位註解
- [ ] 沒跑過的項目明說沒跑，不宣稱完成

## 來源與致謝

- 20 個概念清單與萬用 Prompt 整理自 @prompt_case 2026-12-25 的
  Threads 貼文與留言串：https://www.threads.com/@prompt_case/post/DhXpj52penh
- 第五層（角色資產生產）整理自 Ryan Tsai（@rt2026mech）2026-12-25
  的 Threads 貼文：https://www.threads.com/@rt2026mech/post/DhXvJVECNPK
  完整指南（免費，含提示詞與檢查清單）：https://ryantsai.gumroad.com/l/anime-character-to-3d
  作者授權方法用於自己角色（含商用），但請勿轉售指南；本技能只整理
  流程概念，未收錄其提示詞原文。
- 本技能的診斷表、工作流程、參數建議與驗收清單為整理者（凱文大叔）
  依實作經驗補充；留言串中「AI 應自己預測需求、不該要使用者找名詞」
  的意見，成為本技能第一條核心原則。
