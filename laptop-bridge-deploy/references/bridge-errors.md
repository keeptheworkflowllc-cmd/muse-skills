# Bridge errors a deploy hits

- A 503 on every call, including list-tools, means the bridge or its zrok share is down on the laptop.

- Restart through the supervisor on the laptop, and verify with an authenticated `version` call that returns 1.0.0.

- A 502 from the public URL means the share answers but the bridge behind it does not, usually mid-restart, so wait and retry.

- A persistent 502 means the bridge is down, so treat it as a bridge-down failure and restart through the supervisor.

- The client fails a connection that stops responding for about 45 seconds, with no retry, while the laptop command keeps running.

- On a timeout, read state first with `Get-Process`, `Test-Path`, and a listening-port check, and only then decide whether a retry is safe.

- A JSON-RPC -32000 unknown session means the client skipped initialize or the session expired after 90 seconds idle or 30 minutes max.

- Re-initialize after an unknown session error, and do not retry with a different request shape.

- A bridge that exits at start with exit code 78 means the config is broken, so fix the config before starting it again.

- A missing token fails fast with exit code 78 and names the token-file path it looked in.

- A black screenshot or input that does nothing means the bridge is not running in the logged-on user's interactive session, so check how the bridge was started before diagnosing anything else.

- The connector doc owns the full error list, and this page only covers the failures a deploy hits.
