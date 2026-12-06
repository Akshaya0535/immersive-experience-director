# Production implementation

## Architecture and medium selection

Inspect project dependencies, versions, conventions, rendering mode and deployment constraints before selecting libraries. Verify version-sensitive APIs against official documentation. Keep the existing stack unless a change has a clear purpose. Do not turn an editorial page into a game engine to obtain a reveal.

Prefer semantic DOM plus CSS/SVG for text-led composition and UI. Use video when a fixed cinematic sequence communicates the idea and its transfer/decoding/accessibility tradeoffs are acceptable. Use Canvas 2D for dense illustrative drawing when DOM is unsuitable. Choose Three.js for owned imperative scenes, or React Three Fiber when scene composition benefits from the existing React app. R3F is a renderer over Three.js, not an additional visual requirement. Use GSAP for coordinated timelines or scroll relationships when native CSS/Web Animations are insufficient. Avoid duplicate animation stacks without a concrete need.

Separate content/navigation, enhancement capability, scene state, asset loading, renderer ownership and motion orchestration. Keep essential copy, links and controls in accessible HTML. SSR-capable apps should produce useful initial content and guard browser-only imports. Lazy-load scene code after the initial content path; preserve layout while it loads.

## Build a vertical slice

Implement a semantic chapter and primary action first. Add one representative visual, then responsive and reduced-motion modes, then failure handling. Profile the real asset and shader path before replicating it across chapters. A placeholder sphere cannot validate the production model's load, transparency or texture costs.

## Three.js / R3F / WebGL discipline

- Own a bounded renderer/canvas lifecycle. Pause offscreen or hidden activity; use demand rendering for scenes that settle and explicitly invalidate on changes. Continuous simulation needs an appropriate loop.
- Use elapsed/delta time deliberately; clamp large deltas after backgrounding. Mutate refs for frame-by-frame scene updates rather than scheduling React state every frame. Avoid allocations and synchronous layout reads in the render loop.
- Track resource ownership. Dispose owned geometries, materials, textures, render targets, controls, listeners and timers on removal. Do not dispose shared cached assets while other scenes use them. Test remount and route changes.
- Fit cameras to meaningful subjects across aspect ratios. Update projection and render size on resize. Cap device pixel ratio with measured quality tiers; a high-DPI mobile display is not proof of GPU capacity.
- Reduce draw calls through instancing/merging where appropriate. Audit transparent overdraw, shadows, texture dimensions, shader samples and post-processing buffers. Optimize the actual bottleneck using CPU/GPU evidence.
- Prepare assets offline: appropriate glTF mesh/texture compression, mipmaps, sensible topology and multiple quality variants. Verify decoder delivery, color-space handling, lighting and material appearance against the installed Three.js version. Do not blindly apply compression that damages a hero object's finish.
- Shaders need explicit uniforms, precision choices, bounded iteration and portable feature checks. Provide a less expensive material or poster where unsupported. Do not assume a WebGL2 or WebGPU path is universal.
- Handle renderer creation failure, context loss, decoder failure, timeout and asset errors with a useful static mode. Restore only if safe; prevent retry loops. Keep content available throughout.

## GSAP and scroll orchestration

Use component-scoped contexts or the supported React integration, and revert animations/triggers on cleanup. Handle breakpoint and reduced-motion changes with media-scoped setup. Avoid stale triggers after route changes. Refresh measurements after fonts/assets/layout changes, without creating a refresh loop. Test React development remount behavior where applicable.

Use one owner per animated property. Keep the canonical scene-progress model separate from DOM measurement. A pinned scene needs a defined reading interval, a way to skip it, correct focus behavior and a mobile alternative. Avoid global scroll interception by default. Repeated navigation must not accumulate timelines, event listeners or canvases.

## Loading and degradation

Model states such as baseline → loading → enhanced, with error/timeout → baseline. Essential UI is independent of scene readiness. Offer real progress only when measurable; otherwise show an honest loading indicator without a fictitious percentage. Make failure recoverable, with a bounded user-triggered retry if useful. Do not preload every chapter before showing the first.

Select quality using capabilities and measured behavior, not user-agent labels alone. Respect explicit low-effects settings and motion preferences. Connection hints may help when available but are not reliable sole gates. Limit quality oscillation using stable thresholds. Provide appropriately cropped posters and keep the same calls to action across all tiers.

## Delivery

Use licensed local assets or authorized remote sources. Keep secrets out of client bundles. Preserve input validation and application security conventions when adding forms or APIs. Include useful metadata, social previews and semantic routes where within scope. Document setup, build, environment variable names, asset provenance and fallback behavior. Run the project's relevant build/type/lint checks and browser verification. State which checks were unavailable. Production readiness includes content, interaction, failure handling and measured quality—not only successful compilation.
