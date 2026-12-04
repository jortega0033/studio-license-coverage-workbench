# Studio License Coverage Workbench

Small creative studio asset usage rule comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8873/ in Chrome.

    python -m studio_license_coverage_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline symbolic coverage engine for explicit usage rules, conflicts and reproducible counterexamples. Extend it to richer condition dimensions, archived revisions and comparison bundles.

**Score.** Count wrong effect, source-rule or conflict classifications against direct enumeration on independent scenarios. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Compile exact asset usage coverage and show conflict witnesses. Match exact statuses and rule IDs on all points of 240 independent small rule sets. The worked case finds the day-five conflict. | 81 | [#1](https://github.com/jortega0033/studio-license-coverage-workbench/issues/1) |
| 2 | Negated and grouped selectors. Sixty original selector families match direct enumeration. | 89 | [#9](https://github.com/jortega0033/studio-license-coverage-workbench/issues/9) |
| 3 | Change impact across revisions. Eighty revised rule sets emit verified changed points. | 87 | [#10](https://github.com/jortega0033/studio-license-coverage-workbench/issues/10) |
| 4 | Larger product catalogs. Fifty expanded compiled diagrams preserve exact provenance. | 92 | [#11](https://github.com/jortega0033/studio-license-coverage-workbench/issues/11) |
| 5 | Rule source packaging. Seventy imported fixture bundles preserve keys and precedence. | 86 | [#12](https://github.com/jortega0033/studio-license-coverage-workbench/issues/12) |
| 6 | Studio comparison exports. Thirty saved coverage reports reproduce every classified sample and witness. | 91 | [#13](https://github.com/jortega0033/studio-license-coverage-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 526 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/studio-license-coverage-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
