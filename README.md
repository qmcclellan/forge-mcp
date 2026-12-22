# forge-mcp

**forge-mcp lets an AI coding assistant look up real facts about my Forge project tool instead of guessing, and it can't change anything while it does.**

It is a small [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. Claude Code, or any other MCP client, connects to it and can ask questions like "which templates does Forge have?", "what files does the `python-worker` template create?" or "what does `forge doctor` check?". The answers come straight from a Forge checkout on disk.

[Forge](https://github.com/qmcclellan/forge) is my command-line tool that starts new software projects from tested templates. forge-mcp is its read-only companion. Built by [Quentin McClellan](https://quentinmcclellan.com).

## Why it matters

An assistant that works from memory will invent template names, file paths and commands. Giving it a narrow, read-only window into the real source fixes that without handing it the keys:

- **Grounded answers.** Every answer is read from the Forge files, or from mappings that tests tie back to Forge's source.
- **Read-only by design.** No write tools, no shell commands, and no network calls during normal use. Validation commands come back as plain text marked `"executed": false`.
- **Locked to one folder.** Every requested path is checked before it is read: no `..`, no absolute paths, no symlinks, no binary files, and nothing over 64 KB. Errors come back as structured codes and don't reveal host paths.
- **Fails closed.** If the Forge folder isn't set, or doesn't look like Forge, the server refuses to start.
- **CI that tests a clean install.** An earlier release declared a dependency range that let a fresh install pull `mcp` 2.0, which removed the API this server uses. My existing virtualenv hid the problem. The fix pinned `mcp[cli]>=1.28,<2`, and the CI workflow now installs from scratch on every pull request so that kind of break shows up in the log.

## Try it

Needs Python 3.10 or newer and a copy of Forge.

```bash
git clone https://github.com/qmcclellan/forge.git
git clone https://github.com/qmcclellan/forge-mcp.git
cd forge-mcp
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

forge-mcp --version
forge-mcp --forge-root ../forge
```

The last command starts the server on stdio and waits for an MCP client. Press Ctrl-C to stop it. You can set `FORGE_REPOSITORY_ROOT` instead of passing `--forge-root`.

To use it from Claude Code, see [docs/claude-code-setup.md](docs/claude-code-setup.md) and [examples/claude-code.mcp.json](examples/claude-code.mcp.json).

## Tools

| Tool | What it answers |
|---|---|
| `get_forge_overview` | Forge version, CLI entry point, capabilities, templates, which docs are present |
| `list_templates` | Available templates with language, runtime and tags |
| `get_template_summary` | One template: purpose, files, variables, what it generates |
| `list_template_files` | Sorted file list for one template |
| `read_template_file` | One text file inside a template |
| `get_project_structure` | The folder layout Forge creates for each template type |
| `get_validation_commands` | The commands to check a generated project, as text (never run) |
| `read_forge_document` | A Forge doc by name from a fixed allowlist (README, runbook, architecture and others) |
| `explain_forge_doctor` | What `forge doctor` checks and which checks are required |
| `get_template_change_checklist` | The steps for changing a Forge template safely |

Full inputs, outputs and error codes: [docs/tool-contract.md](docs/tool-contract.md).

## How it works

```mermaid
flowchart LR
    C[Claude Code or another MCP client] -->|stdio| S[server.py<br/>10 read-only tools]
    S --> K[services.py<br/>answers and mappings]
    K --> R[repository.py<br/>file reads]
    R --> P[paths.py<br/>path safety checks]
    P --> F[(Forge checkout<br/>read only)]
```

forge-mcp never imports Forge's Python code or runs its CLI. It only reads files under the one folder you point it at. More detail: [docs/architecture.md](docs/architecture.md) and [docs/security-boundary.md](docs/security-boundary.md).

## Tests and CI

```bash
python3 -m pytest -q
```

The suite (about 135 tests) covers path safety, startup checks, each tool's output, the exact tool list and the declared `mcp` dependency range. It runs against a small Forge-shaped fixture in `tests/fixtures/`, so it doesn't need a real Forge checkout.

GitHub Actions runs the suite on every pull request to `main`, in a clean Python 3.12 environment with no cache, and logs which `mcp` version was installed. Comments like `KS-0046` point to issue IDs in my private backlog.

## What it doesn't do

forge-mcp is version 0.1.1 and read-only on purpose. It doesn't create projects, edit templates, touch Git, or talk to Nexus or any other service. Forge itself does those things.

## More

- Forge: [github.com/qmcclellan/forge](https://github.com/qmcclellan/forge)
- Portfolio: [quentinmcclellan.com](https://quentinmcclellan.com)
