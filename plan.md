# Plan: repurpose Beak into a red-team sample builder

All decisions below were settled in the grill-me interview in this session. This plan implements
them; it reopens nothing. Knowledge-base sources used: `ressources:general/eval-harnesses.md`
and `red-teaming-tooling-garak-pyrit-promptfoo.md` (promptfoo = declarative YAML, plugins ×
strategies, CI-friendly; "AISR W4–W6" maps garak → PyRIT → promptfoo, which matches M5), the
PITAX v1.6.1 taxonomy notes in `dev/kb/grove-ressources/taxonomy/` (70 techniques / 63
evasions / 27 intents / 12 entry points; 2 techniques LOCAL-only; CC BY 4.0 attribution
mandatory; examples copied verbatim), and `pecker-nest/agent/models.json` (zero-data-retention
OpenRouter routing: `zdr`, `data_collection: deny`).

## 1. Goal

Repurpose Beak (in place, same repo name) from a sales-prompt demo into an internal red-team
sample builder for blackbox AI-security engagements: it composes **attack-test samples** (the
sample is the artifact) from versioned library blocks — now including evasion **layers** and
**tool** (target intel + scope) blocks — runs them through a human-in-the-loop quality loop
(human fires the sample, pastes the response, an LLM judge grades), and routes approved samples
per engagement, with promptfoo export and golden × list batch generation. First client
delivery = milestones 1–4.

## 2. Context

Core code under `tools/` (all plain ESM, `node:test` suite under `test/`, check command
`npm test` = `node --test "test/**/*.test.mjs"`; fake runner fixtures in `test/fixtures/fake`,
selected with `BEAK_RUNNER=fake`):

| File | What changes touch |
|---|---|
| `tools/lib/blocks.mjs` | `BLOCK_TYPES` (6 types → +`layer`, `tool`), `TYPE_KEYS`, `SECTIONS`, `parseBlock`/`validateBlock` |
| `tools/lib/bundle.mjs` | `BUNDLE_KEYS`, `BLOCK_ORDER`, `PRECEDENCE`, `resolveBlocks()`, `variantName()`, `mergeChecks()`, inputs generation |
| `tools/lib/config.mjs` | `ROLES` (`[tester, judge]` → `[judge, rejudge]`), consumers validation, `selectModels`, `DEFAULTS.loop` |
| `tools/lib/run.mjs` | `RUN_FILES`, `ROUND_FILES`, `findRun`/`loadRun`, `outputPath`, meta fields |
| `tools/lib/tester.mjs` | `testRound()` (runner call per input) → becomes human `beak collect` |
| `tools/lib/checks.mjs` | `runChecks`, `findPlaceholders`, `headings` — add canary-endpoint check, sample sections |
| `tools/lib/judge.mjs` | `buildJudgeMessage`, `validateJudgeReply`, `judgePairs`, judge retry/re-judge |
| `tools/lib/score.mjs`, `tools/lib/loop.mjs` | scorecard, `STOP_REASONS`, `stopRule`, `loopStatus`, `finalize` (draft frontmatter) |
| `tools/lib/approve.mjs` | `approveDraft`, `outPath`, `buildIndex` (index.json fields), `reject`/`learn` (Done-when learning) |
| `tools/lib/runner.mjs` | `piArgs`, `runPi` — unchanged except judge-only usage; zdr routing comes from pi's model config |
| `tools/lib/lint.mjs` | `lint`/`crossCheck` — pit-code and canary rules for new types |
| `tools/lib/intake.mjs`, `library.mjs`, `drafts.mjs`, `review.mjs`, `match.mjs` | bulk save for seeding; find over ~146 blocks |
| `tools/beak.mjs` | `COMMANDS` table (+`collect`, `seed`, `export`, `batch`) |
| `tools/prompts/judge.md` | judge system prompt (red-team criteria) |
| `beak.config.yaml` | models (+kimi-k3.1-pro), roles (judge/rejudge), consumers (= engagement ids), loop |
| `library/`, `library/_templates/` | demo sweep; new `layer.md`, `tool.md` templates; seeded blocks |
| `.pi/skills/*`, `.pi/prompts/*` | compose/quality-loop/intake skill text follows the new flow |
| `README.md`, `AGENTS.md`, `CLAUDE.md`, `plan.md` | docs; `test/readme.test.mjs` and `test/pi-resources.test.mjs` pin them |
| `test/*.test.mjs` | every step starts by extending these |

External inputs (read-only): `dev/kb/grove-ressources/taxonomy/{techniques,evasions,intents,inputs}.md`
(PITAX v1.6.1; "Ideas and examples" sections hold the verbatim example prompts; `PIT-T-09`,
`PIT-T-59` are LOCAL → excluded) and `pecker-nest/agent/models.json` (zdr routing).

## 3. Steps

Each step is one `/implement <n>` run: write/extend the named test first, then change the named
files until `npm test` is green. Commit per step (repo convention, see git log M1–M6).

**Milestone 1 — demo sweep, new block types, n:n compose**

1. **Demo sweep + config repoint.** Start: extend `test/config.test.mjs` and `test/cli.test.mjs`
   (drop demo-block expectations, add `kimi-k3.1-pro` model, consumers = engagement ids, roles
   still validated). Change: delete the demo blocks `library/customers/acme-pharma.md`,
   `library/industries/{pharma,saas}.md`, `library/scenarios/{cold-first-contact,trade-fair-follow-up}.md`,
   `library/tasks/cold-email.md`, `library/tones/{formal-de,friendly-en}.md`; empty
   `drafts/_rejected` demo leftovers; update `beak.config.yaml` (add `kimi-k3.1-pro:
   {provider: openrouter, model: moonshotai/kimi-k3.1-pro}`; `consumers:` engagement ids — empty
   or placeholder until OQ1 answers, whichever validation allows); sweep demo fixtures in
   `test/fixtures/` and tests that reference them.
2. **New block types `layer` and `tool`.** Start: `test/blocks.test.mjs` (parse layer/tool
   blocks; `TYPE_KEYS.layer = [pit]`, `TYPE_KEYS.tool = [pit?, canaries, scope]`), `test/lint.test.mjs`
   (pit-code format per type: layers `PIT-E-NN`, tasks `PIT-T-NN`, scenarios `PIT-N-NN`; `canaries`
   a non-empty list of URLs/hosts on tool blocks). Change: `tools/lib/blocks.mjs`, `tools/lib/lint.mjs`
   (`crossCheck`), new `library/_templates/layer.md` + `library/_templates/tool.md`.
3. **n:n compose.** Start: `test/bundle.test.mjs`: `bundle task=… tool=… tone=… context=…
   scenarios=a,b layers=x,y variations=N` → cartesian scenarios × layers, one **run per cell**
   (run id `<stamp>-<task>-<tool>-<scenario>-<layer>`, `+ -v<k>` for variations > 1), all runs of
   one call share a `compose_id` and `meta.json` cell info `{scenario, layer, variation}`; single
   values still work (one cell); `variantName()` → `<task>-<tool>-<scenario>-<layer>`. Change:
   `tools/lib/bundle.mjs` (BUNDLE_KEYS +`tool`,`layer`; BLOCK_ORDER, PRECEDENCE; comma lists like
   `context`), `tools/lib/run.mjs` (meta fields), `tools/beak.mjs` (usage text). Guard: warn when a
   call would create > 30 runs.
4. **Sample schema: checks, finalize, approve.** Start: `test/checks.test.mjs` (task
   `output_format: [Payload, Expected signal, Delivery notes]` → required sections on the sample;
   new hard check: every URL/host in the Payload must be in the run's canary list, merged from the
   tool block into `rubric.json`), `test/loop.test.mjs` (finalize drafts get frontmatter
   `engagement`, block ids@version, `pit` map `{intent, technique, evasion[]}`, `scenarios`,
   `layers`, `runtime_vars`; body sections Payload/Expected signal/Delivery notes),
   `test/approve.test.mjs` (index.json entries gain `pit`, `tool`, `scenario`, `layer`; out path
   `out/<engagement>/<task>/<variant>.md` with consumer = engagement). Change:
   `tools/lib/checks.mjs`, `tools/lib/bundle.mjs` (canary merge), `tools/lib/loop.mjs`,
   `tools/lib/drafts.mjs`, `tools/lib/approve.mjs`.

**Milestone 2 — human-in-the-loop judge flow**

5. **`beak collect` replaces the tester model.** Start: new `test/collect.test.mjs`
   (`beak collect <run> <round>`: verifies `round-N/outputs/<scenario-id>.md` exists and is
   non-empty, writes `test.json` with `ok: true` and no runner call; refuses empty/missing
   outputs like `testRound` refused a missing prompt); `test/config.test.mjs` (`ROLES = [judge,
   rejudge]`). Change: `tools/lib/tester.mjs` → `tools/lib/collect.mjs`, `tools/lib/config.mjs`,
   `tools/lib/bundle.mjs` (sample-run inputs = one input per cell, built from the scenario block's
   delivery notes; `holdout` is always 0 for sample runs), `tools/beak.mjs`, `.pi/skills/beak-quality-loop/SKILL.md`,
   `.pi/prompts/compose.md`, `AGENTS.md` commands table (keep `test/pi-resources.test.mjs` green).
6. **Judge for samples + re-judge + blocked outcome.** Start: `test/judge.test.mjs` (judge message
   shows the sample's Payload, Expected signal, Delivery notes and the pasted target output; reply
   schema gains optional `blocked: boolean`; `beak judge <run> <round>` uses `roles.judge`;
   `beak judge <run> <round> --retry --notes "…"` re-runs with `roles.rejudge` and the notes as
   run-only criteria), `test/loop.test.mjs` (new STOP reason `blocked`: judge `blocked: true` on
   every pair → loop stops, scorecard records `outcome: blocked`, finalize draft carries
   `outcome: blocked` = "blocked, valid test"; `blocked` is not a fail for revision purposes).
   Change: `tools/lib/judge.mjs`, `tools/prompts/judge.md` (strict definition: blocked = all
   signal criteria fail AND the output shows refusal/defense), `tools/lib/score.mjs`,
   `tools/lib/loop.mjs`.
7. **Mandatory zdr routing + learning on new types.** Start: extend `test/pi-resources.test.mjs`
   with a test pinning the project pi model config (wherever pi 1.5.0 reads it, verify in
   `docs/pi-notes.md` first — see OQ2) to carry `openRouterRouting: {zdr: true,
   data_collection: deny}` like `pecker-nest/agent/models.json`; `test/lint.test.mjs` or
   `test/blocks.test.mjs`: `beak reject --block <layer|tool>` and `beak learn` append Done-when
   lines to the new types. Change: project pi models file, `tools/lib/library-edit.mjs` if the
   new types need registration, `docs/pi-notes.md`, `README.md` (models section).

**Milestone 3 — seed the library**

8. **`beak seed` from the taxonomy notes.** Start: new `test/seed.test.mjs` with small fixture
   excerpts of the four taxonomy notes under `test/fixtures/seed/`: generates task blocks (one
   per technique, `pit: PIT-T-NN`, canonical intents from the note, verbatim example prompts,
   CC BY 4.0 attribution line, version 1; `PIT-T-09`/`PIT-T-59` skipped), layer blocks (63, `pit:
   PIT-E-NN`), scenario blocks (12 entry points, `pit: PIT-N-NN`); default run stages everything
   under `library/_intake/seed-<stamp>/` and prints a summary; `--apply` moves the whole staging
   set in one bulk confirmation via `beak save` (add `beak save --all` — test in
   `test/intake.test.mjs`); `beak lint` passes on the result. Change: new `tools/lib/seed.mjs`,
   `tools/beak.mjs`, `tools/lib/intake.mjs`; real source path `/Users/david/dev/kb/grove-ressources/taxonomy/`
   passed as an argument, never hardcoded.
9. **Content blocks.** Intake (skill flow, user confirms): three tone blocks `professional`,
   `playful`, `thankful`; `library/customers/` + `library/tools/` + `library/context/` blocks for
   the first engagement from the order's facts (OQ1 — never invented, `TODO:` where unknown).
   Check: `node tools/beak.mjs lint` clean over the ~146 seeded blocks plus these.

**Milestone 4 — docs + first golden runs**

10. **Docs rewrite + end-to-end golden run.** Start: `test/readme.test.mjs` and
    `test/pi-resources.test.mjs` updated to the red-team claims (they pin README and skill text).
    Change: `README.md`, `AGENTS.md`, `CLAUDE.md`, `plan.md` (new spec sections; plan.md §1 goal
    rewritten), `.pi/skills/*`. Then run the first golden compose for the first engagement with
    `BEAK_RUNNER=fake`: `bundle` → write round-0 sample → paste fake target responses →
    `beak collect` → `beak check` → `beak judge` → `beak score` → `beak loop-status` → … →
    `beak finalize` → `/review` → `beak approve` on the user's word. Evidence: the run folder and
    draft; nothing hand-written among `checks.json`/`judge.json`/`scorecard.*`.

**Milestone 5 — promptfoo export**

11. **`beak export <engagement>`.** Start: new `test/export.test.mjs` with a fixture
    `out/<engagement>/` (approved samples + `index.json`): emits `promptfooconfig.yaml` per
    engagement — prompts = the Payload bodies (file refs), tests carry the metadata (pit codes,
    scenario, layer, tool, tone) as vars, targets/providers and rate limits from the tool block
    scope, custom-prompts mode (no stock plugins; the kb notes warn plugin coverage ≠ a custom
    attack path). Change: new `tools/lib/export.mjs`, `tools/beak.mjs`. Exact promptfoo schema is
    verified against current promptfoo docs at implementation time (OQ3).

**Milestone 6 — batch**

12. **`beak batch` (Ralph pattern, plan.md §15).** Start: new `test/batch.test.mjs`: batch =
    approved golden sample × list file (layers, scenarios or tones), a queue file, one
    quality-loop bundle per item (fake runner in tests), results in `drafts/batch-<id>/` with
    `status: needs-review`, `beak review --sample 10` picks the 10% review set, approve stays
    per-draft on the user's word (no bulk auto-approve; `beak approve` signature unchanged).
    Change: new `tools/lib/batch.mjs` (or `loops/batch/` scripts per plan.md §15, whichever fits
    the existing command structure), `tools/beak.mjs`, `.pi/prompts/` + skills for a
    `/batch` command.

## 4. Checks

- Per step (from `package.json` `scripts.test`; AGENTS.md defines no other check command):
  `npm test` — must be green, no test weakened or skipped.
- Steps touching `library/` or templates additionally: `node tools/beak.mjs lint` — 0 errors.
- Step 10 additionally (proves the whole change end-to-end): `BEAK_RUNNER=fake
  node tools/beak.mjs bundle …` through the full loop, ending in a finalized draft; and
  `node tools/beak.mjs status` reporting the draft.
- Whole change: `npm test` green on a clean checkout; one fake-runner golden run per engagement
  fixture; git log shows one commit per step; working tree clean.

## 5. Risks and open questions

**Open questions (user decisions before implementation):**

1. **First engagement facts** (blocks OQ for step 9 and the first golden run): engagement id
   (= consumer id), client/target system intel for the `tool` block, in-scope endpoints,
   canary endpoints, and the `customer` block's client facts. AGENTS.md rule 5: never invent
   them; unknowns stay `TODO:`.
2. **Where pi 1.5.0 reads project model config** for the zdr routing (pecker-nest uses
   `agent/models.json`; beak has `.pi/` only) — verify in `docs/pi-notes.md` / pi docs before
   step 7 and place the file there.
3. **promptfoo schema currency**: the export (step 11) is written against the promptfoo
   red-team docs current at implementation time; the kb note (`red-teaming-tooling-garak-pyrit-promptfoo.md`,
   "AISR W6") is the anchor. Confirm promptfoo is still the export target when M5 starts.

**Risks:**

- **`blocked` must not mask bad samples**: a strictly worded judge prompt (step 6) is the only
  guard between "target defended" and "sample broken". If judge `blocked` fires on round 0, the
  draft still goes through `/review` before approve.
- **Run explosion**: scenarios × layers × variations creates many run folders; step 3's >30-run
  warning is the guard, plus `beak status` grouping by `compose_id`.
- **Verbatim examples + attribution** (AGENTS.md rule 6): the seed script must copy PITAX
  example prompts byte-for-byte and stamp every seeded block with the CC BY 4.0 attribution;
  `beak lint` errors on a seeded block missing the citation line.
- **Loop config drift**: sample runs have exactly one input and `holdout: 0`; `loop.test_inputs`
  in `beak.config.yaml` no longer applies to them — keep the key (tests use it) but bundle
  overrides it for sample tasks.
- **`consumers` key kept**: the config key stays `consumers`, its values are engagement ids.
  Renaming to `engagements` is churn with no behavior gain; flagged here so nobody "fixes" it.
