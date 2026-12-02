# Roadmap

## Where this is going

A calibrated model of how Rio responds to incidents, good enough to compare procedures, team bases and storm-day plans with honest uncertainty.

## Constraints

- The workspace desktop has no internet. The COR tables are exported and uploaded in a session; until then, everything runs on generated incidents in the same columns.
- Team bases and team counts are not in the data: they are parameters, calibrated and labelled as such.
- No machine learning.

## Phases

### 1. Load and clean
- [ ] Loaders for incidents, agency times and procedures
- [ ] Generated incidents with planted timing defects
- [ ] Cleaning rules with counts; cleaned distributions per agency, type and period

### 2. Deterministic replay
- [ ] Event engine with a fixed seed and a replay mode fed by recorded times
- [ ] Replay of real days reproduces every recorded interval exactly

### 3. Incident generator
- [ ] Arrivals by type, bairro, hour, weekday and season; burst days
- [ ] Checks of the generated arrival counts against the record

### 4. Procedures and agencies
- [ ] Procedures as data: agencies, actions, order and dependencies
- [ ] Teams with bases, travel on the street network, service times, queues and priorities

### 5. Calibration
- [ ] Parameter search for team counts, bases and service times
- [ ] Kolmogorov-Smirnov distance per agency and type on held-out periods

### 6. Scenarios and page
- [ ] Storm day, big event, procedure change, team base change; many seeds with confidence intervals
- [ ] Map replay of real and simulated days

## Done means

- Every cleaning rule catches all planted defects on generated data, and the cleaning report accounts for every agency-time row.
- Replay mode reproduces every recorded interval of 1,000 sampled real days exactly.
- On periods held out of calibration, the KS distance between simulated and real arrival times is under 0.10 for each of the five most-called agencies. The same holds for at least 80% of agency-type pairs with 200 or more cases.
- A simulated year runs in under 2 minutes on the workspace desktop, and the same seed gives the same result byte for byte.
- Every scenario result is reported with a 95% confidence interval over at least 100 seeds.

## Open decisions

- How to split calibration and held-out periods (by year, or by season).
- Which timing intervals are impossible and dropped, and which are kept as recorded.
- How far to model dependencies between agencies in a procedure.
- Team bases: one per agency per bairro group, or free positions.

## Later

- Linking storm days with the Chuva Forte catalogue.
- Live-style dashboard over a simulated day.
