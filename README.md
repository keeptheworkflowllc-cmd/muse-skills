# Muse skills

Two reusable skills for Muse, the personal AI agent. Each skill is a
folder with a `SKILL.md`, a `skill.yaml`, and its references and scripts.
MIT licensed (see LICENSE).

## powershell-51-authoring

Write and test PowerShell 5.1 scripts so they parse and run under 5.1,
not just under PowerShell 7 on the VM. Covers the ASCII-only rule (the
em-dash / CP1252 trap), smart-character replacement, quoting traps
(`$Script:` scope-colon, JSON bodies, `$LASTEXITCODE`, empty-string
splatting), loud errors with fail-closed exit codes, and VM testing with
shims. Ships the shared `ascii_gate.py` helper.

## laptop-bridge-deploy

Deploy a finished program from the VM to a Windows laptop through the
laptop-control bridge, with gates that stop a bad deploy before it runs.
Covers the pre-deploy gate, the zip + base64 chunk transfer with SHA-256
verification, laptop-only token handling, bridge timeout survival, and
post-deploy verification.

## Using these

These skills were written for Muse's skill system (a `SKILL.md` plus
`skill.yaml` per skill). Drop a skill folder into your skills directory
and load it before the matching work. Paths inside the skills refer to
the author's setup (`~/workspace`, a Windows laptop) — adapt them to
yours.
