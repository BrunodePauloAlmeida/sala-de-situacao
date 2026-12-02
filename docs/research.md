# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro).

## Tables (`datario.adm_cor_comando`)

| Table | Rows | Contents |
| --- | --- | --- |
| `ocorrencias` | 91,406 | Incidents from February 2015 to April 2024: procedure, event id, bairro, start, end, deadline, description, severity, coordinates, status, type (Primario 90,231; Secundario 1,167) |
| `ocorrencias_orgaos_responsaveis` | 255,570 | Agency involvement per incident: agency code, arrival, start and end times, status |
| `procedimento_operacional_padrao` | 42 | Standard operating procedures |
| `procedimento_operacional_padrao_orgaos_responsaveis` | 275 | Agencies and actions per procedure |

## Most frequent procedures

| Procedure | Incidents |
| --- | --- |
| Accident or breakdown without victims | 41,611 |
| Accident with victims | 19,286 |
| Police operation | 5,060 |
| Water pocket on the road | 4,231 |
| Fallen tree | 3,695 |
| Works in a public place | 2,945 |
| Pedestrian hit | 2,430 |
| Event in a public or private place | 2,277 |
| Demonstration | 2,192 |
| Vehicle fire | 1,300 |
| Building fire | 873 |
| Water or sewage leak | 692 |

## Agency arrival times

Minutes from incident start to agency arrival. Quartiles before cleaning; the extremes show the defects.

| Agency | Calls | Q1 | Median | Q3 | Extremes |
| --- | --- | --- | --- | --- | --- |
| CET-Rio | 134,954 | 1 | 1 | 4 | −28 million and +4 million minutes |
| Bombeiros | 45,819 | 1 | 4 | 26 | |
| PM | 26,616 | 2 | 6 | 42 | |
| Comlurb | 14,578 | 10 | 68 | 179 | |
| GM | 12,659 | 3 | 13 | 85 | |
| Light | 5,493 | 6 | 101 | 323 | |
| Seconserva | 5,423 | 18 | 99 | 229 | |
| Lamsa | 4,589 | 1 | 2 | 9 | |

## Methods (standard references)

- Discrete-event simulation; two-sample Kolmogorov-Smirnov distance for comparing distributions.
