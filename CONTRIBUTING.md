# Contributing

Thanks for taking a look.

## Most useful contributions

1. **Rendering bugs on real hardware.** A GPU/browser/OS combination where it looks wrong, **with a screenshot**. This is the highest-value report by a wide margin — it is the one thing that cannot be reproduced from a description.
2. **Performance data** on lower-end hardware (integrated graphics, older mobile GPUs).
3. **Documentation fixes**, especially in the optics. If a derivation is wrong or unclear, say so.

## Before opening a PR

- Keep `index.html` **dependency-free and single-file.** That constraint is the point of the project, not an accident. A PR that adds a bundler will be closed.
- Run the diagnostics: press `G` for the hairline grid and `D` to cycle the shader debug views. If the grid still bends smoothly with no wobble or sparkle at the rim, the change is probably safe.
- Test in Chrome, Safari **and** Firefox. Cross-browser parity is a headline claim.
- Include a before/after screenshot for anything visual. Prose descriptions of shader changes are close to unreviewable.

## Things that will be pushed back on

- Adding a build step, framework, or npm dependency.
- Replacing the WebGL path with `backdrop-filter` + SVG filters. That is Chromium-only; see [docs/implementation-paths.md](docs/implementation-paths.md).
- Removing the Fresnel gate on specular, the gradient clamp, or the `textureGrad` filtering. Each of those exists because of a specific visual failure documented in [docs/tuning-and-failure-modes.md](docs/tuning-and-failure-modes.md).

## Code style

Match what is there. Two-space indent, no semicolon crusade, comments that explain *why* rather than *what*. The shader comments carry the reasoning — please keep that up, since the maths is not self-evident.

## Licensing of contributions

By submitting a contribution you agree it is licensed under the [Apache License 2.0](LICENSE), including its patent grant.
