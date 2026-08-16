# Implementation Paths

> There are three ways to do this on the web. The popular one — `backdrop-filter: url(#svg-filter)` — is **Chromium-only** and cannot practically do a spectral rainbow. If the requirement is cross-browser *and* better than everyone else's, WebGL2 is the only path.

## Browser support reality (checked August 2026)

| Capability | Chrome / Edge / Arc | Safari | Firefox |
|---|---|---|---|
| `backdrop-filter: blur()` | ✅ | ✅ | ✅ |
| `backdrop-filter: url(#svgFilter)` | ✅ | ❌ | ❌ |
| `feDisplacementMap` in a *normal* `filter` | ✅ | ✅ | ✅ |
| WebGL2 + `textureGrad` + anisotropy | ✅ | ✅ | ✅ |

- WebKit bug **245510** ("`backdrop-filter: url(#some-svg-filter)` doesn't work with SVG filters like `feDisplacementMap`") is still open.
- MDN browser-compat-data issue **24110** tracks the same gap for Firefox.
- W3C SVG WG issue **1142**, *"Filter Effects: define interoperable backdrop displacement/refraction for 'liquid glass' UI"*, was only **filed in June 2026**. It is a proposal with no vendor commitment, no draft spec text, and no shipping implementation. Do not plan around it.

**Translation:** every viral "CSS liquid glass" demo renders as a plain blurred rectangle — or nothing at all — for roughly half the audience. That is a differentiator if you get it right, not just a compatibility chore.

---

## Path A — WebGL2 (recommended)

**What it buys you.** True per-wavelength dispersion in a single pass, total internal reflection, analytic geometry that resizes and animates for free, correct anisotropic filtering, and identical output in all three engines.

**The one hard part** is getting page content into a texture. Options, best to worst:

1. **Render the content in the canvas to begin with.** If the thing under the glass is a hero, a marquee, big typography, or a media wall, draw it into a Canvas2D or WebGL layer yourself. Pixel-exact, zero snapshot cost. Keep a visually-hidden DOM copy for screen readers and SEO.
2. **Snapshot the DOM once with `html-to-image`, then scroll the texture.** The insight that makes this fast: *you do not need to re-snapshot every frame.* Photocopy the page once, then slide the magnifier over the photocopy. Scrolling becomes a UV offset. Re-snapshot only on resize, theme change, or content mutation (a debounced `MutationObserver`).
3. **Per-frame re-snapshot.** Don't. `html-to-image` costs tens of milliseconds; you will never hold 60fps.

**Sharpness under magnification.** A bitmap magnified 1.3× goes soft, and soft magnified text is the tell that instantly reads as fake — real glass magnifies letters and they stay *crisp*. Two fixes: render the content texture at ≥ `devicePixelRatio` (2× is already supersampled relative to CSS pixels, which covers magnification up to ~1.4×), or render your typography as **MSDF** and let it stay razor sharp at any zoom.

**Two draw calls, not one.**

```
PASS A  fullscreen triangle  -> the page + contact shadow.  Cheap.
PASS B  quad covering ONLY the panel's bounding box -> the glass shader.
```

Pass B must **not** early-out on the mask. Early-return is non-uniform control flow, and screen-space derivatives after non-uniform control flow are undefined — which silently breaks `textureGrad` and takes the edge quality with it. Restricting the quad to the panel's AABB is what makes running the full shader on every covered pixel cheap.

**Budget.** 8 spectral samples over a 470×148 CSS-px panel at 2× DPR is about 1.1M texture fetches per frame. Trivial on any GPU from the last decade. The reference demo holds 350+ fps in *software* rasterisation.

---

## Path B — CSS `backdrop-filter` + SVG `feDisplacementMap` (Chromium only)

**What it buys you.** Live DOM underneath with no snapshot at all, and far less code.

**How it works.** Precompute a displacement vector field, encode it as an image (R = x offset, G = y offset, 128 = neutral), and feed it to `feDisplacementMap`:

```js
const px = { r: 128 + x * 127, g: 128 + y * 127, b: 128, a: 255 };
```

```html
<svg><filter id="glass" color-interpolation-filters="sRGB">
  <feImage href="data:image/png;base64,..." result="map"/>
  <feDisplacementMap in="SourceGraphic" in2="map"
                     scale="40" xChannelSelector="R" yChannelSelector="G"/>
</filter></svg>
```

```css
.glass { backdrop-filter: url(#glass) blur(2px); }
```

**Hard limits.**

- **Chromium only.** Blank or unfiltered in Safari and Firefox.
- **8 bits per channel** caps displacement at ±127 px per axis.
- **One displacement per pass.** Dispersion needs a separate filter chain per wavelength, channel-isolated with `feColorMatrix` and recombined with `feBlend`. Three passes gets you RGB fringing; a real rainbow would need 8–12 and the performance falls apart.
- **Everything invalidates the map.** Resize, radius change, size animation — all force a full regeneration. Only `scale` animates cheaply.

**When to use it anyway:** a Chromium-only internal tool, an Electron app, or as a cheap fallback tier.

---

## Path C — Hybrid tiering

Ship the best available effect per engine:

1. **WebGL2 available and not `prefers-reduced-transparency`** → Path A.
2. **Chromium without WebGL2** → Path B.
3. **Anything else, or reduced-transparency / reduced-contrast** → solid tinted panel with a 1px border and a real drop shadow.

Detect once at startup, set a class on `<html>`, never feature-sniff per frame.

---

## Making it feel alive

The "liquid" in Liquid Glass is not the optics — it is the **response**. Static glass reads as a decal. Drive a critically-damped spring from scroll velocity and let it push a few parameters:

```js
const want = clamp(vel / 2600, -1, 1) * reactivity;
squash += (want - squash) * min(1, dt * 9);
// then: thickness *= 1 + |squash| * 0.22
//       depth     *= 1 + |squash| * 0.30
//       halfHeight *= 1 + squash * 0.05   (a touch of squash-and-stretch)
```

Faster scroll → thicker glass → stronger bend → springs back at rest. Gate the whole thing on `prefers-reduced-motion`.

---

## Accessibility and the things that get you in trouble

- **Never render the panel's own label inside the shader.** Keep it in the DOM, above the canvas, focusable and selectable. The glass is decoration; the text is content.
- **Refracted content destroys contrast.** Whatever sits *on* the glass needs a scrim or a guaranteed-contrast backing, because you cannot predict what scrolls underneath it.
- Respect `prefers-reduced-transparency`, `prefers-contrast`, and `prefers-reduced-motion`. All three have a legitimate fallback here.
- `pointer-events: none` on the canvas so the real DOM keeps handling clicks — unless the panel itself is the interactive element, in which case put a transparent DOM element on top of it.
- **Battery.** A full-screen animated shader on a laptop is real power draw. Pause the RAF loop when the panel is off-screen (`IntersectionObserver`) or the tab is hidden.

## Related

- [README](../README.md)
- [Optics and shader math](optics-and-shader-math.md)
- [Tuning and failure modes](tuning-and-failure-modes.md)
