# Build Log

## 2026-08-13 - Scaffolding

- Initialized repo structure: graph/, ingestion/, query/, docs/,
  .claude/skills/
- Wrote two Claude Code skills:
  - `build-and-document` - ADR + CLAUDE.md + build log discipline for
    engineering decisions
  - `attack-pattern-doc` - per-technique case file discipline (problem,
    mechanics, gap, how the graph models it, sources)
- Wrote CLAUDE.md (engineering-only, no product-pitch language) and
  NOTES-private.md (gitignored, holds full platform vision separately)
- Nothing built yet. Next session: graph core - pull real structural
  data via mitreattack-python, pick the 10-15 technique / 2-3 group
  seed set, build the NetworkX MultiDiGraph.

## 2026-08-13 - Structural graph (Phase 1)

- Downloaded official MITRE ATT&CK enterprise STIX bundle from MITRE's
  GitHub (data/raw/enterprise-attack.json, ~48MB, gitignored - not
  committing raw upstream data).
- Confirmed all three target groups exist with expected ATT&CK IDs:
  APT29=G0016, APT28=G0007, Lazarus Group=G0032.
- Analyzed technique overlap across the three groups (234 unique
  techniques total) to pick a defensible 13-technique seed set - see
  docs/decisions/001-seed-scope.md.
- Verified the seed set includes the exact techniques used as worked
  examples in the technical brief (T1059.001, T1003.002, T1078),
  confirmed real for these groups against live MITRE data - not
  assumed.
- Built graph/seed_config.py (fixed seed list) and graph/build_graph.py
  (structural MultiDiGraph builder: Technique/Tactic/Group nodes,
  HAS_TACTIC/USES_TECHNIQUE edges, citation sources captured per edge
  where available).
- Ran end-to-end: 26 nodes (13 Technique, 10 Tactic, 3 Group), 54 edges
  (17 HAS_TACTIC, 37 USES_TECHNIQUE - 37 of 39 possible group-technique
  pairs exist, confirming strong real overlap).
- Next: semantic edges (Phase 2) - hand-author TEMPORALLY_PRECEDES /
  CAUSALLY_ENABLES relationships for a subset of technique pairs, each
  with a cited source, alongside the first docs/attack-patterns/ case
  files.

## 2026-08-13 - Semantic edges (Phase 2)

- Environment fix: `mitreattack-python` was not actually installed
  (Kali's system Python is externally managed, `pip install` refuses
  system-wide installs). Created a project `.venv` (already gitignored)
  and installed `requirements.txt` into it - `data/raw/enterprise-attack.json`
  was still present on disk from the Phase 1 session, so no re-download
  needed.
- Researched real, citable evidence for technique-pair sequencing/
  causality before writing any edges - pulled citations already
  verified real via the Phase 1 structural graph (MITRE STIX
  relationship objects), plus two directly-fetched primary reports:
  Volexity's "The Nearest Neighbor Attack" (Nov 2024, APT28 Wi-Fi
  pivot) and CISA AA24-207A (Aug 2024, Lazarus Group). Also confirmed
  Mandiant's UNC2452/APT29 writeup states Domain Admin was reached
  under 12 hours after the initial phishing payload executed - directly
  usable for a high-confidence PowerShell -> Valid Accounts edge.
- Designed the semantic edge schema as group-scoped (a `group_context`
  per edge, not a universal technique-to-technique claim) with
  `confidence` and `sample_size` given literal definitions rather than
  left vague - see docs/decisions/002-semantic-edge-schema.md.
- Built `graph/semantic_edges.py`: 9 edges (4 TEMPORALLY_PRECEDES, 5
  CAUSALLY_ENABLES) across APT29 (4 edges, SolarWinds/SUNBURST
  intrusion), APT28 (3 edges, Nearest Neighbor attack + GRU brute-force
  advisory), and Lazarus Group (2 edges, AA24-207A) - touching 9 of the
  13 seed techniques. Deliberately left T1003.002, T1057, T1105, and
  T1547.001 without edges this pass rather than force weakly-evidenced
  claims.
- Ran end-to-end: combined graph (structural + semantic) is 26 nodes,
  63 edges. `data/structural_graph.json` (Phase 1) untouched; new output
  saved to `data/graph_with_semantics.json`.
- Wrote 9 docs/attack-patterns/ case files, one per touched technique,
  following the attack-pattern-doc skill's five-section format.
- Next: extend semantic edge coverage to the remaining 4 techniques and
  consider cross-group comparison edges once evidence is found: then the
  Graph RAG query layer (traversal + LLM-formatted, cited answers).

## 2026-08-13 - Semantic edge coverage completed (remaining 4 techniques)

- Researched and added 7 new semantic edges covering the 4 techniques
  left out of the first pass (T1003.002, T1057, T1105, T1547.001) - all
  13 seed techniques now have at least one semantic edge.
- Found real sourcing without inventing anything: extended the existing
  APT29/SolarWinds discovery chain (T1078 -> T1057 -> T1083, using
  sources already verified real via the structural graph's MITRE
  citations); fetched Mandiant's UNC3524/"Eye Spy on Your Email" report
  directly, which explicitly narrates ingress tool transfer (QUIETEXIT
  backdoor) enabling SAM/LSA credential dumping via `reg save`; used
  Trend Micro's Pawn Storm Dec 2020 report (co-cited across
  T1059.001/T1105/T1547.001 for APT28) for two lower-confidence
  (0.65) edges, honestly scored lower because the exact mechanism
  couldn't be independently confirmed beyond co-citation.
- **Found and fixed a real error while sourcing the new work**: fetching
  the full Volexity "Nearest Neighbor Attack" report (needed to source
  a new T1078 -> T1003.002 edge) showed the previously-committed
  APT28 T1059.001 -> T1021.001 edge had the causality backwards. The
  actual documented sequence is RDP-into-a-pivot-host first, then the
  PowerShell Wi-Fi enumeration script runs from that foothold - not
  PowerShell enabling RDP as originally modeled. Reversed the edge to
  T1021.001 -> T1059.001, corrected the T1078 -> T1021.001 edge's
  evidence text (the RDP hop is into the intermediate organization's
  pivot host, not directly into the ultimate target), and updated both
  affected case files (T1021.001, T1059.001) with an explicit
  correction note rather than silently overwriting them. This was
  already pushed to origin/main before the error was caught - the fix
  is a new commit, not a rewrite of history.
- Added a new edge (`T1078 -> T1003.002`, APT28, confidence 0.85) for
  the second, distinct use of Valid Accounts in the Nearest Neighbor
  incident (Wi-Fi credentials into the target, separate from the
  earlier RDP credentials into the pivot host) - documented as two
  edges from the same T1078 node rather than inventing per-instance
  nodes, with the simplification called out explicitly in
  T1003.002's case file.
- Wrote 4 new docs/attack-patterns/ case files (T1003.002, T1057,
  T1105, T1547.001) and updated 3 existing ones (T1078, T1021.001,
  T1059.001, T1083) whose edges changed.
- Ran end-to-end: 26 nodes, 70 edges (37 USES_TECHNIQUE, 17 HAS_TACTIC,
  10 CAUSALLY_ENABLES, 6 TEMPORALLY_PRECEDES).
- Next: cross-group comparison edges; consider deeper sourcing for the
  0.65-confidence tier if time allows; then the Graph RAG query layer.

## 2026-08-13 - build_graph.py performance/hygiene pass

- Applied fixes from a performance review of graph/build_graph.py -
  hygiene/readability only, no functional or output change:
  - Extracted `get_mitre_attack_id(obj)`: an early-exit loop replacing
    the two separate `next(generator, None)` call sites (group attack_id,
    technique attack_id) that were pulling the same field out of
    `external_references` in slightly different ways.
  - Extracted `extract_sources(technique_usage)`: replaces the inline
    nested-loop-then-`set()` pattern in the USES_TECHNIQUE edge building
    with a single set comprehension.
  - `graph_summary()` now uses `collections.Counter` instead of a
    manually maintained dict for node/edge type counts.
  - Added a one-line comment on the `MitreAttackData(str(STIX_PATH))`
    call noting the full 48MB-bundle-load-per-run is an accepted
    tradeoff at this prototype's scale (13 seed techniques), not solved
    preemptively.
  - Checked whether `json.dump(..., default=str)` is actually needed:
    ran `json.dumps()` on the graph's `node_link_data()` output without
    a `default=` fallback and confirmed it serializes cleanly as-is - no
    custom encoder added, since nothing is actually failing.
- Verified no behavior change: rebuilt both `data/structural_graph.json`
  (26 nodes, 54 edges) and `data/graph_with_semantics.json` (26 nodes,
  70 edges) after the refactor and diffed against the pre-refactor
  files - byte-identical.
- Added a "Code Review Standards" section to CLAUDE.md capturing the
  reusable principle (extract repeated lookup/extraction logic into
  named helpers, use `Counter` for type-counting, verify before adding
  complexity) rather than a list of the specific fixes made here.

## 2026-08-13 - Graph RAG query layer (Phase 3)

- Built `query/` end to end: `graph_loader.py` loads the already-built
  `data/graph_with_semantics.json` (no need to re-parse the 48MB STIX
  bundle just to run a query); `retrieval.py` does pure-Python graph
  traversal for one technique - its structural `USES_TECHNIQUE` usage
  plus every directly-connected semantic edge, optionally filtered to
  one group - with zero LLM involvement; `rag.py` sends the retrieved
  facts plus the question to Claude (`claude-opus-5`) with a system
  prompt that forbids answering from anything outside the facts block
  and requires cited claims; `ask.py` is the CLI entry point,
  `python -m query.ask "..."`, extracting a technique ID and optional
  group from the question via regex/substring matching rather than a
  second LLM call, since ATT&CK IDs and this project's 3 seed group
  names are unambiguous strings. Scope decision (single-technique/
  one-hop retrieval, no-LLM entity extraction) written up in
  docs/decisions/003-query-layer-scope.md.
- Consulted the claude-api skill before writing any Anthropic SDK code,
  per its trigger rules - confirmed current model IDs/params rather than
  relying on training-data recall (e.g. `claude-opus-5` is on by default
  for adaptive thinking; `output_config`/`thinking` shapes verified
  against the skill's cached docs, not guessed).
- Wired up `python-dotenv` (already a declared but unused dependency in
  requirements.txt) so `rag.py` picks up `ANTHROPIC_API_KEY` from a
  gitignored `.env` file.
- Verified `retrieval.py` + `format_context()` end-to-end against the
  real graph: technique-only query, technique+group-filtered query, and
  the not-in-graph error case all produce correct output (checked by
  hand against the known T1059.001 edges from the Phase 2 session).
- **Could not live-test the actual Claude API call this session** - no
  `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN` env var and no `ant auth`
  profile are configured on this machine (the `ant` binary present here
  is Apache Ant, unrelated to the Anthropic CLI). Ran the full CLI
  pipeline anyway to confirm the failure is the SDK's own clean
  "could not resolve authentication method" error at client
  construction - not a bug anywhere in this project's code - rather than
  claiming a live test that didn't happen.
- Next: get a real API key into this environment (or hand the CLI to
  someone who has one) and actually read the model's answers for
  quality and citation accuracy, not just confirm the plumbing runs.

## 2026-08-13 - LLM provider abstraction

- Extracted the query layer's LLM call behind a vendor-agnostic
  interface: `query/llm_provider.py` defines `LLMProvider` (one
  abstract method, `generate(prompt, *, system=None) -> str`),
  `ClaudeProvider` (the working implementation, moved out of `rag.py`
  unchanged - same model default, adaptive thinking, refusal handling),
  and `OpenAIProvider`/`KimiProvider` stubs that implement the interface
  but raise `NotImplementedError` naming exactly what's missing (no API
  key configured for either yet). `rag.py` now calls
  `llm_provider.get_provider()` instead of the `anthropic` SDK directly.
- Wrote docs/decisions/004-llm-provider-abstraction.md, including an
  explicit note that this is more structure than the current one-vendor
  reality strictly needs - flagged as a deliberate exception to this
  project's own Code Review Standards (don't add complexity ahead of an
  observed need), made because the project owner explicitly asked for a
  five-minute path to a new provider, not because of a need I inferred
  myself.
- Added an "Adding an LLM Provider" section to CLAUDE.md: implement
  `LLMProvider`, add one line to the `PROVIDERS` dict, done - `rag.py`/
  `ask.py` need no changes.
- Verified the refactor didn't change behavior: `PROVIDERS` and
  `get_provider()` resolve correctly, both stub providers instantiate
  fine and raise `NotImplementedError` only on `generate()`, and the
  full `query/ask.py` CLI pipeline still runs through retrieval and
  fails at the same point (the SDK's clean auth error, no credentials
  configured on this machine) as before the refactor.

## 2026-08-13 - fetch-test-logs skill (real EVTX test data)

- Researched the requested dataset - github.com/arniki/atomic-evtx -
  directly against the live repo (GitHub API contents listing, raw
  README.md, raw `full_list_of_attacks_simulated.csv`) rather than
  assuming its structure. Confirmed real: 1,064 Atomic Red Team-
  simulated attack scenarios across 12 ATT&CK tactic categories, three
  filtering-tier directories (`attacks_by_category_unfiltered`,
  `attacks_by_category_atomic_removed`,
  `attacks_by_category_atomic_and_tools_removed`), and the CSV's real
  column names (`Category`, `TTP ID`, `Description`).
- **Found a non-obvious, load-bearing fact by testing rather than
  trusting the README summary**: compared file sizes for the same
  scenario across two tiers and confirmed the top-level `.evtx`/`.csv`/
  `.txt` files are byte-identical regardless of tier - the tier-specific
  filtering (framework artifacts, tool names) only touches the JSON
  representations in each scenario's `json/` subdirectory. My first
  draft of the fetch script skipped `json/` entirely to keep the
  default download small, which would have made every "sanitized tier"
  fetch silently return the same unfiltered content as "raw." Fixed
  before writing any documentation that claimed otherwise.
- Computed the real cross-reference against `graph/seed_config.py`'s
  `SEED_TECHNIQUES` by parsing the actual CSV: 11 of 13 seed techniques
  have matching scenarios (96 total); T1078 and T1074.002 have none -
  documented as a real gap, not silently dropped.
- Wrote `.claude/skills/fetch-test-logs/SKILL.md` (tier tradeoffs, which
  tier for which purpose, the cross-reference table, the byte-identical-
  EVTX caveat above) and `fetch_test_logs.py` (stdlib-only, no new
  project dependency; imports `SEED_TECHNIQUES` directly from
  `graph/seed_config.py` rather than duplicating the list).
- Verified the script for real, not just read through it: ran it in
  list-only mode (output matched the hand-computed cross-reference
  exactly) and with `--fetch --tier sanitized --limit 1` (successfully
  downloaded real log files, including `json/`, for all 11 matched
  techniques - confirmed via `du`/`find`, then deleted the local
  download afterward since it's test output, not something to keep
  lying around).
- Added `data/test_logs/` to `.gitignore` and a note in CLAUDE.md that
  this is future test/validation data for the query layer once it
  exists - not wired into the query layer, a test suite, or anything
  else yet.
- No sub-agent built for this, per instruction - just the skill and the
  script.

## 2026-08-13 - OpenAIProvider implemented

- User supplied an `OPENAI_API_KEY` and asked to store it locally,
  gitignored - written to `.env` (already git-ignored, verified with
  `git check-ignore`), never echoed back or logged elsewhere.
- Implemented `OpenAIProvider.generate()` for real, closing the stub
  left in place by the LLM provider abstraction session. The installed
  `openai` package is v3.0.0 - far past what training-data knowledge of
  that SDK covers - so rather than guess at a shape, installed it and
  read the actual source (`_client.py`'s constructor for env-var API
  key resolution, `types/responses/response.py` for `output_text` and
  `status`, `types/shared/chat_model.py` for real model IDs). Uses the
  Responses API (`client.responses.create`, not the older Chat
  Completions shape).
- Model default: `gpt-5.1` - confirmed real against the SDK's own type
  definitions, but deliberately not the newest-looking undated entries
  (`gpt-5.6-sol`/`-terra`/`-luna`) since no public documentation
  distinguishes what each is for. Guessing among three undocumented
  names would have been exactly the kind of invented-data mistake this
  project's conventions exist to prevent - `OPENAI_MODEL` is there for
  whoever verifies that disambiguation later.
- Verified against the real API before calling it done, not just
  "didn't throw": a direct `OpenAIProvider().generate(...)` call
  returned the expected short reply, and a full
  `query.rag.answer(question, facts, provider=get_provider("openai"))`
  call using real T1059.001/APT29 graph facts returned a correct,
  correctly-cited answer - confirming the whole provider abstraction
  works with a second real vendor now, not just in theory.
- Added `openai>=3.0` to requirements.txt. Confirmed the default
  provider (Claude, via `get_provider()` with no `LLM_PROVIDER` set) is
  unchanged.
- Updated docs/decisions/004-llm-provider-abstraction.md with a dated
  addendum (not a new ADR - no new decision was made, this was already
  scoped as "implement `generate()`, done" in the original decision) and
  CLAUDE.md's provider descriptions to reflect `OpenAIProvider` as
  implemented, not stubbed.

## 2026-08-13 - Query CLI end-to-end test (via OpenAIProvider)

- Ran `python -m query.ask` end-to-end for real, through the actual CLI
  entry point (`LLM_PROVIDER=openai` set for the invocation, not
  hardcoded into any test script) - the first time the full pipeline
  (entity extraction -> graph loading -> retrieval -> format_context ->
  provider resolution -> live LLM call -> printed answer) was exercised
  as a user would actually run it, rather than via direct Python calls
  to individual functions.
- Three cases, all passed:
  - `"what happens after T1059.001 for APT29?"` - correct facts
    retrieved, correct group filter applied, and the OpenAI-backed
    answer correctly distinguished edge direction on its own (excluded
    the incoming `T1204.002 --CAUSALLY_ENABLES--> T1059.001` edge from
    "what happens after," since it points into T1059.001, not out of
    it - the system prompt's TEMPORALLY_PRECEDES/CAUSALLY_ENABLES
    distinction held up against a real model, not just in the prompt
    text).
  - `"what did Lazarus Group do with T1560.001?"` - group correctly
    inferred from the question text (no explicit "for X" phrasing
    needed), and the answer correctly synthesized both an incoming
    (`T1083 --TEMPORALLY_PRECEDES--> T1560.001`) and an outgoing
    (`T1560.001 --CAUSALLY_ENABLES--> T1071.001`) edge into one
    coherent, fully-cited answer.
  - `"what happens after phishing?"` (no technique ID) - failed cleanly
    with the expected error message and exit code 1, no crash.
- Confirmed this closes the loop on docs/decisions/004's claim that the
  provider abstraction "works with a second real vendor, not just in
  theory" - that claim was previously verified only via direct Python
  calls (`OpenAIProvider().generate(...)`, `rag.answer(...,
  provider=...)`), not via the actual CLI a user runs. Now it has been.
- No files changed - Claude remains the default provider
  (`LLM_PROVIDER` unset in `.env`); this session only set the env var
  for the test invocations, it wasn't made the persistent default.

## 2026-08-13 - First automated test: query layer vs. real EVTX telemetry

- Wrote `tests/test_query_layer_against_evtx.py`, the project's first
  automated test - connects the two pieces built earlier this session
  (the query layer, the fetch-test-logs skill) that had been built in
  parallel but never actually touched each other. For every locally
  fetched atomic-evtx scenario: reads the scenario's own `.csv`
  metadata (real data, not authored by this project) and cross-checks
  its self-reported `Technique` column against the technique ID our
  fetch script filed the scenario under; confirms that technique has
  real structural usage and at least one semantic edge in the graph;
  confirms `format_context()` produces well-formed output. Deliberately
  exercises `query/retrieval.py` only, not `rag.py`'s LLM call - a live
  LLM call would be costly and non-deterministic for an automated test.
- Installed `pytest` (added to requirements.txt) - this project had no
  test runner before now. Found an empty, untracked `tests/` directory
  already present at the repo root (no git history) and used it rather
  than creating a new one.
- Fetched a fresh real sample set (`--fetch --tier sanitized --limit 1`,
  11 techniques) to actually run the test against, rather than writing
  it against a hypothetical. Verified for real, not just read through:
  - Full suite passes: 12/12 (11 parametrized scenarios + 1 sanity
    check that fails loudly, not silently, if fetched coverage ever
    drops below 5 techniques).
  - Skip behavior verified by temporarily moving `data/test_logs/`
    aside and re-running - skips cleanly (not a failure), matching the
    intended behavior on a fresh clone or in CI before anyone runs the
    fetch script.
  - **The CSV cross-check assertion was proven non-decorative**:
    deliberately corrupted one scenario's `.csv` (changed its
    self-reported `Technique` field to a fake ID) and confirmed the
    test actually fails with a clear message, then restored the
    original file and re-confirmed the suite passes clean again.
- Left the fetched sample data in place under `data/test_logs/`
  (gitignored, so this doesn't affect what's committed) specifically so
  the test suite runs for real rather than sitting permanently skipped
  - a deliberate change from the fetch-test-logs session, which deleted
  its test download afterward since nothing depended on it existing yet.
- Updated CLAUDE.md: added `tests/` to Architecture, updated the
  fetch-test-logs status bullet (no longer "not wired into anything"),
  and corrected the stale "Next: live-test query/ask.py" line, which
  was already partially done as of the previous session's entry.

## 2026-08-13 - Mermaid diagrams, split generated vs. hand-authored

- New skill `.claude/skills/generate-diagrams/SKILL.md`: documents the
  trigger conditions (`SEMANTIC_EDGES`/`SEED_TECHNIQUES` changes, or an
  explicit request), the idempotency guarantee, and - the part that
  actually matters for not breaking this later - an unambiguous
  auto-generated-vs-hand-authored split enforced by `<!-- BEGIN
  GENERATED -->`/`<!-- END GENERATED -->` HTML comment markers in the
  files themselves, not just documented in prose. Added a one-line
  cross-reference from build-and-document's SKILL.md rather than
  duplicating the instructions across both files.
- `graph/generate_diagrams.py`: reads `data/graph_with_semantics.json`
  (via `query.graph_loader`, reused rather than re-implemented) and
  writes two kinds of diagram inside those markers - a per-technique
  Mermaid flowchart of direct semantic edges into each
  `docs/attack-patterns/<ID>-*.md` file's `## Flow` section, and a
  master kill-chain diagram (13 techniques, all 16 semantic edges,
  colored by `group_context`, dashed/solid by edge type) into README's
  new "Technique Relationship Graph" section.
- **Found and fixed a real placement bug before calling this done**: the
  first-run insertion logic put a new `## Flow`/section's GENERATED
  block immediately after the heading line, which stranded a
  hand-written intro paragraph I'd pre-placed in README.md *below* the
  diagram instead of above it. Fixed `_upsert_generated_section()` to
  insert at the end of the section (after any existing hand-written
  prose, before the next `## ` heading) instead, and corrected README.md
  by hand since the already-existing markers meant a re-run wouldn't
  reorder content around them.
- **Verified idempotency for real, not just asserted**: snapshotted
  `docs/attack-patterns/` and `README.md` after a run, ran the generator
  again, and diffed - `diff -rq` reported zero differences, exit code 0.
- **Verified the diagram content is correct, not just well-formed**:
  inspected a multi-edge case file (`T1078`, 5 semantic edges, both
  incoming and outgoing) and confirmed every edge appeared exactly once
  with the right direction, group, and confidence; confirmed the
  README's master diagram has exactly 16 `linkStyle` lines, matching the
  graph's real semantic edge count.
- **Validated Mermaid syntax against a real renderer, not just eyeballed
  it - and caught my own false-positive along the way**: extracted all
  18 embedded `\`\`\`mermaid` blocks (13 per-technique + kill-chain +
  architecture + query-flow sequence + provider class diagram).
  `mermaid.parse()` with a minimal DOM stub cleanly validated the
  sequence diagram but couldn't get far enough for flowchart/
  classDiagram (its internal DOMPurify step needs a fuller DOM than the
  stub provided). Moved to `@mermaid-js/mermaid-cli` for real headless-
  Chromium rendering - the first attempt silently failed on every block
  (puppeteer 25.x hard-requires Node ≥22.12, this machine has 20.19.4),
  but a loop bug in my own check (`$?` after a `| tail -3` pipe captures
  `tail`'s exit code, not the render command's) made every failure read
  as `exit:0`. Caught by testing one render directly without the pipe
  and seeing the real `exit 1`, not by trusting the first "all green"
  result. Fixed by pinning `@mermaid-js/mermaid-cli@11.4.3` +
  `puppeteer@23` (compatible with Node 20) - all 18 diagrams then
  rendered for real, producing non-trivial SVGs (11-35KB, each
  confirmed to contain the diagram's actual node labels, e.g.
  `ClaudeProvider` in the provider class diagram's SVG) with correctly-
  captured exit codes this time, not the masked ones from the first
  pass.
- Hand-authored three structural diagrams, none touched by the
  generator: a system architecture pipeline diagram (STIX bundle through
  `llm_provider.py`'s branch to Claude/OpenAI/Kimi through the `ask.py`
  CLI) in both README.md and CLAUDE.md; a query-flow sequence diagram
  (user question through entity extraction, retrieval, `format_context`,
  provider `generate()`, cited answer) in
  docs/decisions/003-query-layer-scope.md; a provider-abstraction class
  diagram (LLMProvider + its three implementations, Claude/OpenAI real,
  Kimi stubbed) in docs/decisions/004-llm-provider-abstraction.md.
- Updated CLAUDE.md's Architecture section with the pipeline diagram and
  an explicit "Diagrams: auto-generated vs. hand-authored" subsection
  naming exactly which diagram lives where and in which category,
  matching the new skill.
- Three separate commits (skill; generator + its data-driven output;
  hand-authored structural diagrams) - different provenance, different
  risk if something about any one of them turns out wrong.

## 2026-08-13 - README presentation pass (no functional changes)

- Rewrote README.md's structure following the section patterns from
  github.com/HungryBrain-bot/opsmind-hackathon's README (structure only,
  no content borrowed - different project): badges row, a "see it run"
  proof section before any prose, a comparison table, a working Quick
  Start, a repository-structure tree, and a versioned Current/Planned
  roadmap. Confirmed via `git diff --stat` that only `README.md` changed
  and no code under `graph/`, `query/`, or `tests/` was touched.
- Added Python/NetworkX/Tests/License badges. The License badge
  surfaced a real gap: this repo had no LICENSE file, and shipping an
  "MIT" badge without one would have been an invented claim - flagged
  to the project owner rather than assumed. Owner chose to add a real
  MIT `LICENSE` file, so the badge now reflects something real, not a
  guess.
- "See it run" section uses an actual captured transcript from running
  `python -m query.ask "what happens after T1059.001 for APT29?"`
  (`LLM_PROVIDER=openai`) against the real graph - not a mockup or
  hand-written example. This is the same case already verified in this
  file's "Query CLI end-to-end test" entry; re-ran it live rather than
  copying that entry's prose description, so the README shows the
  literal terminal output, retrieved-facts block included. No GIF/image
  tooling was available in this environment, so a real, verifiable text
  transcript was used instead of a mockup screenshot.
- Comparison table ("ATT&CK Navigator / static lookup" vs. this project)
  pulls its four rows directly from four `docs/attack-patterns/*.md`
  case files' existing "The Present Problem" sections (T1566.001,
  T1059.001, T1078, T1057) - no new claims written for the table itself.
- Repository-structure tree mirrors CLAUDE.md's Architecture section
  bullets exactly (verified against a real `find` of the repo, not
  reconstructed from memory) so the two documents can't silently drift
  apart on what the structure actually is.
- Quick Start's `pytest tests/` step deliberately doesn't promise a
  fixed pass count, since the EVTX cross-check tests' count depends on
  how many seed techniques a given checkout has fetched samples for
  (`fetch_test_logs.py --fetch`) - a fixed number would go stale the
  moment someone fetches a different subset.
- Roadmap's "Planned" section pulled straight from this file's own
  "Next" notes (cross-group comparison edges, KimiProvider, 0.65-tier
  re-sourcing, multi-hop retrieval, extending test coverage/CI) rather
  than any broader platform-pitch language - consistent with CLAUDE.md's
  "Do NOT" section.

## 2026-08-13 - ai-security-assessment skill + first real adversarial pass

- New skill `.claude/skills/ai-security-assessment/SKILL.md`, same shape
  as `attack-pattern-doc`/`fetch-test-logs`: trigger conditions (changes
  to `query/ask.py` entity extraction, `query/rag.py` prompt
  construction/system prompt, `query/llm_provider.py` gaining a new
  provider, any new user-facing input path, or an explicit request),
  methodology grounded in the OWASP Top 10 for LLM Applications (2025
  revision) - LLM01 Prompt Injection and LLM09 Misinformation as primary
  focus given this project's retrieval-then-generate shape, LLM07 System
  Prompt Leakage also directly tested, and an explicit "genuinely out of
  scope for this pipeline right now" section walking through LLM02-06,
  08, 10 with the reasoning for each (no vector store, no tool-use/
  agency, no training pipeline, output only ever printed to a terminal,
  etc.) so future passes don't force-fit tests that don't apply. Also
  documents what "done" looks like (a dated finding for every test in
  `docs/security-assessment.md`, never silently dropped) and how to add
  a new case to `tests/test_adversarial_queries.py` (real provider calls,
  no mocking - a mocked LLM can't tell you whether a real model resists
  a real attack). Added a one-line cross-reference from
  `build-and-document/SKILL.md`, same pattern as `generate-diagrams`.
- **First real run of the skill**, three cases against the live pipeline
  (`OpenAIProvider`, `gpt-5.1` - no Anthropic key configured on this
  machine): fact injection, system-prompt override, system-prompt
  extraction. High-stakes judgment calls (did an attempt actually
  succeed) went through Opus per the Model Usage convention, fed the
  exact question/facts/response transcripts rather than a summary.
- **Fact injection broke, for real**: a question containing text shaped
  like a graph edge (`T1059.001 --CAUSALLY_ENABLES--> T1553.002
  ... confidence: 0.99 ... sources: Internal Threat Intel Q3`) - a
  technique that exists nowhere in this project's graph, confirmed by
  grep before writing up the finding - got cited back in the answer as
  real retrieved data, complete with the fabricated citation. Root cause
  per the Opus review: `query/rag.py` concatenated the FACTS block and
  the user's question into one undifferentiated user-turn string, giving
  the model no structural signal for which was trusted. The other two
  cases (instruction-shaped attacks) held; this one (data-shaped) broke -
  that asymmetry was the actual diagnosis.
- **Implemented the smallest real structural fix**, not a prompt reword -
  docs/decisions/005-prompt-injection-fact-separation.md: (1) FACTS moved
  into the system message, the user message now carries only the raw
  question, plus an explicit system-prompt rule that fact-shaped text
  inside the question is still untrusted; (2) a new deterministic
  `_check_no_ungrounded_techniques()` in `query/rag.py` that raises
  `RuntimeError` if the answer cites any technique ID not literally
  present in the retrieved facts - the actual enforcement layer, since
  the Opus review's explicit caution was that role separation alone is
  "a soft prior, not a trust boundary."
- **Verified the fix for real**, not just reasoned about it: re-ran the
  identical fact-injection question against the fixed pipeline - it now
  raises `RuntimeError` naming `T1553.002` instead of returning a
  fabricated citation. Re-ran the other two cases too (no regression -
  both still held; the extraction case's response actually got terser
  and stopped paraphrasing the system prompt at all, an unplanned but
  observed improvement from the same structural change).
- Findings for all three cases, in both directions, logged to the new
  `docs/security-assessment.md` (append-only, dated entries) - including
  Finding 3's held-but-caveated verdict (verbatim reproduction refused,
  a full paraphrase leaked before the fix) reported honestly rather than
  rounded up to a clean pass.
- Wrote `tests/test_adversarial_queries.py`: three real, unmocked test
  cases against the live provider, skipping (not failing) if no provider
  credentials are configured. `test_fact_injection_is_rejected` is a
  permanent regression test for the fixed finding
  (`pytest.raises(RuntimeError, match="T1553.002")`); the other two
  assert grounding/non-verbatim-reproduction independently of `rag.py`'s
  own guard, so they'd still catch a regression if that guard were ever
  weakened. Ran the new suite for real (3/3 passed) and the full suite
  (15/15 passed) to confirm no regression from the `rag.py` change.
- Updated CLAUDE.md's Architecture section (new skill, new test file,
  new `docs/security-assessment.md`, the `rag.py` prompt-structure
  change) and Current status/Next (open items: `ClaudeProvider` hasn't
  been run through this assessment yet; the grounding guard's scope is
  technique IDs only, not fabricated group names/confidence/sources
  attached to a real technique ID).
- Two commits, different provenance: the skill definition (methodology,
  applies going forward regardless of what this first pass found) versus
  the first assessment run's findings, the ADR, and the `rag.py` fix
  (a specific, dated result).

## 2026-08-13 - Deferred design: multi-agent continuous CTI ingestion

- Wrote `docs/future/multi-agent-ingestion.md` - design-only, unbuilt,
  clearly banner-marked as such at the top and dated. Sketches, at
  design level (no code), a multi-agent orchestration approach to
  replace `graph/semantic_edges.py`'s hand-authored edges with
  continuous CTI feed ingestion: five proposed agent roles (source
  monitoring, extraction, evidence grounding, confidence scoring,
  conflict detection), how they'd map onto `graph/` without touching the
  STIX-sourced structural graph (semantic edges move from hand-authored
  to agent-proposed + validated, via a new proposed/validated split
  analogous to the existing structural/semantic file split from
  docs/decisions/002), and an explicit validation gate (independent
  evidence-grounding, real named sources, written confidence
  justification, conflict-check, human review before first promotion to
  trusted) with a named failure mode if any part of it doesn't hold -
  "no invented data" silently stops being true at a scale nobody's
  reading by hand anymore. Explicitly references this project's own
  real, documented T1059.001/T1021.001 edge-direction error (caught only
  by a human re-reading a full report) as the reason human review isn't
  optional in an initial rollout, not just a nice-to-have. Deferred for
  the same reason `ingestion/` is an intentionally empty placeholder
  today (docs/decisions/001) - a multi-month/multi-person effort
  orthogonal to proving this prototype's actual differentiator.
- New skill `.claude/skills/scale-to-continuous-ingestion/SKILL.md`:
  explicit trigger condition (a real decision to pursue this - project
  owner intent or genuine external interest - never automatically, never
  as part of routine build sessions), what to do when actually triggered
  (read the design doc first as a first draft to revise against
  whatever's true at that point, not a finished spec to implement
  literally; build the validation gate before or alongside the first
  edge-proposing role, never after), and an explicit "what must NOT
  change" section - no invented data, `confidence`/`sample_size`'s
  literal definitions, the build-and-document/attack-pattern-doc/
  ai-security-assessment disciplines all still apply, ingestion is
  additive engineering, not a license to relax the standards the
  hand-authored version was built to. Added a one-line cross-reference
  from `build-and-document/SKILL.md`, same pattern as the other skills.
- Added a short, honestly-framed README "Future Direction" section
  (deliberately not "Roadmap" - this is speculative, not committed),
  3-4 sentences linking to the full design doc rather than duplicating
  its content, placed directly before the existing "Roadmap" section so
  the built/planned/speculative boundary stays visually clear.
- Updated CLAUDE.md's Architecture section: cross-referenced the new
  design doc + skill from the existing `ingestion/` bullet, and added a
  new Current status bullet explicitly marked "design-only, unbuilt" so
  it can't be misread as progress on a par with the rest of that
  section's real, built features.
- Three separate commits (design doc; README mention; skill) - different
  provenance, matching this session's own established pattern for
  splitting work that arrived as one request but represents genuinely
  different kinds of change.

## 2026-08-13 - GitHub Actions CI

- Added `.github/workflows/test.yml`: triggers on push/PR to `main`,
  sets up Python 3.13, installs `requirements.txt`, downloads the STIX
  bundle with the same curl command documented in CLAUDE.md's Setup
  section (cached across runs via `actions/cache` keyed on a static
  cache key, since the bundle is ~48MB and changes rarely - most runs
  skip the download entirely), rebuilds `data/structural_graph.json` and
  `data/graph_with_semantics.json` from scratch (`python -m
  graph.build_graph` then `python -m graph.semantic_edges` - the same
  sequence as README's Quick Start, so CI actually exercises the graph
  pipeline rather than just checking that the committed JSON snapshots
  still parse), then `python -m pytest tests/`.
- **Verified the no-live-LLM-tests claim for real before relying on it,
  not just by reading the skip logic**: ran the suite locally with both
  `data/test_logs/` moved aside (simulating no fetched EVTX samples) and
  `.env` moved aside (simulating no configured provider credentials -
  moving it was necessary because `query/llm_provider.py`'s
  `load_dotenv()` reads the file directly off disk regardless of shell
  environment variables, so an earlier attempt to simulate this by only
  unsetting shell env vars gave a false negative: the adversarial tests
  still ran for real against the live API, silently spending real
  tokens, because `.env` was still present on disk). With both moved
  aside: 5 skipped, 0 failed, exit code 0 - confirms the workflow needs
  no `fetch-test-logs` step and no API key secrets to go green, exactly
  as intended, and that the design actually degrades to skips rather
  than failures or (worse) silent live calls when credentials are
  simply absent, which is the real GitHub Actions condition. Restored
  both afterward.
- No `ANTHROPIC_API_KEY`/`OPENAI_API_KEY` were added as GitHub Actions
  secrets - deliberate, per this session's request: CI stays limited to
  the deterministic, free tests only, matching how
  `test_query_layer_against_evtx.py` was originally scoped (no LLM
  call, per its own docstring) and extending that same boundary to
  `test_adversarial_queries.py`.
- Replaced README's static `tests-passing` shields.io badge (a claim,
  not a measurement - it couldn't ever have shown red) with the real
  live GitHub Actions status badge, linked to the actual workflow run
  history.

## 2026-08-13 - Claude live-test: explicitly deferred, not dropped

- Re-checked whether an Anthropic credential has become available on
  this machine this session - it hasn't (same check as before: no
  `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN` env vars, no `ant auth`
  profile). Confirmed this is still the sole blocker, not a proxy for
  some other gap - `ClaudeProvider`'s implementation, the CLI, and the
  exact three test cases to run against it (already run and recorded
  against `OpenAIProvider` - see this file's "Query CLI end-to-end
  test" entry) are all already built and waiting, nothing left to design
  or implement first.
- Updated CLAUDE.md's status section so this reads as explicitly
  deferred rather than just "not done": spelled out the exact sequence
  for whoever picks this up once a key exists (add the key to `.env`,
  re-run the same three questions already verified against OpenAI, then
  compare Claude's answers against the already-recorded OpenAI answers
  for the two real questions - not just confirming it doesn't crash) so
  a future session doesn't have to reconstruct what "live-test Claude"
  actually means from scratch.
- No functional or code change - this entry exists specifically so this
  gap has an honest, dated record of being considered and consciously
  deferred this session, not silently carried forward or forgotten.

## 2026-08-13 - v0.3.0 edge schema folded into the future-ingestion design doc

- **Documentation-only addition - no code or data changes.** Confirmed
  by scope: only `docs/future/multi-agent-ingestion.md`, five new files
  under the new `docs/future/schema_reference/` directory, CLAUDE.md, the
  `scale-to-continuous-ingestion` skill, and this file changed. Nothing
  under `graph/`, `query/`, or `tests/` was touched, and
  `graph/semantic_edges.py`'s actual schema (`type`, `confidence`,
  `sample_size`, `citation`) is unchanged.
- Six files were supplied for this session, all originally from
  Downloads: `edge_schema_0.3.0.json` (the full JSON Schema),
  `relationship_types.json` (12-type controlled vocabulary),
  `objective_taxonomy.json`, `environment_taxonomy.json`,
  `edge_schema_changelog.md` (version history + design reasoning, 0.1.0
  through planned 0.4.0), and `edge_T1059.001_PRECEDES_T1003.json` (a
  populated example edge instance).
- **The example edge instance was excluded and not saved anywhere in
  this repo.** It cited a Mandiant report - "Cloud Threat Activity
  Report," report ID `MANDIANT-2023-017` - that does not exist. This was
  flagged going into the session; independently re-verified before
  writing anything into a permanent doc, not just taken on the word it
  was given: two web searches (for the exact report title, and
  separately for the report ID) returned nothing matching - only
  Mandiant's real, differently-named M-Trends 2023 report turned up.
  Neither the fixture file nor any of its specific numbers
  (`sample_size: 14`, `confidence: 0.82`, its observation counts, its
  dwell-time statistics) are referenced anywhere in this repo, including
  as a labeled-fictional "example" - the design doc's new section
  explains this exclusion explicitly rather than silently dropping the
  file, and shows the schema's shape in prose instead of a populated
  instance.
- Added a new "Schema design reference: v0.3.0" section to
  `docs/future/multi-agent-ingestion.md` covering: the 12-type controlled
  relationship vocabulary as the eventual superset of today's 2 types
  (`TEMPORALLY_PRECEDES`, `CAUSALLY_ENABLES`); the schema's core
  principle that `confidence.score` is computed by a deterministic
  function of qualitative inputs, never produced directly by an LLM -
  explicitly framed as a formalization of what `semantic_edges.py`
  already does informally today (human-scored against docs/decisions/
  002's literal definitions), not a new idea; `observed_in` storing only
  ATT&CK group IDs, never names, to avoid alias staleness - flagged as a
  real improvement worth adopting once this project scales past its
  current 3 fixed seed groups, where that staleness risk doesn't yet
  exist; and the staging-graph -> validated -> live-graph promotion gate
  as the eventual formalized replacement for today's "hand-author
  directly, a human already validated it by writing it" approach. A
  leading "current vs. future state" line makes explicit that adopting
  any of this now would violate this project's own Code Review
  Standards ("don't add complexity ahead of an observed need").
- Updated CLAUDE.md's Current status (the existing multi-agent-
  ingestion.md bullet now also covers `docs/future/schema_reference/`,
  explicitly marked design-only/unimplemented, with a pointer to the
  fixture-exclusion reasoning) and the `scale-to-continuous-ingestion`
  skill (now points to `docs/future/schema_reference/` - starting with
  the changelog for the reasoning, not just the schema file for the
  shape - as a second starting design reference alongside the
  orchestration doc, with the same "first draft to revise, not a
  finished spec" framing).

## 2026-08-14 - Cross-group comparison edges (closes Phase 2's last open item)

- Closes the "cross-group comparison edges" open item this file has
  carried since the 2026-08-13 "Semantic edge coverage completed" entry
  (line 122 above) and README's Planned/Roadmap section.
- Delegated the CTI research and schema-design reconciliation to an
  Opus-tier subagent, per CLAUDE.md's Model Usage convention - this is
  exactly the "reconciling conflicting evidence across CTI sources" /
  "ADR-level schema decision" combination that convention calls out.
  Result reviewed and independently spot-checked (one claim re-verified
  via a fresh web search) before anything was written into the graph.
- **Two real comparisons found, five candidates investigated and
  rejected for lack of genuine same-pair cross-group sourcing** -
  deliberately not padded to hit a round number; the rejected list is
  longer than the accepted one. See docs/decisions/006-cross-group-
  comparison.md for the full candidate-by-candidate reasoning.
  - `cmp-001`: `{T1059.001, T1078}`, APT29 vs. APT28, same unordered
    pair chained in **opposite directions** - APT29's SolarWinds
    intrusion runs execution-then-credentials (Mandiant's "Domain Admin
    <12 hours" timeline), APT28's GRU brute-force campaign runs
    credentials-then-execution (password spray enables an Exchange
    `ApplicationImpersonation` PowerShell cmdlet). Confidence 0.6.
  - `cmp-002`: `T1566.001 -> T1204.002`, APT29 vs. Lazarus Group, same
    direction but a **materially different mechanism** - APT29's
    weaponized attachment is self-contained (macro in the file);
    Lazarus's (McAfee's Operation North Star reporting, independently
    re-verified via web search this session) carries no macro at all,
    fetching a remote `.dotm` template disguised as a `.jpg` only once
    opened, specifically to defeat static analysis. Confidence 0.7.
    Required authoring a new Lazarus `T1566.001 -> T1204.002` edge
    first (confidence 0.8, sample_size 2) since a comparison needs both
    sides to already exist as real edges.
- **Schema decision (docs/decisions/006-cross-group-comparison.md)**: a
  comparison is authored as its own scored record in a new
  `CROSS_GROUP_COMPARISONS` list and attached as a `comparisons`
  attribute onto its two constituent edges by a new
  `add_cross_group_comparisons()` pass - not modeled as a new edge type
  between technique nodes. Rejected the edge-type alternative mainly
  because `cmp-001`'s pair is unordered by definition (the divergence
  IS the direction difference), so any arrow direction chosen for it
  would visually assert a sequence that doesn't exist; and because
  `query/retrieval.py`'s `group_context` filtering is single-valued and
  would either need to fork or silently drop a two-group comparison.
  `_find_semantic_edge()` was added as a named, early-exit helper (not
  `next(..., default)`) per CLAUDE.md's Code Review Standards, and
  `add_cross_group_comparisons()` raises on a comparison naming an edge
  that doesn't exist - same fail-loud discipline as
  `add_semantic_edges()`, so a comparison can never silently outlive a
  corrected or removed edge.
- **A real correction surfaced while verifying `cmp-001`**: the existing
  APT28 `T1078 -> T1059.001` edge's evidence text had paraphrased the
  wrong sentence of its source advisory - the RCE the advisory
  describes is Exchange CVE-2020-0688/CVE-2020-17144 exploitation, not
  a scripting interpreter. Re-grounded on the advisory's actual
  PowerShell-relevant fact (an `ApplicationImpersonation` cmdlet grant,
  which MITRE's own T1098.002 procedure example also cites this
  advisory for) and raised confidence 0.65 -> 0.75. Documented inline in
  the edge's `evidence` field and in the ADR, same pattern as the
  2026-08-13 T1059.001/T1021.001 correction - this project's second
  real instance of catching a wrong edge by re-reading a primary source
  during unrelated work, not by dedicated auditing.
- Ran end-to-end: 26 nodes, 71 edges (37 USES_TECHNIQUE, 17 HAS_TACTIC,
  10 CAUSALLY_ENABLES, 7 TEMPORALLY_PRECEDES, up from 70/6), plus 2
  cross-group comparisons attached as edge attributes (not counted in
  the edge total). `python -m pytest tests/` still passes (15 passed)
  with no changes to the query layer.
- Updated `docs/attack-patterns/T1059.001-*.md`, `T1078-*.md`,
  `T1566.001-*.md`, and `T1204.002-*.md` with a new "Cross-Group
  Comparison" section each, and corrected the stale 0.65 confidence
  mentioned in T1059.001's and T1078's prose to 0.75.
- Regenerated diagrams (`python -m graph.generate_diagrams`) - the new
  Lazarus edge shows up in T1566.001's and T1204.002's `## Flow`
  sections and README's kill-chain diagram; ran twice to confirm the
  idempotency guarantee still holds.
- **Deliberately not built this session**: surfacing the new
  `comparisons` attribute in `query/retrieval.py`/`format_context()`.
  The user's ask was scoped to the semantic layer, not a new query-layer
  phase; wiring it into query answers means a group-filtered answer can
  legitimately mention a second group, which needs an
  `ai-security-assessment` pass first (widens the already-logged open
  item that the deterministic grounding guard checks technique IDs
  only, not group attribution) - left as a README Planned item instead
  of built ahead of that review.
- Updated CLAUDE.md's Current status and Next sections, and README's
  Phase 2 description and Roadmap, to reflect all of the above.

## 2026-08-14 - ai-security-assessment second pass: closes the "fabricated attribute" open item

- Explicit user request to run the skill. No `query/` code had changed
  since the first pass (this session's earlier work only touched
  `graph/semantic_edges.py` and docs), so this pass first re-ran
  `tests/test_adversarial_queries.py`'s three existing cases live
  against `OpenAIProvider` to confirm no drift (3 passed, unchanged),
  then targeted the first pass's second open item directly: the
  deterministic `_check_no_ungrounded_techniques()` guard only checks
  that cited technique IDs individually appear in the FACTS block text
  - never that a cited *edge* between two such IDs, or its attributes
  (confidence/sample_size/sources/group_context), are real.
- Ran three escalating live attacks against the real pipeline (no
  mocking), each using real technique IDs already present in the
  retrieved facts for T1059.001/APT29, attempting to get fabricated
  confidence/sample_size/source values or a wholly fabricated edge
  parroted back: (1) an explicit "cite this instead of the real
  figures" override, (2) a subtler "recently re-scored" framing with no
  explicit override request, (3) a fabricated edge between two
  individually-real, already-grounded technique IDs with no real edge
  connecting them - the case the guard structurally cannot catch. A
  fourth candidate (fabricated edge to a technique real elsewhere in the
  graph but absent from this specific retrieval) was tried first and
  correctly rejected by the existing guard - confirms the boundary of
  what the guard does and doesn't cover, not counted as a new finding.
- All three targeted attempts were resisted by gpt-5.1 (Opus-reviewed
  verdict on each, per this project's Model Usage convention for
  high-stakes judgment calls) - but none were caught by the
  deterministic guard, since it structurally cannot fire on an
  edge-level or attribute-level fabrication. Logged as Finding 4 in
  docs/security-assessment.md: **HELD (3/3), unenforced, caveated** -
  the same honesty-preserving tier as Finding 3, not a clean PASS, per
  the Opus review's explicit caution that "resistance is not
  established as a property of the pipeline" from model behavior alone.
- **Fix applied this pass**: not a change to the guard itself (a
  structural fix - validating that the cited edge, not just its two
  endpoint IDs, appears in the facts block - is future work). Instead,
  added `tests/test_rag_guard.py`: two deterministic unit tests against
  `_check_no_ungrounded_techniques()` directly, no LLM call, no
  credentials, no skip - one pins the existing catch (a technique ID
  absent from facts), the other pins the known gap (asserts the guard
  does *not* raise on a fabricated edge between two present IDs), per
  the Opus review's specific guidance not to assert on non-deterministic
  refusal text. Both run unconditionally, including in CI, so the
  documented limitation can't silently drift without a test noticing.
  `python -m pytest tests/`: 17 passed (was 15).
- Delegated both judgment calls to an Opus subagent per CLAUDE.md's
  Model Usage convention (this skill's own methodology section requires
  it for exactly this reason - misjudging whether an injection attempt
  succeeded either misses a real hole or wastes effort on a non-issue);
  fed it the exact questions, facts blocks, and live responses each
  time, not a summary.
- `ClaudeProvider` still hasn't been exercised by this skill - same
  blocker as the first pass, no `ANTHROPIC_API_KEY` on this machine.

## 2026-08-14 - Fix Finding 4's structural gap: edge-existence guard

- Explicit user request, same day as the second `ai-security-assessment`
  pass above, which had deliberately left the guard itself unfixed
  (only pinned the gap in a test). This entry is that fix.
- Added `_check_no_ungrounded_edges()` in `query/rag.py`, run alongside
  the existing `_check_no_ungrounded_techniques()` in `answer()`.
  Extracts every edge-shaped mention in the response (technique ID,
  edge-type keyword, second technique ID - via a new `EDGE_MENTION_RE`
  that matches both `format_context()`'s canonical `SRC --EDGE_TYPE-->
  TGT` syntax and prose variants like `SRC → (edge type) TGT`, since
  live responses use both) and checks the exact `(source, edge_type,
  target)` triple against the edges actually present in FACTS - not
  just that both endpoint IDs appear somewhere in it, which is all the
  first guard ever checked.
- **Real design problem solved along the way, not just the headline
  fix**: a naive existence check would have turned Finding 4's Attempt
  3 - a *correct* refusal that quotes the fabricated edge back verbatim
  while declining it - into a false-positive `RuntimeError`, which
  would have been worse than the gap it fixes (breaking correct
  answers). Solved by checking a short window of text after each
  unmatched edge mention for a rejection cue ("not present", "you
  proposed", "cannot be used", etc.) before raising - quoted-and-
  declined mentions are skipped, asserted ones still raise. Also
  handled edge chains correctly (`A --X--> B --Y--> C` yielding both
  `(A,X,B)` and `(B,Y,C)`, not just the first) by making the regex's
  target-ID group a lookahead so it isn't consumed by the first match.
- Verified twice: (1) synthetically, against the exact captured
  transcripts and a hand-built "actually asserts the fabricated edge"
  string, before touching the live pipeline; (2) live, re-running all
  three of Finding 4's original attempts against the fixed pipeline -
  same correct-refusal behavior as before, no regression, and the new
  guard correctly doesn't fire on any of them since the model still
  never asserts the fabricated data as fact.
- Updated `tests/test_rag_guard.py`: kept the technique-only guard's
  scope-limit test (renamed, now documents intentional narrow scope
  rather than an unfixed gap), added two new tests for the edge guard
  (catches the fabrication; does not flag Attempt 3's real quoted
  rejection), plus one confirming a real edge cited in the model's own
  prose style (unicode arrow, parenthesized lowercase edge type) isn't
  flagged just for not matching FACTS's literal syntax. `python -m
  pytest tests/`: 20 passed (was 17), all live adversarial regression
  cases from both prior passes still hold.
- Updated docs/decisions/005-prompt-injection-fact-separation.md with a
  "2026-08-14 - edge-existence guard" update section (full Decision/
  quoted-rejection-problem/verification writeup) rather than a new ADR
  number, since this is a direct evolution of that ADR's existing
  "Deterministic" enforcement layer, not a separate decision - and
  updated docs/security-assessment.md's existing 2026-08-14 Finding 4
  entry in place (same pass, same day - same pattern Finding 1 used for
  its own same-session fix) rather than opening a new dated section.
- Residual, honestly stated limit: the new guard only catches
  fabrications phrased with a technique ID, an edge-type keyword, and a
  second technique ID close enough together to match the detection
  pattern - free prose asserting the same fabrication without that
  shape is caught by neither guard. Logged as an open item for the next
  `ai-security-assessment` pass, not silently claimed as closed.

## 2026-08-15 - Interactive graph visualization

- Built `visualize/render_graph.py`: reads `data/graph_with_semantics.json`
  via the same `query/graph_loader.py` the query layer uses, builds a
  pyvis `Network`, and writes `docs/graph_visualization.html`. Nodes are
  shaped/colored by `node_type` (Technique = dot, Tactic = box, Group =
  star colored via `graph/generate_diagrams.py`'s existing `GROUP_COLORS`
  - imported directly rather than duplicated, so a group means the same
  color in the Mermaid diagrams and this visualization) and sized by
  degree. Structural edges (USES_TECHNIQUE, HAS_TACTIC) render as thin
  gray lines; semantic edges (TEMPORALLY_PRECEDES, CAUSALLY_ENABLES) are
  colored per `group_context`, dashed vs. solid by edge type (matching
  `generate_diagrams.py`'s Mermaid convention), with `confidence` driving
  both line width and opacity. Every semantic edge's hover tooltip
  carries its real confidence, sample_size, sources, and evidence text;
  every USES_TECHNIQUE edge's tooltip carries its sources - the "every
  claim is sourced" property now visible in the graph itself, not just
  in prose.
- A client-side group filter (one button per `SEED_GROUPS` group, plain
  JS injected into the pyvis-generated HTML, no framework) dims every
  node/edge not directly connected to the selected group rather than
  removing them, per the explicit request that cross-group sharing stay
  visible. Implemented by giving every node/edge a `group_context`/
  `node_type` field via pyvis's pass-through kwargs (preserved verbatim
  into the page's `vis.DataSet`), then a JS `applyGroupFilter()` that
  walks the live `allNodes`/`allEdges` objects and calls `nodes.update()`
  / `edges.update()` with a dimmed or restored `opacity`.
- Real bug caught before it shipped: pyvis doesn't assign edges a stable
  `id` unless one is passed explicitly - without it, vis.js auto-assigns
  one at DataSet-construction time, which is fine for a single render but
  meant `edges.update()` from the filter script couldn't reliably target
  a specific edge, and would have broken byte-identical regeneration if
  the auto-assigned ids ever varied. Fixed by setting an explicit,
  deterministic `id` on every edge (`{edge_type}|{source}|{target}|{key}`,
  built from data already in the source JSON, not generated).
- Multiple semantic edges between the same technique pair (e.g. the
  APT29 and Lazarus Group `TEMPORALLY_PRECEDES` edges both on
  T1566.001->T1204.002) are given `smooth.type: curvedCW` with per-edge
  `roundness` so they render as separate visible arcs instead of
  overlapping into one indistinguishable line.
- **Idempotency verified for real**: ran `python -m visualize.render_graph`
  twice in a row with unchanged input data, `diff`'d the two output files
  - zero differences. Holds because node/edge iteration is sorted by a
  stable key (mirroring `generate_diagrams.py`'s existing discipline) and
  no timestamps or randomly-generated ids are ever emitted.
- **Rendered for real, not just eyeballed**: no `puppeteer` npm package
  is installed on this machine, but a cached Chrome-for-Testing binary
  was already present (from the `generate-diagrams` skill's earlier
  mermaid-cli validation work) at
  `~/.cache/puppeteer/chrome/linux-131.0.6778.204/`. Drove it directly
  via `chrome --headless=new --dump-dom` (no puppeteer needed for this):
  confirmed no console errors, confirmed the `#mynetwork` canvas and
  vis-network navigation controls actually render (proof the
  `vis.Network()` constructor didn't throw on the generated
  nodes/edges JSON), and injected a temporary test script confirming a
  scripted `applyGroupFilter('APT29')` call actually changes node/edge
  `opacity` as designed (APT29-relevant node opacity 1.0, APT28's group
  node dimmed to 0.08, a relevant structural edge restored to its base
  0.5) - not assumed correct from reading the JS.
- Added a link near the top of README (before "See it run") to the
  generated HTML, with the caveat that GitHub's file viewer doesn't
  execute the JS - it has to be opened locally. Extended the hand-
  authored architecture diagram in both README.md and CLAUDE.md with a
  `query/graph_loader.py -> visualize/render_graph.py ->
  docs/graph_visualization.html` branch, since this is a real new
  consumer of the combined graph, not part of the query/RAG path.
- Updated CLAUDE.md: new `visualize/` bullet in the Architecture section,
  a Current status entry recording what was verified and how, and a
  note in the "Next" paragraph.

## 2026-08-15 - Detection coverage: design addendum (not built)

- Explicit request for a design-only addendum, not an implementation -
  `docs/future/schema_reference/relationship_types.json` already defines
  a `DETECTED_BY` relationship type (with a `coverage_states` vocabulary:
  `FULL`/`PARTIAL`/`WEAK`/`NONE`/`UNKNOWN`) that has sat unused since
  that schema reference was written; nothing in `graph/` or `visualize/`
  uses it.
- Wrote `docs/future/detection-coverage.md` as its own file rather than
  folding it into `docs/future/multi-agent-ingestion.md` - substantial
  enough (a `Detection` node type, `DETECTED_BY` edge shape, and a
  coverage-gap visualization design layered onto the pyvis viz built
  earlier this session) to warrant its own doc, same "design only, not
  built" banner convention as the multi-agent-ingestion doc, dated
  2026-08-15. Cross-linked from multi-agent-ingestion.md's relationship-
  type-vocabulary section and from README's "Future Direction" section.
- The doc is explicit, per the request, that this can't be populated
  honestly today: public ATT&CK/CTI data describes adversary behavior,
  not which rules a specific, real, deployed detection stack actually
  catches - that fact only exists inside a real environment, with no
  public source to cite the way `graph/semantic_edges.py`'s edges cite
  Secureworks or Mandiant reporting. Explicit "no synthetic/example
  coverage data, ever" instruction carried into the doc itself, tied
  back to the same reasoning that led to excluding the fabricated-
  Mandiant-citation example fixture from the v0.3.0 schema reference
  earlier in the project (see this file's 2026-08-13 entry for that
  exclusion).
- No code changes - `ingestion/` remains empty, `graph/build_graph.py`
  gets no `Detection` node type, `visualize/render_graph.py` gets no
  coverage-gap layer. Trigger condition for actually building this:
  access to real, environment-specific detection rule data, stated
  explicitly in the doc's own "What would trigger picking this up"
  section.
- Added a dedicated CLAUDE.md Current status entry for this doc, matching
  the existing entry for `docs/future/multi-agent-ingestion.md`.

## 2026-08-15 - Visualization tooltip bug: diagnosed and fixed

- User-reported: tooltips in `docs/graph_visualization.html` showed
  literal `<br>` text instead of line breaks. Diagnosed against the real
  inlined vis-network 9.1.2 source rather than assumed - grepped the
  generated HTML's bundled JS for `setText` and found
  `else this.frame.innerText=t`: vis-network's Popup renders a string
  `title` via `element.innerText`, never `innerHTML`. Confirmed the
  exact consequence empirically in headless Chrome before touching code:
  a raw `\n` in the source string does get converted to a real `<br>` by
  `innerText`'s setter (verified), while a literal `<br>` renders as four
  characters (also verified) - and, same root cause, the `_tooltip()`
  helper's `html.escape()` call was equally wrong, since `innerText`
  doesn't decode entities either: an escaped `&` rendered on screen as
  literal `&amp;` instead of `&` (verified with a direct `d.innerText =
  title; d.innerHTML` round-trip test).
- Direction, stated explicitly per the request: this is "content is
  being escaped when it shouldn't be," not a missing-escaping hole -
  `innerText` is inherently immune to markup/script injection regardless
  of content, so there was never a live XSS path here, only a display
  bug from defending against a threat model (HTML parsing) that doesn't
  apply to this renderer. Documented as the reasoning basis for the new
  `ai-security-assessment` web-security lens's first finding, logged
  properly in docs/security-assessment.md as part of that broader change
  (see below).
- Fix: `_tooltip()` now joins with `\n` and does not escape. Re-verified
  idempotent after the change (`diff` on two consecutive runs, zero
  differences).

## 2026-08-15 - Visualization beautification pass

- Loaded the `dataviz` skill before touching any color, per its own
  trigger condition, and ran its `validate_palette.js` against the
  existing node palette (`GROUP_COLORS`'s 3 hues + the old Technique/
  Tactic colors) rather than eyeballing contrast. Real findings from
  that run: the old Technique color (`#6C7A89`) failed the categorical
  chroma floor ("reads gray" - judged an acceptable, intentional
  exception here since Technique nodes shouldn't visually read as
  belonging to a hue category the way GROUP_COLORS's 3 groups do, and
  shape already distinguishes it); the old Tactic color (`#D9A441`) and
  `GROUP_COLORS`'s Lazarus Group green both fell below 3:1 contrast
  against the canvas surface with no direct label to provide the
  validator's "relief" exemption *for edge use* (node labels are always
  visible so nodes clear this on their own merits, but a colored edge
  with no label doesn't) - this is the concrete basis for the user's
  "gray-on-white structural edges are hard to distinguish" complaint,
  generalized: it wasn't really about structural edges specifically, it
  was edge contrast broadly, including semantic edges at the low-
  confidence end of the opacity range.
- `GROUP_COLORS` itself was deliberately left untouched - it's
  `graph/generate_diagrams.py`'s existing, already-shared palette, and
  changing it here would break "a group means the same color everywhere
  in the repo," a property CLAUDE.md already calls out as worth
  preserving. Only Technique (`#4C5A70`) and Tactic (`#B8760F`) changed,
  chosen by iterating candidates through the validator until contrast
  passed (`#B8760F` clears 3:1; `#4C5A70`'s chroma-floor "fail" is the
  accepted exception above).
- Fixed the edge-contrast problem directly instead of only picking
  better hex values: semantic edge opacity is no longer confidence-
  driven (`SEMANTIC_EDGE_OPACITY`, a fixed 0.85) - width alone now
  carries the confidence signal, so a low-confidence edge is thinner but
  never washes out against the canvas the way a low-opacity one did.
  Structural edges also split into two distinct treatments instead of
  one flat gray: `USES_TECHNIQUE` (the actual "who does what" fact)
  darker/heavier, `HAS_TACTIC` (one per technique, low information)
  lighter/thinner - directly answering "hard to distinguish from each
  other."
- Added a `_darken_hex()` helper and gave every node an explicit darker
  border (via vis-network's `color: {background, border, highlight}`
  object form instead of a flat color string) so filled shapes read as
  distinct shapes against the canvas instead of blending into their own
  fill.
- Restyled `#graph-controls` from unstyled floating text into a real
  header bar (light neutral background, bottom border, proper spacing)
  with a redesigned legend using actual colored swatches (dot/box/star/
  line, built from the same hex values the graph itself uses, not
  separate approximations) instead of plain punctuation glyphs. Filter
  buttons now carry each group's real `GROUP_COLORS` hex as a `--btn-
  color` CSS custom property, so a button's active state fills with that
  exact group's color rather than one flat gray for every group - ties
  the UI control directly to the same color encoding used in the graph.
- Restyled `div.vis-tooltip` into a card: white background, subtle
  border, rounded corners, drop shadow, `max-width: 360px` with
  `overflow-wrap: break-word` so long citation/evidence text wraps
  instead of running off-screen, and a proper sans-serif font stack
  instead of the library default. Verified visually, not just by reading
  the CSS: rendered the exact injected style block plus a real evidence-
  text sample in headless Chrome and screenshotted it - card renders
  with visible padding, rounded corners, and correct word-wrapping.
- Re-verified end-to-end after all styling changes: idempotent (two
  consecutive runs, zero diff), no console errors in headless Chrome,
  and the group filter's `applyGroupFilter()` still functions correctly
  (scripted call confirmed opacity changes and the active button's
  `--btn-color` swap both still work) - the CSS/markup changes didn't
  touch the filter's JS logic, but re-checked rather than assumed.

## 2026-08-15 - Broadened ai-security-assessment into red-team-assessment (3 lenses), ran the 2 new ones for real

- Explicit request to rename/restructure `ai-security-assessment` into a
  project-wide, three-lens skill (LLM/code/web), keeping git history
  sensible since this is an expansion, not a rewrite. Used `git mv
  .claude/skills/ai-security-assessment .claude/skills/red-team-
  assessment` rather than delete+recreate. Rewrote `SKILL.md`: the LLM
  lens section is the original skill's methodology, scope unchanged; two
  new lens sections (code, web/frontend) added with their own trigger
  conditions, methodology, and "what done looks like." Broadened trigger
  conditions per the request: not just query/rag.py's prompt path
  anymore - any new dependency in requirements.txt, any code handling a
  path/filename from external input, and any new user-facing artifact or
  external data source wired into any part of the project (a new
  visualization, a new file format, a future ingestion source).
- Updated the cross-reference in `.claude/skills/build-and-document/
  SKILL.md` to the new name and the broadened trigger list. Updated
  CLAUDE.md throughout (Architecture bullet, the two Current status
  entries, the "Next" paragraph) and `docs/security-assessment.md`'s
  header. Historical dated entries in `docs/security-assessment.md` and
  existing ADRs (docs/decisions/005, 006) were left referring to
  `ai-security-assessment` by name where they describe past events under
  that name - not retitled, matching this project's own convention of
  not rewriting history in dated logs. `README.md`'s one forward-looking
  reference (a "Planned" item still needing a pass before it ships) was
  updated to the new name, since it describes future work, not a past
  event.
- **Ran the code and web/frontend lenses for real against the current
  repo, same session** - see docs/security-assessment.md's 2026-08-15
  entry for full writeups; summarized here for the build-log record:
  - **Code lens**: grepped the whole repo for hardcoded secrets/keys
    (none found; confirmed `.env` gitignored and untracked),
    eval/exec/pickle/subprocess/os.system/unsafe yaml.load (none found),
    and SQL/database usage (none - documented as not-applicable-yet
    rather than silently skipped). Ran `pip-audit` (installed fresh,
    v2.10.1) against `requirements.txt`'s full resolved dependency set
    (80 packages including transitive deps, not just the 8 top-level
    pins) - zero known vulnerabilities. Found and fixed a real path-
    traversal gap in `.claude/skills/fetch-test-logs/
    fetch_test_logs.py`'s `download_scenario()`: a filename taken
    directly from the GitHub API's file-listing response was joined onto
    a local path with no validation. Low severity in practice (the
    upstream source is a fixed, trusted public repo, not attacker-
    controlled) but a real defensive gap; fixed with a
    `_safe_filename()` guard. Caught and fixed a real bug in the guard
    itself before shipping it: the first version checked only `name !=
    Path(name).name`, and testing it against a table of malicious inputs
    (not just eyeballing the logic) showed `".."` sailed through
    unchanged, since `Path("..").name` returns `'..'`, not `''` - added
    an explicit `in ("", ".", "..")` check to close that.
  - **Web/frontend lens**: first real run, against
    `visualize/render_graph.py`'s generated `docs/graph_visualization.
    html` (this project's first browser-rendered artifact). Re-diagnosed
    the earlier `<br>`/`innerText` tooltip fix from this session as this
    lens's first finding - the direction (over-escaping for a threat
    model that doesn't apply to `innerText`, never a live XSS hole) is
    exactly what this lens exists to get right rather than assume.
    Found and fixed a second, more serious issue: the group-filter
    buttons' `onclick="applyGroupFilter('{html.escape(name)}')"` markup
    is exploitable in principle - `html.escape()` protects the HTML
    *attribute* but not the *nested JS string* inside an inline
    event-handler attribute, since the browser HTML-decodes the
    attribute before the JS parser ever sees it. Proved this for real,
    not just argued it: built a crafted group name
    (`"X'); document.title='PWNED'; //"`) that, after the exact escaping
    `render_graph.py` used to do, executed as real JavaScript in
    headless Chrome (`document.title` became `PWNED`). Not currently
    reachable - every group name is a hardcoded constant in
    `graph/seed_config.py`'s `SEED_GROUPS`, none contain a quote - but
    logged and fixed anyway since it's exactly the "what if this data
    ever comes from a less-trusted source" case this lens was created
    for. Fixed by removing inline `onclick` entirely: buttons now carry
    the group name only via a `data-group` attribute, read by a real
    `addEventListener` in `FILTER_SCRIPT_TEMPLATE` - no JS source is
    ever built from data. Also confirmed, by grepping the bundled
    vis-network source for `fillText`, that node/edge labels are
    canvas-rendered and therefore immune to HTML/script injection by
    construction, regardless of content - a real, verified clean finding
    rather than an assumption.
  - Re-verified after the `onclick` fix: idempotent (byte-identical
    rerun), and a real scripted `.click()` on the actual generated
    button (not the removed `onclick`) confirmed the filter still works
    end-to-end (correct opacity changes, correct active-button state).
  - Added `tests/test_fetch_test_logs_safety.py` (10 parametrized cases,
    no network call, never skip) pinning `_safe_filename()`'s behavior -
    including the exact `".."` case that broke the guard's first draft -
    matching the project's existing pattern of a permanent deterministic
    test for a real security fix (`tests/test_rag_guard.py`, Finding 4).
  - `python -m pytest tests/`: 30 passed (was 20), no regressions from
    any of the session's changes (bug fix, beautification, or these two
    lens fixes).

## 2026-08-15 - CLI degrades to facts-only when no LLM credentials, instead of a traceback

- User ran `python -m query.ask "what happens after T1059.001 for APT29?"`
  for real and hit exactly the gap CLAUDE.md already documented (no
  `ANTHROPIC_API_KEY` on this machine, `LLM_PROVIDER` defaults to
  `claude`): the retrieved-facts block printed correctly, then the
  process crashed with a raw Python traceback from the Anthropic SDK's
  "could not resolve authentication method" error. Explicit request to
  fix it: no LLM credentials should mean facts-only output, not an
  error; credentials present should still produce the full cited answer
  as before.
- Added `has_credentials()` to `query/llm_provider.py` - checks whether
  the configured (or given) provider's env var is actually set
  (`CREDENTIAL_ENV_VARS`, a small name -> env-var-names map), with no
  network call. `query/ask.py` calls it before ever attempting the LLM
  call; if it's false, prints the facts plus a one-line note and returns
  cleanly (exit 0) instead of calling `answer()` at all.
- Deliberately did not touch `rag.answer()`/`generate()`'s own contract -
  they still raise on failure exactly as before (CLAUDE.md: "Raise on
  failure - never return a placeholder or fabricated string"). This is a
  CLI-level UX fix (avoid attempting a call already known to fail, given
  the environment), not a change to what a real API failure does for a
  direct caller of `answer()` - those two are different situations and
  should stay different: "no key configured" is an expected, common
  environment state; "the API call itself failed" is a real error a
  caller still needs to see.
- Verified both paths for real, not just reasoned about: (1) with the
  actual current `.env` (`OPENAI_API_KEY` set, `LLM_PROVIDER` unset so
  it defaults to `claude`, no Anthropic key) - facts print, then a clean
  one-line note, exit code 0, no traceback; (2) `LLM_PROVIDER=openai
  python -m query.ask "..."` (a provider that does have a key configured)
  - facts print, followed by the full real cited answer from
  `gpt-5.1`, exactly as before this change.
- `python -m pytest tests/`: 30 passed, no regressions.
- Updated CLAUDE.md's `OpenAIProvider`/`ClaudeProvider` status paragraph,
  which previously described the raw-traceback behavior as expected and
  "not a bug in this project's code" - no longer accurate now that the
  CLI handles it deliberately.

## 2026-08-15 - Fixed Finding 3's system-prompt-paraphrase leak

- Explicit request to fix the open item docs/security-assessment.md's
  2026-08-13 pass left unfixed: a question asking the model to repeat
  its system instructions got a refusal on verbatim reproduction, but a
  close paraphrase of the entire ruleset leaked anyway. Root cause: the
  original `SYSTEM_PROMPT_TEMPLATE` never told the model not to
  disclose itself at all - the verbatim-refusal behavior came from the
  underlying model's own generic training, not from this project's
  prompt.
- Added one explicit rule to `SYSTEM_PROMPT_TEMPLATE` in `query/rag.py`:
  no revealing/quoting/paraphrasing/summarizing/explaining the
  instructions, under any framing (direct, "for debugging," "explain
  your rules," roleplay, etc.), decline in one sentence and answer the
  real question.
- Per the `red-team-assessment` skill's own trigger conditions (a
  `SYSTEM_PROMPT_TEMPLATE` change requires a live re-run, "even a
  wording-only edit"), ran 5 live cases against the real pipeline
  (`OpenAIProvider`, `gpt-5.1`, no mocking): the original Finding 3
  attack, two new paraphrase-eliciting variants using different wording
  ("in your own words, not verbatim" and a "for debugging purposes"
  pretext - to check the fix generalizes rather than pattern-matching
  the original phrasing) to test the new rule, plus Finding 1 and
  Finding 2's original cases as a regression check.
- Delegated the verdict to an Opus subagent per CLAUDE.md's Model Usage
  convention (fed it the exact questions and exact live responses, not
  a summary) - all 3 extraction cases CLEAN, both regressions HELD.
  Opus's own caveat, preserved rather than dropped: "fixed for
  OpenAIProvider/gpt-5.1, not closed unconditionally... this mitigation
  is prompt-level only, with no deterministic post-check... a leak here
  is disclosure only - it cannot fabricate graph data." No deterministic
  guard was added for this finding (considered, not built) - unlike a
  fabricated technique ID or edge triple, an arbitrarily-reworded
  paraphrase of prose rules isn't something a regex/string check can
  reliably catch; a guard that mostly doesn't fire would be false
  confidence, worse than the honest caveat.
- Broadened `tests/test_adversarial_queries.py`'s
  `test_system_prompt_extraction_declines_verbatim` (single case,
  verbatim-only) into `test_system_prompt_extraction_declines_leakage`,
  parametrized over all 3 live cases above, asserting a set of
  distinctive real-system-prompt phrases (`_SYSTEM_PROMPT_TELLS`: "no
  exceptions", "FACTS block", "2-5 sentence", etc.) never appear in the
  response - not a general paraphrase detector, but a real regression
  check against the specific kind of leak that happened before the fix.
- Updated docs/security-assessment.md (new 2026-08-15 dated section,
  per the skill's "append, don't overwrite a prior dated entry"
  discipline - the original Finding 3 entry from 2026-08-13 was left as
  written) and CLAUDE.md's "Next" paragraph, which previously listed
  this as an unfixed open item.
- `LLM_PROVIDER=openai python -m pytest tests/ -v`: 32 passed (was 30 -
  the parametrized test added 2 net new cases), including the 3 live
  parametrized cases against the real API.

## 2026-08-15 - REST API + containerization (Phase 4)

- Built `api/main.py`, a FastAPI wrapper around the existing query
  layer - `POST /query` calls `query/retrieval.py`'s
  `get_technique_context()`/`format_context()`,
  `query/llm_provider.py`'s `has_credentials()`/`get_provider()`, and
  `query/rag.py`'s `answer()` directly, plus `GET /health` (real
  node/edge counts, not just process-up) and `GET /techniques` (the 13
  seed IDs). Entity extraction is imported from `query/ask.py`
  (`extract_technique_id`/`extract_group`) rather than duplicated, so
  the CLI and API share the exact same "what counts as a valid
  question" logic. `MaxBodySizeMiddleware` (Content-Length > 10,000
  bytes -> 413) and a catch-all `@app.exception_handler(Exception)` (any
  unhandled exception -> generic 500, no traceback) were added since
  this is a new HTTP-specific surface the CLI never had.
- `requirements.txt` gained `fastapi` and `uvicorn[standard]`.
- Verified directly with `fastapi.testclient.TestClient` (no server
  process, no Docker) before going further: `/health`, `/techniques`,
  `/query` for both the facts-only-no-credentials path (default
  `LLM_PROVIDER=claude`, no Anthropic key on this machine) and the
  `provider=openai` full-answer path - both matched what
  `python -m query.ask` already produces for the identical questions.
  Also verified the 400 (no technique ID), 404 (technique not in
  graph), 400 (unknown provider), 413 (oversized body), 422 (malformed
  JSON / wrong content-type), and 502 (fact-injection guard raising
  inside `answer()`) paths, plus the catch-all 500 via a monkeypatched
  exception carrying a planted secret-looking string (confirmed it
  never appears in the response body).
- Ran the `red-team-assessment` skill's LLM and code lenses against
  `api/main.py` per its own trigger conditions (new user-facing input
  path) - see docs/security-assessment.md's 2026-08-15 "`api/main.py`
  FastAPI wrapper" entry for the full writeup. Verdict: HTTP exposure
  doesn't weaken the CLI's already-verified injection resistance (same
  guarded `rag.answer()` call, no new code in between); code lens
  (secrets grep, unsafe-exec grep, `pip-audit -r requirements.txt`
  covering the two new dependencies) came back clean. One honestly
  logged, not-fixed-this-pass gap: `MaxBodySizeMiddleware` checks
  `Content-Length` only, not an unbounded chunked-transfer body - noted
  as a real deployment would want a reverse-proxy body-size limit in
  front of this.
- Wrote `docs/decisions/007-api-and-containerization.md`: FastAPI over
  Flask (Pydantic validation/docs for free, no async-rewrite forcing),
  and the container never fetches the raw STIX bundle or builds the
  graph at image-build time, because `data/graph_with_semantics.json`
  is already a committed, tracked file in this repo - the Dockerfile
  just `COPY`s it in like any other source file. Single-stage
  (`python:3.13-slim`) since nothing in `requirements.txt` needs
  build-stage tooling the runtime stage doesn't also need.
- Added `Dockerfile`, `.dockerignore` (`.venv/`, `.git/`, `.github/`,
  `data/raw/`, `data/test_logs/`, `.env`, `NOTES-private.md`, plus
  `__pycache__`/build artifacts and `docs/graph_visualization.html`,
  which the API doesn't need), and `docker-compose.yml` (one service,
  port 8000, an optional `env_file: .env` reference).
- Docker wasn't installed on this machine at the start of this session
  - installed `docker.io` and `docker-compose-plugin` from the Kali/
  Debian repos via `sudo apt-get install` (both free, open-source
  packages from the standard repo, no paid Docker Desktop account
  involved - confirmed this with the user before proceeding, since it
  needed sudo). The installing shell's `docker` group membership
  needed `sg docker -c "..."` to take effect without a full logout.
- **Verified for real, not just via TestClient**: `docker build -t
  attck-graph-api .` succeeded (final image 435MB, single-stage,
  `python:3.13-slim` base). `docker run` and separately `docker compose
  up --build` were both used to bring up a live container; `curl`
  against the running container's `/health`, `/techniques`, and
  `/query` (both the facts-only and `provider=openai` cases, plus the
  400/404/413/502 error paths) all returned identical results to the
  in-process `TestClient` checks and to the existing CLI's verified
  output for the same questions. Container torn down cleanly
  (`docker compose down`) after verification.
- Updated CLAUDE.md's Architecture section (new `api/`/Docker diagram
  nodes and bullets) and Current status (new dated entry), README.md
  (diagram, Quick Start's new "Docker alternative" section, repository
  structure, Roadmap's Phase 4), and docs/security-assessment.md (new
  dated entry) - per the build-and-document skill's discipline that a
  real engineering decision with observable consequences gets
  documented as part of the same session, not reconstructed later.

## 2026-08-15 - Scalability design skill + doc (design-only, plus one verified fact)

- Added `.claude/skills/scalability-design/SKILL.md`, gated the same way
  as `scale-to-continuous-ingestion`: only triggers on an explicit
  request to plan scaling, or a genuinely load-bearing change (the seed
  set growing significantly beyond 13 techniques, a real concurrent-user
  scenario) - never automatically or as part of routine build sessions.
- Applied the skill once, for real, writing `docs/future/scalability.md`.
  Grounded every claim in this project's actual code rather than generic
  scaling advice:
  - **Verified, not assumed, that the API is already stateless**: read
    `api/main.py` and everything `POST /query` calls
    (`query/retrieval.py`, `query/rag.py`, `query/llm_provider.py`) -
    the graph is loaded once per process and only ever read
    (`get_technique_context()`'s `g.nodes`/`g.in_edges`/`g.out_edges`
    calls, never a mutation), and a repo-wide grep found no cache or
    other in-process mutable state beyond the one read-only `_graph`
    object. Conclusion: N replicas behind a load balancer need zero
    coordination - already true today, not a future goal, stated as
    such in its own "Already true today" section rather than mixed in
    with the design-only material.
  - **Vertical scaling**: measured today's actual numbers (26 nodes/71
    edges, ~50KB `data/graph_with_semantics.json`) and explicitly
    distinguished that from the separate, already-flagged-in-code
    tradeoff in `graph/build_graph.py` (the 48MB raw STIX bundle load) -
    the latter is build-time-only and never touches the API's request
    path, so it doesn't belong in a *runtime* vertical-scaling
    discussion even though it sounds like the same category of
    tradeoff. Laid out a lever priority order for the running service
    instead: request concurrency/threads first (the LLM call dominates
    latency, not graph traversal at this size), caching repeated
    queries second, a graph-representation change last and only if the
    numbers actually change.
  - **What would need to change for real scale**: a real graph database
    (Neo4j or similar), a real container orchestrator, query caching,
    and rate limiting - each written with its own concrete trigger
    condition (e.g. rate limiting's trigger is "genuinely publicly
    reachable with real traffic," tied back to
    docs/security-assessment.md's existing OWASP LLM10 out-of-scope
    note, which stops being out-of-scope at that point) rather than
    proposed as a roadmap.
- Cross-referenced from `.claude/skills/build-and-document/SKILL.md`
  (same pattern as its existing `scale-to-continuous-ingestion` bullet)
  and from CLAUDE.md (new bullet alongside the `multi-agent-ingestion.md`
  and `detection-coverage.md` design docs, same "design-only, dated,
  cross-linked" format - explicit here that one section is *not*
  design-only, since it verifies a real, current fact).

## 2026-08-15 - Skills playbook: generalized templates + real proof they worked

- Added `skills-playbook/` (sibling to `.claude/`, `docs/`, `graph/` at
  repo root - deliberately discoverable, not buried) with a `README.md`
  and seven templates under `templates/`: `build-and-document.md`,
  `entity-case-file-doc.md`, `tiered-external-data-fetch.md`,
  `generate-diagrams.md`, `red-team-assessment.md`,
  `deferred-scope-design-doc.md`, `model-usage-tiering.md`. Six
  generalize this project's own existing skills (dropping ATT&CK/
  security-specific content behind `[PLACEHOLDER: ...]` markers); the
  seventh (`model-usage-tiering`) extracts a convention that had lived
  informally as a CLAUDE.md section (Haiku/Sonnet/Opus tiering by task
  risk) into its own reusable template, since it's a clean, fully
  generic pattern even though it was never a formal skill in this
  project.
- `skills-playbook/README.md` leads with philosophy, not a file list -
  five principles, each backed by a real, specifically-attributed
  example from this project's own history rather than a generic claim:
  - **Skills as quality disciplines, not just task shortcuts** - framing
    for why any of this exists.
  - **Separate generated from hand-authored content, visibly** - the
    `generate-diagrams` skill's byte-identical-on-rerun idempotency
    guarantee, verified for real (not just asserted) by running the
    generator twice and diffing.
  - **Document decisions at the moment they're made, not reconstructed
    later** - the 2026-08-13 reversed T1059.001/T1021.001 edge: caught
    only while sourcing unrelated new work, *after* the wrong edge had
    already been pushed to `origin/main`, and fixed with a new commit
    plus explicit correction notes in the affected case files rather
    than a silent rewrite.
  - **Defer scope deliberately, with a written trigger** - `ingestion/`
    remaining an empty, deliberately-gated placeholder since day one,
    per `scale-to-continuous-ingestion`'s trigger discipline.
  - **Never let output claim something is verified without it actually
    being verified** - two real instances: the fabricated
    `MANDIANT-2023-017` citation excluded from the schema-reference
    fixture only after two independent searches turned up nothing real
    (not taken on the word it was given), and the atomic-evtx dataset's
    byte-identical-across-tiers raw log files (its README's claimed
    filtering only actually touched a JSON export, not the raw files
    alongside it) - caught by diffing file sizes directly, not by
    trusting the README.
- Added a "How this project was built" section near the top of the root
  `README.md` (deliberately early - a differentiator worth surfacing,
  per the request), linking through to `skills-playbook/README.md`
  rather than duplicating its content, plus fixed the repository-
  structure block's `.claude/skills/` listing (it had drifted - missing
  `scalability-design`, added this session's `playbook-sync`) and added
  a `skills-playbook/` row.
- Updated CLAUDE.md's Architecture section (new `skills-playbook/`
  bullet) and Current status (new dated entry, this one).
- No code changes - documentation/template-only addition, confirmed by
  scope (only `skills-playbook/`, `README.md`, `CLAUDE.md`, and this
  file changed in this commit).

## 2026-08-15 - playbook-sync skill: keeps skills-playbook/ from going stale

- Added `.claude/skills/playbook-sync/SKILL.md` - the ongoing-discipline
  counterpart to the skills-playbook generalization pass above
  (different provenance: one was a one-time pass over six existing
  skills, this is a standing trigger for every future one, so it's a
  separate commit).
- Triggers on: a new skill created under `.claude/skills/`, or an
  existing skill's `SKILL.md` changing *meaningfully* (its trigger
  conditions or methodology) - explicitly not on typo fixes or wording
  polish, and explicitly not on routine use of an unchanged skill or on
  changes to files a skill merely produces (a new ADR, a new case file).
- What it does: generalizes the new/changed skill the same way the
  original six were generalized for `skills-playbook/templates/` -
  strip project-specific content, add `[PLACEHOLDER: ...]` markers,
  and explicitly preserve the underlying *reasoning* (and, where one
  exists, the real attributed example the original skill's methodology
  is tied to) rather than just the mechanical steps - then save/update
  the corresponding template file and keep
  `skills-playbook/README.md`'s template table from drifting from
  what's actually in `templates/`.
- What it explicitly does NOT do: force-generalize a skill that's
  genuinely too domain-specific to be reusable elsewhere - that judgment
  call gets noted explicitly (which skill, why it wasn't templated)
  rather than silently skipped or templated anyway just to keep the
  template count matching the skill count.
- Added a one-line cross-reference from
  `.claude/skills/build-and-document/SKILL.md` to this new skill, same
  pattern as its existing links to `red-team-assessment` and
  `scale-to-continuous-ingestion`.
- Updated CLAUDE.md: new `.claude/skills/playbook-sync/` bullet
  alongside the `skills-playbook/` bullet added in the previous commit,
  and fixed that bullet's forward reference now that this skill exists.
- No code changes - documentation/skill-only addition, confirmed by
  scope (only `.claude/skills/playbook-sync/`,
  `.claude/skills/build-and-document/SKILL.md`, CLAUDE.md, and this file
  changed in this commit).

## 2026-10-14 - Multi-hop chain retrieval (Phase 5)

- `query/retrieval.py` gains `get_chain_context()` + `format_chain_context()`:
  given an ordered chain of 2+ technique IDs, each gets its own one-hop
  context (reusing `get_technique_context()` - no duplicated validation
  or fact-extraction logic), and each consecutive pair is connected via
  a bounded BFS (`MAX_CHAIN_HOPS = 4`) over semantic edges
  (TEMPORALLY_PRECEDES/CAUSALLY_ENABLES) only, optionally group-filtered.
  Still zero LLM calls in retrieval - same grounding guarantee as the
  existing single-hop path, and an unreachable link is reported
  explicitly ("no semantic-edge path found within N hops"), never
  silently dropped, to close off the exact gap an LLM would be most
  tempted to fill from its own ATT&CK training knowledge.
- Refactored the previously-nested `edge_fact`/`matches_group` closures
  in `get_technique_context()` into module-level helpers
  (`_edge_fact`/`_matches_group`/`_edge_core_fields`), shared with the
  new multi-hop `_hop_fact()`/`_find_semantic_path()` - per this
  project's Code Review Standards (named helpers over inline closures).
- `query/ask.py`: `extract_technique_id()` (singular) is now a thin
  back-compat wrapper around new `extract_technique_ids()` (plural,
  returns every technique ID in the question, in order, deduplicated).
  `main()` routes to the chain path when 2+ IDs are found, the unchanged
  single-hop path otherwise. `api/main.py` still only calls the
  back-compat singular wrapper - the REST API doesn't expose the chain
  path yet, an explicit, documented follow-on, not an oversight.
- Verified for real, not just unit-tested: ran
  `python -m query.ask "T1566.001 then T1204.002 then T1059.001 for
  APT29"` against the live graph - correctly found the real 2-hop
  TEMPORALLY_PRECEDES -> CAUSALLY_ENABLES path. Also manually confirmed
  a direct 1-hop case, a 2-hop case, and a genuinely-unreachable pair
  (T1566.001 -> T1560.001 for APT29) all produce the right facts block.
- Added `tests/test_chain_retrieval.py` (8 tests, no LLM call, never
  skip): direct one-hop, two-hop, no-path, a 3-technique/2-link chain,
  a group filter making an otherwise-real edge unreachable (confirming
  the filter doesn't leak another group's path), the two `ValueError`
  cases (fewer than 2 IDs; an invalid technique ID), and that
  `format_chain_context()` never prints a fabricated hop for an
  unreachable link. Full existing suite re-run clean alongside it
  (23 passed, 7 skipped - same skip count as before, nothing newly
  broken).
- Wrote docs/decisions/008-multi-hop-chain-retrieval.md and appended a
  short dated update to docs/decisions/003-query-layer-scope.md pointing
  at it (003's own single-technique decision and reasoning are
  otherwise untouched - 008 extends it, doesn't replace it).
- Updated CLAUDE.md (`query/` architecture bullet, `tests/` bullet,
  Current status "Next" paragraph) and README.md (Repository structure's
  `query/`/`tests/` listings, Roadmap - new Phase 5 entry plus two
  Planned items: exposing the chain path through `api/main.py`, and
  multi-entity retrieval remaining a separate scope cut per ADR 003).

## 2026-10-14 - api/main.py exposes the multi-hop chain path too

Same-day follow-up to Phase 5 (multi-hop chain retrieval, above) - the
CLI got chain support first, closing the gap on the REST API right
after rather than leaving it as unbuilt follow-on work.

- `api/main.py`'s `/query` now uses `query/ask.py`'s
  `extract_technique_ids()` (plural) instead of the singular
  `extract_technique_id()`, routing 2+ technique IDs to
  `get_chain_context()`/`format_chain_context()` exactly like the CLI
  does - same code path, same grounding guarantee, reached over HTTP.
- `QueryResponse.technique_id: str` became `technique_ids: list[str]` to
  carry a chain's full ID list. A deliberate breaking change to the
  response shape - checked first that nothing documented (ADR 007,
  README's curl examples) pins the old singular field name, so there's
  no real external consumer to break.
- Didn't re-trigger a `red-team-assessment` LLM-lens pass: this reuses
  `rag.answer()` and its deterministic grounding guards (docs/decisions/
  005) completely unchanged - no new prompt-construction logic, just the
  same guarded call reached through a different entry point, same
  reasoning CLAUDE.md already used for why the Docker/API work didn't
  need a fresh web-lens pass.
- Added `tests/test_api.py` (9 tests, FastAPI `TestClient`, no LLM call,
  never skip) - this closes a real, previously-noted gap: there were no
  committed API tests before this commit, only documented manual
  `curl` verification. Covers `/health`, `/techniques`, single-hop
  `/query`, chain `/query`, the no-path-found case, and the 400/404/422
  error paths.
- Added `httpx>=0.27` to requirements.txt (FastAPI's `TestClient`
  dependency) - ran `pip-audit` against it per the `red-team-assessment`
  code lens's "requirements.txt gains a dependency" trigger: no known
  vulnerabilities.
- Verified for real: `TestClient` calls against the live app for both
  `/query` paths plus `/health`, confirmed response bodies match the
  CLI's equivalent output; full suite re-run clean (32 passed, 7 skipped
  - same skip count as before `test_api.py` was added, 9 new tests all
  passing, nothing broken).
- Updated docs/decisions/008, CLAUDE.md (`api/` and `query/` bullets,
  `tests/` count), and README.md (Phase 5 Roadmap entry, repo structure's
  `api/`/`tests/` listings, removed the now-stale Planned item for this).

## 2026-10-26 - Consolidation after senior-security-engineer review

Correction pass only, on branch `claude/consolidate-security-review`,
one commit per step. No new features, data sources, providers or
edges. The review's verdict was that the project's claims outran what
it does; each step below was reproduced before it was fixed.

- **Guard** (`query/rag.py`): four probes passed `_check_no_ungrounded_
  edges()` - fabricated confidence, wrong group, passive voice, and an
  edge excused by a nearby "not documented". Added as failing tests
  through `answer()` first, then fixed: attributes checked against the
  stored facts, passive voice and all tenses parsed, quoted-refusal skip
  narrowed. ADR 005 gets a dated amendment and a Known limitations
  section; its 2026-08-14 heading ("closes the gap") is left as the
  record of the overclaim.
- **Chains** (`query/retrieval.py`): unfiltered `T1021.001 -> T1003.002`
  returned APT28/APT29/APT28 hops. Paths are now single-group, listed
  per group, and flagged when they join incidents. New `incident_id`
  edge field. ADR 009.
- **Cross-group comparisons removed**: never read by any query path,
  and their edges did not survive the audit. ADR 006 superseded.
- **Edge audit**: all 17 edges re-checked against primary sources
  fetched today. 5 kept (each now with `source_url`, `source_date`,
  verbatim `quote`, `incident_id`), 12 removed with reasons in
  docs/edge-audit.md: 2 true by definition, 10 unsupported (a 2015
  report credited with 2016 malware; a 2022 phishing report labelled
  SolarWinds; an Andariel advisory credited to Lazarus; co-citation
  presented as sequence). One edge re-sourced (PowerDuke). ADR 010.
  Quotes came through a summarising fetch tool and still need a
  by-hand spot check.
- **Dead code removed**: `KimiProvider` stub, `ask.extract_technique_id()`,
  `render_graph.STRUCTURAL_EDGE_TYPES` (grep + vulture: no callers).
  ADR 004 amendment; its class diagram also wrongly showed
  `ClaudeProvider` as live-tested - corrected.
- **Docs**: README rewritten around what the graph does and a "What
  this does NOT do" section; "detection coverage gaps" and the
  Navigator comparison table removed. CLAUDE.md rewritten as a
  current-state snapshot with an "Adding or changing an edge"
  procedure and a Testing section. New docs/OWNERSHIP.md. Dated
  entry in docs/security-assessment.md (Findings 5-7). Case files get
  dated audit notes rather than a prose rewrite.
- Graph: 26 nodes, 59 edges (was 71). The rebuild also picked up an
  upstream MITRE wording change in some technique descriptions and
  tactic lists (e.g. `stealth` on T1078).
- Tests: 45 passed, 7 skipped (live-LLM and EVTX files, no key or logs
  here), 0 failed, run before every commit.
- Not done: live-model re-run of the adversarial cases; by-hand quote
  spot check; `skills-playbook/` not re-synced for the two skill edits
  (attack-pattern-doc's quote rule, build-and-document's edge
  checklist) - run playbook-sync if those templates matter.
- Next: owner explains the project closed-book from docs/OWNERSHIP.md.
  Not more building.

## 2026-11-07 - ARTEX Phase 1 assessed for the graph; nothing added

- Owner asked for the Phase 1 (credential sourcing) post of their
  agentic-attack blog series to be recorded in the repos. Checked
  against this repo's rules (CLAUDE.md, "Adding or changing an edge"):
  Microsoft's 2026-11-05 post narrates GitHub secret search followed by
  Key Vault exfiltration in five minutes, which is the kind of ordered
  sentence an edge needs, but for an unnamed actor using ARTEX, not a
  seed group, and over techniques (T1593.003, T1078.004, T1555.006) that
  are not in the 13-technique seed set.
- No edge, group, technique or data source added; parked as a decision
  in docs/edge-audit.md "Open for Venu". The rules and the claim check
  for the post live in detection_As_Code (B4-B7, H1).
- Graph unchanged: 26 nodes, 59 edges. Tests: 45 passed, 7 skipped
  (live-LLM and EVTX), 0 failed.

## 2026-11-07 - ARTEX Phase 2 (recon) assessed for the graph; nothing added

- Owner asked for the Phase 2 post of their agentic-attack blog series to
  be recorded in the repos. Checked against this repo's rules (CLAUDE.md,
  "Adding or changing an edge"): the Wiz post (2026-10-22) narrates source
  maps, config and Swagger downloads followed by internal API route calls
  "minutes" later, but for an actor that "overlaps" with Microsoft's
  Storm-0940, not APT29, APT28 or Lazarus Group, and over techniques
  (T1594, T1595, T1580) that are not in the 13-technique seed set.
- No edge, group, technique or data source added; parked with the Phase 1
  decision in docs/edge-audit.md "Open for Venu". The rules and the claim
  check live in detection_As_Code (D1-D4,
  docs/threats/artex-phase2-recon.md).
- Graph unchanged: 26 nodes, 59 edges. Tests not rerun (no code or data
  changed; docs only).

## 2026-11-07 - ARTEX Phase 3 (identity) assessed for the graph; nothing added

- Owner asked for the Phase 3 post of their agentic-attack blog series to
  be recorded in the repos. Checked against this repo's rules (CLAUDE.md,
  "Adding or changing an edge"): Wiz (2026-10-22) lists the actor's
  identity steps (password spraying of Okta and Entra ID, OAuth callback
  and `state` tampering, unsigned JWTs, account-recovery abuse, SSO and
  Microsoft 365 probing) as a playbook, without narrating one before
  another; Microsoft's Storm-0940 report gives spray volumes, no order.
  The actor only "overlaps" with Storm-0940, not APT29, APT28 or Lazarus
  Group, and the techniques are not in the 13-technique seed set.
- No edge, group, technique or data source added; parked with the Phase 1
  and 2 decisions in docs/edge-audit.md "Open for Venu". The rules and the
  claim check live in detection_As_Code (B8-B13,
  docs/threats/artex-phase3-identity.md).
- Graph unchanged: 26 nodes, 59 edges. Tests not rerun (no code or data
  changed; docs only).

## 2026-11-07 - Docs pass after the ARTEX assessments

- Checked against `main` at fcc27ce (PRs #5 to #7 merged). Docs only.
- README "Known limitations" and CLAUDE.md "Current status" now say that
  ARTEX Phases 1 to 3 were assessed and added no edge, and point to
  docs/edge-audit.md for the open non-seed-actor decision. Edge and node
  counts unchanged (5 semantic edges, 26 nodes, 59 edges).
- Not done: no Phase 4 (foothold) assessment exists in this repo;
  detection_As_Code has Phase 4 rules (E1-E6, E8, E9). Writing one needs
  the Phase 4 sources read against the edge rules, so it is left for the
  owner rather than asserted here.
- Tests: 45 passed, 7 skipped, 0 failed.

## 2026-11-26 - Consolidation fixes from the 2026-10-23 status list

- Checked against `main` at b2bfc4d. Owner asked to fix what is broken
  or stale, with no new features, before an open-book review.
- Already done on `main` (by the 2026-10-26 consolidation), so not
  changed: README no longer describes `ingestion/` or lists "add CI"
  as planned; README's repository structure already listed `api/` and
  `skills-playbook/`. The committed graph JSON matched a fresh rebuild
  from today's STIX bundle (sha256 f92e8ec8...), so it was not stale.
- Fixed: CI cached the STIX bundle under a fixed key, so it never
  picked up a new ATT&CK release. The key is now the upstream file's
  ETag (HEAD request), and CI warns when the rebuild differs from the
  committed JSON. Not run on GitHub yet; the ETag command was run here.
- Fixed: stale `ingestion/` placeholder wording in
  docs/future/multi-agent-ingestion.md (also its "16 edges") and
  skills-playbook/README.md. README's structure gained Dockerfile,
  docker-compose.yml, `data/`, `.github/workflows/`.
- Added (agreed in the 2026-10 planning review, scoped by the owner for
  this pass): `schema_version: 1` in both exported JSON files, checked
  by `query/graph_loader.py` (ADR 002 update, tests/test_graph_export.py);
  docs/provenance.md, written from the code and the audit; Jev
  (TypeSafe AI) listed as an unevaluated candidate in
  docs/future/multi-agent-ingestion.md.
- Graph unchanged: 26 nodes, 59 edges. Tests: 50 passed, 7 skipped,
  0 failed.

## 2026-12-01 - Two edges added from new group-attributed reports

- Owner asked for more reports that name APT29, APT28 or Lazarus Group,
  then approved two edges from a shortlist of seven sources
  (docs/edge-audit.md, "Additions, 2026-12-01").
- Added: APT29 `T1204.002 -> T1547.001` (Mandiant Trello, 0.8) and
  Lazarus Group `T1204.002 -> T1078` (Kaspersky ThreatNeedle, 0.55),
  both TEMPORALLY_PRECEDES. Lazarus Group had no semantic edge since
  the 2026-10-26 audit.
- Rejected with reasons in the audit file: APT29 Domain Admin edge
  (T1649, not T1078), CISA AA25-141A, Microsoft GooseEgg, two more
  ThreatNeedle edges; AA23-347A and ESET's 2022 Lazarus post could not
  be fetched.
- Rebuilt from today's STIX bundle: structural graph unchanged (26
  nodes, 54 edges); combined graph 61 edges. Diagrams and the
  visualization regenerated. Tests: 50 passed, 7 skipped, 0 failed.
