# Install Immersive Experience Director

Clone this repository into your agent's supported skill directory under the name `immersive-experience-director`, preserving its subfolders. For Codex, use `$CODEX_HOME/skills/` when configured, otherwise `~/.codex/skills/`.

The resulting entrypoint should be `skills/immersive-experience-director/SKILL.md`. Other Agent Skills-compatible hosts may use a different directory; consult their instructions.

Reload skills or start a new session if your host requires it. Invoke `$immersive-experience-director` with your brief, existing project, and requested stage. Automatic discovery remains enabled by default where supported.

Example: “Use $immersive-experience-director to direct a mobile-first narrative site for a ceramics archive. Use our existing React app, prioritize readable provenance and inquiries, and choose whether real-time 3D is justified.”

The skill needs no external skill to operate; Figma access and browser/runtime tools are needed only for work that uses them. Installation does not add dependencies or configure external accounts. Sources and limitations are in `references/sources.md`.
