# v0.0.2 — The Drowned Sector

A fullscreen, side-view 480×270 pixel-art duel. All scenery, sprites, rain and sound are original procedural or hand-authored code. No external assets or runtime dependencies. Open `public/index.html` or import the repository in Vercel (static output `public`).

A/D or left/right move; W/Up/Space jump; J/Z strike; K/Shift dash; L/X guard; Esc pauses; F2 toggles diagnostics. Touch controls on coarse-pointer devices. Defeat NEXUS or finish the 60-second encounter with more health. Platforms are one-way ledges. Attack telegraphs, stamina, dodge invulnerability and directional blocking are shared rules. Adaptive counts persist locally; v0.0.2 uses a new model key because the action vocabulary changed. Prior prototype memory is not migrated.

Tests cover learning, persistence, jump/land, hit and dash behavior, and deterministic round completion. CI checks syntax and compressed HTML size. No browser visual or physical-device performance verification has yet been recorded for this version. Full TypeScript migration, renderer comparison and stronger learning baselines remain planned. Vercel is the initial host; Cloudflare is the eventual option.
