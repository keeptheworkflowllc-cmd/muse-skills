# PowerShell 5.1 vs 7.x

- PowerShell 5.1 reads a BOM-less `.ps1` file as the system ANSI codepage, and that codepage is CP1252 on US Windows.

- PowerShell 7 reads a BOM-less `.ps1` file as UTF-8, so the same non-ASCII byte means different characters in each version.

- A file that parses under 7 can fail under 5.1, and that is the whole reason the ASCII rule exists.

- `ConvertTo-Json` defaults to a depth of 2 in both versions, and it truncates nested objects past that depth with a warning, so always pass `-Depth` for nested bodies.

- The VM pwsh 7.7 check behind this rule is a four-level hashtable that truncated at depth 2 with a warning, while `-Depth 10` serialized it fully.

- The `?` alias for `Where-Object` and the `%` alias for `ForEach-Object` exist in both versions, so they work in both, but prefer the full cmdlet names in shared scripts because they read clearly.

- Both versions accept `-File` and `-Command`, but prefer `-File` with a path for laptop runs, because `-Command` with a quoted string is where quote mangling happens.

- Launchers pass `-ExecutionPolicy Bypass` on the command line, which sets process scope only and does not change the machine policy, and that is the same in both versions.

- PowerShell 7 accepts the ternary operator and the null-coalescing operator, while 5.1 rejects both at parse time.

- PSScriptAnalyzer with `PSUseCompatibleSyntax` targeting 5.1 flags the ternary as an error, and that check was verified on the VM.

- `ForEach-Object` with `-Parallel` runs only under 7.x, and 5.1 rejects it at parse time, so the same 5.1-target check catches it.

- Native-command stderr is not an error under `$ErrorActionPreference = 'Stop'` in either version, and the VM pwsh 7.7 check behind this rule is a native command that wrote to stderr and exited 3 while the script kept running.

- An empty string in a splatted array is kept by 7.x and dropped by 5.1, so a native command on the laptop sees fewer arguments than the same call on the VM, and the VM pwsh 7.7 check behind this rule is a splatted array with an empty string that arrived intact.

- PowerShell 7 expands a scoped variable written bare inside a double-quoted string, while 5.1 treats a colon after a `$name` as a scope marker and fails when no variable name follows it, so wrap scoped values in a subexpression and put literal `$name:` text in single quotes.

- PSScriptAnalyzer runs under 7 on the VM, so it is a static check and not a run, and it cannot catch Windows-only cmdlets, COM calls, or runtime encoding behavior.

- Report VM results as passed 5.1-target static checks, never as verified for 5.1.
