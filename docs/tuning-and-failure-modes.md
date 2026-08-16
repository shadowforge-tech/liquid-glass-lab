# Tuning and Failure Modes

> The physics gets you 60% of the way. The remaining 40% is tuning, and it is where every DIY attempt dies. These are the seven failure modes, each with the symptom, the cause, and the fix — plus the diagnostic that finds them in seconds.

## The diagnostic: a 1px hairline grid

Put a **1-pixel grid at 40px spacing** under the glass before anything else. Straight thin lines are the harshest possible test of a displacement field — every wobble, every band of aliasing, every discontinuity in the bevel shows up on a grid long before you would spot it on text. If the grid bends smoothly and stays a clean line all the way through the rim, everything else will look right. In the reference demo the grid is always there in the background; press `G` to overlay a stronger one, and `D` to cycle the shader debug views (normal, offset magnitude, bevel profile, sample position, TIR coverage).

---

## The seven failure modes

### 1. The whole panel looks milky grey
**Cause:** a broad specular highlight (low exponent) applied at full strength across the flat top. At `N = (0,0,1)` a `pow(dot(H,N), 11)` term still returns ~0.24, and adding that to a dark backdrop in linear space is a *lot* of milk.
**Fix:** gate specular by the Fresnel term — `* (0.06 + 0.94 * F)`. Physically correct and it kills the wash in one line. This is the single most common reason DIY glass reads as frosted plastic.

### 2. The rim sparkles / looks like rainbow confetti
**Cause:** the bevel compresses a wide strip of backdrop into a few pixels. That is minification, and you are sampling it unfiltered at LOD 0.
**Fix:** `textureGrad` with real `dFdx`/`dFdy` of the sample position, plus extra widening by the local gradient (hardware anisotropy caps around 16:1 and the bevel exceeds it). Make sure the derivatives are computed in **uniform control flow** — no early-return, no `if` on TIR.

### 3. A ring of hard aliasing right at the outer edge
**Cause:** the quartic bevel profile has *infinite* slope at `t = 0`. A pixel-sampled height field cannot represent that.
**Fix:** clamp the gradient magnitude (`uSlope`, useful range 1.2–2.2). Physically this is just rounding the very lip of the bevel, which every manufactured edge has.

### 4. The centre of the panel is tinted or dirty
**Cause:** unnormalised spectral weights. If the accumulated weight is not exactly 1 per channel, the flat centre picks up a colour cast even though every wavelength sampled the same texel.
**Fix:** `col = acc / max(wsum, 1e-4)` componentwise. Never hardcode a divisor.

### 5. Edges fringe purple and green instead of throwing a rainbow
**Cause:** three samples (R, G, B). That is literally the signature of a cheap lens.
**Fix:** 8–12 samples across 400–680 nm with approximate CIE weights. Cost is linear in samples and you are nowhere near GPU-bound.

### 6. Magnified text goes soft
**Cause:** the backdrop texture is at 1× CSS resolution, so any magnification above 1.0 samples below 1:1.
**Fix:** render the content texture at ≥ `devicePixelRatio`, or use MSDF text. Real glass magnifies letters and they stay *crisp* — soft magnified text is the tell that reads as fake instantly.

### 7. It looks like a sticker, not an object
**Cause:** no contact shadow, no motion response, no environment reflection.
**Fix:** all three. A contact shadow offset downward by ~0.7× the bevel height. A velocity-driven spring on thickness and depth. A cheap studio environment (two soft strip lights) mixed in by Fresnel. Individually subtle; together they are most of the "expensive" feeling.

---

## Parameter reference

| Parameter | What it actually controls | Useful range |
|---|---|---|
| `ior` | Index of refraction. How hard the ray bends. | 1.45–1.75 |
| `disp` | Dispersion multiplier on Cauchy's B. Rainbow strength. | 0.8–2.5 |
| `samp` | Spectral samples. 3 = fringing, 8+ = rainbow. | 8–12 |
| `depth` | Optical path length (slab + gap). **The main "thickness" knob.** | 20–55 |
| `mag` | Whole-panel lens magnification. | 1.03–1.12 (UI), up to 1.35 (loupe) |
| `bev` | Bevel *width* in px. Needs ≥ 8–10 device px to develop. | 24–50 |
| `thick` | Bevel *height*. Shapes the normals. | 18–36 |
| `slope` | Gradient clamp. Lower = softer, safer rim. | 1.2–2.2 |
| `lip` | Edge inversion. **This is the "pulls the letters" knob.** | 0.3–0.9 |
| `sq` | Superellipse exponent. 2 = circular, 4.2 = Apple squircle. | 4.0–5.0 |
| `spec` / `fres` | Highlight and sheen intensity. | 0.8–1.4 / 0.5–1.0 |
| `frost` | Widens the sampling footprint. Frosted glass, free. | 0.0–1.0 |

**Starting point that works:** `ior 1.50 · disp 1.50 · samp 8 · depth 30 · mag 1.08 · bev 36 · thick 22 · slope 1.55 · lip 0.32 · sq 4.2 · spec 1.15 · fres 0.65`

## Geometry rules of thumb

- **Corner radius drives everything.** Thick glass needs a big radius — that is why Apple's controls are pills. On a 12px-radius button there is nowhere for a bevel to live and it will never read as thick.
- **Bevel width ≈ 20–30% of the panel's half-height.** Less and the edge is a hairline; more and the flat clear centre disappears.
- **Depth is the thickness illusion, not bevel height.** Want a chunkier slab? Raise `depth` first. Raising `thick` mostly makes the rim more violent.

## The A/B that sells it

Wire a key that sets `disp = 0` while held. Showing someone the same panel with and without spectral dispersion is the fastest way to make the work legible — the difference is obvious the instant they toggle it, and it is the moment people ask how it was done. (`space` in the reference demo.)

## Honest limitations

- This is a **screen-space** approximation: orthographic view, no perspective, backdrop treated as a flat plane at a fixed depth. Fine for UI; it will not survive being tilted in 3D.
- Dispersion magnitude is **stylised**, not simulated — real glass dispersion at this scale is sub-pixel. The structure is physical (`1/λ²`), the magnitude is dialled up 30–200×.
- No caustics cast *outside* the panel, no light transport into the page. The contact shadow is a fake.
- Not free on battery. Pause the render loop when off-screen or backgrounded.

## Related

- [README](../README.md)
- [Optics and shader math](optics-and-shader-math.md)
- [Implementation paths](implementation-paths.md)
