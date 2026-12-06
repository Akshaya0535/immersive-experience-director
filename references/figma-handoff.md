# Figma design and engineering handoff

## Choose a workable output

Inspect the host's available Figma tools and required workflow skills before use. Work within the user's named file and design system. Confirm the target from available context rather than silently creating an unrelated file. Without Figma access, produce a clearly labeled design specification and asset manifest; do not claim native layers, variants or prototype links exist.

Figma proves composition and interaction intent; a browser prototype proves runtime rendering and GPU behavior. Use both where necessary. Do not promise shader, scroll physics or frame-rate parity from a design prototype alone.

## Organize by purpose

Adapt page names to the existing file. Useful groups are research/decisions, foundations, components, responsive scenes, interaction specification, and delivery. Keep reference material visibly separated from authored design. Link each scene to its narrative beat and primary task.

Use established variables and styles first. Define semantic color, typography, spacing, radius and motion roles; document how these map to implementation tokens. Build repeatable elements as components with meaningful states. Use auto-layout, constraints and realistic content; avoid a handoff made only of flattened screenshots. Include focus, selected, loading, empty and error states where applicable. Name exports semantically and record scale, crop and intended format.

## Responsive design

Design compositions at small and large widths and at the transition where the layout actually changes. Annotate fluid behavior, minimum/maximum sizes, text wrapping, order and safe areas. Mobile may use a different camera, crop, image or chapter structure. Keep equivalent meaning and task completion. Include long headings, content expansion, landscape and zoom cases.

Specify when 3D becomes a poster or image sequence, what causes that switch, and what assets are needed. Do not export desktop artwork and label it mobile without checking legibility and interaction.

## Motion and 3D annotations

For every transition record trigger, target, property, start/end value, duration or scroll interval, easing, interruption, exit/cleanup, reduced-motion equivalent and touch/keyboard behavior. Define normalized scene progress and coordinate units. For 3D include camera framing, object transforms, light/environment intent, model variants and poster framing. Use a browser reference for effects that Figma cannot faithfully represent.

## Handoff acceptance

Provide file/node links if actually available, component/token mapping, responsive rules, asset/license manifest, storyboard and working prototype links, accessibility notes and unresolved questions. Engineers should be able to implement a scene without guessing its behavior after resize or failure. Record deviations discovered during implementation back into the design spec. Inspect representative rendered screens against the current approved design; do not rely solely on exported pictures.
