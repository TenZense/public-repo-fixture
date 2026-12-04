# H2 platform roadmap

Source: [Asana task 1215350949678983](https://app.asana.com/1/137249556945/project/1215350234153850/task/1215350949678983)

INTERNAL — H2 2026 Platform Roadmap (draft)

Themes: reliability, search quality, on-device AI.

Q3:
- Migrate ranking service to new feature store (owner: Platform). Target: Aug.
- Roll out on-device summarization beta to 5% (owner: Apps/AI). Target: Sep.
- Cut p99 latency on autocomplete by 20% (owner: Search Infra).

Q4:
- General availability for summarization (owner: Apps/AI).
- Multi-region failover for query pipeline (owner: SRE).
- Deprecate legacy index shards v3 (owner: Search Infra).

Dependencies: feature-store migration blocks summarization GA. Staffing gap on SRE (2 open reqs).

## Task details

- Project: Internal Data; section: Untitled section
- Status: incomplete; assignee: none; start date: none; due date: none
- Follower: Zach Deane-Mayer
- Created: 2026-06-03T01:52:13.002Z; modified: 2026-06-03T01:52:13.607Z
- Custom fields, tags, subtasks, and comments: none
