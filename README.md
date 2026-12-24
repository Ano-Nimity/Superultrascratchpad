Here is the complete, updated setup for **mac-local-search**—a single read-only Python MCP server that covers directory browsing (including `/Applications`), Spotlight search, macOS/hardware specs, and running processes, merged safely into your existing `anythingllm_mcp_servers.json`.

### 1. Install `uv` and Initialize the Project

```bash
# Install uv if you do not already have it
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"

# Create the MCP project directory and install the Python MCP SDK
mkdir -p ~/mcp-mac-search && cd ~/mcp-mac-search
uv init --bare
uv add "mcp[cli]"

```

*(Verification: `uv --version` prints a version and `uv run python -c "import mcp; print(mcp.__version__)"` exits `0`.)*

### 2. Create `allowlist.json` and `server.py`

`allowlist.json` limits which paths the server can traverse so your full home folder and dotfiles stay out of reach:

```bash
cat <<'EOF' > ~/mcp-mac-search/allowlist.json
{
  "roots": [
    "/Applications",
    "/System/Applications",
    "~/Documents",
    "~/Desktop"
  ]
}
EOF

cat <<'EOF' > ~/mcp-mac-search/server.py
import json
import subprocess
from pathlib import Path
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("mac-local-search")
ALLOWLIST_PATH = Path(__file__).with_name("allowlist.json")


def _allowed_roots() -> list[Path]:
    data = json.loads(ALLOWLIST_PATH.read_text(encoding="utf-8"))
    return [Path(p).expanduser().resolve() for p in data.get("roots", [])]


def _resolve_allowed(target: str) -> Path:
    resolved = Path(target).expanduser().resolve()
    for root in _allowed_roots():
        if resolved == root or root in resolved.parents:
            return resolved
    raise ValueError(f"Path not in allowlist: {resolved}")


def _run(cmd: list[str], timeout: int = 10) -> str:
    proc = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout, check=False)
    if proc.returncode != 0:
        return f"Command failed ({proc.returncode}): {proc.stderr.strip()}"
    return proc.stdout.strip()


@mcp.tool()
def list_roots() -> list[str]:
    """List configured allowlisted directories."""
    return [str(p) for p in _allowed_roots()]


@mcp.tool()
def list_directory(path: str, include_hidden: bool = False) -> list[dict]:
    """List entries in an allowlisted directory (such as /Applications)."""
    target = _resolve_allowed(path)
    if not target.is_dir():
        raise ValueError(f"Not a directory: {target}")
    entries = []
    for item in sorted(target.iterdir(), key=lambda p: p.name.lower()):
        if not include_hidden and item.name.startswith("."):
            continue
        stat = item.stat()
        entries.append({
            "name": item.name,
            "path": str(item),
            "is_dir": item.is_dir(),
            "size_bytes": stat.st_size,
        })
    return entries


@mcp.tool()
def spotlight_search(query: str, only_in: str | None = None, limit: int = 50) -> list[str]:
    """Search indexed files and apps via macOS Spotlight (mdfind)."""
    cmd = ["mdfind"]
    if only_in:
        cmd.extend(["-onlyin", str(_resolve_allowed(only_in))])
    cmd.append(query)
    out = _run(cmd, timeout=15)
    if out.startswith("Command failed"):
        return [out]
    return [line for line in out.splitlines() if line][: max(1, min(limit, 200))]


@mcp.tool()
def system_specs() -> dict:
    """Return macOS version and hardware overview."""
    return {
        "os": _run(["sw_vers"]),
        "hardware": _run(["system_profiler", "SPHardwareDataType"]),
    }


@mcp.tool()
def running_apps() -> str:
    """List currently running processes."""
    return _run(["ps", "-axo", "pid,comm"])


if __name__ == "__main__":
    mcp.run(transport="stdio")
EOF

```

*(Verification: `ls -la ~/mcp-mac-search` shows `allowlist.json`, `server.py`, `pyproject.toml`, and `uv.lock`.)*

### 3. Smoke-Test Before Touching AnythingLLM

```bash
cd ~/mcp-mac-search
uv run mcp dev server.py

```

*(Verification: MCP Inspector connects and exposes `list_roots`, `list_directory`, `spotlight_search`, `system_specs`, and `running_apps`; calling `list_directory` with `{"path": "/Applications"}` returns `.app` entries.)*

### 4. Back Up and Merge Into Your Existing `anythingllm_mcp_servers.json`

Because your config file already exists and is non-empty, back it up first, validate its JSON, and merge `mac-local-search` under `mcpServers` without overwriting your existing servers or their `env` / `anythingllm` settings:

```bash
MCP_CFG="$HOME/Library/Application Support/anythingllm-desktop/storage/plugins/anythingllm_mcp_servers.json"
UV_BIN="$(command -v uv)"
MCP_DIR="$HOME/mcp-mac-search"

# 1. Back up existing config
cp "$MCP_CFG" "${MCP_CFG}.bak.$(date +%Y%m%d%H%M%S)"

# 2. Validate JSON and merge (fails loudly if mac-local-search already exists)
python3 -m json.tool "$MCP_CFG" >/dev/null
python3 - "$MCP_CFG" "$UV_BIN" "$MCP_DIR" <<'PY'
import json, sys
cfg_path, uv_bin, mcp_dir = sys.argv[1:]
with open(cfg_path, "r", encoding="utf-8") as f:
    data = json.load(f)

servers = data.setdefault("mcpServers", {})
if "mac-local-search" in servers:
    raise SystemExit("Key 'mac-local-search' already exists; rename it in the script to avoid overwriting.")

servers["mac-local-search"] = {
    "command": uv_bin,
    "args": ["--directory", mcp_dir, "run", "python", "server.py"],
    "anythingllm": {"autoStart": True},
}

with open(cfg_path, "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
print("Merged mac-local-search into", cfg_path)
PY

```

*(Verification: `python3 -m json.tool "$MCP_CFG"` exits `0`, and your `.bak` file sits beside it.)*

### 5. Reload and Test in AnythingLLM

1. Open **Agent Skills** in AnythingLLM and click **Refresh**.
2. Confirm `mac-local-search` appears alongside your existing servers with all 5 tools enabled.
3. Run a read-only `@agent` prompt such as *"List the apps in `/Applications` and check my macOS version."*
