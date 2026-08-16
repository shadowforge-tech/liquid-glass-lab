# Liquid Glass Lab

**Real-time refracting glass for the web.** Not a backdrop blur with a white border — an actual ray traced through a bevelled surface, bent by Snell's law, split into eight wavelengths, and checked for total internal reflection at the exit face.

One HTML file. Zero dependencies. Zero network requests. Works in Chrome, Safari and Firefox.

![Liquid glass panel refracting colour bands and large type, with visible spectral dispersion on the rim](docs/media/hero.png)

**[▶ Live demo](https://shadowforge-tech.github.io/liquid-glass-lab/)** · [Optics and shader math](docs/optics-and-shader-math.md) · [Implementation paths](docs/implementation-paths.md) · [Tuning guide](docs/tuning-and-failure-modes.md)

---

## Why this looks different

Most "liquid glass" on the web is `backdrop-filter: blur()` with a light border. Blur throws information away. Refraction *moves* it — which is why letters here bend and get pulled around the rim instead of smearing into fog.

| | Typical CSS approach | This |
|---|---|---|
| Distortion | Blur, or a single displacement pass | Snell refraction through a bevelled height field, **twice** (entry + exit) |
| Colour fringing | None, or 3 RGB samples | **8–16 spectral samples** with Cauchy dispersion → an actual rainbow, not purple/green fringing |
| Edge line | A CSS border | **Total internal reflection** past the critical angle — the real caustic |
| Corner | `border-radius` (curvature jumps at the splice) | **Superellipse squircle**, continuous curvature |
| Magnification | None | Weak-lens magnification; text stays sharp |
| Browsers | Chromium only (SVG filters in `backdrop-filter`) | **Chrome, Safari, Firefox** |

The rainbow appears **only where there is contrast underneath to split**, exactly like real glass. It isn't scripted or faded in — it falls out of the physics.

![A glass nav bar over body copy, letters magnified and bent at the edges](docs/media/nav.png)

## Quick start

```bash
git clone https://github.com/shadowforge-tech/liquid-glass-lab.git
cd liquid-glass-lab
python3 -m http.server 8000   # or: npx serve .  — or just open index.html
```

Then open `http://localhost:8000`.

| Control | |
|---|---|
| **Scroll** | run content under the glass |
| **Drag** | move the panel |
| **Hold `space`** | dispersion off — the A/B that shows what the effect is actually doing |
| **`G`** | hairline grid overlay (the best refraction-quality diagnostic) |
| **`D`** | cycle shader debug views: normal, offset magnitude, bevel profile, sample position, TIR coverage |
| **`H`** | hide the UI |

Sliders live-tune every parameter. **Copy JSON** exports your settings.

## Presets

| Preset | For |
|---|---|
| **Apple-ish** | the default pill — buttons, floating panels, cards |
| **Nav bar** | wide and short: narrow bevel, optical depth carries the thickness |
| **Thick slab** | a chunky paperweight — heavy magnification and dispersion |
| **Prism** | dispersion turned up; useful for seeing what each knob does |
| **Loupe** | a circular magnifier, 1.34× and razor sharp |

## How it works

You don't model glass. You model **the slope of its skin** — slope is what steers light.

1. **Signed distance field** for a superelliptical rounded box gives every pixel its distance from the edge.
2. **Bevel profile** turns that distance into a height field. A quartic squircle arc, near-vertical at the rim, flat on top.
3. **Gradient** of the height field is the surface normal (clamped, or the infinitely-steep rim aliases).
4. **`refract()` twice** — air→glass through the curved top, glass→air through the flat bottom. The second one is where total internal reflection happens.
5. **Repeat per wavelength** with `n(λ) = A + B/λ²`. Violet bends more than red; the edges throw a rainbow.
6. **Light it** — Schlick Fresnel for the sheen, specular gated by the *same* Fresnel term so the flat top stays clear.

Full derivation with code in [docs/optics-and-shader-math.md](docs/optics-and-shader-math.md).

> **Honest disclosure:** dispersion magnitude is stylised. Real crown glass has `B ≈ 0.0042 µm²`, which is sub-pixel across 30px of UI and completely invisible. This exaggerates it ~30×. The *structure* is physical (offset scales as 1/λ²); the magnitude is dialled up on purpose.

## Browser support

| | Chrome / Edge | Safari | Firefox |
|---|---|---|---|
| This (WebGL2) | ✅ | ✅ | ✅ |
| `backdrop-filter: url(#svgFilter)` | ✅ | ❌ | ❌ |

The popular CSS approach depends on SVG filters inside `backdrop-filter`, which is Chromium-only — [WebKit bug 245510](https://bugs.webkit.org/show_bug.cgi?id=245510) is still open, and the W3C proposal to standardise it ([svgwg#1142](https://github.com/w3c/svgwg/issues/1142)) was only filed in June 2026 with no vendor commitment. Details and a full comparison in [docs/implementation-paths.md](docs/implementation-paths.md).

## Using it in a real project

The lab draws its backdrop into a Canvas2D texture so it's self-contained. In a real page you'd snapshot your DOM once (`html-to-image`), upload it as an `SRGB8_ALPHA8` texture, and treat scrolling as a UV offset — you don't re-snapshot per frame. Architecture, accessibility and fallbacks are in [docs/implementation-paths.md](docs/implementation-paths.md).

Accessibility is not optional here: keep the panel's own text in the DOM above the canvas, give it a contrast scrim, and honour `prefers-reduced-transparency`, `prefers-contrast` and `prefers-reduced-motion`.

## Security

No dependencies, no build step, no network requests, no storage, no telemetry — the page makes zero outbound connections and uses no `eval`, `innerHTML`, cookies or `localStorage`. See [SECURITY.md](SECURITY.md).

## Performance

Two draw calls per frame. Pass A blits the backdrop; pass B runs the glass shader over **only the panel's bounding box**. Eight spectral samples over a 470×148 CSS-px panel at 2× DPR is ~1.1M texture fetches per frame — trivial on any GPU from the last decade. It holds 350+ fps in *software* rasterisation.

## Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The most useful contributions are GPU/browser combinations where it renders wrong, with a screenshot.

## License

[Apache License 2.0](LICENSE) — permissive, commercial use fine, with an explicit patent grant.

"Liquid Glass" is Apple's design language. This project is an independent, from-scratch implementation of the underlying optics and is not affiliated with, endorsed by, or derived from Apple Inc.
