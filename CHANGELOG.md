# Changelog

## Unreleased

## 0.3.13 (2026-12-07)

### Privacy note
- PRIVACY.md: states what the server keeps (web server logs only), the log retention, and a contact address.

## 0.3.12 (2026-11-10)

### Validation works out of the box
- **Workflow validation is now on by default** (`enableWorkflowValidation` defaults to `true`; the hooks treat an unset option as on). Set it to `false` to opt out. The README calls this out in the intro, the privacy note and the validation section. The eval harness now passes `false` explicitly when `EVAL_ENABLE_PLUGIN_WORKFLOW_VALIDATION=0`.
- The workflow build instructions injected when recall is skipped now only go out in n8n projects (n8n codebase or consumer). With validation on by default they would otherwise be added to every prompt in every project.
- `validatorCloudUrl` now defaults to the hosted validator (`https://n8nhindsight.applikuapp.com/public/validate-workflow`). Before, the default was empty, so with no local `n8n-mcp` install every validation call failed with "validator_mode=default found neither local validator nor validator_cloud_url". A fresh install with `enableWorkflowValidation` on now validates against the cloud with no further config. A local `n8n-mcp` install still takes precedence in `default` mode.
- README: the local-only escape hatch now names the `validatorMode` plugin option. It previously named `EVAL_PLUGIN_VALIDATOR_MODE`, which only the eval harness reads.

## 0.3.11 (2026-06-25)

### Build-layer injection + gotcha design gate (the benchmarked plugin)
- **Curated node caveats** — injects per-node deprecation/limit warnings read generically from `nodes.db`, so the model designs around documented node constraints before writing the workflow.
- **Multi-output wiring + output ordering** — for nodes the model actually used, injects the node's output structure and ordering so multi-output nodes (IF, Switch, etc.) are wired correctly.
- **Reversed-loop soft-fail** — a schema-valid but structurally broken loop (reversed wiring) is now soft-failed so the validator forces a fix instead of passing it through.
- **Gotcha design gate ON by default** — new `gotchaDesignGate` option (default `true`, replacing `workflowValidationBudgetMode`): injects a hardened "design-around-known-bugs" directive that reconciles every node flagged with a known `[OPEN]`/`[CLOSED·not_planned]` bug against its documented workaround. This is the **ship default** the published benchmark measures.

## 0.3.10 (2026-06-16)

### Node-detection precision (general FP rules) + corpus re-tag
- General false-positive rules in the canonical node detector (`hooks/lib/node_lookup.py`), replacing per-word patches: **R1** suppresses a fuzzy match whose source word is a real English word (`custom→customer`, `extract→extruct`, `table→teable`) — genuine typos still correct, and a node name spelled with separators (`Rabbit MQ → rabbitmq`) is kept; **R2** demotes an exact match to a *third-party* node whose key is an English word (`consolidate`/`reply`/`search`), requiring an explicit `<name> node` reference. First-party (`nodes-base` + `nodes-langchain`, incl. agent/chat/openai) always match bare.
- Ships a lazy-loaded English-word oracle (`node_lookup_words.txt.gz`) plus a small in-code tech-vocabulary supplement (`async`/`loops`/`inbox`/`utils`/…). Loaded only when an R1/R2 check fires.
- The entire GitHub issue/PR corpus (~5.5k items) was re-retained with this detector, so `node:<tag>` gotcha recall is clean across the board.
- Tier-2 semantic recall now gates on the **gotcha-only** count: it fires when a detected node has zero known gotchas (restoring community how-to coverage) and is skipped when the node already has high-engagement bugs.
- Removed the transition-era untagged gotcha fallback (corpus is now fully tagged; the Tier-2 gate covers zero-gotcha nodes).
- Retry diagnostics route through the per-user `NK_DEBUG_LOG` (was a hardcoded `/tmp` path).

## 0.3.9 (2026-06-15)

### Version-aware bug surfacing (node-tagged gotcha recall)
- GitHub issues/PRs are now tagged `node:<community_tag>` at ingest by a single canonical detector (`hooks/lib/node_lookup.py`), vendored byte-identically into the ingest repo and guarded by a cross-repo hash-parity test — the tag the ingest side writes is exactly the tag recall queries.
- Tagging is gated by **engagement** (`reactions + comments*4`, floor 5), not a hand-curated bug list: high-signal issues earn their node tag; low-engagement noise does not.
- `do_gotcha_recall` queries `node:<tag>` with `tags_match: all_strict` (excludes untagged cross-node noise) and folds the user's task keywords into the query, so dense nodes surface bugs relevant to *this* task. Results dedup by source issue.
- Two-layer progressive disclosure in `auto-recall.sh`: Tier 1 (node-filtered gotcha + node specs, always) → Tier 2 (broad semantic, conditional — fires only when the detected node has **zero** known gotchas, restoring how-to coverage without flooding well-covered nodes with community noise).
- **Mental models removed** — node-tagged + engagement-ranked gotcha recall replaces the curated bug catalogs (and their staleness/maintenance burden).

### Surgical-edit repair mode (now the default)
- New `workflowEditStyle` option (`rewrite` | `surgical`). In surgical mode, INVALID validator feedback instructs the model to patch only the failing nodes via a scripted JSON edit and a `!!DRAFT!!` draft marker, instead of regenerating the whole file — cutting output tokens on large-workflow repair rounds by ~99% per fix.
- The validation hook skips files whose first line is `!!DRAFT!!` (work-in-progress drafts): no validation, no budget charge, in all modes.
- `workflowEditStyle` now defaults to `surgical` and `workflowValidationBudgetMode` defaults to `adaptive`, validated by a full 128-prompt A+B+C run (plugin 84.4% vs MCP 80.5% validated, -24% cost, -31% input tokens). Set `rewrite`/`static` to restore the previous behavior.
- Adaptive validation budget: only stagnant repair rounds spend budget — rounds that reduce the error count are free (hard ceiling of 3x max-calls).
- Stagnation failover: after two consecutive non-improving surgical rounds, feedback flips to one-full-rewrite guidance; errors without resolvable patch targets get node-level rewrite hints.
- Bash-triggered validation: removing the draft marker by any means now triggers validation via content-hash tracking — the Edit-tool recipe is a suggestion, not a requirement.
- Stop-hook safety net: a session can no longer end with an unvalidated draft pending (capped at 2 nudges, fail-open).

### LLM judge for eval results (`scripts/eval/judge_results.py`)
- Post-hoc Opus judge scoring every eval result on intent fit and gotcha
  coverage — two dimensions schema validation cannot measure.
- Blinded (no condition/model provenance), fail-closed, verdicts cached as
  `.judge.json`; per-prompt checklist upgrade via `judge_criteria.jsonl`.
- Judge sessions run in an isolated scratch config (no plugins/hooks/MCP)
  with credentials symlinked, never copied.

## 0.3.8 (2026-06-11)

### Validator warnings, smarter context injection, multi-node gotcha recall
- Validator warnings now reach the model: a deduped, capped warnings block renders in both VALID and INVALID feedback (previously computed everywhere, shown nowhere).
- Validator budget counter in feedback ("X of Y calls used") with guidance to batch fixes into one re-write instead of thrashing.
- Node-spec injection on validation errors is deterministic and announced: error nodes ordered by error count, with an explicit "(+N more node schemas omitted)" marker instead of silent arbitrary drops.
- Node detection noise fixes: the bare words "n8n" and "workflow" no longer match the n8n meta-node or Workflow Trigger; event phrasing ("added", "created", "updated"…) upgrades a service to its trigger variant only within the same clause, so action targets stay action nodes.
- Gotcha recall covers all detected node types (round-robin, capped), so the first-detected node can no longer hide other nodes' known bugs.
- Hook resilience: a timed-out semantic recall no longer discards gotcha/node-spec results; malformed recall responses degrade to no-results instead of suppressing the entire injection; hook timeouts raised.
- Local validator suppresses false positives on dynamically loaded option lists and expression values.
- The deep-search skill is now model-invocable and teaches validation-budget discipline.
- Eval harness: per-run isolated config dirs, optional transcript preservation, targeted prompt selection, validator call-count reporting.
- State and debug log moved from /tmp to ~/.cache/n8n-knowledge (0700 dir, 0600 log). Set N8N_KNOWLEDGE_RUNTIME_DIR to override. Old /tmp files are no longer read; delete them manually if present.

## 0.3.7 (2026-06-11)

### Plugin-side validator enrichment & deterministic scoring
- Validator preflight guard with scoring parity: fails closed on cloud/local validator mismatch (both engines must be verifiably equivalent).
- Plugin-side validator enrichment: validator node-spec injection decorates results with resource-locator and IF-filter hints for structured patch targeting.
- Deterministic gotcha scorer: scoring now produces consistent results across plugin-vs-MCP delta annotations, enabling reliable fail-closed validation in mixed-mode environments.
- Logical nodes-table content hash for interpreter-independent serialization: workflow validator state now uses content-addressable hashing instead of binary layout, so plugin and MCP validators agree on structural equivalence.
- Allow mixed validator modes when engines are verifiably equivalent: plugin and MCP validators can coexist and cross-verify if both produce identical node specs and execution signatures.

### Validator result refinement
- Validator results now include delta annotations showing plugin-vs-MCP differences for forensic verification.
- Results summarizer highlights equivalence or divergence with confidence scoring for each delta.

## 0.3.6 (2026-06-10)

### Validator node-spec injection & resource-locator hints
- Validator now injects node-spec data on INVALID results: when workflow validation catches an error, the validator populates the relevant node's resource-locator fields and IF-filter hints to enable structured patch targeting.
- Resource-locator and IF-filter hints in validator spec injection: error results include enough metadata to guide Claude on which node property to fix and what values are allowed.
- Plugin-side validator framework: establishes the pattern for validator enrichment and preflight validation before MCP/cloud execution.

## 0.3.5

### Backstop recall (mid-turn context injection)
- New `PostToolUse` hook refreshes n8n knowledge-base context **during** an agentic session — after `Edit`/`Write`/`Task`, not just on the user's prompt. Gated, deduped by topic, and capped per session (`backstopRecallCap`, default 4).
- New `PreToolUse`-on-`Task` hook can prepend context into a subagent's prompt. **⚠️ WORK IN PROGRESS — UNTESTED. Ships dormant and disabled** (`enableSubagentInjection=false`). The `updatedInput` mechanism it relies on has not been verified at runtime; do not enable it until a future release confirms it works.
- Smart query windowing keeps the recall query under Hindsight's 500-token cap and anchors it on the first not-yet-recalled keyword, so successive tool calls surface new topics.
- New config: `enableBackstopRecall`, `backstopRecallCap`, `backstopRecallMaxTokens` (default 8000), `backstopRecallBudget` (default `high`), `enableSubagentInjection`.
- All recall consumers (auto-recall hook, backstop, manual skill) now share one rendering path via `recall-cli.sh`; the manual recall skill now returns the same first-class `<result>` format with source metadata.
- `triggerKeywords` is now configurable with a `DEFAULTS` sentinel (extend, replace, or reset the broad-keyword list).
- Hooks never block a tool call: any failure exits cleanly with no injection.

### GitHub issue state
- Every GitHub result is now prefixed with its canonical state — `[OPEN]`, `[CLOSED·completed·DATE]`, `[CLOSED·not_planned·DATE]`, `[CLOSED·duplicate]` — derived from raw `state`/`state_reason`/`closed_at`. Observations inherit the state from their primary source fact.
- Header guidance clarifies state semantics (closed·completed ≈ usually fixed; closed·not_planned ≈ won't be fixed by upgrading) and that versions in result text are the reporter's environment, not the fixed-in version — verify live state before designing around an item.
- Removed the over-asserting legacy phrase "fixed — update n8n for the fix"; `closed·completed` no longer implies a release fix exists (it can be a resolved/duplicate/not-a-bug closure).
- Reconciled the stale-vs-completed contradiction: a `closed·completed` issue carrying a `Stale` label is now framed honestly ("likely auto-closed/abandoned, not necessarily fixed; verify") instead of the contradictory "stale — no resolution".

## 0.3.3
- Source-aware observation scoring: synthesized observations score from their primary source fact's engagement (instead of empty own-metadata), with a raw≥synthesis tie-break.
- Results wrapped in `<result>` tags with a `kind="synthesis|post"` label and a verify-against-sources note.
- Recall requests include `source_facts`; observations surface their cited source post's engagement and URL.
