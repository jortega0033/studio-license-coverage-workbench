# Studio License Coverage Workbench

Phase 1 of [the program](https://github.com/jortega0033/studio-license-coverage-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Check a stated usage against the entered rules | Evaluate exact date and dimension coverage | The B web result changes on days four through six |
| Find gaps and contradictions | Show one witness and the winning rule IDs | The day-five witness names R2 and R3 |
| Share what was checked offline | Save and export the input revision and finding | The reopened export gives the same witness |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable inputs and exact results. Exports retain the source revision.

Phase 1 evaluates user-entered fictional rules over up to 40 asset keys, 12 regions, eight channels, 120 date cuts and 1,000 rules. It labels the effect of those inputs.

### Core method

1. Use finite asset, region and channel keys plus integer calendar days with half-open ranges. Validate unknown dimension keys and reversed dates. Sort endpoint cuts and split only at declared boundaries. A rule has a finite selector on each axis, one priority and an allow or deny value.
2. Compile a decision graph in fixed axis order. Carry candidate rule bitsets through selector branches. At each terminal choose the highest priority and detect opposing effects at that level. Store winning rule IDs and a status of allowed, denied, conflict or uncovered.
3. Intern equal branch maps and equal terminal records by canonical keys. Merge only when effect and source evidence agree. Return one concrete point as a witness per conflict or coverage difference. Verify it by scanning the original rules on that point.
4. Use a separate direct evaluator to enumerate every point in small finite cases. On the pinned large fixture compare seeded spot checks and every conflict witness and report the graph size.

### Data contracts

- Rule has stable ID, finite selectors, integer dates, priority and effect. Query has one key per axis and a day.
- Result is a canonical classification, ordered highest-priority rule IDs, a point witness if needed and the source revision.

### Local workflow and failure boundaries

Open the three-rule fixture, inspect day five in region B and export the exact conflict evidence. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. R1 allows web in regions A and B on [0,10) at rank one. R2 denies B on [4,6) at rank two. R3 allows B on [5,7) at rank two. For B, day four is denied, day five conflicts, day six is allowed and day ten is uncovered.
2. R2 and R3 have the same top rank on day five. The conflict lists both keys and picks that B web day as a witness.
3. Swapping rule rows keeps the same ordered evidence and classification.
4. For SC-Large generate IDs 0 through 999. Rule i selects asset i modulo 40, channel floor(i/7) modulo 8, region (3i plus floor(i/40)) modulo 12, and all regions when i is divisible by five. The start is i modulo 119 and the end is the lesser of 119 and start plus one plus i modulo nine. Priority is i modulo seven. Even IDs allow and odd IDs deny.

Match exact statuses and rule IDs on all points of 240 independent small rule sets. The worked case finds the day-five conflict.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/studio-license-coverage-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact statuses and rule IDs on all points of 240 independent small rule sets. The worked case finds the day-five conflict.
2. Verify every returned witness by scanning the original rules. Rule reorder preserves the exact result.
3. Complete the pinned 1,000-rule CPU fixture within 90 seconds on recorded hardware. Offline Chrome must reopen the saved coverage and export the same examples and IDs.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 SC-01 Define rule selectors and exact date ranges | The current scaffold | 13 |
| 2 | #3 SC-02 Partition dates and selector masks | #2 SC-01 | 13 |
| 3 | #4 SC-03 Compile exact coverage and conflict witnesses | #3 SC-02 | 16 |
| 4 | #5 SC-04 Compare a direct rule matrix | #2 SC-01 | 13 |
| 5 | #6 SC-05 Build rule coverage and conflict review | #4 SC-03 | 13 |
| 6 | #7 SC-06 Connect offline coverage replay and export | #5 SC-04, #6 SC-05 | 13 |

Freeze inputs in SC-01. The engine follows SC-02 and SC-03. Reference work in SC-04 can start after input format is fixed. The browser and verification tickets bring the results together.
