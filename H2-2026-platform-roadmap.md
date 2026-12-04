# H2 2026 platform roadmap (draft)

The roadmap focuses on reliability, search quality, and on-device AI. The following are planned milestones, not confirmed releases.

## Q3

- **August:** Platform targets migration of the ranking service to the new feature store.
- **September:** Apps/AI targets an on-device summarization beta rollout to 5%.
- Search Infra aims to reduce autocomplete p99 latency by 20%.

## Q4

- Apps/AI plans general availability of summarization.
- SRE plans multi-region failover for the query pipeline.
- Search Infra plans to deprecate legacy index shards v3.

The feature-store migration blocks summarization general availability. SRE has a staffing gap, with two open requisitions.

Source: Asana task 1215350949678983, “H2 platform roadmap.”
