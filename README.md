# @stackline/color

> A tiny, framework-agnostic color picker foundation for modern web applications.

[![npm version](https://img.shields.io/npm/v/@stackline/color.svg?style=flat-square)](https://www.npmjs.com/package/@stackline/color)
[![license](https://img.shields.io/npm/l/@stackline/color.svg?style=flat-square)](https://github.com/alexandroit/color)
[![GitHub repository](https://img.shields.io/badge/GitHub-repository-181717?style=flat-square&logo=github)](https://github.com/alexandroit/color)
[![Docs](https://img.shields.io/badge/docs-alexandro.net-0f766e?style=flat-square)](https://alexandro.net/docs/vanilla/color/)
[![Reddit community](https://img.shields.io/badge/community-r%2FStackline-ff4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/Stackline/)

**[Documentation](https://alexandro.net/docs/vanilla/color/)** | **[npm](https://www.npmjs.com/package/@stackline/color)** | **[Issues](https://github.com/alexandroit/color/issues)** | **[Repository](https://github.com/alexandroit/color)**

**Current package version:** `1.0.5`

---

## What's new in 1.0.5

Security maintenance release. The published runtime code and public API are unchanged.

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## Why this package?

`@stackline/color` is maintained as part of the Stackline package collection.

## Compatibility

| Item | Value |
| :--- | :--- |
| Package | `@stackline/color@1.0.5` |
| API target | `See the package-specific API reference` |
| Supported Node.js | `See supported framework requirements` |
| License | `MIT` |
| Module type | `module` |
| Main entry | `./dist/index.cjs` |
| Module entry | `./dist/index.js` |
| Types | `./dist/index.d.ts` |
| Runtime dependencies | `none` |

## Installation

```bash
npm install @stackline/color
```

## Usage and API reference

> A maintained **framework-agnostic color picker foundation** for modern web applications, with a precise TypeScript color engine, a lightweight vanilla UI layer, and a documentation site centered on a live playground.


**[Documentation & Playground](https://alexandro.net/docs/vanilla/color/)** | **[npm](https://www.npmjs.com/package/@stackline/color)** | **[GitHub Download](https://github.com/alexandroit/color/tree/main/downloads)** | **[Issues](https://github.com/alexandroit/color/issues)** | **[Repository](https://github.com/alexandroit/color)**

**Latest version:** `1.0.4`

---

## Why this library?

Most color picker packages solve the visible UI, but not always the long-term foundation:

- pure color parsing and conversion are often coupled too tightly to one framework
- APIs can feel heavier than they need to for simple DOM use
- accessibility, keyboard support, and alpha handling are not always polished
- future wrappers often end up re-implementing the engine instead of sharing one core

`@stackline/color` is built as a clean TypeScript-first foundation package. The core stays framework-agnostic, the vanilla DOM layer stays light, and future React, Vue, and Angular wrappers can reuse the same engine instead of replacing it.

Version `1.0.2` keeps that stable API while making functional color parsing linear and updating package documentation and GitHub release tooling.

## Features

| Feature | Supported |
| :--- | :---: |
| TypeScript-first core library | ✅ |
| Framework-agnostic runtime | ✅ |
| ESM + CJS + bundled types | ✅ |
| Zero runtime dependencies | ✅ |
| 2D saturation/value area | ✅ |
| Hue slider | ✅ |
| Alpha slider | ✅ |
| HEX, RGB, HSL, and HSV input support | ✅ |
| Rich normalized color snapshots | ✅ |
| Keyboard and pointer interaction | ✅ |
| CSS variable theming | ✅ |
| Mobile-friendly pointer events | ✅ |
| Documentation site with live playground | ✅ |
| Future wrapper-ready architecture | ✅ |

## Table of Contents

1. [Installation](#installation)
2. [Direct Download](#direct-download)
3. [Quick Start](#quick-start)
4. [API Overview](#api-overview)
5. [Color Snapshot Output](#color-snapshot-output)
6. [Customization](#customization)
7. [Accessibility and Interaction](#accessibility-and-interaction)
8. [Documentation and Playground](#documentation-and-playground)
9. [Run Locally](#run-locally)
10. [Security](#security)
11. [Community and Links](#community-and-links)
12. [License](#license)

## Installation

```bash
npm install @stackline/color
```

## Direct Download

If you prefer plain JavaScript instead of npm, download the browser bundle from GitHub:

- [GitHub downloads folder](https://github.com/alexandroit/color/tree/main/downloads)

The archive includes `color.browser.js` and exposes `window.StacklineColor`.

```html
<div id="picker"></div>
<script src="./color.browser.js"></script>
<script>
  const picker = StacklineColor.createColorPicker({
    el: "#picker",
    color: "#7c3aed",
    hue: true,
    alpha: true
  });

  console.log(picker.getColor().hex);
</script>
```

## Quick Start

```ts
import { createColorPicker } from "@stackline/color";

const picker = createColorPicker({
  el: "#picker",
  color: "#7c3aed",
  hue: true,
  alpha: true,
  onChange: (color) => {
    console.log(color.hex, color.rgb, color.hsl);
  }
});
```

## API Overview

The package is centered around a small public surface:

```ts
import {
  createColorPicker,
  createColorSnapshot,
  formatColor,
  parseColor
} from "@stackline/color";
```

Core runtime capabilities:

- `createColorPicker(options)` mounts a picker into a selector or DOM element
- `picker.getColor()` returns the current normalized snapshot
- `picker.setColor(input)` updates from HEX, RGB, HSL, HSV, or structured color input
- `picker.update(options)` changes runtime options such as `alpha`, `hue`, or labels
- `picker.destroy()` removes the picker cleanly

Useful core helpers:

- `parseColor(input)`
- `createColorSnapshot(hsva)`
- `formatColor(input, format)`
- `hexToRgba(value)`
- `rgbaToHex(value, includeAlpha?)`
- `rgbaToHsva(value)`
- `hsvaToRgba(value)`
- `hsvaToHsla(value)`
- `hslaToHsva(value)`

## Color Snapshot Output

Every color change returns a normalized snapshot:

```ts
{
  hex: "#7c3aed",
  hexa: "#7c3aedff",
  rgb: { r: 124, g: 58, b: 237 },
  rgba: { r: 124, g: 58, b: 237, a: 1 },
  hsl: { h: 262, s: 83, l: 58 },
  hsla: { h: 262, s: 83, l: 58, a: 1 },
  hsv: { h: 262, s: 76, v: 93 },
  hsva: { h: 262, s: 76, v: 93, a: 1 },
  alpha: 1
}
```

## Customization

The default UI is intentionally minimal and controlled through CSS variables.

Size is customizable too, so the picker can scale from compact utility usage to roomier settings panels.

```css
.my-picker {
  --rv-color-max-width: 360px;
  --rv-color-panel-height: 256px;
  --rv-color-slider-height: 18px;
  --rv-color-handle-size: 20px;
  --rv-color-line-handle-width: 16px;
  --rv-color-line-handle-height: 26px;
  --rv-color-radius: 18px;
  --rv-color-focus: #0f766e;
  --rv-color-surface: #f8fafc;
}
```

If you prefer to manage styles yourself, disable auto-injection:

```ts
createColorPicker({
  el: "#picker",
  injectStyles: false
});
```

Then inject the exported base styles manually:

```ts
import { COLOR_PICKER_STYLES } from "@stackline/color";
```

## Accessibility and Interaction

The vanilla picker already ships with practical defaults:

- keyboard support for the main area, hue slider, and alpha slider
- visible `:focus-visible` outlines
- `role="slider"` with descriptive `aria-valuetext`
- pointer events for mouse, touch, and pen
- mobile-friendly interaction without extra runtime dependencies

## Documentation and Playground

The docs site includes:

- a live playground as the main entry
- installation and quick start guidance
- API usage examples
- real vanilla setup code
- live snapshot output and theming examples

Docs: `https://alexandro.net/docs/vanilla/color/`

## Run Locally

```bash
npm install
npm run build:all
```

Verification:

```bash
npm run typecheck
npm test
```

Minimal browser example:

- [examples/basic/index.html](https://github.com/alexandroit/color/blob/main/examples/basic/index.html)

## Security

Report vulnerabilities privately by following [SECURITY.md](SECURITY.md). Do
not disclose exploit details in a public issue.

## Community and Links

- [Stackline website](https://alexandro.net/)
- [GitHub projects](https://github.com/alexandroit)
- [npm packages](https://www.npmjs.com/~alex360qc)
- [Reddit community — r/Stackline](https://www.reddit.com/r/Stackline/)
- [Maintainer LinkedIn](https://www.linkedin.com/in/aleinfo/)

Use the repository's issue tracker for reproducible bugs and feature requests.
Join r/Stackline to share examples, ask usage questions, and discuss releases.

## License

MIT

## Credits and original authors

- Alexandro Paixao Marques.
- Copyright (c) 2026 Alexandro Marques.
- Stackline maintenance: [Alexandro Paixao Marques](https://www.linkedin.com/in/aleinfo/) and [Stackline contributors](https://github.com/alexandroit).

Original copyright, license notices and contributor acknowledgements remain part of this distribution. Stackline maintenance does not replace authorship of the original work.

## Community and Links

- [Stackline website](https://alexandro.net/)
- [GitHub projects](https://github.com/alexandroit)
- [npm packages](https://www.npmjs.com/~alex360qc)
- [Reddit community — r/Stackline](https://www.reddit.com/r/Stackline/)
- [Maintainer LinkedIn](https://www.linkedin.com/in/aleinfo/)

Use this repository's issue tracker for reproducible bugs and feature requests. Join r/Stackline for examples, usage questions and release discussions.
