# H2 2026 platform roadmap

This draft roadmap focuses on reliability, search quality, and on-device AI.

## Q3 milestones

- Migrate the ranking service to a new feature store (Platform; target: August).
- Roll out an on-device summarization beta to 5% (Apps/AI; target: September).
- Reduce autocomplete p99 latency by 20% (Search Infra).

## Q4 milestones

- Make summarization generally available (Apps/AI).
- Introduce multi-region failover for the query pipeline (SRE).
- Deprecate legacy index shards v3 (Search Infra).

The feature-store migration blocks general availability of summarization. SRE has a staffing gap of two open requisitions.

Source: [Asana task 1215350949678983](https://app.asana.com/1/137249556945/project/1215350234153850/task/1215350949678983).
