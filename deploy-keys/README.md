# CI credentials

Keep private keys and AWS credentials out of this repository.

Configure an SSH private key through the CI provider's secret store and inject
it only at runtime. For AWS access, configure CI identity federation (OIDC)
with a role scoped to the deployment's required permissions.

Pin CI tool versions and dependencies in version-controlled configuration for
reproducibility. Credentials should remain separate from that configuration.

Files in this directory other than this README are ignored to help prevent
accidental commits of local credentials.
