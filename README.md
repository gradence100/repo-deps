# repo-deps

**Interactive dependency graph for any Python project.**

Point it at a Python project directory, and it scans all Python files to build an import graph, then generates a self-contained HTML page with an interactive force-directed visualization.

## Why

When you join a new Python codebase, the hardest part is usually figuring out how the modules relate to each other. `repo-deps` gives you a bird's-eye view: each module is a node, each import is an edge, and you can pan, zoom, drag, and hover to explore.

No setup, no configuration, no external dependencies (D3.js is loaded from CDN).

## Usage

### Quick start (installed)

```
# Install directly from GitHub
pip install git+https://github.com/gradence100/repo-deps.git

# Then run from anywhere
repo-deps /path/to/python/project
```

### Without install (clone only)

```
# Clone the repo, then use PYTHONPATH
git clone https://github.com/gradence100/repo-deps.git
cd repo-deps
PYTHONPATH=. python -m repo_deps /path/to/python/project
```

This creates `repo-deps.html` in the target project directory. Open it in a browser.

### Options

| Flag | Description |
|------|-------------|
| `-o FILE` | Write output to a specific file path |
| `--json-only` | Output raw JSON graph data instead of HTML |
| `--skip dir1,dir2` | Extra directory names to skip (comma-separated) |
| `--title "My Project"` | Custom page title |

### Examples

All examples below assume you've installed the package (`pip install ...`)
or are running with `PYTHONPATH=.` from the repo root.

```
# Basic usage
repo-deps .

# Custom output path
repo-deps ~/projects/myapp -o ~/Desktop/deps.html

# JSON output (for scripting or further processing)
repo-deps . --json-only -o graph.json

# Skip virtual environments and build artifacts
repo-deps . --skip venv,build,dist
```

## Output

A single HTML file that opens in any modern browser. The graph is:

- **Interactive**: drag nodes, zoom with scroll, pan with click-drag on background
- **Self-contained**: all styles, scripts, and data are embedded in one file. D3.js is loaded from CDN for the force simulation; if you open the file offline, the graph still renders and you can still explore static node positions and hover info, just without animated force layout
- **Informative**: hover a node to see its file path and import counts
- **Responsive**: resizes with the browser window

## How It Works

1. Discovers all `.py` files under the given directory (skipping `.git`, `__pycache__`, `venv`, etc.)
2. Parses `import` and `from ... import` statements from each file
3. Resolves local imports to their file paths (stdlib and common third-party packages are filtered out)
4. Generates a D3.js force-directed graph with nodes for modules and edges for dependencies

The force layout runs in the browser, so the graph is always interactive and adjusts as you drag nodes.

## Install

```
pip install git+https://github.com/gradence100/repo-deps.git
```

Then run from anywhere:

```
repo-deps /path/to/project
```

## License

MIT
