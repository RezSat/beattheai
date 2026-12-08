# Working on Beat the AI

Read README.md for the current architecture, milestone scope, performance targets and acceptance requirements. M0 is documentation only; M1 is a rendering experiment before production gameplay.

Load the applicable skills from https://github.com/RezSat/agent-skills before implementation:

- skills/rezsat/engineering-style/SKILL.md
- skills/rezsat/engineering-delivery/SKILL.md
- skills/rezsat/typescript-quality/SKILL.md
- Focused research, TDD, debugging or review skills when relevant.
- Capsule workflow only in a supported Codex environment; inspect its current prerequisites.

Use the RezSat skills' current revision and record the revision used for substantive work. React/Layro and native desktop defaults do not apply to this game.

Keep runtime dependencies at zero initially. Justify every added dependency with a concrete problem. Avoid speculative ECS, workers, WebGPU, WASM or generalized rendering frameworks. Keep simulation deterministic under a seed and independent of rendering, effects, input transport and persistence.

Do not fabricate game behavior, test results, performance measurements or deployment status. Distinguish CPU submission, frame intervals and physical latency. Real integrated-graphics and mobile measurements are required before performance claims. Headless CI is not a hardware benchmark.

Keep player learning data local, bounded, versioned and validated. Do not add tracking, external inference or mandatory server calls. Keep opponent actions fair and graphics quality independent of game mechanics.

Use natural commit titles, focused changes and executable acceptance evidence. Review diffs before delivery. Do not merge or publish production deployments until authorized and the relevant checks pass.
