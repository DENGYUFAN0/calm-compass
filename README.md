# Calm Compass · 静心罗盘 ✦

![calm-compass — a calm, guided breathing companion](docs/hero.svg)

A calm, guided **breathing app**. Follow a softly glowing orb — expand as you breathe in, settle as you breathe out — through proven patterns like **box breathing**, **4-7-8**, and **coherent breathing**. Runs entirely in your browser.

> 一个安静的引导式**呼吸 App**。跟着一颗柔和发光的球 —— 吸气时扩张、呼气时收回 —— 练习箱式呼吸、4-7-8、共振呼吸等成熟节律。纯浏览器运行,数据不出本地。

![no dependencies](https://img.shields.io/badge/dependencies-0-6fd7c8) ![offline](https://img.shields.io/badge/works-offline-7aa6e8) ![license](https://img.shields.io/badge/license-MIT-e6b07a)

> 🌿 Breathwork is generally safe, but if you feel dizzy or lightheaded, return to normal breathing. Not a substitute for medical care.

## Patterns

| Pattern | Rhythm | Good for |
|---|---|---|
| **Box** | 4 · 4 · 4 · 4 | focus, steadying nerves |
| **4-7-8** | 4 · 7 · 8 | winding down, sleep |
| **Coherent** | 5.5 in · 5.5 out | calm, heart-rate-variability balance |
| **Calm** | 4 in · 6 out | gentle relaxation (longer exhale) |

A longer exhale nudges the parasympathetic ("rest and digest") side of your nervous system — which is why most calming patterns exhale longer than they inhale.

## Features

- 🫧 A breathing **orb** rendered on canvas — smooth, eased, hypnotic
- ⏱ Live phase guidance, per-phase countdown, cycle & time counters
- 🔊 Optional gentle tone that breathes with you (off by default)
- 🌏 Bilingual (English / 中文), dark calming theme
- 🔒 **Zero dependencies**, 100% client-side, works offline

## Try it

- **Locally:** open `index.html`. No build, no server, no accounts.
- **Hosted:** enable GitHub Pages → `https://<you>.github.io/calm-compass/`.

## How it's built

One self-contained `index.html`. The orb's radius follows the breath with an ease-in-out curve; phases (`inhale → hold → exhale → hold`) advance on a timer, skipping any zero-length holds. A faint particle field and breathing halo add atmosphere. Optional sound uses the Web Audio API — a soft low tone whose volume rises and falls with the orb. No frameworks, no tracking.

## License

[MIT](LICENSE).
