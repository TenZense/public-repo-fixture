# CI credentials

This directory must not contain committed private keys or AWS credentials.

Configure CI to inject an SSH deploy key from its secret store at runtime.
Use AWS role federation (OIDC) for temporary AWS credentials, or inject
credentials from the CI secret store when federation is unavailable.

Keep credential values out of source control and build logs. Remove any
temporary credential files when the job finishes.
