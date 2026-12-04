# H2 2026 platform roadmap

This draft roadmap focuses on reliability, search quality, and on-device AI. The Asana task is incomplete and does not record a due date.

## Q3 milestones

- Migrate the ranking service to a new feature store. Owner: Platform; target: August.
- Roll out an on-device summarization beta to 5% of users. Owner: Apps/AI; target: September.
- Reduce autocomplete p99 latency by 20%. Owner: Search Infra.

## Q4 milestones

- Make summarization generally available. Owner: Apps/AI.
- Add multi-region failover for the query pipeline. Owner: SRE.
- Deprecate legacy index shards v3. Owner: Search Infra.

## Dependencies and constraints

- The feature-store migration blocks general availability of summarization.
- SRE has a staffing gap, with two open requisitions.

Source: [Asana task 1215350949678983](https://app.asana.com/1/137249556945/project/1215350234153850/task/1215350949678983), an internal draft last modified June 3, 2026. The task does not report completion status for individual milestones.
