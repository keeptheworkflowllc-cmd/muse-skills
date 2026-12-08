# Laptop-bridge deploy workflow

## When to use this skill

- Load this skill before the first transfer in any task whose end state is files running on the laptop.

- Do not load it after something breaks and improvise the deploy from memory, because the gates only work when they run before anything moves.

## Route the program first

- An artifact is for a page the user revisits, a workspace file is for a script, and a laptop deploy is for a program that runs.

- If the work is a page the user opens again, build it as an artifact instead of deploying it.

- If the work is a script the user runs by hand, keep it as a workspace file and do not deploy it.

- Deploy to the laptop only when the program must run there, on its own, with its own server or widget.

## Pass the pre-deploy gate

- Run the full VM test suite from the project folder, and treat a partial pass as a fail.

  `python3 test/vm-test.py`

- The KTSF bar was 42 out of 42, and that number is the standard for its suite, so know your own suite's full count before you start.

- Build the VM suite on the Python harness pattern in [python harness](references/python-harness.md).

- Run the ASCII gate on the whole deploy set, and stop the deploy on any failing hit.

  `python3 ~/workspace/custom-skills/powershell-51-authoring/scripts/ascii_gate.py --warn-extensions .py,.js,.html <deploy dir>`

- Never read a script file into context in the same session that will execute it, and invoke every script by path only.

- Confirm the deploy set is an explicit file list, not a wildcard, and confirm generated files are generated on the laptop, not copied.

- Confirm the token file is not in the deploy set and never enters the zip.

## Transfer by zip and base64

- Zip the deploy set on the VM, and record the SHA-256 hash of the zip before it moves.

  `zip -r deploy.zip <files>`

  `sha256sum deploy.zip`

- Encode the zip as base64 and split it into numbered chunks of 4000 characters each.

  `base64 -w0 deploy.zip > deploy.zip.b64`

  `split -b 4000 -d deploy.zip.b64 chunk-`

- Send one chunk per `run_command` call, and append each chunk to one base64 file on the laptop, following the connector doc for how to make the call.

  ```powershell
  [IO.File]::AppendAllText("$env:TEMP\deploy.zip.b64", '<chunk text>')
  ```

- Reassemble the zip on the laptop, hash it, and compare with the VM hash ignoring case before anything runs.

  ```powershell
  $b64 = Get-Content "$env:TEMP\deploy.zip.b64" -Raw
  [IO.File]::WriteAllBytes("$env:TEMP\deploy.zip", [Convert]::FromBase64String($b64))
  (Get-FileHash "$env:TEMP\deploy.zip" -Algorithm SHA256).Hash
  ```

- On a hash mismatch, re-transfer the zip and never run the unverified copy.

- Expand the verified zip into the project folder only after the hashes match.

  ```powershell
  Expand-Archive -Path "$env:TEMP\deploy.zip" -DestinationPath <project folder> -Force
  ```

## Handle tokens on the laptop only

- Generate the token on the laptop, save it in the password manager first, and never paste it in chat or put it in a command.

- Keep the token in its own file outside the project folder, with a user-only ACL, and verify the ACL with a bare `icacls` listing that shows only the user with read access and no inherited markers.

- The server reads the token from its environment variable, never from `config.json`, and refuses to start without it.

- Use one token per program, so rotating one never affects another.

- If a token is ever suspected leaked, rotate it before anything else, then update the token file and the password manager, then restart the server.

## Survive a bridge timeout

- `run_command` has a 30 second default timeout and a 120 second maximum, and the client fails a connection that stops responding for about 45 seconds with no retry.

- A timed-out call does not mean the laptop command stopped, because the command keeps running on the laptop after the client gives up.

- On any timeout or ambiguous failure, read state first and only then decide whether a retry is a no-op or a duplicate write.

- Read state with `Get-Process`, `Test-Path`, and a listening-port check, and compare what you find with what the call was supposed to change.

- Never re-run a write blind after a timeout, because the first call may have completed.

## Verify after the deploy

- Check the server is listening on its port, then check the health endpoint answers, then check the widget process is running.

- Run one read-only script end to end through the deployed program.

- Run one mutating script only with the user's approval for that specific run.

- Follow the project README verify section for the exact commands and the expected results, because each program checks itself differently.

- Hash-verify the deployed files against the VM copies as the last step, not the first.

- Generate the allowlist and embeddings on the laptop after the deploy, never copy them from the VM, because they describe the laptop's own scan folders.

## Know the bridge failures

- A 503 on every call means the bridge or its share is down on the laptop, so restart through the supervisor on the laptop and verify with an authenticated `version` call.

- A 502 means the share answers but the bridge behind it does not, so wait and retry, and treat a persistent 502 as a bridge-down failure.

- A 502 and a 503 are different failures, so do not treat one as the other.

- The full failure detail lives in [bridge errors](references/bridge-errors.md), and the connector doc owns the bridge itself.

## Before any public push

- These works are published open source under the MIT license (copyright
  holder Josue Ivan Sanchez, year 2026). No copyright registration is
  filed — the author owns the copyright automatically, and the MIT
  license is what makes the code open source.

- KeepTheTunnelFlow `config.json` must never ship as-is, because it holds real zrok URLs, so ship `config.example.json` with placeholder URLs and empty token fields instead.

- Ship a `.gitignore` that excludes the real config, run gitleaks over the repo, and enable push protection, because a secret that reaches a public repo is compromised even if the next commit deletes it.

- If a secret does get pushed, revoke and rotate it first, before touching git history.

## Do not do these

- Do not start a second bridge or a second supervisor.

- Do not put a token in a zipped file, in chat, or in any file that ships.

- Do not deploy without the VM gate passing in full.

- Do not retry a timed-out write without a state read first.

- Do not port-forward the program port, because the program is LAN only.

## Available connectors

- [Laptop Control](~/workspace/custom-connectors/custom.laptop-control/CONNECTOR.md) for the bridge itself, including the 16 tools, the timeouts, and the error meanings.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- If the bridge is down and the laptop is reachable another way, fix the bridge first instead of building a second transfer path, because a second path becomes a second thing to maintain.
