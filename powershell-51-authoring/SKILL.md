# PowerShell 5.1 authoring and testing

## Write ASCII only

- Write every `.ps1`, `.psm1`, `.cmd`, and `.bat` file with ASCII characters only.

- Windows PowerShell 5.1 reads a `.ps1` file without a byte order mark as the system ANSI codepage, and that codepage is CP1252 on US Windows.

- An em dash is UTF-8 bytes E2 80 94, and byte 0x94 maps to a curly closing quote in CP1252.

- The parser then treats that byte as a string terminator, so the string ends mid-expression and the parser desyncs for lines after it.

- A file can look fine in a UTF-8 editor and parse fine under PowerShell 7 and still break under 5.1, so never trust how a file looks.

- Run the ASCII gate on every script before you call it done, and treat a failing hit as a stop, not a warning.

  `python3 ~/workspace/custom-skills/powershell-51-authoring/scripts/ascii_gate.py <path>`

- The gate fails on any byte above 0x7F in `.ps1`, `.cmd`, and `.bat` files, and it warns only on the extensions you pass with `--warn-extensions`.

- Saving as UTF-8 with a byte order mark is not a substitute for ASCII-only text, because the mark must be defended on every file while ASCII-only text is defended once.

- PSScriptAnalyzer does not flag the em dash itself as an error, since it only warns indirectly through the byte order mark rule, so the ASCII gate is the required check.

## Replace smart characters

- Editors and models insert smart characters by habit, so check for them in every script you write or edit.

- Replace an em dash with two hyphens, an en dash with one hyphen, and an ellipsis with three periods.

- Replace curly quotes with straight quotes and a non-breaking space with a plain space.

- A smart character can hide inside a comment, so the ASCII gate scans comments too, and a hit in a comment still fails the deploy.

## Quoting traps

- A colon after a `$name` inside a double-quoted string makes 5.1 read the part before the colon as a scope name, so a space after the colon fails the parse.

  ```powershell
  $note = "The setting lives in $Script: scope."
  ```

- Write literal text that contains a dollar sign and a colon in single quotes, where nothing expands.

  ```powershell
  $note = 'The setting lives in $Script: scope.'
  ```

- When you do want the value of a script-scoped variable inside a double-quoted string, wrap it in a subexpression.

  ```powershell
  $message = "The count is $($Script:Count)."
  ```

- Never build a JSON body with a PowerShell string literal, because hand-written quotes mangle when the command travels through the bridge.

  ```powershell
  $body = '{"name": "' + $id + '"}'
  ```

- Build a hashtable and pipe it through `ConvertTo-Json` instead, and pass `-Depth` for nested bodies because the default depth of 2 truncates nested objects.

  ```powershell
  $body = @{ name = $id } | ConvertTo-Json -Depth 10
  ```

- The KTSF run endpoint takes `{"name": "<script id>"}`, not `{"script_id": ...}`, so check the endpoint contract in the project README before you build a body for it.

- Native-command stderr is not an error under `$ErrorActionPreference = 'Stop'`, so a failing native command keeps the script running.

  ```powershell
  $ErrorActionPreference = 'Stop'
  curl.exe --bad-flag
  Write-Host "This line still runs."
  ```

- Check `$LASTEXITCODE` after every native command that matters, and throw when it is not zero.

  ```powershell
  curl.exe --bad-flag
  if ($LASTEXITCODE -ne 0) { throw "curl failed with exit $LASTEXITCODE" }
  ```

- An empty string in a splatted array vanishes before it reaches a native command under 5.1, so the command sees fewer arguments than you passed.

  ```powershell
  $cmdArgs = @("one", "", "three")
  curl.exe @cmdArgs
  ```

- PowerShell 7 keeps the empty string, which is why a script can pass on the VM and still break on the laptop, so never pass an empty string to a native command through splatting.

- Prefer `-File` with a path over `-Command` with a quoted string for laptop runs, because `-Command` is where quote mangling happens.

## Handle errors so failures are loud

- Put `-ErrorAction Stop` on the calls that matter inside a `try` block, and handle the failure in `catch`.

  ```powershell
  try {
      $token = Get-Content $tokenFile -ErrorAction Stop
  } catch {
      [Console]::Error.WriteLine("Token file missing.")
      exit 78
  }
  ```

- Write diagnostics to stderr before you exit, so a silent failure is impossible.

- Use fail-closed exit codes, and never let a script start without the config it needs.

- KTSF uses exit 78 for a missing token, which means the config is broken and a retry without a fix is pointless.

## Test on the VM with shims

- The VM has no Windows and no PowerShell 5.1, so VM testing proves the harness, not the script.

- Build a fake shim for each Windows binary the script needs, and put the shims in `test/bin/` inside the project.

- A shim is a small executable that records its arguments and returns canned output, like the KTSF `test/bin/powershell` shim, which finds the `-File` argument and runs that file with `sh`.

- Drive the script through the shim from a Python test harness, and assert on the recorded arguments and the script output.

- Run the gate suite on the project directory before you call the script done, because it runs the ASCII scan, PSScriptAnalyzer with 5.1-target rules, and ruff in one pass.

  `python3 ~/workspace/dev-tools/vm-gate/gate.py --target <dir>`

- The first real parse happens on the laptop through a read-only `run_command` call, never by executing a mutating script untested.

- A script that passes on the VM can still fail on the laptop for a 5.1-only reason the shims cannot see, so report VM results as passed 5.1-target static checks, never as verified for 5.1.

## Invoke by path only

- Never read a script file into context in the same session that will execute it.

- Invoke the script by path only, and let the runner read the file.

- Reading the file first mixes review with execution and risks running a stale or edited copy.

- If you read the file to diagnose a failure, do not run it again in that session.

## Available connectors

- [Laptop Control](~/workspace/custom-connectors/custom.laptop-control/CONNECTOR.md) for the bridge that runs your scripts on the laptop through `run_command`, which is how the first real parse happens.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Understanding file encoding in VS Code and PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/vscode/understanding-file-encoding?view=powershell-7.6&viewFallbackFrom=powershell-7) for the Microsoft account of why a BOM-less script with non-ASCII bytes breaks under 5.1.

- [about_Quoting_Rules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_quoting_rules?view=powershell-7.4) for the quoting rules behind the scope-colon trap and the subexpression fix.

## Alternatives for better results

- When a task is pure text manipulation with no Windows-only calls, write it in Python on the VM and run it there instead of shipping a script to the laptop.

- If the laptop ever moves to PowerShell 7 as the default engine, revisit this skill, because the encoding rule softens then while the quoting traps mostly stay.
