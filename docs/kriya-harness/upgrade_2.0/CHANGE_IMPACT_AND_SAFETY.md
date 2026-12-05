# Harness 2.0: change impact and safe execution

Read **before editing any existing file**, in either repository. Track H's
`CHANGE_IMPACT_AND_SAFETY.md`, the harness upgrade's, track E's and every
other track's protections still apply; where a file is listed by several
tracks, all rules hold and it is held on the shared board in `status.md`.
A change not listed here needs the owner's approval and a row first.

## 1. Protected (no Harness 2.0 exception)

`lib/auth.ts`, `lib/agent/policy.ts`, `lib/agent/tools.ts`,
`lib/agent/metering.ts`, `lib/agent/queue.ts`, `lib/agent/run-task.ts`,
`lib/connectors.ts`, `lib/connectors/*`, `lib/memory/*`,
`lib/skill-library.ts`, `lib/skill-engine.ts`, `lib/harness/gateway.ts`,
`lib/harness/metering.ts`, `kriya.charges`, `kriya.usage_events`,
`lib/harness/evolve/gate.ts` (reused as is), the browser service and its
egress guard. Client: `src/modes.js` `MODES`, approvals, sandbox rows in
`bundle/cordis.patch.yml`, `src/checkpoints.js`, `src/verify.js`
`MAX_ATTEMPTS`, `src/loop.js` `MAX_STEPS`. DSH itself (never edited).

## 2. Kriya-Tavi: existing files that change

| File | Phase | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- | --- |
| `skills-harness/index.ts` | W1 | New export `HARNESS_ROLE_SKILL_MANIFESTS` (15 cartridges in W1; `kriya-role-graphics` joins in W13) | `HARNESS_SKILL_MANIFESTS`, `HARNESS_EDIT_SKILL_MANIFESTS` unchanged | WT-SK-01; ET-SK-02 |
| `lib/harness/default-skills.ts` | W1 | `HARNESS_ROLE_DEFAULTS` built together with the existing sets (no id twice); `defaultSkillSet()` adds them only with `harness.workforce` on | Off → exactly today's set (`HARNESS_DEFAULTS` or with edit skills) | WT-SK-02; ET-SK-02 |
| `lib/harness/skills.ts` | W1, W11 | W1: cartridge items get `cartridge` and `invocation` fields with the switch on. W11: overlay versions with `harness.cartridgeOverlay` on | Off → same response and ETag as today | WT-SK-03, WT-OV-01 |
| `lib/harness/contract.ts` | W1, W2, W11 | Optional fields of DATA_MODEL §4 on `ModelsResponse`, `SkillsResponse` items, `TurnRequest` | Every existing field and strictness unchanged | WT-CT-01; HT-API-* |
| `scripts/harness-contract.ts`, `docs/kriya-harness/contract.json` | W1, W2, W11 | Export the new optional fields and the cartridge id lists | Existing exported schemas unchanged | Regenerated file diff reviewed; client `check:seams` |
| `app/api/harness/v1/models/route.ts` | W2 | The `orchestra` and `workforce` advertisement | Off → byte-identical body | WT-ORC-03 |
| `app/api/harness/v1/sessions/[id]/turns/route.ts`, `lib/harness/mirror.ts` | W11 | Write `cartridgeOutcomes` counts via `withUser(device.id)` when all of DATA_MODEL §4's conditions hold | Turn handling and idempotency by `seq` unchanged | WT-OV-03; existing mirror tests |
| `lib/config.ts` | W1, W2, W7 | The eight keys of DATA_MODEL §3 in the Kriya Harness block | Existing keys and defaults unchanged | HT-REG-01 (updated list) |
| `tests/harness/regression.test.ts` | W1, W2, W7 | HT-REG-01's key list gains the eight keys with their defaults | Existing assertions unchanged | Itself |
| `db/schema.ts` | W7 | Mirrors of the new tables; `'scout_model'` in `resourceUsage.kind` | Existing definitions unchanged | Typecheck; WT-DB-01 |
| `tests/db/migrations.test.ts` | W7 | Down/up case for `20271201000000` | Existing cases unchanged | Itself |
| `worker/index.ts` | W7 | One `schedulerLoop` statement after the fact job, behind `harness.scout`, errors caught; one `janitor()` statement deleting snapshots older than 30 days | Other steps unchanged; a scout failure never stops the loop | WT-SC-07 |
| `lib/harness/evolve/profile-schema.ts`, `lib/harness/evolve/profile.ts` | W10 | Fields `cartridges`, `orchestra`, `gates`, `critic`, `milestones` (boolean, default false, left out of the id when false) and `escalateAfter` (0–4, left out when 2) | Every existing profile id unchanged (HU-EV-01's recorded ids) | HU-EV-01, WT-EV-01 |
| `lib/harness/evolve/propose.ts` | W10 | The new fields as one-factor moves | Same candidates for profiles without them (HU-EV-03) | HU-EV-03, WT-EV-02 |
| `lib/config.ts`, `tests/harness/regression.test.ts` | W16 | `harness.mcp` (off; needs `next.mcp`) and its HT-REG-01 entries. Owner approval 2026-11-23 (W16 instructions: "MCP P3a: delivery of registry servers") | Existing keys and defaults unchanged | HT-REG-01 |
| `lib/harness/contract.ts`, `docs/kriya-harness/contract.json` | W16 | `McpServersResponse` and the `GET /mcp` route entry, regenerated | Every existing schema and route unchanged | WT-MCP-01; HT-API-01 |
| `lib/harness/bench/cli.ts`, `lib/harness/bench/seed.ts` | W8, W9 | `--level role-<role>`; `--cartridge-candidate <file>` sets `KRIYA_BENCH=on` and `KRIYA_CARTRIDGE_FILE` | Existing levels, flags, seeds and their hashes unchanged | HT-BEN-*, WT-BEN-01 |
| `components/owner/nav.tsx` | W7 | One link "Evolve" → `/owner/harness` (a static list like every other section; the page says when the Scout is off, RA-62) | Other links unchanged | Browser check (owed, OR-19) |
| `AGENTS.md` | W0 | A short "Harness 2.0" paragraph under track H pointing here; the owner applies it | Other text unchanged | — |
| `status.md` | every phase | Own rows under track H | Others untouched | — |

**New files (no row needed):** `docs/kriya-harness/upgrade_2.0/**`,
`skills-harness/kriya-role-*/**`, `lib/harness/cartridges.ts`,
`lib/harness/cartridge-ids.ts`,
`lib/harness/scout/**`, `app/owner/harness/**`, `actions/harness-evolve.ts`,
`queries/harness-evolve.ts`, `components/owner/harness-evolve/**`,
`lib/harness/bench/seed-role-*.ts`, `lib/harness/mcp.ts`, `app/api/harness/v1/mcp/route.ts` (W16), `tests/harness/workforce/**`,
`tests/db/harness-workforce-rls.test.ts`,
`supabase/migrations/20271201000000_harness_workforce.sql`.

## 3. kriya-harness (client): existing files that change

| File | Phase | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- | --- |
| `src/modes.js` | W1–W10 | `SWITCHES` gains `cartridges`, `orchestra`, `gates`, `critic`, `milestones`, all default **false**, each needing the loop | Existing switches, defaults and `MODES` unchanged | WT-REG-01; existing modes tests |
| `src/launch.js` | W2 | Read `orchestra` from `GET /models` into `KRIYA_ORCHESTRA_HEAD` / `KRIYA_ORCHESTRA_WORKER` (aliases only, checked against `allowed`) | Absent field → env unchanged | WT-ORC-04 |
| `plugins/loop/index.js` | W1–W10 | With each switch on only: `role`/`contracts`/`spec_tests` on plan steps (`PLAN_STEP_W`); `agentOptions.model` in `spawn`; `kriya_advise` for builders; gates in `verify`; critic after pass; `kriya_milestones` | Off → tool schemas, guidance and spawn request byte/structurally identical | WT-REG-02, WT-ORC-01; every existing loop test |
| `src/loop.js` | W1, W2, W6 | `builderPrompt` section order of ORCHESTRA §6 **only** with cartridges on; `runStep` gains optional `tierFor` and `afterPass` inputs; with `tierFor` given, an `untouched` stall yields one head-tier attempt first (ARCHITECTURE §5) | Off → v1/v2 prompts byte-identical; the loop guard's stall rule unchanged; attempt and plan bounds unchanged | KV2-REG-01; WT-REG-02 |
| `src/verify.js` | W3, W5 | `verifyStep` calls `runGates` when given; class `contract changed` recorded; `expect: "red"` for spec-test steps reusing the existing red-phase code (`onOriginals`) | Without gates or `expect` → identical results; `MAX_ATTEMPTS` unchanged; the surgical-bugfix red proof unchanged | Existing verify tests; WT-GATE-00; WT-PLAN-05 |
| `src/failure.js` | W3 | Class `contract changed` (rank 3) | Existing classes, ranks and signatures unchanged | KV2 failure tests |
| `plugins/kriya-tools/index.js` (`kriyaSkills`) | W1 | `candidate()` hard-codes `invocation: { modelInvocable: true, userInvocable: true }` (found in W0 S4); with `harness.workforce` items carrying `invocation`, use `modelInvocable: skill.invocation?.modelInvocable !== false`. The loop loads cartridge bodies through this provider's own `get`, not DSH's skill tool, because DSH keeps `modelInvocable: false` skills out of model-facing catalogues (`dsh-skill` README) | Items without `invocation` map exactly as today | WT-SK-04 |
| `plugins/browser/*` / `src/browser.js` | W4 | Export the existing localhost guard for gates; add a headless page-report function used by G-UI | Browser tools, Preview and their guard unchanged | Existing browser tests; WT-GATE-UI-* |
| `bin/kriya.js` | W4, W5, W11, W17, W19 | `kriya stack use|show|forget`, `kriya eval baseline confirm`, `kriya share on|off|status` (W11, default off), `kriya receipt make|verify` (W19, on request only), `kriya release use`, `kriya doctor --gates`, `kriya report` (W17) | Existing commands unchanged | WT-CLI-01 |
| `contract/contract.json`, `contract/SOURCE.md` | W1+ | A fresh copy of Kriya's export (now with `cartridgeIds`) and its sha256 in `SOURCE.md`, in the same change | Existing routes and schemas unchanged | `tests/contract.test.js` (the recorded-copy hash) |
| `src/cartridges.js` (`cartridgeSource`) | W9 | With `process.env.KRIYA_BENCH === "on"` and `KRIYA_CARTRIDGE_FILE` set (only the bench runner sets them, after checking the file's sha256), `body(c)` returns the candidate file's `body` for the cartridge whose id matches `cartridgeId` (sha256 checked again); every other cartridge is fetched as before. Owner approval 2026-11-23 (OR-20) | Without `KRIYA_BENCH=on`, `KRIYA_CARTRIDGE_FILE` is never read; normal builder prompts unchanged | WT-CAR-10 in `tests/workforce-cartridges.test.js` (WT-CAR-06 was already the glob test) |
| `plugins/loop/index.js` (`kriya_step`) | W11 | With cartridges on, after a step: `recordOutcome(builder's cartridge@version, status)`; a no-op unless the person ran `kriya share on`. Owner approval 2026-11-23 ("Approve, start W11") | The step's result, its rendering and every other tool unchanged | WT-OV-C2 |
| `plugins/mirror/index.js` | W11 | Asks `GET /models` once; only with its `workforce: 1` and the share opt-in, a turn carries `cartridgeOutcomes` (counts only); counts not stored go back for a later turn. Owner approval 2026-11-23 | Turns without counts are byte-identical; queueing, retry and drop unchanged | WT-OV-C3; existing mirror tests |
| `scripts/check-seams.js` | W16 | A 16th seam: `createMcpToolDefinition` exported by `dsh-mcp-client` (used by `plugins/mcp`) | The other seams unchanged | `check:seams` |
| `plugins/repo/*` (`pr_create`) | W19 | The draft pull request's body starts with the session's proof receipt (DIFFERENTIATORS D1), then the branch section and the agent's notes | Only with repository tools on; every other repository rule unchanged | WT-RCP-06; WT-REPO-14 |
| `scripts/check-seams.js` | W17 | A 17th seam: `tools.guard` (a synchronous guard's reason denies a call), used by `plugins/deploy` for WD-22's refusals | The other seams unchanged | `check:seams` |
| `contract/schemas/` | W3 | JSON Schemas for contracts (GATES §4) | — | `check:seams` |

| `src/modes.js` | W13–W19 | `SWITCHES` gains `explore`, `grounding`, `repo-tools`, `mcp`, `deploy`, `runstrip` (all default false) | Existing switches unchanged | WT-REG-01 |
| `src/verify.js` | W16 | `onOriginals` and the strict-loop helpers' `HEAD:` reads in the same file (`src/verify.js` ~l.300–342; `src/strict.js` has none) take an optional `base` (default `"HEAD"`); `kriya_plan` records `base` in the ledger | Without repository tools every call passes `"HEAD"`: identical behaviour | KV2 originals tests; strict tests; WT-REPO-15 (a committed weakened test still fails against `base`) |
| `src/browser.js` | W4, W13 | **As built in W4: unchanged.** Gates import its exported `localUrl` and `browserTarget` and launch their own browser (`src/gates/page.js`, RA-47) | The agent's browser, its tools and the localhost guard unchanged | Existing browser tests; WT-GATE-UI-* | Agent browser tools and their localhost guard unchanged; the hook never runs on the agent's own pages | WT-GATE-3D-00; existing browser tests |
| `plugins/overview/*`, `plugins/progress/*`, `plugins/preview/*`, `plugins/changes/*` | W18 | Become the Project, Proof, Live, Changes tracks with the switch on; old ids aliased for one release | Off → today's tracks unchanged | WT-UX-*; existing tab tests |
| `src/doctor.js` | W17 | Gate self-tests and the capability matrix | Existing doctor checks unchanged | WT-DOC-01 |
| `src/gates/{index,detectors,page}.js`, `src/contracts.js`, `src/doctor.js`, `contract/schemas/scene_direction.json` | W13 | G-3D in `BUILT` and the runner; five detectors (GX-COLOR, GX-ALLOC-LOOP, GX-NO-DISPOSE, GX-DPR, FE-ASSET-LICENCE) and the asset licence list from `scene_direction.json`; `withGateBrowser` also passes its browser to the callback; the `scene_direction` contract; a G-3D matrix row. Owner approval 2026-11-23 (WD-17) | Existing gates, detectors, contracts and matrix rows unchanged; the extra callback argument is ignored by existing callers | WT-GATE-3D-00…10; WT-GX-01…07; WT-DET-01; WT-DOC-02 |
| `src/loop.js` (`validatePlan`, `runStep`), `plugins/loop/index.js` | W14 | `explore` on plan steps (2–3, roles frontend/designer/graphics) only with the option; `runStep`'s optional `explore` input runs `exploreTakes` for such a step; the plan tool's `explore` field, the explore host and `askTake` only with `KRIYA_EXPLORE=on` and cartridges on. Owner approval 2026-11-23 (WD-18) | Off: plan validation, tool schemas, `runStep` and step results unchanged; attempt bound unchanged | WT-EXP-01…07; every existing loop test |
| `src/profiles.js` (the package map) | W13–W19 | One line per new plugin, mapping its `@kriya-ai/harness-<name>` to `plugins/<name>`: the bundle row's companion, without which the row can't load (found in W15) | Existing entries unchanged | `check:seams`; HT-REL-03 dumps |
| `bundle/cordis.patch.yml`, `expected/*.dump.yml` | W13–W19 | One row per new plugin, behind its switch; MCP client row (P3a) | Existing rows unchanged; dumps reviewed | `check:seams` |

| `tests/fake-kriya.js` | W2 | `/models` returns `orchestra` when a test passes `script.orchestra` | Every existing test's fake behaviour unchanged | The full client suite |
| `src/launch.js` | W2 | `planTiers` reads `orchestra`; `launchEnv` gains an optional ninth argument and never takes the levels from the shell; `runDsh` starts on the head with `--orchestra` and the advert | Without the advert or the switch, env and start tier as before | WT-ORC-04; existing launch tests |

**Crew (owner, 2026-12-02; `../crew/CREW.md`):**

| File | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- |
| `src/local-skills.js`, `src/launch.js` (skills) | `relinkMovedSkills()`: a link in `~/.kriya/skills` into a plugin cache version that was deleted is re-pointed to the newest version holding the same skill; run on the Skills page and before each agent run (best effort); DSH's duplicate symlink warning for a broken link is dropped | Folders the person owns, working links and really-gone sources untouched | `tests/local-skills.test.js` (plugin update) |
| `src/cartridges.js` | `bundledCartridges()` and the shipped-copy fallback in `cartridgeSource`; `selectCartridge`'s optional `{ prefer }` after globs, before BM25 | A served list wins; without `prefer` selection is identical | WT-SK-04, WT-SK-05, CR-01, CR-03 |
| `src/modes.js` | `SWITCHES` gains `crew` (default **true**, owner decision) | Other switches, defaults and `MODES` unchanged | CR-08; existing modes tests |
| `src/launch.js` (crew) | With `KRIYA_CREW=on`, `applyWorkforce(env, true, ["cartridges"])` | The person's `--no-cartridges` wins; nothing else turned on | CR-08; standalone tests |
| `src/loop.js` | `runStep` passes `cwd` as a second argument to `cartridgeFor` | Prompts and bounds unchanged | full loop suite |
| `plugins/loop/index.js` | `lead(cwd)` passes the pinned role as `prefer` at the three `selectCartridge` calls, only with `KRIYA_CREW=on` | Off → identical | CR-03 |
| `src/daemon.js` (`flowEnv`) | A run pinned to a profile gets `KRIYA_CREW=off` | Profile switches otherwise unchanged | FL-02 |
| `src/profiles.js`, `bundle/cordis.patch.yml`, `expected/*.dump.yml` | One `kriya-crew` row behind `KRIYA_CREW`, Web UI only | Existing rows unchanged | CR-08; profile dumps |
| `package.json` | `files` gains `cartridges/` | — | CR-01 |
| Kriya `skills-harness/kriya-role-ml/*` | Body with the eight-stage playbook, version 1.1.0 | Within `maxChars`; only `SKILL.md` and `kriya.json` in the folder | `tests/harness/workforce/cartridges.test.ts` |

**Standalone, MCP and web search (owner, 2026-12-02; `../MCP_SERVERS.md`):**

| File | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- |
| `plugins/kriya-tools/index.js` (`kriyaSkills`) | Signed out, or Kriya down before any list: the Kriya skills shipped in `kriya-skills/index.json` (sha256 per body; Editing Studio ones only with `KRIYA_EDIT=on`), read from the package | A served list wins; an unreachable Kriya after a list keeps that list, marked incomplete; nothing shipped → as before | kriya-tools tests; skills-page; skill-switches |
| `src/local-skills.js`, `plugins/skills/client.js` | The same file seen from two roots is one skill; real duplicates shown as a collapsed note with the copy that's used | Broken links and DSH warnings still under "Needs attention" | local-skills, skills-page |
| `src/modes.js` | `SWITCHES` gains `my-mcp` (default **true**, owner decision) | Others unchanged | MS-09 |
| `src/daemon.js` (`flowEnv`) | A profile-pinned run also gets `KRIYA_MY_MCP=off` | — | FL-02 |
| `src/profiles.js`, `bundle/cordis.patch.yml`, `expected/*.dump.yml` | Rows `kriya-my-mcp` (every profile, off with `KRIYA_MINIMAL`), `kriya-mcp-servers` (Web UI), `kriya-web-search`; `web` config pins `searchProvider: kriya-search`, `fetchProvider: http` | DeepSeek's search stays off; other rows unchanged | MS-09; profile dumps |
| `bin/kriya.js` | `kriya mcp …`; the `skills on/unlink` help lines put in the right place | Other commands unchanged | MS-11 |
| `scripts/sync-cartridges.js`, `package.json` | Also writes `kriya-skills/`; `files` gains it | — | CR-01 |
| `SAFETY.md`, `RELEASE_NOTES.md` | "MCP servers you add"; Unreleased notes | — | — |

**Keys, Windows and the Editing Studio default (owner, 2026-12-02; `../MCP_SERVERS.md` §7):**

| File | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- |
| `src/modes.js` | `EDIT_PLATFORMS`, `editSupported`, `editDefault` (on at launch only on `darwin-arm64` when the person set nothing) | `SWITCHES` `edit` stays `false`; `MODES` unchanged | ET-REG-01, WIN-01 |
| `bin/kriya.js` | `useLoop` calls `editDefault`; `kriya edit` says when the computer isn't supported; `kriya mcp key`, `add github`; hidden key input | Other commands unchanged | ET-REG-01, MS-11 |
| `src/mcp.js` (`mcpSession`) | Optional `bearer`, only from `src/my-mcp.js`; clearer 401/403 messages | Without `bearer` no credential is ever sent (registry) | MS-12; existing MCP tests |
| `src/cockpit.js` (`runner`) | Windows: retry an ENOENT CLI as `.cmd` through a shell, plain arguments only | Other platforms: one call, as before | WIN-02; cockpit tests |
| `src/local-skills.js` | Junctions on Windows; per-link guard in the repair | Other platforms: `dir` links as before | local-skills |
| `plugins/skills/client.js`, `plugins/crew/client.js`, `plugins/mcp-servers/client.js` | DESIGN.md typography, 44 px targets on phones | Routes and behaviour unchanged | skills-page, CR-09, MS-10 |
| `tests/edit-runtime.test.js` | ET-REG-01 states the platform default | The switch is off in code | — |
| `.github/workflows/ci.yml` | `windows-smoke` job | Other jobs unchanged | WIN-04 |

**Frontier head, cheap worker at peak (owner, 2026-12-03):** the head designs each step, code
decides escalation, the builder sees every earlier attempt, the critic reads the change, every
role cartridge goes one minor version up, and Standalone Mode turns on every local feature.
Off (no orchestra, no cartridges, no critic), prompts, schemas and behaviour are byte for byte
as before (WT-REG-02, WT-ORC-08, WT-ORC-12).

| File | Allowed change | Must stay true | Regression test |
| --- | --- | --- | --- |
| `src/loop.js` | `validatePlan` option `blueprint` (`cleanBlueprint`, bounded); `builderPrompt` renders a step's blueprint in [4] after its files (`BLUEPRINT_CHARS` 1,600) and option `history` as the prior-attempts ledger at the end of [5] (`LEDGER_CHARS` 1,400); `runStep` keeps that ledger only with the orchestra, passes the cartridge's `escalateAfter` and the failed gate ids to `orchestra.tier`, snapshots the passing files before the critic and hands it `{ from, to }`, and on a last-attempt pass records the critic's findings as advice (`review`), never a polish or a change of status; polish and take builders record their tokens | Without the options the plan and prompt are byte for byte as before; [1]–[4] identical on every attempt; the attempt bound, pass, fail and blocked rules unchanged | WT-REG-02, WT-ORC-11, WT-ORC-12, WT-ORC-16, WT-ORC-19, WT-CRI-04 |
| `src/orchestra.js` | `tierFor`: architect steps (a role `architect` or files under `.kriya/contracts/`) and spec-test steps start on the head; E = the profile's `escalateAfter` (KRHE) if set, else the cartridge's, else 2; a critical failure (`contract changed`, `tests changed`, failed G-SAST, G-SECRETS or G-TENANT) sends the next attempt to the head | An `environment` failure stays on the worker; the model never picks its level; off, `undefined` | WT-ORC-06, WT-ORC-13, WT-ORC-14, WT-ORC-15 |
| `src/critic.js` | `critiquePrompt` takes a bounded diff (`DIFF_CHARS` 9,000; secrets replaced by `sha256` prefixes: G-SECRETS' key shapes, `secret=`-style assignments, this process's secret-named environment values; `.env` files never shown), the six root-cause standards for every role, and an advisory line | Advisory only: the critic decides nothing; polish kept only if every check and gate passes | WT-ORC-17, WT-CRI-RUN-03, WT-CRI-01–04 |
| `plugins/loop/index.js` | `kriya_plan` gains an optional `blueprint` per step with the orchestra or cartridges on; the tier mapping above; the cartridge's `escalateAfter` reaches `runStep`; the critic's diff from Kriya's checkpoint trees; advice snippets kept on the live record for the ledger; a late `kriya:orchestra` section (constant text) only for an orchestrated lead, never its builders, critic or advisor; a last-attempt review shown to the head | Without the orchestra and cartridges the schema and prompts are as before | WT-ORC-20, WT-ORC-RUN-03 |
| `src/runstrip.js`, `plugins/runstrip/index.js`, `plugins/runstrip/client.js` | `levelSplit`: builds and recorded builder tokens per level, local-model builds at $0, reviews and advice, from the ledger only; shown in the Run strip's attempts list and the Proof track | Never from model text; the lead's own turns aren't guessed; nothing shown without the orchestra | WT-ORC-21; workforce-ux |
| `src/modes.js` | `STANDALONE_SWITCHES` adds `loop-v2`, `anchor`, `repo-tools`, `provider-tools`, `deploy` | Every write those tools make still needs the person's approval of the exact action and is refused in Auto; the person's flag, variable or saved choice wins; connected launches unchanged | SA-05, SA-WEB |
| `cartridges/index.json`, `cartridges/SOURCE.md` | Re-synced from Kriya | Every body matches its sha256 | CR-01; crew tests |
| `tests/standalone.test.js`, `tests/workforce-critic.test.js` | The new Standalone list; the last-attempt review is advisory | — | — |
| Kriya `skills-harness/kriya-role-*/*`, `skills-harness/cartridges/*.json` | Every cartridge one minor version up (ml 1.2.0): the root-cause protocol, deeper invariants, 3–4 judgement items, `escalateAfter` (security, database, systems, cloud, designer, graphics 1; others 2); `limits.maxChars` = `maxPromptChars` (4,000–4,500) | Within budget (raw file); only `SKILL.md` and `kriya.json` in each folder; no link or shell block | `tests/harness/workforce/cartridges.test.ts` |
| Kriya `tests/harness/workforce/{cartridges,candidates,overlay}.test.ts` | The repository's cartridge versions are 1.2.x | Behaviour asserted unchanged | — |
| `src/gates/index.js` | `runGates` adds G-DETECT whenever the cartridge names detectors, even if its `gates` omit it | Without a cartridge, or with no detectors, the gate list is as before | WT-GATE-12 |
| `src/gates/detectors.js` | New `TS-SUPPRESS`, `SEC-XSS`, `SEC-WEAK-RAND`, `QA-WEAK-ASSERT` (added lines only; plain code, no pattern from data); `MB-SYNC-IO` also judges React Native files (sync file, SQLite and storage calls on the JS thread) | Every detector fires on its defect and not on the fix; old code is never blamed | WT-GATE-00, WT-DET-01, WT-DET-04 |
| `src/cartridges.js` | `ROOT_CAUSE`: the shared protocol rendered once after the cartridge body (not twice if a served body already has it) | Only with a cartridge; without one the builder prompt is unchanged | WT-ORC-22, WT-REG-02 |
| `contract/contract.json`, `contract/SOURCE.md` | Re-copied: the four detector ids | Hash recorded | `tests/contract.test.js` |
| `package.json`, `package-lock.json`, `install.sh`, `RELEASE_NOTES.md` | 2.4.0 | — | smoke |
| Kriya `lib/harness/cartridge-ids.ts`, `docs/kriya-harness/contract.json` | The four detector ids, regenerated | Ids only; nothing else in the contract changes | HT-API-01 |
| Kriya `skills-harness/**` (second pass, 2026-12-03) | Cartridges one more minor version (1.2.0; ml 1.3.0): the protocol moves to the harness and each `SKILL.md` gets an "Edge cases that bite" section instead; G-DETECT in the gates of security, qa, sdet, cloud, devops, designer and fullstack; detectors wired (frontend glass and TS-SUPPRESS; security BE-LOG-SECRET, SEC-XSS, SEC-WEAK-RAND, TS-SUPPRESS; fullstack BE-EMPTY-CATCH, BE-LOG-SECRET, SEC-BODY-ID, FE-HEX, FE-CLICK-DIV, FE-FETCH-EFFECT, TS-SUPPRESS; backend TS-SUPPRESS; qa and sdet QA-WEAK-ASSERT); wider globs for backend, security, database, ml and mobile | Each file within its unchanged `maxChars` | `tests/harness/workforce/cartridges.test.ts`, CR-01 |
| Kriya `lib/harness/install-script.ts` | Regenerated from kriya-harness 2.4.0 `install.sh` | Generated, never hand-edited | HT-INS-03 |
| `tests/cli.test.js`, `tests/standalone.test.js` (SA-WEB) | The signed-out runs set `KRIYA_LOCAL_MODEL=off`, so a real Ollama on the test machine isn't found | Auto-detection is still covered by LO-04 | — |
| `src/release.js` `PERSONS_ONLY` (real-run fix, 2026-12-03) | `supabase db reset` is refused only with `--linked` or a non-loopback `--db-url` (the CLI resets the local stack by default); `supabase db push` runs with `--local` or a loopback `--db-url` | Hosted databases stay the person's; a `--db-url` from a variable counts as hosted | WT-DEP-08, WT-DEP-08b |
| `src/launch.js`, `src/cockpit.js` `runner` | The agent's shell gets `SUPABASE_HOME=<tmp>/kriya-supabase` unless the person set one (the folder sandbox denies `~/.supabase`, so the CLI couldn't start); provider tools drop it and run with the person's own login | No login reaches the agent's shell; a person's own `SUPABASE_HOME` wins | env.test.js (agent's Supabase home) |
| `src/modes.js`, `plugins/loop` `devenvGuidance` | New switch `devenv` (`KRIYA_DEVENV`, on; owner request 2026-12-03): the agent starts Docker itself and waits for `docker info`, runs Node versions with `fnm exec`, never fakes `HOME`; remote databases stay the person's | Off (`--no-devenv`): the prompt is as before; under 1,000 characters | LG-SW-02 |
| `src/intent.js`, `plugins/router` | The best one or two picked skills of at most 1,500 characters ride along whole in the router's late section (a real run named four skills and loaded none); larger ones stay named only | Late section (order 10260), so the cached prefix holds; skills are the catalog's own (`ctx.skills.get`), never a cut body | IR-05, IR-08 |
| `src/gateway-proxy.js` own-model relay | OpenRouter's 402 `in_flight_budget_exhausted` (refused before generating anything) and a paid provider's 429 are asked again up to 4 times, waiting `Retry-After` or 2/4/8/16 s, at most 180 s in all; any other 402, and every error of a local server, is passed on unchanged | Never retries a request that generated anything | OM-06b, LL-17 |
| `src/lean.js` (new), `plugins/loop` (agent/created, `readHook`, section `kriya:lean` at 10255), `src/recon.js` `readPage(max)`, `plugins/router` | Lean mode (owner, 2026-12-03): an agent whose own model is local (`local`, `local-N`), or every agent with `KRIYA_LEAN=on`, loses every Kriya tool outside `LEAN_TOOLS` through DSH's `tools.restrict({ deny })` (the person's own `mcp__` tools stay), reads 200-line pages, gets one inlined skill and a short "work lean" rule. `KRIYA_LEAN=off`: as before | Tools are hidden from that agent, never removed; a failed restriction leaves every tool; paid agents unchanged unless `KRIYA_LEAN=on` | LEAN-01..03; probe on the real DSH (status.md) |
| `plugins/loop` `devenvGuidance` | One more sentence: batch independent searches and reads, don't re-read (every step resends the conversation) | Behind `devenv` | LG-SW-02 |
| `src/spend.js` (new), `src/launch.js`, `src/gateway-proxy.js` | `KRIYA_DAILY_CAP_USD`: a daily limit on the person's own paid models, from the cost the provider reports, in integer micro-USD in `~/.kriya/own-spend.json`; past it the relay answers 402 `kriya_daily_cap` before the provider is asked; local models are never counted or refused | Unset: no limit (counted only); never prices a model itself; at most one request past the limit | SPEND-01..03 |
| `src/local-lead.js` (new), `src/launch.js`, `bundle/cordis.patch.yml` (picker entry), `plugins/loop` (`askHead`, `orchestraFor`, `refinePlan`, local-led advise and critic), `src/loop.js` `runStep`/`builderPrompt`, `plugins/loop` plan tool | Local lead (owner, 2026-12-03): a picker entry "Local lead · <local> + <head>" when a local worker and a paid head are set; the session and every builder run on the local model; the head gets only tool-less, non-streamed calls through the relay: refine the draft plan from a code-built context pack (≤ 3,500 characters, no `.env*`), diagnose a step the local builder keeps failing (the builder gets the diagnosis, never the head as builder), answer `kriya_advise`. At most `KRIYA_HEAD_CALLS` (default 8, max 30) a session, counted by code; a failed call still counts | Picked only by the person (or `KRIYA_LOCAL_LEAD=on`); not picked: Orchestration and every other entry unchanged; a head answer is guidance, never evidence; a refused or broken refinement keeps the draft | LL-01..16, LL-RUN-01 (real DSH) |
| `src/local-stream.js` (new), `src/gateway-proxy.js` local routes | Local requests run one at a time; a builder's first attempt sends `reasoning_effort: "none"` (Ollama 0.40.19 ignores `think:false` on `/v1`), the lead and retries think (`KRIYA_LOCAL_THINK` on/off overrides); a local stream's tool-call arguments are repaired (fences, trailing commas, bare keys, Python literals) before DSH reads them, and a `stop` that called a tool finishes as `tool_calls` | Paid routes unchanged; unrepairable arguments pass on unchanged, so DSH reports them as before | LL-10..14 |
| `bundle/cordis.patch.yml` `tool-result-pruner`, `src/modes.js` | New switch `pruner` (`KRIYA_PRUNER`, on): DSH's own tool-result pruner (disabled in the DSH base) keeps the head and tail of a tool result over 6,000 characters in older turns | Off (`--no-pruner`): as before; DSH's own plugin, not edited | LL-09, expected dumps |
| `src/runstrip.js`, `plugins/runstrip` | Run strip chips "frontier N/M" (head calls this session) and "$x of $y today" (own-model spend against `KRIYA_DAILY_CAP_USD`) | Read-only display | LL-15 |
| `plugins/my-mcp` | MCP readiness (TE-RUN-01 race, 2026-12-05): before an agent's first tool assembly (`agent/created`, serial) the plugin waits for the person's quick local stdio servers to list their tools, at most `READY_MS` (2 s) in all; package-runner servers (npx, uvx, bunx…) are never waited for | A stuck or slow server costs at most 2 s once a process; nothing else changes | TE-RDY-01, TE-RUN-01 5/5 |
| `src/daemon.js` `PROFILE_ENV` | Accepts the Harness 2.0 profile arms Kriya already sends (`KRIYA_CARTRIDGES`, `ORCHESTRA`, `GATES`, `CRITIC`, `MILESTONES`, `ESCALATE_AFTER`); before, the daemon dropped them | Names only; values still `on`/`off` or `0`–`4` (contract `RunProfile`) | CC-D-07, Kriya `tests/harness/evolve.test.ts` |
| `src/strict.js` | Anti-cheat diff guard: also refuses fewer test cases, tests commented out, an assertion that can't fail, assertions made weaker, and Go/Rust/pyright silencers (`//nolint`, `#[allow(`, `_ = err`, empty `if err != nil {}`), for JS/TS/Python/Go/Rust | Behind `strict-loop`; only adds refusals | AC-01..05 |
| `src/recon.js` `targetedTests`, `src/verify.js`, `src/modes.js` | Tiered tests (switch `tiered-tests`, `KRIYA_TIERED_TESTS`, **off**): a step other than the last may pass on its targeted tests (changed tests, importers within two hops, name matches, at most 20); the plan's last open step always runs the full confirmed check | Off: as before; a red-first step and the last step never tier | TT-01..04 |
| `src/continue.js` (new), `plugins/budget`, `plugins/loop`, `src/modes.js` | Auto-continue (switch `auto-continue`, `KRIYA_AUTO_CONTINUE`, **off**): when the turn budget stops a lead whose recorded plan has open steps, a new turn is queued, at most `KRIYA_AUTO_CONTINUE_MAX` (default 3, max 10) a session | Never after a repeat stop, a person's stop, or past `KRIYA_DAILY_CAP_USD`; decided by code from the plan, never model text | AU-01..02 |
| `src/orchestra.js`, `src/own-models.js`, `src/launch.js`, `bundle/cordis.patch.yml`, `plugins/cockpit`, `plugins/loop`, `src/scout.js` (new), Kriya `harness.orchestraCoder`, contract `orchestra.coder` | Cascade (owner, 2026-12-05): a third level, the coder. The head designs (plans, design/architect steps, specs, escalations), the coder builds, the local worker scouts (a code-built dossier ≤ 6,000 characters, plus an optional bounded `kriya_scout` report ≤ 3,000). Picker entry "Cascade · …" first when a coder is set; the lead keeps read-only planning tools (`CASCADE_LEAD_TOOLS`); critic and advisor never run on the local model | No coder set (Kriya's `harness.orchestraCoder` off, the default; no own coder): Orchestration exactly as before; `KRIYA_CASCADE=off` keeps it out of the start pick | CS-01.., CS-RUN-01 (real DSH), WT-ORC-03 |
| `src/lean.js` smart lean, `plugins/loop`, `plugins/router` | Smart lean (on unless `KRIYA_LEAN=off`): heavy tool families (browser/Playwright MCP, reverse engineering, hosted DB/deploy/providers) are hidden from an agent whose latest message or step doesn't call for them, recomputed per message; builders don't get the skill catalogue tool when JIT skills inlined one | Hidden, never removed; the person's words bring them back | WP-BR-RUN-01, ST-RUN-06 |
| `src/usage.js` (new), `plugins/loop`, `plugins/router`, `plugins/runstrip` | Run strip "Used in this session": skills (loaded or inlined), MCP servers, connectors and Kriya tools, counted from executed calls in this process; builders count for their lead | Read-only display, in memory; never from model text | US-01 |
| `plugins/loop` plan todos | Switch `plan-todos` (`KRIYA_PLAN_TODOS`, on): the plan's steps appear as DSH's task list, ticked as code marks them; orchestrated leads end with Done / How / Not done / Next | Off: as before | upgrade-1205, cascade-run |
| `plugins/context` (new), `src/context-meter.js` (new), `src/profiles.js`, `bundle/cordis.patch.yml` | The Context tab (owner, 2026-12-05, "like Claude Code's context panel"): the open session's latest request by category (system prompt, Kriya guidance, system, Kriya and MCP tools, skills, memory files, messages, tool results), the window used and free, installed skills marked loaded / inlined / not used, MCP servers and connectors used. Measured through DSH's documented `system-prompt/assemble` and `llm/stream` waterfalls; estimates at 4 characters a token are scaled to the provider's reported prompt when known | Read-only: changes no prompt, tool or request; auxiliary calls (titles, compaction) not counted; a measuring error never stops a request; Web UI only | CX-01..04 |
| `plugins/overview` | Its Connectors list now shows the person's MCP servers (it was always empty) | Read-only | existing overview tests |
| `src/intent.js` router picks | A skill is named or inlined only when it shares at least two distinct words with the request (`MIN_MATCHED`), and Kriya's video-editing skills only when the request says one of their own keywords; "one" and "tell" are stop words. Found with the Context tab: a package.json question had a captions skill inlined | Fewer, not other, picks; the model can still load any skill itself | IR-08 (updated), IR-09, IR-10 |
| `src/modes.js` `STANDALONE_SWITCHES` | Standalone also turns on `tiered-tests` and `auto-continue` (owner, 2026-12-05: everything built on by default in Standalone) | Each yields to the person's own flag or variable; the last step still runs the full check; continues capped at 3 and stop at `KRIYA_DAILY_CAP_USD` | standalone tests |
| `src/verify.js` `autoCheck`, switch `auto-check`, `plugins/progress` | Proof (owner, 2026-12-05: "Not checked" though the task finished): with no check of the person's, Kriya picks the project's own `check` script (else typecheck, lint and test, those present) by code, keeps it in `~/.kriya/verify.json` marked `auto`, and says so on the Proof page with the other candidates to switch to | Never a build or deploy script; the person's own check or `KRIYA_VERIFY_CHECK` always wins; off: as before. On in Standalone | AC-AUTO-01 |
| `plugins/loop` plan todos at `agent/pre-step`, `src/scout.js` guidance | The checklist stays on screen (owner: "like Claude Code's task list"): DSH clears the todo dock at each turn's start, so a plan still open is shown again on the turn's first step; a lead doing three or more steps without `kriya_plan` keeps a `todo_write` checklist | A view only; never on builders; an error leaves the turn unchanged | upgrade-1205, full suite |
| `src/effort.js` (new), switch `effort`, `src/launch.js`, `bundle/cordis.patch.yml`, `plugins/loop` | Effort (owner: "low, medium, high, extra, like Claude Code"): OpenRouter models, and the Orchestration and Cascade choices they lead, offer low / medium / high / xhigh in DSH's picker, sent as OpenRouter's `reasoning.effort`. With none picked, Kriya picks one per turn by code at DSH's `agent/request` seam: low for a short question, medium by default, high for design, security, hard debugging or a long brief; never xhigh | The person's pick (launch default or the picker's `model/selection`) always wins; local models, Kriya tiers and other providers unchanged; with no effort chosen nothing is sent, as before; off: as before. On in Standalone | EF-01..07 |
| `src/orchestra.js` `shortName`, `cascadeName`, `src/launch.js` `orchestraName`, Local lead name | Short picker names (owner: the Orchestration line was too long): "Orchestration · deepseek-chat + Kriya budget", "Cascade · claude-sonnet-4.5 + qwen3-coder", "Local lead · mimo:9b + Gemini neon" (no provider prefix, vendor path, tier suffix or `:free`) | Names only; ids and routing unchanged | EF-08, OM-05, LM, WF tests |

**New client files:** `tests/workforce-orchestra-peak.test.js`, `tests/workforce-orchestra-peak-run.test.js`,
`src/orchestra.js`, `src/contracts.js`,
`src/milestones.js`, `src/outcomes.js`, `src/critic.js`, `src/gates/**`, `src/stack.js`,
`src/explore.js`, `src/receipts.js`, `src/release.js`, `plugins/repo/**`,
`plugins/grounding/**`, `plugins/mcp/**`, `src/mcp.js`, `plugins/deploy/**`, `plugins/runstrip/**`,
`plugins/missions/**`, `plugins/crew/**`, `src/crew.js`, `cartridges/**`,
`plugins/my-mcp/**`, `plugins/mcp-servers/**`, `plugins/web-search/**`, `src/my-mcp.js`,
`src/web-search.js`, `kriya-skills/**`, `tests/mcp-servers.test.js`, `tests/tools-e2e.test.js`,
`scripts/smoke.js`, `tests/windows.test.js`,
`scripts/sync-cartridges.js`,
`tests/workforce/**`, `tests/fixtures/gates/**`, `src/continue.js`, `src/scout.js`, `src/usage.js`, `src/context-meter.js`, `plugins/context/**`, `tests/context.test.js`, `src/effort.js`, `tests/effort.test.js`,
`tests/upgrade-1205.test.js`, `tests/cascade-run.test.js`.

## 4. Stop conditions

Stop and ask the owner when a change would: touch a §1 file; raise
`MAX_STEPS`, `MAX_ATTEMPTS`, a cap or a price; let any gate run against a
non-loopback address; let a model write a command a gate runs; serve a
scouted change without the owner's approval; run KriyaBench or any agent
command on Kriya's servers; make a real paid model call or benchmark
without the owner's go-ahead; run anything locally against the live
database (`.env`, `.env.local`); need a secret; or need a DSH change.
