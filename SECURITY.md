# Security Policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Use GitHub's private vulnerability reporting: go to the **Security** tab → **Report a vulnerability**. That opens a private channel visible only to maintainers.

You should get an acknowledgement within 7 days.

## Threat model

This project is a **single static HTML file** with no server component, no build step, and no dependencies. That eliminates most of the usual attack surface, but for the record:

**What it does not do**

- No network requests. The page makes zero outbound connections — no CDNs, no fonts, no analytics, no telemetry.
- No dependencies. Nothing from npm, no lockfile, no supply chain.
- No storage. No cookies, no `localStorage`, no `sessionStorage`, no IndexedDB.
- No `eval`, no `new Function`, no `innerHTML` with dynamic content.
- No user input is parsed, persisted, or transmitted. Slider values live in memory for the lifetime of the tab.
- No build step, so no bundler, transpiler, or postinstall script runs on your machine.

**What it does**

- Creates a WebGL2 context and compiles GLSL shaders.
- Draws text and shapes into an offscreen Canvas2D and uploads it as a texture.
- Reads `devicePixelRatio`, `matchMedia('(prefers-reduced-motion)')`, and pointer/wheel/key events.
- Writes to the clipboard **only** on an explicit "Copy JSON" click.

**Residual risk**

- GPU driver bugs. Any WebGL content can in principle trip a driver bug. Shaders here are ordinary fragment shaders with no compute, no extensions beyond `EXT_texture_filter_anisotropic`, and no unbounded loops (the spectral loop is capped at 16 iterations).
- Resource use. A full-screen animated shader draws real power. Anything embedding this should pause its `requestAnimationFrame` loop when the panel is off-screen or the tab is hidden.

## Content Security Policy

`index.html` inlines its CSS and JavaScript so it can be opened from `file://` with no server. That requires `'unsafe-inline'` for `style-src` and `script-src`.

If you are embedding this under a strict CSP, extract the `<style>` and `<script>` blocks into separate files and serve them with a nonce or hash. Nothing in the code depends on being inline.

## Supported versions

The `main` branch is the only supported version.
