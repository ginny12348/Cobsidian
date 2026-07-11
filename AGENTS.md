# AGENTS.md

## Cursor Cloud specific instructions

Cobsidian is a single, local, dependency-light Python product (an agent workflow "skill" for Obsidian/Markdown vaults). There is **no web server, no database, no build step, and no listening port**. "Running the app" means invoking the Python helper scripts in `skills/cobsidian/scripts/` against a vault (a folder of `.md` files), and optionally running the stdio MCP server.

Standard install/test/lint commands are already documented — see `.github/workflows/validate.yml` (authoritative CI steps), `INSTALL.md`, and `CONTRIBUTING.md`. Dependencies are refreshed automatically by the startup update script (`pip install -r requirements-mcp.txt -r requirements-dev.txt`).

Non-obvious caveats for this environment:

- Use `python3` (there is no `python` on PATH in the VM). All README/INSTALL commands that say `python ...` should be run as `python3 ...`.
- No build/compile step; `python -m compileall skills/cobsidian` is only a syntax check (it is what CI runs in place of a build).
- Tests are stdlib `unittest`: `python3 -m unittest discover tests` (168 tests).
- The bundled `examples/` folder is a synthetic vault — use it for testing; no personal/Obsidian vault is required. Do not commit private vault content.
- The MCP server (`skills/cobsidian/mcp_server.py`) speaks **stdio only** (launched by an MCP host as `command: python`); it does not open a network port, so there is no URL/localhost to hit.
  - Its tools are namespaced with a `cobsidian_` prefix (e.g. `cobsidian_dry_run`, `cobsidian_scan_vault`).
  - `cobsidian_dry_run` requires **both** `topic` and `text` arguments.
  - Resolve the vault by passing an explicit `vault` argument to each tool, or set `COBSIDIAN_VAULT` / `COBSIDIAN_CONFIG` in the server's env; otherwise calls fail with "Provide a vault path or --config with vault.path."
- Typical end-to-end flow: `dry_run.py` (plan create/append + duplicate risks + backlink suggestions) → write the `.md` note (with `[[wiki links]]`) → `scan_vault.py` / `validate_notes.py --strict` to confirm.
