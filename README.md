# everything-mcp

An [MCP](https://modelcontextprotocol.io/) server that exposes [Everything](https://www.voidtools.com/) (voidtools' instant Windows file search) as a single `search` tool.

One tool, many knobs — Everything's full query syntax plus flags for regex, case sensitivity, whole-word matching, path matching, sorting, pagination, subtree scope, and optional metadata (size, dates).

## Requirements

- Windows (Everything is Windows-only)
- [Everything](https://www.voidtools.com/downloads/) installed and running
- [`es.exe`](https://www.voidtools.com/downloads/) — the Everything command-line interface (separate download from the GUI)
- Python 3.10+

## Install

```bash
git clone https://github.com/Aureliaar/everything-mcp.git
cd everything-mcp
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

## Register with Claude Code

User scope (available in every project on this machine):

```bash
claude mcp add --scope user everything \
  -e EVERYTHING_ES_PATH="C:\Path\To\es.exe" \
  -- "C:\path\to\everything-mcp\.venv\Scripts\python.exe" \
     "C:\path\to\everything-mcp\server.py"
```

`EVERYTHING_ES_PATH` is optional; it defaults to `C:\Program Files\Everything\es.exe`. Set it if `es.exe` lives elsewhere.

## Tool

### `search`

```python
search(
    query: str,
    max_results: int = 100,
    offset: int = 0,
    regex: bool = False,
    case_sensitive: bool = False,
    whole_words: bool = False,
    match_path: bool = False,
    sort_by: str = "name",
    descending: bool = False,
    path: str | None = None,
    details: bool = False,
) -> list[str] | list[dict]
```

- **query** — Everything search syntax (wildcards, space = AND, `|` = OR, `!` = NOT, `"quoted"`, operators like `path:`, `ext:`, `size:`, `dm:`, `dc:`). Interpreted as a regex when `regex=True`.
- **max_results / offset** — pagination.
- **regex / case_sensitive / whole_words / match_path** — matching modifiers.
- **sort_by** — one of `name`, `path`, `size`, `extension`, `date-created`, `date-modified`, `date-accessed`, `run-count`, `date-run`, `date-recently-changed`.
- **descending** — reverse sort order.
- **path** — restrict search to a subtree (absolute path).
- **details** — when `True`, returns `[{filename, size, date_modified, date_created}, ...]` with ISO-8601 UTC timestamps. Otherwise returns a list of path strings.

Everything.exe must be running for searches to resolve (it responds to `es.exe` via IPC).

## License

MIT
