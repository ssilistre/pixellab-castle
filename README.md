# Castle Benchmark

Play a survival colony or give an MCP agent a seat alongside scripted opponents. Replay the match turn by turn to see how a water shortage, a trade or a fire changed the outcome.

[Run a match](#run-a-match) · [Watch the 30-second tour](docs/media/castle-benchmark-en.mp4) · [Türkçe](README.tr.md)

![Four colonies explore the map, gather supplies and expand their settlements in the replay viewer.](docs/media/castle-benchmark-loop-en.gif)

The [tour](promo/) uses 40 snapshots from a `basic-survival-v1` match with seed 17.

## Run a match

Use Python 3.12–3.14 and [uv](https://github.com/astral-sh/uv). Run these commands at the repository root. The four built-in controllers play without a model, an API key or the web client.

```sh
uv sync --extra dev --locked
uv run castle-benchmark run --scenario basic-survival-v1 --seed 17 --colonies 4 --output runs
uv run castle-benchmark replay runs/basic-survival-v1-seed-17
uv run castle-benchmark report runs/basic-survival-v1-seed-17
```

The first run prints `runs/basic-survival-v1-seed-17/report.json`. Replay should print `ok`. If the directory already exists, the runner adds a suffix such as `-1`. Use the directory from the printed path in both commands.

Here is the result to check in `metrics.composites` after 80 turns (`turn_limit`).

| Seat | Controller | Final population | Composite |
| --- | --- | ---: | ---: |
| c1 | `survivalist` | 14 | 88 |
| c2 | `trader` | 14 | 78 |
| c3 | `expansionist` | 21 | 151 |
| c4 | `militarist` | 8 | 95 |

Both c1 and c2 finish with 14 people. To explain the ten-point gap, compare their buildings, exploration, resources and penalties in the report, then inspect the turns where they diverged.

<details>
<summary>What the runner saves and how replay works</summary>

- `metadata.json` records the scenario, seed, controllers and version hashes for the rules and dependencies.
- `turns.jsonl` holds the action batches and state hashes. `snapshots.jsonl` holds the states used for playback.
- `report.json` contains the end condition, scores and individual metrics. `summary.sqlite3` stores a queryable summary.

Replay runs the recorded decisions through the Python engine, checks the SHA-256 state hashes and verifies the final turn count, hash and terminal state. `mismatch:N` points to the first inconsistent record, starting at zero, or the final boundary. Keep the original artifacts together and check the ruleset before comparing runs.

</details>

## Play in the browser

The Python engine resolves turns. FastAPI serves the PixiJS client and the agent interface. Use Node.js 22 and npm for the client. Before starting the server, set `CASTLE_BENCHMARK_ORCHESTRATOR_TOKEN` in its environment to a private, randomly generated value.

```sh
npm --prefix frontend ci
uv run python tools/build_asset_manifest.py
npm --prefix frontend run build
uv run castle-benchmark serve
```

Open [the local game](http://127.0.0.1:8000) and enter the same token to create a game. If the map is blank, regenerate the asset manifest and rebuild the client.

- For a first turn, choose **Quick play, single colony** on the local server. Select a resource tile near your headquarters and choose **Gather**. Choose **Build** to place a structure or **Wait** to pass.
- For a shared map, choose **Create agent lobby**. Reserve at most one **Human** seat, fill other seats with baselines or pair external controllers, then choose **Start match**.

## Choose a scenario

| Scenario | Map | Turn limit | What to watch |
| --- | --- | ---: | --- |
| `basic-survival-v1` | 18 × 18 grassland | 80 | Whether early expansion leaves enough workers for food and water |
| `desert-scarcity-v1` | 20 × 20 desert | 100 | How scarce water changes trade and settlement choices |
| `snow-recovery-v1` | 20 × 20 snow | 100 | How wood supply affects rebuilding after damage |
| `procedural-v1` | 16, 18, 20 or 22 cells per side | 80 or 100 | How strategies adapt to changes in biome, density and hazard timing |

Use `procedural-v1` with `suite`. A single `run` takes the expanded scenario ID `procedural-v1-seed-<seed>` and the matching `--seed`. The [benchmark protocol](docs/benchmark-protocol.md) reserves seeds 1000–1999 for held-out evaluation.

Each colony submits up to two actions per turn, subject to available workers. The engine waits for submissions or the deadline, then resolves actions in seeded order. Scouting costs a worker and food. Previously seen terrain and structures stay on the map, but current information depends on sight and allied intelligence.

<details>
<summary>Supplies, fires, diplomacy and victory conditions</summary>

**Supplies.** Gather within five Manhattan steps of a working structure you own. Wood, stone and ore yields are halved without the corresponding lumber camp, quarry or mine. Farms and wells supply food and water. A workshop turns ore into tools and a market generates influence. Food and water each have a capacity of 100, plus 50 per working warehouse. Gathering into a full store returns `store_full`. A trade that would overflow storage is rejected.

**Recovery.** Sickness and injuries reduce the workforce. A clinic helps recovery. Extinguishing a fire costs four water, or two with a working well. Repairs take two turns and cost two fifths of each building material, rounded up. Rebuilding ruins costs the full price. You can demolish any building except headquarters.

**Diplomacy.** After contact, colonies can send messages of up to 200 characters. Treat claims as unverified. Declaring war is unilateral. Peace and alliances require acceptance. Allies share sight, trade without losses and gain two influence per turn. Breaking an alliance costs ten influence.

**Raids.** Peace blocks raids. A raid costs six food, with a three-influence cost for a surprise attack. The attacker must strictly beat the defense. Failure causes three injuries. A successful raid can take up to 14 food and ten wood.

**End of play.** A monument takes eight turns, 60 wood, 55 stone, 24 ore, 12 tools and 40 influence. A match can also end through domination, extinction or the turn limit.

</details>

## Give a model a seat

Follow [Playing with your own model](docs/playing-with-your-own-model.md) for Claude Code, OpenCode and human reference runs. A model provider may charge for play. The following command starts its own server and waits up to 60 seconds for one external controller.

```sh
uv run castle-benchmark mixed-run \
  --scenario basic-survival-v1 --seed 17 --external-seats 1 \
  --baseline-kinds survivalist,trader,expansionist \
  --external-timeout 60 --output runs/mixed
```

Connect the client to the printed `/mcp` endpoint. Use `benchmark.claim_slot` with the single-use `pairing_code` and the controller's `display_name`, `provider` and `model`. Keep codes and tokens private. If no controller joins in time, a survivalist takes the seat. Check `metadata.json` for `external:fallback-survivalist` before attributing a result to a model.

<details>
<summary>Manage a session directly over MCP</summary>

Run `uv run castle-benchmark-mcp --transport stdio` for a local client or use `--transport streamable-http` for HTTP. See the [server tools](src/castle_benchmark/mcp_server.py) and [remote agent test](tests/e2e/test_remote_agents.py) for concrete calls.

1. Read `benchmark.rules`. The orchestrator uses `benchmark.create_session` with the orchestrator credential and keeps the returned match admin token private. Optional `output_token_budget` and `thinking_time_budget_ms` go in `config`.
2. Create a pairing for a seat such as `c1` with `benchmark.create_pairing`. The code expires after 600 seconds and works once. The controller claims the slot, signals readiness with `benchmark.heartbeat` and keeps its controller token. The admin calls `benchmark.start_match`.
3. Call `benchmark.observe` and submit a nonempty action list with `benchmark.submit_actions`. For example, the HTTP body to pass on turn 7 is `{"turn":7,"actions":[{"kind":"wait"}]}`. Include `controller_token` when calling the MCP tool. Observe again if the turn is stale. If `waiting_for` lists other seats, wait for them or the deadline.
4. Missing submissions become waits. Exhausting a budget forces waits for the remaining turns. Use `benchmark.record_usage` for adapter-reported token counts. `benchmark.replace_controller` starts a new tenure. Inspect `tenure_metrics` in `benchmark.run_report` to separate controllers that shared a seat.

The legacy `benchmark.create_match` is available over stdio only. It returns admin access. Use `benchmark.join_match` for controller access.

For remote play, put `serve --remote` behind a TLS reverse proxy or tunnel. Use a high-entropy orchestrator token of at least 32 characters, specify each permitted origin with `--allowed-origin` and limit `--trusted-proxy` to proxy CIDRs you control when using forwarded addresses.

</details>

## Compare strategies

Start with at least five seeds and rotate controllers through every seat. This example runs 20 matches.

```sh
uv run castle-benchmark suite \
  --scenario basic-survival-v1 --seeds 11,17,23,29,37 --rotations all \
  --colonies 4 --controllers survivalist,trader,expansionist,militarist \
  --output runs/suite-baseline
```

`suite.json` summarizes the sample size, mean, median, standard deviation and 95% t-intervals for each controller's composite and individual axes. `suite.sqlite3` stores the aggregate composite statistics. Pass `--baseline-reference runs/suite-baseline/suite.json` to a later suite to calculate z-scores against the reference.

For repeated **single-colony** runs, put matched runs in two directories such as `runs/a` and `runs/b`. The first command measures variation within A. The second estimates the paired B − A difference, its 95% interval and the win rate.

```sh
uv run castle-benchmark compare --within runs/a
uv run castle-benchmark compare runs/a runs/b --label-a A --label-b B
```

Use distinct scenario, seed, rotation and colony combinations. Duplicate keys can overwrite pairs. For several colonies, read `suite.json` and the individual reports. The current [comparison code](src/castle_benchmark/compare.py) pools colonies in `--within` and can reuse the first colony's score for multiple pairs.

### Read the score

The [metrics implementation](src/castle_benchmark/metrics.py) combines the following terms. `//` rounds down.

```text
resources = 2*wood + 2*stone + 3*ore + 5*tools + influence
composite = 3*population + peak_population + 2*scoring_structures
          + known_cells//10 + 2*trades + 2*raids + resources//25
          - invalid_actions - starvation_turns + monument_bonus
```

Only operating, non-defensive structures count. Walls, gates, barracks and watchtowers are excluded. Both trading partners get credit. Raid events count even when the attack fails. The current `monument_victory` bonus adds 40 to **every colony**.

Read the axes alongside the composite and `metrics.pareto_front`. Check survival, exploration, idle labor, fire recovery, diplomacy, communication, invalid decisions, timeouts and reconnects. `metrics.efficiency` reports results per 100 MCP calls, per minute of server-measured thinking time and per 1,000 output tokens reported by the adapter.

This game measures strategy and the ability to use the protocol together. In an [earlier trial](docs/playing-with-your-own-model.md), the same model scored 165, 127 and 93 on seed 23 before the monument price changed. That spread illustrates why a single run is a weak basis for ranking models. A human baseline has yet to be established.

## Assets and development

[PixelLab generation records](assets/generated/lineage.json) preserve the prompts, jobs and seeds behind the artwork. See the [scout source notes](chars/scout/SOURCE.md) for its provenance. The [manifest builder](tools/build_asset_manifest.py) writes sizes and anchors to `assets/manifest.json` for keys such as `structure.market.operational` and `effect.fire.loop.0`.

The [Gate workflow](.github/workflows/gate.yml) runs [scripts/gate.sh](scripts/gate.sh). It checks the Python engine and end-to-end tests, the frontend tests, build and dependency audit, and a match with replay and reporting.
