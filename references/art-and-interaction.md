# Cinematic art direction and interaction

## Define a visual grammar before effects

Specify hierarchy and composition using actual content: reading order, dominant subject, negative space, type scale and line length. Choose color roles and contrast together. Describe material through light, roughness, depth and texture at the asset level; avoid using post-processing to conceal weak composition. Establish focal hierarchy at representative mobile and desktop sizes.

Create a small set of frames that prove different beats, including one ordinary content section. A compelling hero cannot compensate for unreadable supporting information. Use typography as structure, with licensed fonts, realistic copy length, loading fallbacks and multilingual expansion where relevant.

For cinematic work, state camera role (observer, participant, guide), focal subject, apparent lens/perspective, motion amplitude, rhythm, lighting continuity, and transition motivation. A cut, dissolve or static frame can be more effective than a continuous camera flight. Define still-frame quality before adding motion.

## Storyboard behavior, not screenshots alone

For each meaningful scene use `assets/templates/storyboard.md`. Include entry and exit, user control, duration or scroll interval, repeat/reverse behavior, interrupted states, mobile framing and equivalent reduced-motion behavior. Separate reading time from spectacle. Do not force visitors to wait through a scene to access an action.

Model important states explicitly: initial, ready, focused/hovered, active, paused, loading, unavailable, failed, complete. State transitions should work when a visitor scrolls quickly, goes backward, resizes, navigates away, returns from history or changes motion preference. Use native scrolling by default. If a bespoke scroll mechanism is justified, prove keyboard, anchor, history and touch behavior.

Use one canonical progress value for a synchronized sequence. Map it to camera, text and media with named intervals. Keep content presence distinct from visual opacity so invisible objects cannot receive focus or block clicks. Avoid competing animation systems writing the same property.

## Sound

Sound is optional and must earn its role. Default to silent until explicit user interaction enables audio. Provide discoverable mute/pause controls, visible state and text equivalents for information. Fade transitions and handle suspended browser audio contexts. Do not imply that visitors who cannot hear lose access to the story. License audio and account for transfer/decode cost. Do not autoplay sound as an identity statement.

## Prototype the perceptual risk

Choose the uncertain thing: can visitors read while a reveal runs; does an interaction explain an idea; does the mobile crop retain the subject; is a drag discoverable? Test it with representative content and hardware. Ask for concrete observations, not “does it feel premium?” Capture what users understood and where they hesitated.

Use motion tokens as project-specific starting points, not universal constants: entrances, settling, inter-scene transitions and direct manipulation should have distinct roles. Document actual timing, easing and units in the handoff. For reduced motion, replace spatial travel and parallax with stable composition and immediate state changes; do not simply slow a long flight.
