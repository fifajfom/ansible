# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This repository contains a single Ansible playbook, `ocrping.yaml`, which runs the
`ping` module against `all` hosts (an Ansible connectivity/health check, not an ICMP
ping). There is no long-running service, database, build step, or web UI.

### Tooling
- `ansible` / `ansible-core` and `ansible-lint` are installed via the update script
  (`ansible-lint` pulls in a newer `ansible-core` under `~/.local`).
- `~/.local/bin` is added to `PATH` via `~/.bashrc`, so `ansible-lint`,
  `ansible-playbook`, etc. are available in interactive shells.

### Lint / syntax / run
- Lint: `ansible-lint ocrping.yaml` — note the committed playbook currently trips
  `name[play]`, `name[missing]`, and `fqcn[action-core]` (pre-existing style
  violations, not environment problems). Do not "fix" these unless asked.
- Syntax check: `ansible-playbook --syntax-check -i 'localhost,' ocrping.yaml`
- Run against localhost (no external inventory needed): 
  `ansible-playbook -i 'localhost,' -c local ocrping.yaml` — expect `ok: [localhost]`.
- The repo ships no inventory file, so to run the playbook you must pass one inline
  (e.g. `-i 'localhost,'`) or provide your own inventory.
