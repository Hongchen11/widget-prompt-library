# Widget Prompt Library

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Hongchen11/widget-prompt-library?style=flat&color=ff004c)](https://github.com/Hongchen11/widget-prompt-library/stargazers)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2962ff.svg)](https://hongchen11.github.io/widget-prompt-library/examples/motion-demo.html)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-00c853.svg)](CONTRIBUTING.md)

![Widget Prompt Library — 9 UI widgets and 9 motion effects](examples/demo-screenshot.png)

**▶ [Live demo: all nine motion effects on one page](https://hongchen11.github.io/widget-prompt-library/examples/motion-demo.html)**

A free, open collection of copy-paste prompts for generating UI widgets and web motion effects with AI coding tools (Claude, ChatGPT, Codex, Cursor).

Design language: white background, black text, bold readable type, vivid RGB accents. Everything here runs on free, open-source tech only — vanilla CSS/JS, GSAP free tier, IntersectionObserver. No paid templates, no paid libraries.

> 中文說明：這是一個免費開源的 prompt 庫，收錄九種 UI widget 與九種網頁動效的可複刻 prompt，貼進 Claude／ChatGPT／Codex／Cursor 就能生成。只用免費開源技術，MIT 授權。

If this library saves you time, consider starring the repo — it helps other builders find it.

## What's inside

### UI Widgets — [`prompts/nine-ui-widgets.md`](prompts/nine-ui-widgets.md)
Nine widget prompts: particle sculpture, drum machine, sky clock, holographic ticket, polaroid, water tracker, now playing, weather card, focus timer. Each includes purpose, visual analysis, a copy-paste English prompt, tunable parameters, and notes.

> Inspired by a Threads post by felixleezd showcasing GPT-6.3 Astra UI widgets. The original author did not publish prompts; these are independently reverse-engineered from the visuals, with credit to the original post.

### More UI Widgets — `prompts/more-ui-widgets.md`

Six additional widget prompts from the second half of the same showcase: quick note, sound lab, photo stack, step chart, world clock, sun path. Same format — purpose, visual analysis, copy-paste prompt, tunable parameters, notes. That makes 15 widget prompts in total.

### Motion Effects — [`prompts/nine-motion-effects.md`](prompts/nine-motion-effects.md)
Nine essential web motion effects with prompts: parallax scrolling, sticky navigation, scroll reveal, hover menu, intro animation, marquee, horizontal scroll, mask reveal, scrollytelling.

> Effect list inspired by Leo边减边设计's Douyin video "网站设计师必懂的9种动效". Prompts are original writing based on the standard terminology, not the author's content.

### Live Demo — [`examples/motion-demo.html`](examples/motion-demo.html)
All nine motion effects on one page, vanilla CSS/JS, single file. Open it in a browser and scroll — or try the [hosted version](https://hongchen11.github.io/widget-prompt-library/examples/motion-demo.html).

## How to use

1. Pick a prompt from `prompts/`.
2. Replace the parts with your project details.
3. Paste into your AI coding tool.
4. Tune the parameters listed under each prompt.

All prompts include `prefers-reduced-motion` support and mobile fallbacks.

## Contributing

New widget or motion prompts are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Please only submit prompts you wrote yourself or reverse-engineered with credit, built on free/open-source tech.

## License

[MIT](LICENSE) © Hongchen11
