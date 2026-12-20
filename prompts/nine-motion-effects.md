# 網站設計 9 種動效 — Prompt 集

來源：抖音 Leo边减边设计《网站设计师必懂的9种动效》（2026-11-27，https://www.douyin.com/video/7711359316334234899）
說明：影片因抖音登入彈窗無法逐幀核實口播與示範細節；9 種動效名稱來自影片簡介原文，prompt 為助理依術語通用含義反推撰寫，非原作者內容。
整理日期：2026-12-18
用法：每段 prompt 可直接貼給 Claude／ChatGPT／Codex 生成對應動效；把裡的內容換成你的專案即可。全部使用免費開源方案（原生 CSS/JS、GSAP 免費版、IntersectionObserver），不需付費套件。
通用要求（每段都適用）：支援 prefers-reduced-motion 時停用動畫；行動裝置不卡頓；動畫只用 transform 與 opacity，避免 layout thrashing。

---

## 1. 視差滾動 Parallax Scrolling

是什麼：前景與背景以不同速度移動，產生景深。影片示範疑似 Firewatch 官網的分層山景。

Prompt：
```
Build a parallax scrolling hero section for.
Layer the scene into 3-4 depth layers (background sky, mid-ground mountains/objects, foreground silhouette, headline text). As the user scrolls, translate each layer at a different speed (background slowest at 0.2x scroll, foreground fastest at 0.6x) using requestAnimationFrame and CSS transform: translate3d for smoothness. The headline should fade out and scale down slightly as it leaves. Use plain HTML/CSS/JS or React + GSAP ScrollTrigger (free). Respect prefers-reduced-motion by disabling the parallax. Make it responsive: on mobile, reduce layer offsets by half. No external images — draw layers with inline SVG or CSS gradients in.
```
可調參數：各層速度比、層數、標題淡出時機。

## 2. 吸頂導航 Sticky Navigation

是什麼：導航列捲到頂部後固定吸附。影片示範疑似 Apple MacBook Air 產品頁導航。

Prompt：
```
Create a sticky top navigation bar for. It starts transparent over the hero section; once the user scrolls past 80px, it becomes solid with a subtle shadow and shrinks its height from 72px to 56px with a smooth 300ms transition. Include logo left, menu links center, and a CTA button right. Highlight the menu item matching the section currently in view (scrollspy via IntersectionObserver). On mobile, collapse into a hamburger menu with a slide-down panel. Use position: sticky or fixed, plain CSS/JS or React. Respect prefers-reduced-motion.
```
可調參數：觸發捲動距離、收縮高度、毛玻璃 backdrop-filter 強度。

## 3. 滾動漸顯 Scroll Reveal

是什麼：元素捲入視窗時淡入＋上移出現。

Prompt：
```
Add scroll-reveal animations to. Each element starts at opacity 0 and translateY(24px); when it enters the viewport (IntersectionObserver, threshold 0.15), it transitions to opacity 1 and translateY(0) over 600ms with ease-out. Stagger siblings by 80ms each. Animate only once (unobserve after reveal). Provide a reusable utility: a data-reveal attribute in vanilla JS, or a useReveal hook in React. Respect prefers-reduced-motion by showing elements immediately.
```
可調參數：位移距離、時長、stagger 間隔、threshold。

## 4. 懸停選單 Hover Menu

是什麼：滑鼠移到導航項目上展開下拉選單。

Prompt：
```
Build a hover dropdown mega-menu for the item in a top nav. On mouseenter, the panel fades in and slides down 8px over 200ms; on mouseleave it fades out after a 150ms delay so it doesn't flicker. The panel contains. Add a rotating chevron on the trigger. Keyboard accessible: opens on focus, closes on Escape, aria-expanded managed. On touch devices, first tap opens the panel instead of navigating. Plain CSS/JS or React, no paid libraries.
```
可調參數：延遲關閉時間、面板寬度、欄數。

## 5. 開場動畫 Intro / Preloader Animation

是什麼：頁面載入時 logo／標題依序浮現、遮罩退場。

Prompt：
```
Create a page intro animation for. Sequence: full-screen overlay; the logo/wordmark letters fade and rise in one by one (stagger 60ms, 500ms each); a thin progress line grows beneath; then the overlay splits or slides up to reveal the hero, whose headline lines slide up from behind overflow-hidden masks. Total duration under 1.8s, and never block content longer than that even if assets are slow. Run only on first visit per session (sessionStorage flag). Respect prefers-reduced-motion by skipping straight to content. Vanilla JS/CSS or React + GSAP (free).
```
可調參數：總時長、遮罩退場方式（上滑／左右分開／圓形擴散）、是否每次都播。

## 6. 跑馬燈 Marquee

是什麼：文字或圖片條帶自動無限橫向循環，不需使用者操作。

Prompt：
```
Build an infinite marquee strip for. Duplicate the content twice inside a flex track and animate translateX from 0 to -50% linearly, looping seamlessly. Speed: full loop in 20s. Pause on hover. Add gradient fade masks on both edges. Direction left by default; make speed and direction configurable via CSS variables. Pure CSS animation, no JS needed. Respect prefers-reduced-motion by stopping the animation. Works with text items or logo images.
```
可調參數：速度、方向、邊緣淡出寬度、hover 是否暫停。

## 7. 橫向滾動 Horizontal Scroll Section

是什麼：垂直捲動驅動內容區水平移動（與跑馬燈的差別：跑馬燈自動播，橫向滾動由使用者捲動控制）。

Prompt：
```
Create a horizontal-scroll section for. Pin the section while the user scrolls vertically, translating the card track horizontally from 0 to -(trackWidth - viewportWidth) proportional to scroll progress, using GSAP ScrollTrigger (free) with scrub: 1 for smoothness. Show a thin progress bar under the track. Each card is. On mobile (under 768px), fall back to native overflow-x swipe with scroll-snap instead of pinning. Respect prefers-reduced-motion.
```
可調參數：卡片寬度、scrub 平滑度、是否顯示進度條。

## 8. 遮罩展開 Mask Reveal

是什麼：圖片／區塊被遮罩以拉開、擦除方式逐步揭露。

Prompt：
```
Add a mask-reveal effect to. The image starts fully covered by a overlay panel; when scrolled into view, the panel scales/slides away (transform-origin left, scaleX 1→0, 900ms cubic-bezier(0.77,0,0.18,1)) while the image underneath scales from 1.15 to 1.0, creating a curtain-open effect. Trigger once via IntersectionObserver. Alternative variant: clip-path inset animation for a wipe reveal. Provide both variants and let me switch with a data attribute. Respect prefers-reduced-motion.
```
可調參數：遮罩顏色、方向（左→右／下→上）、圖片縮放幅度。

## 9. 滾動敘事 Scrollytelling

是什麼：捲動進度驅動畫面變化，逐步講故事（左文右圖固定、內容隨段落切換是最常見形式）。

Prompt：
```
Build a scrollytelling section telling the story of. Layout: left column scrolls through 4 text steps (each at least 100vh tall); right column is position: sticky with a visual panel that cross-fades/scales to match the active step (IntersectionObserver, rootMargin -50%). Active step text is full opacity, inactive steps at 0.3. Progress dots on the side indicate current step. On mobile, stack: visual sticky at top (40vh), steps scroll beneath. Vanilla JS or React; visuals can be inline SVG/CSS scenes, no external assets. Respect prefers-reduced-motion by removing cross-fade transitions.
```
可調參數：步驟數、左右比例、切換動畫（淡入／縮放／位移）。

---

## 分析

- 這支影片本質是「術語詞彙表」：留言區最高讚也直說，vibe coding 用戶不知道專有名詞、只能硬描述給 AI。學會名稱後直接告訴 AI 就能做出來——上面 9 段 prompt 就是這個用途。
- 9 種全是免費技術：原生 CSS/JS＋GSAP 免費版＋IntersectionObserver 就能全部實作，不需要任何付費模板或套件，符合你的免費原則。
- 對你的前端庫價值：這是「動效層」分類，跟九種 widget（元件層）、ScreenBench（整套設計系統層）互補。建議之後前端庫索引分三層：元件／動效／整站。
- 跑馬燈 vs 橫向滾動（留言區有人問）：跑馬燈自動無限播、不受使用者控制；橫向滾動由捲動進度驅動、可停可回。選錯會讓使用者困惑，prompt 裡已寫明差別。
- 未核實：影片口播與每種動效的確切示範畫面（抖音登入彈窗擋住）；名稱清單來自簡介原文，可靠。
