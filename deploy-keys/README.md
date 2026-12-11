# CI deployment credentials

Store SSH private keys and AWS credentials in the CI platform's encrypted secrets store. Supply them only to trusted deployment jobs at runtime; never commit them to this repository.

Prefer short-lived AWS credentials through CI workload identity (OIDC). If a deployment requires an SSH private key, use a dedicated, narrowly scoped deploy key stored as a CI secret.

Any files materialized in this directory are ignored by Git, except this README. Remove temporary credential files when the job finishes.
