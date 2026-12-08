# FACTORY.md — Aroma Dark Factory

A reusable, four-seat software factory that runs inside one BAND room.
A human dispatches **one message** (the task brief). After that, no human
touches the code until the factory posts its final report.

> Rule zero: no human writes application code. Humans only write the brief,
> watch the room, and record the demo.

---

## 1. Seats

| Seat | Role | May write code? | May run tests? | May accept a stage? |
|---|---|---|---|---|
| **LEAD** | Plans, splits work into stages, assigns tasks, writes the final report | No | No | No (only opens/closes stages after Verifier + Critic sign) |
| **BUILDER** | Writes all application code | Yes (app code only) | No | No |
| **VERIFIER** | Writes tests from the spec **before** seeing the code; runs them | Yes (tests only) | **Yes — the only seat** | Signs "PASS" |
| **CRITIC** | Reviews diffs for bugs, security, spec drift; plants faults to audit the Verifier | No (except fault branches) | No | Signs "APPROVE" |

Separation of duties: **no seat grades its own work.**
Builder never tests. Verifier never fixes app code. Critic never merges.

Mandates for each seat live in `mandates/`. They are generic: point the
same factory at a different task by changing only `brief.md`.

---

## 2. Models

Each seat can run a different model. Seats may also share one runtime and one model.
Prefer **small open-weight models**: Starfield's $2,000 prize pool is for the best small-model builds.
Recommended split:

- LEAD: a strong reasoning model (open-weight via API, e.g. through OpenRouter, or local via Ollama)
- BUILDER: a strong open-weight coding model
- VERIFIER: a different model family from BUILDER (reduces shared blind spots)
- CRITIC: a different model family again, or a frontier model

Write the exact models you used in `README.md` → "Models" section.

---

## 3. Stage pipeline

```
brief.md ─▶ LEAD: plan.md (stages S1..Sn, acceptance criteria per stage)
              │
              ├─▶ VERIFIER: tests/Sx/*  (from spec only, before code exists)
              ├─▶ BUILDER:  src/ for Sx
              │
              ▼
        VERIFIER runs tests ──fail──▶ BUILDER (bug report, max 3 loops)
              │pass
              ▼
        CRITIC reviews diff + runs fault-injection audit
              │approve                      │reject ─▶ BUILDER
              ▼
        LEAD closes Sx, opens Sx+1   (all earlier tests must still pass: cumulative gate)
              │
              ▼  after last stage
        LEAD posts REPORT.md and stops
```

### Gates
1. **Spec gate** — LEAD's plan lists acceptance criteria that are testable.
2. **Test-first gate** — Verifier's tests for a stage are committed before Builder's code for it.
3. **Green gate** — all tests for this stage **and every earlier stage** pass.
4. **Review gate** — Critic approves: no spec drift, no hard-coded test answers, no secrets.
5. **Fault-audit gate** — Critic plants N faults in a throwaway branch; Verifier's suite must catch them. Catch rate is logged.
6. **Clean-container gate** — before a stage closes, VERIFIER builds the service from scratch in a clean container with **no outbound network** (`docker build` then `docker run --network none`) and runs the suite against it. A service that does not start from a clean container fails the stage. Dependencies are vendored or installed at build time only.

### Limits (stop runaway loops and token burn)
- Max 3 fix loops per stage, then LEAD escalates in the room with a summary.
- Messages follow `protocol/messages.md` — short, structured, no debates.
- One seat speaks at a time on a task: whoever holds the task.

---

## 4. Artifacts in the repo

```
brief.md          the one human-written input
plan.md           LEAD
tests/            VERIFIER
src/              BUILDER
reviews/Sx.md     CRITIC
logs/room/        export of the BAND Desktop room the band worked in (required)
Dockerfile        builds and runs the service with no outbound network
metrics.json      loops, pass rates, fault catch rate, time per stage
REPORT.md         LEAD's final report
```

## 5. Reuse (the mandate test)
Mandates contain no endpoint paths, field names, error codes or anything tied to the task.
All task detail lives in `brief.md`, the job pasted into the room.
To aim the factory at a completely different project: replace `brief.md`, keep everything else.
