# Install Immersive Experience Director

Unzip the archive. Copy the entire `immersive-experience-director` folder into your agent's supported skill directory, preserving its subfolders. For Codex, use `$CODEX_HOME/skills/` when configured, otherwise `~/.codex/skills/`. The resulting entrypoint should be `skills/immersive-experience-director/SKILL.md`, not a doubly nested folder. Other Agent Skills-compatible hosts may use a different directory; consult their instructions.

Reload skills or start a new session if your host requires it. Invoke `$immersive-experience-director` and provide your brief, existing project or requested stage. Automatic discovery remains enabled by default where supported. This ZIP does not install itself, add dependencies, or configure external accounts.

Example request: “Use $immersive-experience-director to direct a mobile-first narrative site for a ceramics archive. Use our existing React app, prioritize readable provenance and inquiries, and choose whether real-time 3D is justified.”

The package includes five workflow references plus a source register, three reusable templates, and optional Codex UI metadata. It needs no external skill to operate; Figma access and browser/runtime tools are needed only for work that actually uses them. Sources and limitations are in `references/sources.md`.
