# Submission texts (copy into the Starfield form)

## Title (≤ 80 chars)
Aroma Dark Factory: Four Seats, One Dispatch, Zero Human Code

## Short description (≤ 280 chars)
A reusable four-seat software factory in one BAND room. LEAD plans, BUILDER codes, VERIFIER writes tests before seeing code and is the only seat that runs them, CRITIC reviews and plants faults to prove the tests work. One human message in, a tested app out.

## Long description (≥ 100 words)
Most multi-agent coding setups let the agent that wrote the code also decide that it works. Aroma Dark Factory removes that conflict of interest. It runs four seats in a single BAND room, each with a generic, reusable mandate.

The LEAD turns a one-paragraph brief into staged acceptance criteria. The VERIFIER writes tests from those criteria before any code exists, and it is the only seat allowed to run them. The BUILDER implements each stage but can never run or edit tests. The CRITIC reviews every diff for spec drift, hard-coded answers and security issues, then plants realistic faults in a throwaway branch to measure whether the test suite really catches bugs.

Stages close only on a cumulative green suite plus Critic approval, with a three-loop limit that stops runaway token burn. Every message follows a short tagged protocol, so the room stays readable and the whole run can be audited from the exported transcript and metrics.json.

For this hackathon a human sent exactly one message. The factory planned, built, tested, reviewed and reported on its own. The same mandates can be aimed at any other software task by replacing a single brief file.

TODO: add the final numbers (stages, tests, fault catch rate, time) and the models used.

## Technologies / tags
BAND, BAND Desktop, MCP, multi-agent, open-weight LLMs, TODO: models, TODO: stack

## Form also needs
- Team name: AromaTeck
- PDF presentation (5–7 slides: problem, factory diagram, seats & gates, results, reuse)
- Demo video (upload or YouTube link) — must include the BAND room recording
- Public GitHub repo (cloneable without a BAND account)
