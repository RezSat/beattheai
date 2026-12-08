# v0.0.2 — The Drowned Sector

A fullscreen, side-view 480×270 pixel-art duel. All scenery, sprites, rain and sound are original procedural or hand-authored code. No external assets or runtime dependencies. Open `public/index.html` or import the repository in Vercel (static output `public`).

A/D or left/right move; W/Up/Space jump; J/Z strike; K/Shift dash; L/X guard; Esc pauses; F2 toggles diagnostics. Touch controls on coarse-pointer devices. Defeat NEXUS or finish the 60-second encounter with more health. Platforms are one-way ledges. Attack telegraphs, stamina, dodge invulnerability and directional blocking are shared rules. Adaptive counts persist locally; v0.0.2 uses a new model key because the action vocabulary changed. Prior prototype memory is not migrated.

Tests cover learning, persistence, jump/land, hit and dash behavior, and deterministic round completion. CI checks syntax and compressed HTML size. No browser visual or physical-device performance verification has yet been recorded for this version. Full TypeScript migration, renderer comparison and stronger learning baselines remain planned. Vercel is the initial host; Cloudflare is the eventual option.

## v0.0.3 — Controls pass

Faster acceleration and braking, stronger air control, variable jump height, six-tick coyote window, eight-tick action buffering, S/Down platform drop, faster attack startup and recovery, dodge recovery cancellation, and left/right mouse attack/guard. Keyboard and touch presses survive between simulation ticks. Both fighters use the same revised mechanics; the existing v2 learning model remains compatible. Tests cover the revised movement and action timing. Browser feel and physical latency require player testing.

## v0.1.0 — ANOMALY

Opening chapter with three connected rooms, lab escape, NEXUS broadcasts, hostile sentinels, local behaviour-based hazard selection, warnings and checkpoint respawns. Retains the existing pixel art renderer and controls. Move right to explore; jump/drop/strike/dash/guard to traverse and evade. The chapter ends at the sealed Black Gate. The kill switch and later regions are not implemented. New campaign uses a separate local memory key. The old duel remains as an engine test mode, not a menu option. Browser visual and physical-device verification remain outstanding.
