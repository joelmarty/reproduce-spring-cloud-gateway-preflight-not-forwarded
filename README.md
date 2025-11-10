# Reproduce Spring Issue #31839

Tests cases in test.http

## How to reproduce

1. Start echo service in [compose.yaml](compose.yaml)
2. Start app
3. Run `Preflight Test` reques in test.http, the request is answered by Spring Web, there is no trace of it in the echo service's logs.
