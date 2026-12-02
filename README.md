# Sala de Situação

**A simulator of Rio's city operations centre: incidents arrive, standard procedures call each agency, teams travel on the real streets, and the model is calibrated until it reproduces nine years of real response times.**

Rio's operations centre (COR) coordinates the response to accidents, floods, fallen trees, fires and events. Each incident type has a standard operating procedure that names the agencies to call:
- the traffic authority;
- the fire brigade;
- the police;
- the cleaning company;
- the power company;
- and others.

The open record has about 91,000 incidents from 2015 to 2024, with every agency's arrival, start and end times. Sala de Situação ("situation room") builds a simulator of that system, checked against the record. With it you can ask what happens on a day with many incidents at once, or when a procedure or a team's base changes.

## The hard problem

1. **Cleaning the timings.** The agency times contain negative and decades-long intervals and missing arrivals. Every rule is explicit, and the cleaned distributions are what the simulator must match.
2. **An incident generator from history.** Arrivals by type, bairro, hour, weekday and season, including bursts (storm days, big events). It is resampled from the record, so simulated days look like real ones.
3. **Procedures as data.** The 42 standard procedures and their 275 agency-action links drive who is called, in what order and with what dependencies (one agency must arrive before another can work).
4. **Discrete-event simulation** with team positions, travel on the real street network (from the master data), service times, queues when teams are busy, and priorities by severity.
5. **Calibration.** Team counts, bases and service times are fitted until the simulated arrival, start and end distributions match the real ones per agency, type and period. The fit uses explicit search over parameters, judged by statistical distance.
6. **Scenarios and a replay page.** A storm day, a big event or a procedure change, compared with the baseline over many seeds, plus a map replay of any real or simulated day.

## How it is checked

- Every cleaning rule has tests with planted defects.
- The simulator replays real days exactly when fed the recorded arrivals and times (a deterministic replay mode).
- The calibrated model is judged by Kolmogorov-Smirnov distance on periods left out of the calibration.
- Scenario comparisons carry confidence intervals over seeds.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

Open data of the City of Rio de Janeiro (Data.Rio), from the public BigQuery project `datario`:
- `adm_cor_comando` (incidents, agency times, procedures);
- `dados_mestres` (streets and bairros).

The tables are exported and uploaded in a session. Until then, tests run on generated incidents in the same columns. The incident descriptions are not used, and outputs are aggregated by type and area.

## Rules this project follows

- No machine learning: simulation, resampling and explicit parameter search.
- The simulator is deterministic for a given seed.
- Results describe the model, calibrated on the record, not live operations.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, SciPy, FastAPI and a TypeScript map page.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
