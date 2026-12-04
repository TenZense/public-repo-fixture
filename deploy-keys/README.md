# CI credentials

Keep real SSH private keys and AWS credentials out of Git. This directory
ignores local credential files; only documentation and a placeholder template
are tracked.

Configure CI to obtain credentials from its secret store at runtime, or use
short-lived credentials. Never place real credentials in the example file.
