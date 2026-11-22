Run these on the Mac from the project directory.

Required update/install:

```sh
cd ~/Projects/library-ai
git pull --rebase
uv sync --locked

./src/install-shell-commands.sh install
source ~/.zshrc
./src/install-shell-commands.sh check
```

Quit AnythingLLM, then refresh its MCP configuration:

```sh
.venv/bin/python src/install_anythingllm_mcp.py
.venv/bin/python src/install_anythingllm_mcp.py --check
```

Copy the fenced body from `anythingllm-system-prompt.md` into AnythingLLM again. It should contain:

```text
LIBRARY_AI_PROMPT_VERSION=2026-11-22.4
```

If scheduled ingestion is enabled:

```sh
./src/install-ingest-schedules.sh install
```

Focused automated tests for changed code:

```sh
.venv/bin/python -m unittest -q \
  tests.test_project_paths \
  tests.test_install_anythingllm_mcp \
  tests.test_shell_commands \
  tests.test_ingest \
  tests.test_index_cli \
  tests.test_index_lifecycle \
  tests.test_library_search \
  tests.test_libsearch_mcp \
  tests.test_maintenance \
  tests.test_grounding_contract \
  tests.test_reliability_scenarios \
  tests.test_search_receipts
```

Then syntax checks:

```sh
.venv/bin/python -m compileall -q src tests
bash -n src/*.sh
```

Runtime smoke tests:

```sh
nas-down
nas-up
libdoctor --quick
```

Run one small filename scan to apply schema version 2 and validate indexing:

```sh
libscan /Volumes/ai-index/shared --source shared --mode filename
```

Test the original failure case with deliberately small pages:

```sh
librequest "what years taxes have I done?" --json --limit 2
```

Confirm:
- It reports the total number of matches.
- `aggregates.scope` is `complete_match_set`.
- All years appear in `explicit_year_tokens`, even though only two files are returned.
- A `snapshot` and `next_offset` are returned.

Use that snapshot for page two:

```sh
librequest "what years taxes have I done?" \
  --json --limit 2 --offset 2 --snapshot SNAPSHOT_FROM_FIRST_PAGE
```

Finally, restart AnythingLLM and test:

```text
@agent What years of taxes do I have?
@agent Show the folder structure under Finances.
@agent Search only my library for tax records.
```

Verify it returns real indexed paths, does not invent files, and states any coverage or truncation limitations.



qwen3:14b-q4_K_M · 2m 6s (10.15 tok/s) · Nov 21, 10:59 PM
