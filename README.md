<div align="center">

<img src="docs/banner.svg" alt="showcase — Six repos. One binary." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-fb7185?style=flat-square)](https://novaterraventures.digital/showcase/)

**Six repos. One binary.**


Site: https://novaterraventures.digital/showcase/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

`showcase` is one [Blood](https://github.com/anomalyco/blood) binary that pulls in all five published Blood library repos — `blood_apps` (vein), `blood_agents` (pulse), `blood_std` (marrow), `blood_asi` (sanguine) and `blood_tui` (corpuscle) — and dispatches them through subcommands. Each library is fetched by tag from its own GitHub repo, named by its package name. `transfuse` (blood-ext) is docs and editor snippets only, so it is not a dependency.

![showcase running in a terminal](docs/screenshot.png)

## What it does

- `showcase lines [FILE]` — count lines (vein's `blood_apps.count_lines`).
- `showcase words [FILE]` / `chars [FILE]` — count words and Unicode scalar values.
- `showcase json [FILE]` — pretty-print JSON with two-space indentation.
- `showcase even` / `csv` / `uuid` — marrow helpers: even-number sum, comma join, UUID canonical form.
- `showcase passk N C K` / `usage [FILE]` — sanguine's pass@k estimator and usage-log summary.
- `showcase tool NAME ARGS` — pulse's tool dispatcher (`echo`, `count`).
- `showcase agent ENDPOINT PROMPT [MAX_STEPS]` — pulse's real HTTP tool loop.
- `showcase tui` — corpuscle's counter TUI.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood pkg lock        # verifies the 16 dependencies fetched by tag
blood check
blood test
blood build showcase.main -o showcase
./showcase lines
```

Dependencies are declared in `showcase/package.blood` with `.Git { url, tag: "v0.3.0" }` and are named by **package name** (`blood_apps`, `blood_agents`, `blood_std`, `blood_asi`, `blood_tui`), not by repo name. The workspace root grants the HTTP and TUI capability trees:

```blood
Workspace {
    members: ["showcase"]
    grants: [
        Grant { via: ["blood_agents", "http", "schedule"], caps: [.Clock] }
        Grant { via: ["blood_agents", "http", "tls"], caps: [.Fs] }
        Grant { via: ["blood_agents", "http", "tls.io"], caps: [.Fs, .Net] }
        Grant { via: ["blood_tui", "tui"], caps: [.Env], allow_ffi: true }
    ]
}
```

## Usage

```sh
$ printf 'a\nb\nc\n' | ./showcase lines
3

$ printf 'one two three\n' | ./showcase words
3

$ printf '{"a":1,"b":[2,3]}' | ./showcase json
{
  "a": 1,
  "b": [
    2,
    3
  ]
}

$ ./showcase even
12

$ ./showcase csv
1,2,3

$ ./showcase passk 10 3 2
0.5333333333333334

$ ./showcase tool echo hi
hi
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0

$ blood build showcase.main -o showcase
ok: built showcase.main -> ./showcase
```

Each library also passes its own tests after the 0.3.0 split: vein 7, pulse 7, marrow 4, sanguine 4, corpuscle 2.

## How it works

- `showcase/main.blood` — dispatch over `std.os.args()`, one `match` arm per subcommand.
- `showcase/package.blood` — five `.Git` deps at `v0.3.0` plus `http` and `terminal` from `.Blood`.
- `workspace.blood` — the root grants needed for the HTTP client and TUI capability trees.
- The libraries were split at 0.3.0 so each repo's root is a library (no `main`) and its CLI lives in `cli/`.

## Project layout

| Path | What it is |
| --- | --- |
| `showcase/main.blood` | The dispatcher and its test |
| `showcase/package.blood` | Package manifest with the five `.Git` deps |
| `workspace.blood` | Workspace members and grants |
| `docs/quick-card.md` | transfuse editor quick card |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/blood-showcase/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
