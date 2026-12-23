# rundeck-noderings-plugin

Rundeck script plugin for NodeRings: a node source plus VM and DNS workflow steps, shipped as
a zip of `plugin.yaml` and the Python scripts in `contents/`.

## Commands

- Full check (Ruff lint, format check, unit tests), changes no files: `make check`
- Lint only: `make lint` (`ruff check .` and `ruff format --check .`, Ruff pinned to 0.17.6)
- Lint one file: `uvx ruff@0.17.6 check contents/vm_create.py`
- Fix and format: `make fmt`
- Unit tests: `make test` (uses `tests/fakeapi.py`, no token; `make venv` installs the tools)
- Build the plugin zip: `python3 build.py`
- `make hooks` turns on the pre-push hook that runs `make lint`.

CI (`.github/workflows/ci.yml`) runs the same `make lint` and `make test` on Python 3.10 to 3.13.
`tests/e2e/rundeck_e2e.py` needs a Rundeck server and a token and orders a billed VM: never run it unasked.

## Code that is copied in

`contents/nr_client.py`, `nr_compute.py`, `nr_dns.py`, `nr_marketplace.py` and `tests/fakeapi.py`
are the NodeRings API client shared with other NodeRings integrations. They are copied in from
another repository and excluded from Ruff. Do not edit them here: describe the fix in an issue.

## Conventions

- Ruff settings live in `pyproject.toml`: line length 120, rules E, F, W, I, B, UP, SIM, RUF.
- The scripts run with the Rundeck server's system `python3` (3.10 or newer) and only the
  standard library: no third-party imports in `contents/`.
- Each script adds its own directory to `sys.path` before importing the `nr_*` modules.
- A new setting goes in `plugin.yaml` and in the script that reads it; `tests/test_plugin_yaml.py`
  checks that they match.
- No type checker runs here; the code is not annotated. Do not add partial annotations.
- Conventional Commits; `CHANGELOG.md` is written by release-please, do not edit it.

## Rules

- Never silence a check (nolint, eslint-disable, noqa, type: ignore, `as any`, rubocop:disable)
  to get green. Fix the cause. A suppression needs the specific rule name and a reason.
- Unused `# noqa` comments fail the lint (RUF100). `# pylint: disable` comments do nothing here.
