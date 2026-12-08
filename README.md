# Beat the AI

A lightweight, single-player browser game in which an opponent learns the player's habits locally. Planned production URL: https://beatai.rezsat.me.

Status: pre-development architecture. No executable game or performance benchmarks exist yet.

## Product hypothesis

Build a one-on-one arena duel in a stylized, atmospheric 2.5D environment. The player moves, attacks, dodges and feints; the opponent learns which actions the player tends to take in recognizable situations. Short rounds, readable telegraphs, rematches and an optional learning report make adaptation visible. The concept is provisional until the first playable prototype demonstrates that it is fun.

The opponent must not read future inputs, secretly alter hitboxes, gain hidden stat bonuses, or use live player input unavailable to a human opponent. Cap reaction speed and use delayed observable state. Keep the rules identical in learning and frozen-baseline modes.

## Technical decisions

- Strict TypeScript, native ES modules, Vite, plain HTML/CSS and Canvas 2D. Zero production npm dependencies is the initial goal. Node 22 (22.12 or later), npm with a committed lockfile, explicit TypeScript checking and production build. Pin tested tool versions during implementation.
- Canvas 2D is the initial renderer, not a claim of universal speed superiority. Compare a representative scene with a minimal WebGL 2 implementation using the same resolution, object count and art. Prefer Canvas if it meets the quality and frame targets. Introduce WebGL only if it materially improves the scene or enables a worthwhile effect within budget. Retain Canvas compatibility if WebGL is introduced; use separate/replaced canvas elements on context changes.
- WebGPU is deferred due to compatibility and complexity. Rust/WASM is deferred until profiling reveals a compute-bound workload that benefits from it. PixiJS is a reserve option if custom GPU rendering becomes unjustified maintenance. Phaser, Three.js, React, ECS, physics libraries and ML frameworks are not required for the initial scope.
- Keep simulation independent from rendering and persistence. Main-thread execution initially. Introduce workers only with measured contention.
- Web Audio synthesizes short effects on demand with a bounded voice count. Unlock audio from a user gesture. No mandatory audio, external font, analytics, AI API or runtime fetches.

## Visual direction

Working direction: dark cinematic arena, layered distant silhouettes, deep navy/charcoal, warm amber player accents and cool cyan opponent accents. Use cached procedural textures and radial glow sprites, limited parallax, crisp silhouettes, anticipatory animations, impact rings, restrained screen shake and brief transitions. Use inexpensive compositing and capped particle counts rather than full-screen blur or expensive post-processing. Provide reduced motion, high-contrast telegraphs, and responsive controls. Quality settings affect only rendering, never simulation or AI.

Use a resolution cap rather than unbounded device pixel ratio. Start with low/standard/high profiles targeting internal pixel caps of 0.6/1.0/1.5 megapixels and particle caps of 48/96/192, adjusted after profiling. Keep the DOM HUD crisp. Cache static backgrounds, rebuild on resize or quality change, and avoid per-frame gradients, canvas reads and allocations where practical. Use hysteresis to prevent quality oscillation.

## Architecture

Planned layout (create files only as working slices need them):

- src/main.ts — initialization and lifecycle
- src/engine/ — fixed-step clock, input, audio, metrics
- src/game/ — rules, collision, world state, combat and round lifecycle
- src/ai/ — observations, predictor, policy and versioned persistence
- src/render/ — Canvas renderer, procedural art and bounded effects
- src/ui/ — DOM menu, HUD, results and controls
- tests/ — deterministic simulation, AI, persistence, browser journeys
- benchmarks/ — reproducible workloads and hardware reports
- docs/ — decisions and development evidence
- .github/workflows/ — CI when executable checks exist

Use requestAnimationFrame, 60 Hz fixed simulation steps, interpolation and a capped catch-up loop (initially 5 steps). Pause and clear held inputs on visibility loss, focus loss and pointer cancellation. Seed simulation RNG separately from visual RNG. Use simple circle/AABB and swept tests for fast attacks where needed. Use bounded entity/particle arrays and pool transient objects when justified. Keep state ownership explicit; no generalized engine abstractions without a concrete use case.

## Learning design

Model discrete actions (e.g. advance, retreat, strafe left/right, attack, dodge, idle) using bounded categorical counts conditioned on previous action, coarse distance band and combat state. Sample meaningful decision events at a fixed cadence, not every rendered frame. Start with Dirichlet/Laplace smoothing and back off to simpler contexts when evidence is sparse. A compact dense array or bounded table is sufficient. Update counts after each observed outcome; decay/renormalize periodically to adapt to changed habits.

For K possible actions, p(a|s) = (count(s,a)+alpha)/(sum_b count(s,b)+K*alpha). Begin with alpha=1. The decision policy scores legal responses against the predicted action distribution, mixes in exploration and uses the same movement, attack and cooldown rules as the player. Prediction and training are separate; record a prediction before observing the next action.

Compare adaptive, frozen and uniform/frequency baselines on identical seeded scenarios: repeated action, alternating pattern, context-dependent behavior, random behavior and a mid-session strategy switch. Record prequential log loss, accuracy, calibration where useful, and win rates over many paired seeds. Random behavior need not become predictable; difficulty is not guaranteed to increase monotonically. Avoid claims of learning from win rate alone.

Persist only bounded aggregate counts, version, settings and optional aggregate statistics in localStorage; validate shape, ranges and finite values on load. Save at round boundaries, not in the frame loop. Storage failure/corruption must not prevent play. Reset memory is an explicit player action. No identity or input telemetry leaves the browser.

## Performance targets (not measurements)

| Metric | Target |
| --- | --- |
| Initial JavaScript (sum of startup chunks, gzip) | 35 KB design budget; hard limit below 100,000 bytes |
| Initial compressed transfer | 150 KB design budget, including HTML/CSS/assets |
| Frame rate | 60 FPS on reference hardware |
| Frame interval | 16.67 ms at 60 Hz |
| Input to next submitted frame | p95 below 50 ms proxy; physical display latency needs separate measurement |
| Gameplay network requests | Zero after initial assets loaded |
| AI model storage | <= 64 KiB initial cap |
| Memory | bounded resources, no sustained growth across rematches |

Initial main-thread allocation: simulation 2 ms, AI 0.5 ms, render submission 6 ms, UI/audio/metrics 1.5 ms, browser/GPU/headroom 6.67 ms. These are engineering allocations, not measured hardware times. Submission time does not measure completed GPU work.

Collect rAF frame intervals (p50/p95/p99, missed-frame counts), simulation/AI/render submission timings, active object counts, asset timings and available memory measures. Use fixed-size timing buffers; update diagnostics at low frequency. Export a local JSON report containing build SHA, browser, resolution, quality, test duration and settings. Distinguish unsupported measurements from zero.

Reference test hardware: Windows 10, 8th-generation Intel Core i5, integrated graphics, 8 GB RAM. Record actual GPU/driver and browser versions rather than guessing. Test cold startup, 60-second warmed runs (three repetitions per quality/renderer), 15-minute soak/rematches, battery and plugged-in use, resize/visibility, reduced-motion and mobile touch. Use the same seeds, workload and settings. Run real-device checks separately from headless CI. A 60 Hz frame interval is distinct from CPU time and end-to-end input latency. No performance claims until measured.

## Incremental milestones

| Milestone | Deliverable and acceptance |
| --- | --- |
| M0 Research | Architecture and assumptions recorded. No game implementation. |
| M1 Rendering spike | Runnable deterministic scene, Canvas/WebGL comparison workload, diagnostics export, initial CI and size checks. Record reference hardware results before choosing final renderer. |
| M2 Duel | Playable complete round with keyboard/touch, movement, collision, attack/dodge, score, pause and rematch; deterministic simulation tests. |
| M3 Adaptive opponent | Genuine predictive updates, fair policy, frozen baseline, seeded learning tests, persistence/reset and reload tests. |
| M4 Art/audio | Complete cinematic visual identity, menu/HUD/results, feedback, sound, quality profiles, accessibility, mobile layouts. |
| M5 Release | Browser regression suite, verified bundle budget, zero gameplay fetches, hardware reports, preview and production deployment smoke tests. |

## CI and delivery

Use GitHub Actions on PRs and main for npm ci, strict type checking, formatting/lint checks when configured, unit tests, production build, gzip budget, and Playwright journeys in Chromium/Firefox/WebKit as supported by the pinned version. Test no gameplay network requests after ready, touch, keyboard, pause, reset, reload, results and restart. Upload build and failure traces. CI is a correctness and regression gate, not a substitute for hardware FPS tests. Use least-privilege workflow permissions and pin actions; never publish credentials.

Cloudflare Pages: connect this GitHub repository, production branch main, build npm run build, output dist, matching Node version. Use branch previews; require CI before merging and do not deploy an unfinished game to the public domain. Associate the custom domain in Pages before configuring DNS; verify HTTPS, compression, cache headers and production smoke tests. Hash assets and avoid stale HTML caching. No Functions or mandatory backend. No service worker initially.

Build in public with factual milestone notes, screenshots/clips of actual game behavior, measured bundle/frame data, and an explanation of the opponent's learning. Avoid fabricated benchmarks and unsupported claims.

## Agent standards

Use the applicable skills from [RezSat/agent-skills](https://github.com/RezSat/agent-skills): engineering-style, engineering-delivery, typescript-quality, and focused research/TDD/review as appropriate. No React/Layro or native desktop workflows apply. Check the skill revision and tool prerequisites when implementation begins. Keep commit subjects natural and descriptive, changes focused, and evidence explicit. Never modify the shared skills repository merely to suit this game.

## Research references

- [MDN Canvas optimization](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)
- [MDN WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices)
- [MDN WebGPU](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API)
- [PixiJS rendering](https://pixijs.com/guides/components/renderers/)
- [Vite guide](https://vite.dev/guide/) and [features](https://vite.dev/guide/features)
- [MDN performance APIs](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API)
- [MDN Web Storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [MDN Web Audio practices](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices)
- [Playwright](https://playwright.dev/docs/intro)
- [Cloudflare Pages build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/), [Git integration](https://developers.cloudflare.com/pages/configuration/git-integration/) and [custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)

No benchmark, executable CI, deployment or hardware validation has been performed in M0.
