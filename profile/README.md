# AITB — Assurance Instrument Test Bench

An assurance bench, not a standards body. It issues no conformance verdicts and claims no trademark.

AITB builds small, deterministic instruments that answer one narrow question about a published benchmark result: **can this number be re-verified, and was the artefact altered after the fact?** Nothing here measures model capability, task quality, or contamination.

## Instruments

| Instrument | Question it answers | Control result |
|---|---|---|
| `gold_grader_selfcheck` | Does the grader pass its own gold answers? | negative control `FAIL 4/10` (exit 1), positive control `PASS 10/10` (exit 0) |
| `result_attest` | Was this result directory changed after it was reported? | clean → PASS, one-byte tamper → FAIL, deleted file → FAIL (`ATTEST: OK`) |
| `link_attest` | Is a cited source gone, or merely refusing scripts? | `ok / antibot / dead / mismatch` classified offline (`LINKATTEST: OK`) |

Each instrument ships its own control set and runs with a single command, no network, no third-party dependencies, Python 3.10+.

A checker that cannot fail is not a check — every instrument is published with the negative control that must fail.

## Where the instruments run

Three of them are proposed upstream to [AISBench/benchmark](https://github.com/AISBench/benchmark/pull/742) as `tools/attestation/`, in response to two findings from published benchmark audits:

- gold answers failing their own graders: 4 of 113 in DeepSWE, 3 of 731 in SWE-bench Pro, 6 of 89 in Terminal-Bench 2.1 (June Kim, *How to Audit a Benchmark*, 2026);
- most benchmarks shipping no runnable replication script: 17 of 24 (BetterBench, NeurIPS 2024).

## Scope

Covered: reproducibility and tamper-evidence of a reported result.

Not covered: task quality, data contamination, model capability, rankings, scoring schemes. The attestation timestamp is local wall-clock, not a trusted external timestamp — tamper-evident yes, non-repudiation no.

## Repositories

- [`aitb-bench`](https://github.com/AITB-Bench/aitb-bench) — the bench itself: instruments, evidence, tooling.

## Contributing

Open an issue with the question you want to make mechanically checkable. Proposals are welcome in proportion to whether a failing control can be written for them.

---

<sub>AITB — Assurance Instrument Test Bench. Instruments only; no verdicts, no marks, no certification.</sub>
