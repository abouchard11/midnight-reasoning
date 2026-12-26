<h1 align="center">midnight-reasoning</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.23502959"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23502959.svg" alt="DOI"></a>
</p>

<p align="center"><b>A reflection and critic library for multi-run AI agents: what one run learns survives into the next, but only when confidence earns it.</b></p>

Each run keeps a local sidecar (`.scratch/reasoning-graph.<runId>.json`) of reflection nodes. Nodes are append-only. A critic pass can ask for one retry; at `shipped`, `promote()` moves the confident, resolved nodes into durable Graphiti memory. Promotion is a human/policy edge: the model may call `reflect()`, never `promote()`.

Two layers:
- **Durable — Graphiti episodes**: confident, resolved reflection nodes that survive process death and can be recalled by later runs. The library emits `group_id: reasoning:<runId>`. The current production adapter stores them in `reasoning-index` and preserves the original group in metadata.
- **Run sidecar**: in-flight reflection nodes during a single run. The JSON document is rewritten on each append, promoted on `shipped`, and discarded on `escaped` or `stopped`.

Graphiti is an **injected port** — the TypeScript library contains no embedded direct client. Production Graphiti access is injected through `createHttpGraphiti()` / `graphitiFromEnv()` and the operator-run adapter at `scripts/graphiti_sidecar.py`. `promote()` without a store throws and leaves the sidecar on disk. `createMemoryGraphiti()` is for tests and dry-runs only; production code must not silently fall back to it.

The shared confidence floor is 0.6: below it the current step may proceed, but the node cannot be promoted or recalled later. Max three reflection attempts per step.

## Quickstart

```sh
npm install
npm test                                               # 23 tests
node scripts/lint-sidecar.js examples/sample-sidecar.json
python3 scripts/graphiti_sidecar.py --selftest
```

## Usage

```ts
import { ReasoningGraph, graphitiFromEnv } from '@midnight/reasoning';

// Production: undefined when GRAPHITI_URL is absent. Do not fall back silently.
const graphiti = graphitiFromEnv();

const rg = new ReasoningGraph({
  runId: run.id,
  projectId: run.project,
  goal: run.outcome,
  doneMeans: run.doneMeans,
  graphiti,
  critic: async () => ({ pass: true, critique: 'Verifier satisfied.', confidence: 0.9 }),
});

const result = await rg.reflect({
  stepId: step.id,
  stepAttempt: step.attempt,
  stepVerifier: step.verifier,
  stepEvidence: step.evidence ?? '',
  criticModel: 'claude-sonnet-4-5',
});

if (result.revised) {
  // increment step.attempt, re-dispatch
}

// Human/policy-closed. promote() throws if graphiti is missing and deletes the
// sidecar only after every promotable node has been accepted by the port.
if (run.status === 'shipped') await rg.promote();
if (run.status === 'escaped') await rg.discard();
```

For tests and explicit dry-runs, inject `createMemoryGraphiti()` directly. Its
episodes are process-local and are not durable Graphiti memory.

## Stack

```
agentic-graph-orchestration     ← canonical work topology + linter
        ↑ consumed by
midnight-agent-skills           ← packaging pair (work + memory closer)
        ↑ consumed by
midnight-reasoning              ← THIS REPO: reflection / critic library
        ↑ consumed by
Kiel (runkiel.com)              ← operator UI + run state
```

Ownership is directed. This library consumes upstream contracts and is consumed by Hermes. It does not edit upstream skills from product work.

## Scripts

```sh
node examples/http-sidecar.mjs   # memory sidecar; GRAPHITI_URL=http://127.0.0.1:8787
```

The production adapter must be started from the Graphiti MCP server project so
it imports the same `GraphitiConfig` bootstrap as the running service. See the
module docstring in `scripts/graphiti_sidecar.py` for the operator command. A
live promotion is an irreversible durable write and remains human/policy-closed.

## Directory structure

```
midnight-reasoning/
├── src/
│   ├── reasoning-graph.ts       # ReasoningGraph class
│   ├── reflect.ts               # runCriticPass() + enforceCriticPolicy()
│   ├── policy.ts                # shared confidence floor
│   ├── sidecar.ts               # append/read/discard per-run sidecar JSON
│   ├── graphiti.ts              # GraphitiPort, memory store, promote/recall
│   └── types.ts                 # ReflectionNode, SidecarGraph, CriticResult
├── scripts/
│   ├── graphiti_sidecar.py       # operator-run production Graphiti adapter
│   ├── promote-live.mjs          # explicit live-promotion harness
│   ├── lint-sidecar.js
│   └── *.test.js
├── examples/
├── references/
├── SKILL.md
├── AGENTS.md
└── package.json
```

## Hard rules

- The model does not own `promote()`. Only a script or human closes a reflection node into Graphiti.
- `promote()` without an injected `GraphitiPort` throws. It does not log-and-succeed.
- `observed` tier reflection nodes never persist. A node must be resolved and meet the confidence floor to promote.
- Sidecar is local scratch. It is not committed to the repo during a run.
- Critic model may propose a retry. It may not auto-close an irreversible product edge.
- Critic confidence below 0.6 lets the current step proceed, but the resulting node is not promotable and cannot become recalled prior context.
- Max three reflection attempts per step. The caller currently owns `noProgressStreak` accounting and must surface to a human at two; the library does not compute that streak yet.

## Production status and limits

No new trust-tier violations. No new durable stores. GBrain and MEMORY.md are untouched.

One real node has completed the production path from local scratch through the
critic and promotion gate into Graphiti, followed by a successful verification
recall. That proves the basic gate and adapter path, not the full cross-run
system.

The current v1 production adapter:

- stores all reasoning episodes in the shared `reasoning-index` group and keeps the library's per-run group in `origGroup` metadata;
- filters by `projectId` in metadata;
- ranks the latest 60 episodes using lexical token overlap, not Graphiti hybrid semantic search;
- does not implement the documented 30-day TTL; and
- has not yet fed recalled context into a live task's first planning step.

See [`KNOWN-GAPS.md`](./KNOWN-GAPS.md) for the full proof boundary, including
contradiction reconciliation and partial-promotion recovery.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Alex Bouchard.

## Related

- [agentic-graph-orchestration](https://github.com/abouchard11/agentic-graph-orchestration) — work topology + linter
- [midnight-agent-skills](https://github.com/abouchard11/midnight-agent-skills) — drop-in skill pair
- Kiel — operator UI that consumes this library, live at runkiel.com (source private)

---

Built by [Alex Bouchard](https://github.com/abouchard11) at [MidnightDev](https://midnightdev.dev) · [Work with me](https://midnightdev.dev/services)
