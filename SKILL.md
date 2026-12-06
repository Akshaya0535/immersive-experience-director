---
name: immersive-experience-director
description: Direct and build distinctive immersive brand websites, from brand research and narrative to cinematic art direction, interaction, Figma handoff, and accessible production implementation. Use for immersive experience briefs, experiential campaigns, portfolios, and narrative web journeys; ordinary UI maintenance does not need this workflow.
---

# Immersive Experience Director

Translate a brand truth into a coherent, usable digital experience. Treat immersion as sustained attention through meaning, pacing, composition, sound, and response—not as a requirement for 3D. Produce original work grounded in the client's audience and assets. Immersive Garden is an influence for ambition and storytelling, never a layout, asset, animation, or identity to reproduce.

## Start at the requested stage

Inspect the brief, repository, existing design system, available assets, and requested deliverable. Preserve established framework and approved direction unless evidence calls for change. For a small change, use only the relevant guidance; do not force a discovery workshop or full redesign. For an end-to-end commission, establish the experience thesis before substantial visual implementation, then carry it through a representative working slice and the full build.

Ask only for information that changes the result and cannot be inferred: audience/task, brand evidence, conversion, deliverable destination, required platform, or hard constraints. Continue independent work with explicit assumptions. Do not invent brand facts, testimonials, performance results, approvals, or asset rights.

Read the relevant references progressively:

- Strategy, source research, narrative, and originality: [creative-direction.md](references/creative-direction.md).
- Art direction, scene beats, interaction and sound: [art-and-interaction.md](references/art-and-interaction.md).
- Figma design, components, prototype, and engineering handoff: [figma-handoff.md](references/figma-handoff.md).
- DOM, Three.js, R3F, WebGL, GSAP, runtime and delivery: [production.md](references/production.md).
- Accessibility, responsive alternatives, performance, and visual QA: [quality.md](references/quality.md).
- Evidence, related ecosystems and authoritative links: [sources.md](references/sources.md). Recheck API/version/license facts before relying on them.

## Direct the work

1. **Frame:** State audience, business outcome, primary visitor task, brand tension, and a measurable success hypothesis. Distinguish source observations from interpretations.
2. **Choose:** For an open brief, develop two or three materially different concepts and recommend one with reasons. Each needs a brand-rooted metaphor, narrative promise, visual grammar, interaction logic, and a feasible fallback. If a direction is already approved, develop it directly. Record why the chosen medium earns its cost.
3. **Specify:** Describe the visitor's journey as beats: purpose, message, composition, trigger, response, navigation, accessible equivalent, and completion. Copy and content architecture precede ornamental effects.
4. **Prove:** Build the riskiest representative slice early: primary content, one signature interaction, mobile composition, reduced motion, and failed-enhancement state. Use this to test the concept and budgets before multiplying scenes.
5. **Produce:** Implement the authorized scope with semantic content, reusable tokens, disciplined resource ownership, responsive assets, and reliable navigation. Use the relevant templates under `assets/templates/` as working documents, not mandatory paperwork.
6. **Verify:** Inspect actual rendered states and interactions. Fix observed defects and rerun affected checks. Report evidence, unresolved limits, changed files, and how to run or review the result. Never call a prototype production-ready because it compiles.

## Non-negotiable experience principles

- The primary message and action survive without the cinematic enhancement. Do not gate content behind preload completion, audio, dragging, hover, or pointer precision.
- Assign every expressive effect a narrative or usability job. Remove effects that compete with reading, navigation, or the primary action.
- Choose DOM/CSS/SVG, editorial imagery, video, Canvas 2D, or real-time 3D according to the task. Do not install a 3D stack by default.
- Preserve keyboard access, readable structure, reduced-motion behavior, and a touch-friendly route through the same content. A static fallback must preserve meaning and action.
- Research principles across references; do not trace a single site's composition or recreate recognizable proprietary sequences. Keep asset provenance and license records.
- Use available specialist skills/tools when appropriate. Figma writes require the host's Figma workflow guidance; API use requires checking the installed versions. No plugin or paid service is assumed. If a tool is unavailable, deliver the best concrete local alternative and state what remains unverified. Do not claim a Figma file was created when only a handoff specification exists.
- This skill authorizes no publication, purchases, asset scraping, or unrelated configuration changes. Follow the user's scope and host permissions.

## Completion contract

Deliver the requested strategy, design, code, or combination. For implementation include runnable instructions, asset provenance, quality/fallback evidence and known limits. Use [delivery.md](assets/templates/delivery.md) to distinguish verified, failed, and untested checks. Deployment is a separate action governed by the user's authorization. For concept-only work, explain implementation assumptions without pretending a build exists.
