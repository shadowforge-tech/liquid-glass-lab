# Optics and Shader Math

> Every step below is one short GLSL function. The whole shader is ~120 lines. The hard part is not the maths — it is knowing which five details separate real glass from a blurred div, and all five are in here.

## 0. The mental model

You are not modelling a solid. You are modelling **the slope of a skin stretched over the panel**, and slope is what steers light. Think of a raindrop on a car window: the middle of the drop is flat and you see straight through it undistorted; the curved rim is where everything smears. Same object, same material — the only thing that changed is the angle of the surface.

So the pipeline is always: `distance from edge → height → slope → bend the ray → sample the backdrop somewhere else`.

## 1. The shape: signed distance field

A **signed distance field (SDF)** is a topographic map: hand it any pixel and it returns how far that pixel is from the panel's edge, negative inside and positive outside. One function gives you the mask, the antialiasing, the bevel, and the normals — which is why nobody sane does this with border-radius.

```glsl
// n = 2   -> circular corner (a plain CSS border-radius)
// n ~ 4.2 -> Apple's continuous-curvature "squircle"
float sdBox(vec2 p, vec2 b, float r, float n){
  vec2 q = abs(p) - b + r;
  vec2 m = max(q, 0.0);
  return min(max(q.x, q.y), 0.0) + pow(pow(m.x, n) + pow(m.y, n), 1.0/n) - r;
}
```

**Why the exponent matters.** A CSS `border-radius` splices a circular arc onto a straight edge. Curvature jumps instantly from zero to `1/r` at the splice point. Your eye reads that jump as a *seam*. The superellipse at `n ≈ 4.2` ramps curvature in smoothly (G2 continuity), which is why Apple's corners look moulded rather than cut. On glass this is amplified, because the seam becomes a visible kink in the refraction, not just an outline.

Antialias with the screen-space derivative, never a fixed epsilon:

```glsl
float aa   = max(fwidth(sd), 1e-4);
float mask = 1.0 - smoothstep(-aa, aa, sd);   // exactly 1px of AA at any zoom
```

## 2. The bevel: distance becomes height

Normalise distance-from-edge into `t` (0 at the rim, 1 at the flat top), then run it through a profile curve.

```glsl
float convexP(float t){ return pow(1.0 - pow(1.0 - t, 4.0), 0.25); }  // quartic squircle arc

float profile(float t){
  // the "lip": a shallow dip just inside the rim
  return convexP(t) - uLip * exp(-pow((t - 0.40)/0.24, 2.0)) * 0.20;
}

float heightAt(vec2 p){
  float d = -sdBox(p - uCenter, uHalf, uRadius, uSq);   // >0 inside
  return uThick * profile(clamp(d / uBevel, 0.0, 1.0));
}
```

Two things are doing real work here:

- **`convexP` is near-vertical at `t = 0`.** All the bending lives in the outer few pixels, then it flattens smoothly into the top. That asymmetry is what makes the centre clear and the edge dramatic.
- **The lip is what "pulls" the letters.** It subtracts a shallow concave dip just inside the rim. Local concavity flips the normal, which flips the image in a thin band — the same inverted sliver you see at the edge of a real glass paperweight. Set `uLip = 0` and the edge merely smears; turn it up and letters visibly get *sucked in and flipped*. This is the parameter that produces the effect you are actually chasing.

## 3. The normal: gradient of the height field

```glsl
float e  = 1.0;   // one device pixel
float hx = heightAt(p + vec2(e,0.0)) - heightAt(p - vec2(e,0.0));
float hy = heightAt(p + vec2(0.0,e)) - heightAt(p - vec2(0.0,e));
vec2  g  = vec2(hx, hy) / (2.0 * e);
g *= min(1.0, uSlope / max(length(g), 1e-5));   // clamp: round off the knife edge
vec3  N  = normalize(vec3(-g, 1.0));
```

> [!warning] The slope clamp is not optional
> `convexP` has *infinite* slope at `t = 0`. A height field sampled on a pixel grid cannot represent infinite slope, so it aliases violently — you get a ring of sparkling garbage. Clamping the gradient is the physical equivalent of rounding the very lip of the bevel, which every real manufactured edge has anyway. `uSlope` between 1.2 and 2.2 is the usable range.

## 4. Refraction: Snell, twice

Snell–Descartes: `n₁ sin θ₁ = n₂ sin θ₂`. GLSL gives you `refract()` for free. The detail everyone misses is that light bends **twice** — once entering the curved top, once leaving the flat bottom.

```glsl
vec2 refractOffset(vec3 N, float ior, float depth, out float tir){
  vec3 R1 = refract(vec3(0.0,0.0,-1.0), N, 1.0/ior);      // air -> glass, curved top
  vec3 R2 = refract(R1, vec3(0.0,0.0,1.0), ior);          // glass -> air, flat bottom
  float ok = step(1e-6, dot(R2, R2));                      // refract() returns 0 on TIR
  tir = 1.0 - ok;
  vec2 o = mix(-R1.xy * depth * 1.05,                      // TIR fallback
               R2.xy / max(-R2.z, 1e-3) * depth, ok);      // normal exit
  float lim = min(uHalf.x, uHalf.y) * 2.2 + 40.0;
  return o * min(1.0, lim / max(length(o), 1e-4));         // never grab half the page
}
```

**Total internal reflection.** Going from dense to rare (glass → air), past the critical angle `asin(1/n)` — about 41.8° for `n = 1.5` — the ray physically cannot escape through the bottom face and the surface becomes a mirror. Analogy: a fish looking straight up sees a circular window of sky; outside that circle the water's surface is a mirror of the lake bed. In UI terms this draws the hard dark caustic line that wraps a thick glass edge. `refract()` returns `vec3(0.0)` when this happens, so detecting it is one `dot()`.

Keep it **branchless** (`mix`, `step`, not `if`). You need screen-space derivatives later, and derivatives after non-uniform control flow are undefined.

Depth should be the optical path length, and it should **not** go to zero at the rim — real UI glass is a bevel sitting on a slab, not a knife:

```glsl
float depth = uDepth + uThick * prof;   // uDepth = slab + gap, never zero
```

## 5. Dispersion: the rainbow

A prism does not *add* colour. It **un-mixes** colour that was already there, because the index of refraction is slightly different for each wavelength. Cauchy's equation:

```
n(λ) = A + B / λ²
```

```glsl
float B    = 0.0042 * uDisp * 34.0;                  // see the warning below
float iorL = uIOR + B * (1.0/(lam*lam) - 1.0/(0.54*0.54));   // anchored at green
```

> [!warning] This is the one place you deliberately break physics
> Real crown glass (BK7) has `B ≈ 0.0042 µm²`. Across 30 pixels of UI that produces a **sub-pixel** colour split — completely invisible. You must exaggerate `B` by roughly 30–200×. Say so out loud when someone asks: it is stylised optics, not a simulation. The *structure* is physical (offset scales as 1/λ², so violet always bends more than red), only the magnitude is dialled up.

**Three samples is not a rainbow.** Sampling only R, G, B gives purple-and-green fringing, which reads as cheap chromatic aberration — the exact look of a bad lens. Six to twelve samples across 400–680 nm gives a continuous spectrum. This is the biggest single visual upgrade in the whole technique.

```glsl
vec3 spectralWeight(float x){    // approximate CIE colour-matching curves
  return max(vec3(
    smoothstep(0.42, 0.66, x) + 0.32 * smoothstep(0.12, 0.00, x),
    smoothstep(0.16, 0.46, x) - smoothstep(0.62, 0.95, x),
    smoothstep(0.36, 0.12, x) * 1.05
  ), vec3(0.0));
}
```

> [!important] Normalise by the accumulated weight
> ```glsl
> acc  += textureGrad(uContent, uv, ddx, ddy).rgb * w;
> wsum += w;
> ...
> vec3 col = acc / max(wsum, vec3(1e-4));
> ```
> This guarantees that where every wavelength lands on the same texel, the output equals that texel *exactly*. Skip it and the flat centre of your panel picks up a colour cast, and the whole thing looks dirty for reasons you will never find by eye.

## 6. Filtering the compression band

At the rim, a wide strip of backdrop gets squeezed into a handful of pixels. That is **minification**, and unfiltered minification is noise. Shrinking a 5000-pixel photo by grabbing every 50th pixel does not give you a thumbnail — it gives you static.

```glsl
// derivative of the MID-wavelength sample position, computed before the loop
vec2 midUV  = vec2(midPos.x, midPos.y + uScroll) / uContentPx;
float widen = (1.0 + uFrost * 6.0) * (1.0 + length(g) * 0.55);
vec2 ddx = dFdx(midUV) * widen;
vec2 ddy = dFdy(midUV) * widen;
// ... then in the spectral loop:
textureGrad(uContent, uv, ddx, ddy)
```

`textureGrad` hands the hardware an **elongated, correctly-oriented footprint** — sharp *along* the rim, blurred *across* it, which is exactly how real caustics look. Enable `EXT_texture_filter_anisotropic` and set max anisotropy; hardware caps around 16:1 and the bevel routinely exceeds that, which is why the extra `length(g)` widening is there as a backstop.

Bonus: `uFrost` widening the same footprint gives you frosted glass for free — no separate blur pass.

## 7. Lighting

**Fresnel (Schlick).** Look straight down into a lake and you see rocks; look across it and you see sky. Same water. That is Fresnel — reflectivity rises steeply at grazing angles.

```glsl
float F = 0.04 + 0.96 * pow(1.0 - clamp(N.z, 0.0, 1.0), 5.0);
col = mix(col, studioEnv(N), clamp(F * uFres, 0.0, 0.88));
```

**Specular — and the trap.** A broad highlight (low exponent) applied at full strength lights the *entire flat top*, washing the panel milky grey. Gate it by the same `F`:

```glsl
col += (s1 * 1.35 + s2 * 0.30 + rim * 0.42) * uSpec * (0.06 + 0.94 * F);
```

At normal incidence `F = 0.04`, so the flat top stays clear. At the rim `F → 1` and the highlight blazes. This is physically correct *and* it fixes the most common cosmetic failure in one line.

**The rim light earns its keep.** The bevel compresses the backdrop into mush — physically correct, visually poor. Real glass gets away with it because a bright caustic highlight rides the same band and dominates it. Add a term keyed to surface steepness:

```glsl
float steep = clamp(length(N.xy) / uSlope * 1.6, 0.0, 1.0);
float rim   = pow(steep, 2.2) * (0.55 + 0.45 * max(dot(normalize(N.xy), vec2(-0.5,-0.86)), 0.0));
```

Without it the edge reads as a dark smear. With it, it reads as glass.

## 8. Colour space

Sample and blend in **linear**, output **sRGB**. Cheapest correct route: upload the backdrop as `gl.SRGB8_ALPHA8` so the hardware linearises on read for free, then one `pow(col, vec3(1.0/2.2))` at the end. Getting this wrong makes highlights look chalky and dispersion look dull, and it is invisible as a bug until you compare side by side.

## Related

- [README](../README.md)
- [Implementation paths](implementation-paths.md)
- [Tuning and failure modes](tuning-and-failure-modes.md)
