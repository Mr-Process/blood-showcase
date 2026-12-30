# showcase — quick card (transfuse)

Editor snippets and docs for the showcase workspaces. `transfuse` ships the snippets; `showcase` is where they get used.

| Subcommand | Call it |
| --- | --- |
| `showcase lines [FILE]` | `blood_apps.count_lines` |
| `showcase words [FILE]` | `blood_apps.count_words` |
| `showcase chars [FILE]` | `blood_apps.count_chars` |
| `showcase json [FILE]` | `blood_apps.format_json` |
| `showcase even` | `blood_std.sum_even` |
| `showcase csv` | `blood_std.join_csv` |
| `showcase uuid [TEXT]` | `blood_std.canonical_uuid` |
| `showcase passk N C K` | `blood_asi.pass_at_k` |
| `showcase usage [FILE]` | `blood_asi.summarize_usage` |
| `showcase tool NAME ARGS` | `blood_agents.run_tool` |
| `showcase agent ENDPOINT PROMPT` | `blood_agents.run_agent` |
| `showcase tui` | `blood_tui.run_counter` |

## Gotchas

1. **Name a `.Git` dep by its package name, not the repo name.** `blood_apps` points at `vein.git`; naming it `vein` fails with `package name mismatch`.
2. **A fetched package may not wire `std.sys.Host`.** The library repo's root has no `main`; the CLI is a `cli/` workspace member.
3. **Grants live in the root workspace**, one per target package (keyed by the last name in `via`).
