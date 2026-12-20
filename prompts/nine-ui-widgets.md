# 前端庫：Astra 九種 UI Widget

來源：felixleezd 於 2026-12-13 在 Threads 展示的 GPT-6.3 Astra UI 設計影片（https://www.threads.com/@felixleezd/post/Dg6M5jKlalb）。
原作者沒有公開原始 prompt，以下每一條都是依畫面反推、可直接貼給 AI 模型（GPT-6.3 Astra / Claude / 其他）生成的複刻 prompt，不是原稿。
影片後段其實還有更多 widget（Quick note、Sound lab、Photo stack、步數圖、世界時鐘、Sun path），這份先收錄開頭九宮格的九種。

## 共通設計語言（九張共用的骨架）

- 每張都是一個獨立小工具卡片：圓角約 24–28px、內距寬鬆、單一主視覺佔 60% 以上面積。
- 標題小而克制：左上小標籤（類別）＋一行名稱，數字用大字重字體當主角。
- 每張只用一個主色＋中性底色，不堆漸層；漸層只出現在「材質本身」是漸層的地方（天空、全息票券）。
- 內容都是完美假資料：短名稱、整數、無缺圖。真實產品要另外處理長文字、空狀態、錯誤狀態。
- 互動都是「一個手勢」：拖、點、滑、切換，不做多步驟流程。

通用前綴（貼在每條 prompt 前面可提高一致性）：

```text
Build a single self-contained HTML file (inline CSS/JS, no external assets).
One widget card, ~360×360px, border-radius 28px, generous padding.
Use a clean grotesque sans (Inter-like), small uppercase category label top-left,
one large numeral or title as the focal point, one accent color only.
Real icons via inline SVG, no emoji. Smooth 60fps motion, respect prefers-reduced-motion.
Include realistic content, no lorem ipsum. Make it fully interactive, not a static mockup.
```

---

## 1. Particle Sculpture — Orbit / Sphere（粒子雕塑）

- **類型**：生成藝術 / 3D 視覺主角卡。適合品牌 hero、音樂播放背景、loading 畫面。
- **視覺分析**：黑底，紫色點陣粒子聚成球體（另有 Torus、Helix 變體可切換），粒子大小隨深度變化，緩慢自轉，滑鼠移動產生視差。文字極少，只有標籤與形狀名稱。
- **關鍵技術**：Canvas 2D 投影或 WebGL points；用球面座標分佈粒子，透視投影＋深度排序。

```text
A dark widget card titled "Orbit" with a real-time particle sculpture:
~3000 violet dots arranged on a sphere surface, rendered on canvas with
perspective projection, dot size and opacity scaled by depth. Slow auto-rotation,
mouse-move parallax tilt. Bottom row: three shape switchers (Sphere / Torus / Helix)
that morph the particles smoothly between forms. Black background (#0a0a0f),
violet accent (#8b7cf6), minimal white labels. No gradients, no glow overload.
```

- **可調參數**：粒子數、主色、形狀組、是否跟隨音訊律動。
- **注意**：低階裝置要降粒子數；加 `prefers-reduced-motion` 靜態版。

## 2. Pocket Drums — BEAT-08（口袋鼓機）

- **類型**：音樂工具 / 互動玩具。適合展示「AI 能做真的能玩的東西」。
- **視覺分析**：橘白配色，4×4 打擊墊格，每格有圖示與名稱（Kick、Snare、Hat…），頂部顯示 120 BPM 與播放鍵，墊子按下有壓縮回饋與亮起狀態，步進器逐格跑燈。
- **關鍵技術**：Web Audio 合成鼓聲（不載入取樣檔）、lookahead 排程器保證節拍準確。

```text
A pocket drum machine widget "BEAT-08": 4x4 grid of pads (Kick, Snare, Hi-Hat,
Clap, Tom, Rim, Shaker, Cowbell...), cream background, orange accent (#ff6a00),
chunky rounded pads with inline SVG icons and tiny labels. Header shows
"120 BPM" with +/- controls and a play button. Sounds synthesized with Web Audio
(no samples). 16-step sequencer: pads light up in time, clicking a pad toggles
its step and previews the sound. Press animation: scale 0.96, 80ms.
```

- **可調參數**：BPM、音色組、格數（8/16 步）、搖擺（swing）。
- **注意**：瀏覽器需使用者手勢才能啟動 AudioContext，第一下點擊再初始化。

## 3. Sky Dial — Alpine Lake 16:50（天空時鐘）

- **類型**：時間 / 環境氛圍卡。適合旅遊、冥想、天氣類產品。
- **視覺分析**：紫色山景剪影＋落日，天空漸層隨時間從清晨藍到黃昏紫再到夜，圓形刻度盤或滑桿控制時間，顯示地名與時刻（Alpine lake 16:50）。漸層用在天空是合理的，因為它模擬真實光線。
- **關鍵技術**：SVG 山形剪影多層視差、依時刻插值天空色票、太陽位置沿弧線移動。

```text
A "Sky dial" widget for an alpine lake: layered SVG mountain silhouettes,
a sun that travels along an arc, and a sky gradient that interpolates through
dawn, noon, golden hour, dusk and night as you drag a circular time dial.
Shows place name "Alpine lake" and current time in large numerals.
Default 16:50, warm violet-orange dusk. Dragging updates sun position,
sky colors, star opacity and water reflection tint in real time.
```

- **可調參數**：地點剪影（山/海/城市）、時間範圍、是否綁真實當地時間。
- **注意**：色票插值要預先定義 5–6 個關鍵時刻，線性混色才不髒。

## 4. Lenticular Pass — Forma® Festival（全息票券）

- **類型**：活動票券 / 會員卡。適合音樂祭、展覽、會員證、邀請函。
- **視覺分析**：彩虹全息漸層隨滑鼠角度流動（lenticular 光柵效果），票面有活動名、日期、條碼/QR 區，字體排版像印刷品。質感來自動態反光，不是靜態彩虹。
- **關鍵技術**：CSS 3D tilt＋`background-position` 隨角度移動的全息漸層＋高光層。

```text
A holographic festival pass widget "Forma Festival": ticket-shaped card with
perforated edge, event name in bold grotesque, date/venue rows, barcode strip.
The surface is a lenticular foil: rainbow gradient shifts with mouse-move tilt
(CSS 3D transform + moving background-position + specular highlight layer).
On touch devices, animate the sheen slowly on its own. Keep text legible:
dark ink on the foil, no white-on-rainbow body text.
```

- **可調參數**：活動名、票種色系（金/銀/彩虹）、是否加 QR。
- **注意**：QR 要用真資料生成，別讓模型畫假 QR 給客戶掃。

## 5. Instant Film — Out of Office（拍立得相片）

- **類型**：相片展示 / 旅遊紀錄。適合個人頁、作品集、回憶類產品。
- **視覺分析**：拍立得白框、底部手寫感標籤（Lago di Braies、Kyoto、On the road），多張可左右滑動切換，照片微傾斜堆疊。溫暖、非科技感，是九張裡的「人味」擔當。
- **關鍵技術**：CSS scroll-snap 或拖曳 carousel、照片用漸層/SVG 風景佔位（正式版換真照片）。

```text
An instant-film photo widget "Out of office": polaroid-style cards with thick
white borders and handwritten-style captions (Lago di Braies, Kyoto, On the road),
slightly rotated in a stack. Swipe or drag to cycle through photos with a
springy throw animation; the next card peeks from behind. Landscape scenes
drawn as layered SVG (lake, mountains, sky) so it works without image files.
Warm off-white background, soft shadow, no UI chrome besides a small counter.
```

- **可調參數**：照片來源、標籤文字、堆疊角度。
- **注意**：正式產品照片要處理載入失敗與直式照片裁切，別只做橫式完美圖。

## 6. Water Tracker — Hydration 1L of 2L（飲水追蹤）

- **類型**：健康習慣 / 進度視覺化。適合健康、習慣養成、目標進度類。
- **視覺分析**：藍色波浪水位佔卡片下半，水面有雙層波浪動畫，進度數字（1L of 2L）壓在水面上方，點 +250ml 水位上升。把「進度條」變成「物理材質」是這張的聰明處。
- **關鍵技術**：SVG path 波浪動畫或 canvas、進度驅動水位高度、數字 count-up。

```text
A hydration tracker widget: a card filled from the bottom with animated blue
water (two overlapping sine waves, slightly different speeds and opacity).
Large numerals "1L of 2L" above the waterline. Buttons +250ml / +500ml raise
the water level with a spring ease and a small splash ripple; reaching the goal
triggers a subtle bubble burst. Deep blue (#1e6fd9) on pale aqua background,
white text where it overlaps water. Persist progress in localStorage.
```

- **可調參數**：目標量、單位、材質（水/咖啡/電量/沙）。
- **注意**：同概念可換材質重用：電量、募資進度、庫存水位都適用。

## 7. Now Playing — Playform Radio（正在播放）

- **類型**：音樂播放器。適合串流、電台、Podcast 介面。
- **視覺分析**：黑底，橘色半圓唱片/聲波圖形當主視覺，曲名與電台名小字排版，播放控制列極簡。沒有專輯封面照片，靠幾何圖形撐場面，成本低又耐看。
- **關鍵技術**：SVG 半圓＋律動 bars、播放狀態切換動畫、進度環或細進度線。

```text
A "Now playing" music widget for "Playform Radio": near-black card, a large
orange semicircle vinyl/disc graphic that rotates slowly while playing,
equalizer bars that animate only in play state. Track title and station name
in small grotesque type, minimal controls (prev / play-pause / next) as inline
SVG, thin progress line with elapsed/total time. Accent orange (#ff7a1a) only.
```

- **可調參數**：主視覺形狀（半圓/唱片/波形）、主色、是否接真音訊。
- **注意**：假播放器做展示可以；接真串流要注意版權與 API 授權。

## 8. Weather — Highlands（天氣卡）

- **類型**：天氣 / 資訊卡。幾乎所有產品都能用到的資訊型卡片。
- **視覺分析**：山地風景當背景層，大溫度數字、條件文字、逐時預報小列。資訊密度是九張裡最高的，但靠大數字＋留白維持清爽。
- **關鍵技術**：背景 SVG 風景隨天氣狀態換色（晴/雨/雪）、逐時溫度小折線或柱狀。

```text
A weather widget for "Highlands": layered mountain landscape background that
changes palette by condition (clear, overcast, rain, snow), huge temperature
numeral, condition label, and a 6-hour forecast strip with small SVG icons
and temperatures. A condition switcher demos all four states with smooth
color transitions. Text sits on a soft scrim for legibility; no glassmorphism
blur panels.
```

- **可調參數**：地點、單位（°C/°F）、預報天數。
- **注意**：真天氣資料要接 API 並處理定位失敗；展示版先用假資料標明。

## 9. Focus Timer — Focus 25 min（專注計時）

- **類型**：番茄鐘 / 計時工具。適合生產力、學習類產品。
- **視覺分析**：薰衣草色底，圓形進度環＋25:00 大數字，開始/暫停一顆按鈕，模式切換（Focus / Break）。九張裡最「產品化」的一張，幾乎可以直接上線。
- **關鍵技術**：SVG stroke-dashoffset 進度環、requestAnimationFrame 或 interval 校正漂移、完成提示音。

```text
A Pomodoro focus timer widget: lavender background (#e6e2f5), circular
progress ring around large "25:00" numerals, mode tabs (Focus 25 / Short 5 /
Long 15), one primary start-pause button and a reset icon. Ring depletes
smoothly, digits use tabular numbers so they don't jitter. On finish: gentle
chime via Web Audio and the ring pulses once. Keyboard: space toggles timer.
```

- **可調參數**：時長組、主色、是否加任務名稱輸入。
- **注意**：分頁切到背景時 interval 會被節流，用結束時間戳計算剩餘才準。

---

## 怎麼用這份庫

1. 挑一張 → 複製「通用前綴＋該條 prompt」→ 貼給 GPT-6.3 Astra（Codex / ChatGPT）或 Claude，產出單一 HTML。
2. 換品牌時只改三個變數：主色、名稱文案、資料內容，骨架不動。
3. 給客戶看之前，補上真實資料的邊界情況：長名稱、空狀態、錯誤狀態——這正是原貼文留言區最多人批評的點（「demo-pretty」）。
4. 九張的共同賣點是「一個材質或一個手勢講完一個功能」：水位、波浪、全息反光、粒子。之後新增 widget 先問：它的材質是什麼？它的手勢是什麼？
