# ai-quality-gate

English | [中文](README.zh-CN.md)

A repository quality gate that runs on pull requests. It extracts rules from requirement and design documents, traces
each rule to the code that implements it and the tests that cover it, and checks the test evidence (does a test assert
the rule, does it cover the boundary values, is it at the right test level, does it run on pull requests) and the
hygiene of CI. **What code can decide is never left to a model; any verdict that can block a merge needs deterministic
evidence.**

- **Report:** a fixed structure ([mock](./mock-report-summary.md)); every number can be recomputed from the ledger.
- **Gate:** only execution evidence (E), code evidence (S) and model-proposed, code-verified evidence (V) can block.
  Model-only judgments (M) are advice. The gate only stops findings that are new against the baseline, touch a changed
  file and are not suppressed.
- **Stability:** a content-addressed verdict cache per item, so the same inputs always give the same verdict.
- **Placement:** suggests moving a check down to a unit test only when it finds a seam in the code.
- **Optional execution evidence:** rule-targeted mutants (extreme value, limit ±1, flipped boundary) run against the
  linked tests; with a diff, only the changed rules are mutated.
- **Diff-level impact analysis:** flags a changed rule implementation that no adequate test guards, and numbers that
  disagree between code and documents (both directions), and lists the tests to run first.
- **Explicit traceability:** verified links become `// covers REQ-07` patches; rules without tests get pending tests
  and a boundary-value table.
- **Shift left to coding time:** an MCP server and a Claude Code hook tell a coding agent which rules a file must keep
  while it edits ([`agent/`](agent/README.md)).
- **Cost:** verdict cache, adaptive voting, prompt caching, per-stage vote counts, and baseline runs on the Batch API
  (half price).

## Usage (GitHub Action)

```yaml
# .github/workflows/quality-gate.yml (full example in examples/quality-gate.yml)
on: { pull_request: {}, push: { branches: [main] } }
permissions: { contents: read, pull-requests: write }
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
      - uses: Mira190/ai-quality-gate@v0
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          enforce: 'false'   # roll out gradually: report only first, then set 'true'
```

Configuration lives in `.quality-gate.yml` (example in [examples/.quality-gate.yml](examples/.quality-gate.yml)):
`fail_on`, which evidence levels may block, the critical-term list, execution commands, and suppressions with an expiry.
On a pull request the gate reads this file from the target branch, so a change cannot add a suppression for its own
finding or loosen the gate that judges it; edits to it take effect after merge.

To produce a report for any repository without gating, use `.github/workflows/repo-health.yml` (workflow_dispatch), or
run it locally:

```bash
node scripts/repo-report.js --repo https://github.com/owner/name --out out
```

Outputs: `report.md`, `report-details.md`, `ledger.json`, `gate.json`, `results.sarif`, `comment.md`,
`baseline.json`, `affected.json`, `construct.patch`, `construct.json`.

## Operations: let the data make the gate stricter or looser

```bash
# action rate per check (needs full git history and the history folder the action saves) → suggested gate.probation
node scripts/usefulness.js --history .quality-gate-state/history --repo .
```

```bash
# calibrate the vote threshold against a gold ledger (Learn then Test) → suggested gate.min_agreement
node scripts/calibrate.js gold/ledger.json run1/ledger.json run2/ledger.json --target 0.9 --delta 0.1
```

## Documents (in Chinese)

- [docs/research-v2.md](docs/research-v2.md): v0.2 research and design (precision, stability, the runtime limits of
  Placement, unknown unknowns)
- [docs/pipeline-design.md](docs/pipeline-design.md): the pipeline stages and v1 measurements
- [docs/research.md](docs/research.md): v1 related work

## Tests

```bash
npm test
```

Golden test: the report for the fixture repository must equal the mock word for word (model replies are replayed from
a cassette).
