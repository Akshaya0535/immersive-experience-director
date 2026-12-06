# Accessibility, performance, responsive alternatives, and visual QA

## Set acceptance criteria before embellishment

Adapt the quality plan to audience and hardware. Name representative browsers/devices, network conditions, screen sizes, content cases and critical tasks. Record evidence and failures separately from goals. Tests below are a baseline for immersive sites, not a legal certification or guarantee of universal device support.

## Accessible experience

Target WCAG 2.2 AA unless the project specifies otherwise. Review the current standard and relevant criteria rather than treating this abbreviated guide as exhaustive.

Keep meaningful headings, reading order, landmarks, links and controls in semantic HTML. Decorative canvases should not duplicate screen-reader announcements; meaningful visual information needs a text/DOM equivalent. For interactive models, provide keyboard-operable controls or an equivalent content route. A blanket canvas aria-label does not replace a complex interaction.

Verify visible focus, logical order, no traps, escape from overlays and sensible focus restoration. Ensure hidden/transitioning content cannot retain accidental focus. Check skip links, anchors and pinned regions. Provide alternatives to dragging and precision gestures. Meet applicable target-size requirements and aim for comfortable touch controls.

Check text contrast (normally 4.5:1, or 3:1 for qualifying large text), relevant non-text contrast, labels, errors and status announcements. Test contrast at the worst moving background, not just one frame. Ensure reflow and zoom, including 320 CSS-pixel width where applicable, without loss of content or task completion. Do not communicate meaning by color alone.

Honor prefers-reduced-motion initially and when it changes. Remove vestibular camera travel, scroll scrubbing and parallax; keep content visible and controls functional. Provide pause/stop/hide for moving content where required, avoid hazardous flashes, and offer a stable path through automatic sequences. Audio needs user control and informational alternatives; video needs relevant captions/transcripts/audio description according to its content. Automated audits supplement manual keyboard and screen-reader checks; they do not establish conformance.

## Project budgets

Set explicit budgets with the client/project constraints. Suggested planning targets, not universal promises: useful initial content before enhancement, an initial compressed JS budget of 200 KB excluding deferred 3D, an LCP image around 250 KB, and a deferred mobile scene around 2 MB. Adjust to fidelity and audience with a recorded reason, and measure real transfers including decoders, fonts and textures.

Core Web Vitals good thresholds are LCP ≤2.5 s, INP ≤200 ms and CLS ≤0.1 at the 75th percentile of field visits. Local lab tests diagnose problems but cannot establish field results. For scene motion, use a project goal such as stable 60 fps on the primary target and a usable lower-cost mode on weaker hardware. Record frame-time distribution, stalls and test device; averages can hide poor interaction.

Measure baseline and enhanced modes separately. Profile initial load, first scene entry, interaction, chapter transition, resize and a multi-minute session. Audit long tasks, decode/upload spikes, GPU memory pressure, canvas count, leaks after navigation and battery-heavy idle rendering. Lower DPR, shadows, post-processing or asset complexity according to the measured bottleneck. Never hide essential content to improve a score.

## Responsive and failure matrix

Verify small phone portrait and landscape, tablet, common laptop and wide desktop; include actual devices when available and name emulated coverage. Check touch-only, keyboard, coarse pointer, zoom, long text, reduced motion, disabled JS for baseline content where applicable, slow network, failed assets, unsupported GPU and context loss. Test history/back, deep links, rapid scroll, reverse scroll, resize during a pinned scene and navigation while loading.

Static/reduced modes must retain brand meaning, content order and the primary action. A blank canvas with a compatibility message is not an adequate fallback for an otherwise informational site. Confirm that fallback controls do not depend on the failed bundle.

## Visual inspection protocol

Capture representative scenes at fixed viewport, content, font-ready state, timeline progress and deterministic random seed when possible. Include entry, middle and exit states rather than only the hero. Compare hierarchy, line breaks, crop, light/material, spacing and action visibility against approved frames. Record intended responsive differences rather than demanding pixel identity between sizes.

Use screenshots for composition and browser interaction/video for pacing, focus, gestures and continuity. Inspect loading, fallback and error states with the same care. Fix the highest-impact observed defect, recapture affected states and check adjacent transitions. Stop when acceptance criteria pass or a concrete dependency blocks work; report unverified items explicitly.

Release evidence should include build/check outcomes, critical-task results, screenshots or recordings, performance conditions and measurements, accessibility methods and findings, asset rights, outstanding defects and an owner/next action. A numerical quality score without evidence is insufficient.
