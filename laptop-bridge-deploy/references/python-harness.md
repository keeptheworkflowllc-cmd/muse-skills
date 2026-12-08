# Python test harness pattern

- The reusable pattern from the KTSF VM suite is a stdlib-only Python harness with a `check()` recorder, exit 0 when all checks pass, fail-closed tests, fake-binary shims in `test/bin/`, and deterministic fixtures.

- KTSF grew from 17 checks at first deploy to 42 out of 42 after the restyle, and that count is the bar for its suite.

- Record every check with a name, a pass or fail boolean, and a short detail string, and print one line per check plus a final count line.

  ```python
  RESULTS = []


  def check(name, ok, detail=""):
      RESULTS.append((name, bool(ok), detail))
      print(("PASS" if ok else "FAIL") + "  " + name + ("  (" + detail + ")" if detail else ""))


  def main():
      failed = [r for r in RESULTS if not r[1]]
      print(str(len(RESULTS) - len(failed)) + "/" + str(len(RESULTS)) + " checks passed.")
      return 1 if failed else 0
  ```

- Exit codes mean something, so use 0 for all pass, 1 for any failure, and 78 for config broken.

- A fail-closed test expects the program to refuse to start without its config, like the KTSF test that expects exit 78 when the token is missing.

- A test that cannot set up its own preconditions fails instead of skipping silently, because a silent skip hides a broken suite.

- Put fake shims for Windows binaries in `test/bin/`, and make them executable inside the harness.

- A shim records its arguments and returns canned output, like the KTSF `test/bin/powershell` shim, which finds the `-File` argument and runs that file with `sh`.

- Make fixtures deterministic by clearing logs and runtime state before assertions, and by regenerating derived files every run instead of trusting stale copies.

- The KTSF harness regenerates the allowlist and embeddings every run, clears the run log and the recents file, and uses a stub embed provider instead of a live model.

- Keep the harness stdlib-only so it runs with zero installs, and run it from the project folder with `python3 test/vm-test.py`.

- Put throwaway venvs for screenshot tools under `/tmp`, never inside the project, and never commit or deploy a test venv.
