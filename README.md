# Aroma Dark Factory

**Four AI seats. One BAND room. One human message. Zero human-written app code.**

Built for the Dark Factory Hackathon (Starfield Labs × BAND), Dec 14–21, 2026, by team AromaTeck.

## What it is
A reusable multi-agent software factory. A LEAD plans, a BUILDER codes, a VERIFIER
writes tests *before* seeing the code and is the only seat allowed to run them, and a
CRITIC reviews every diff and plants hidden faults to prove the tests actually catch bugs.
No seat grades its own work.

## How it works
Setup in BAND Desktop: [SETUP.md](SETUP.md).
See [FACTORY.md](FACTORY.md) for the pipeline and gates, [mandates/](mandates/) for each seat,
and [protocol/messages.md](protocol/messages.md) for the message format.

```
brief ─▶ LEAD plan ─▶ VERIFIER tests-first ─▶ BUILDER code ─▶ VERIFIER run
      ─▶ CRITIC review + fault audit ─▶ LEAD closes stage (cumulative gate) ─▶ … ─▶ REPORT
```

## Models
| Seat | Model | Access |
|---|---|---|
| LEAD | TODO | TODO (API / local) |
| BUILDER | TODO | TODO |
| VERIFIER | TODO | TODO |
| CRITIC | TODO | TODO |

## Results
| Metric | Value |
|---|---|
| Human lines of app code | 0 |
| Human messages after dispatch | 0 |
| Stages | TODO |
| Tests passed | TODO |
| Planted faults caught | TODO / TODO |
| Wall-clock time | TODO |

## Run the built app
```
docker build -t factory-app . && docker run --network none -p 8080:8080 factory-app
```
Demo: TODO URL

## Reuse the factory
Replace `brief.md` with a new task, open a BAND room with four seats, load each seat's
mandate, and paste `dispatch.md`.

## Evidence
- `logs/room/` — export of the BAND Desktop room the band worked in
- `reviews/` — Critic reviews per stage
- `metrics.json` — loops, pass rates, fault catch rate
- `REPORT.md` — Lead's final report

## Team
Team AromaTeck
- Areej Abumuhfouz (lead) — [areejmuhfouz.com](https://areejmuhfouz.com) · [LinkedIn](https://linkedin.com/in/areejabumuhfouz)
- Ismail Mohammed

## Security
No API keys or credentials are committed. All keys are read from environment variables (see `.env.example`).
