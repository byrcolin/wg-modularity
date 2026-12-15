# 0014 - Tooling contract

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | All |
| **Blocked by** | — |
| **Reviewing SIGs** | SIG-UI-UX, SIG-Build, SIG-Core |
| **Decided by / date** | — |

## Question

What is the contract between the CLI, AI agents, the GUI, CMake and the engine?

## Context

- o3de-cli has a single-document `--json` output, error codes and an MCP server with 18 tools.
- o3de-pilot calls o3de-cli's internal functions directly: 72 imports, including private ones.
- The fork's `development` branch removed about 19,000 lines of duplicated object management from `scripts/o3de` and stopped building the Project Manager.
- The CLI crashes on a default Windows console with `UnicodeEncodeError` after writing files.
- Pilot stores AI provider keys as plaintext YAML.

## First leaning

1. **The CLI is the API.** Every capability is a command with `--json` output and stable error codes, including the full chain of references that explains an error.
2. **MCP tools are generated from the command definitions**, so they can never drift from the CLI.
3. **The GUI calls only CLI commands.** Either one process per command, or a long-running `o3de serve` mode speaking JSON-RPC if speed requires it. It never imports internals. Every GUI action can be shown and replayed as a CLI command.
4. **AI features in the GUI act only through the CLI**, so a headless agent can do everything they can.
5. **The CLI installs standalone:** pip or pipx, and eventually single-file executables. "Download the CLI and run it" must be true on all three desktop platforms.
6. **Basics:** UTF-8-safe output on Windows consoles; secrets in the OS keychain; exit codes that never misreport partial success.
7. **The engine keeps only build-time tooling.** `scripts/o3de` object management and the Project Manager retire only once the CLI and pilot replace them, coordinated with SIG-UI-UX.

## Salvage

- The o3de-cli `--json` format, error codes and MCP server.
- The pilot UI.
- The fork's `scripts/o3de` retirement work.
