# Message protocol (BAND room)

Every message starts with a tag line. Keep the body to five lines or fewer.

```
[TAG] Sx from:SEAT to:SEAT
key: value
...
```

| Tag | From → To | Required fields |
|---|---|---|
| TASK | LEAD → any | stage, goal, criteria (ids), files |
| TESTS_READY | VERIFIER → LEAD | stage, tests_per_criterion |
| BUILT | BUILDER → VERIFIER | stage, files_changed, summary |
| BUG | VERIFIER → BUILDER | stage, test, criterion, expected, actual, loop n/3 |
| PASS | VERIFIER → CRITIC, LEAD | stage, tests_passed, cumulative_passed, duration |
| TEST_FIX | VERIFIER → LEAD | test, reason |
| FAULT_AUDIT | CRITIC → VERIFIER | stage, branch, faults_planted |
| WEAK_TESTS | CRITIC → VERIFIER | stage, missed_fault_types |
| APPROVE / REJECT | CRITIC → LEAD, BUILDER | stage, reasons (file:line) |
| ESCALATE | LEAD → room | stage, what failed, decision |
| DONE | LEAD → room | report path, final metrics |

### Example
```
[BUG] S2 from:VERIFIER to:BUILDER
test: tests/S2/test_cancel.py::test_cancel_twice
criterion: S2.4
expected: 409 Conflict
actual: 200 OK
loop: 1/3
```
