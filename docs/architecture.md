# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `studio_license_coverage_workbench/server.py` | SC-01 | Loopback entry point and static resource allowlist. |
| `studio_license_coverage_workbench/contracts.py` | SC-01 | Define rule selectors and exact date ranges. |
| `studio_license_coverage_workbench/partition.py` | SC-02 | Partition dates and selector masks. |
| `studio_license_coverage_workbench/graph.py` | SC-03 | Compile exact coverage and conflict witnesses. |
| `studio_license_coverage_workbench/oracle.py` | SC-04 | Compare a direct rule matrix. |
| `studio_license_coverage_workbench/browser.py` | SC-05 | Build rule coverage and conflict review. |
| `studio_license_coverage_workbench/verification.py` | SC-06 | Connect offline coverage replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
