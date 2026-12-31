# python-preset-ianf-strict-2

The tools, settings and tasks that Python projects on the ianf-strict-2 setup
share. It is the Python counterpart of go-preset-ianf-strict-2.

## What it is

A preset: it names and pins the tools a project's checks run, holds their
settings, and gives every project the same tasks, with Go's names and meanings.
It holds no check of its own and no code a project calls.

It is a Python package. Its dependencies are the tools, each pinned exactly, so
a project that takes it as a dev dependency gets those versions in its
`uv.lock`, the same in the main worktree, a pool worktree and CI. Its package
directory, `src/python_preset_ianf_strict_2/`, holds the files a project uses,
so they reach a project inside the package, wherever uv installed it.

## What a project gets

| File | What it holds | How a project uses it |
|---|---|---|
| `pyproject.toml` | The tools, pinned: ruff, basedpyright, pytest, pytest-xdist and vulture | `python-preset-ianf-strict-2` in its `dev` dependency group, from `[tool.uv.sources]` |
| `src/python_preset_ianf_strict_2/plugin.json` | The devbox packages (Python, uv, go-task, coupled, guardrail-integrity) and `UV_PYTHON_DOWNLOADS=never` | `"include": ["path:$HOME/projects/python/presets/python-preset-ianf-strict-2/src/python_preset_ianf_strict_2/plugin.json"]` in its `devbox.json` |
| `src/python_preset_ianf_strict_2/Taskfile.project.yml` | `setup`, `pre-commit`, `check`, `fix`, `fix:check`, `lint`, `analyze`, `test:unit`, `test:all` (alias `test`) and `dead-code-report`, each run in the project's directory | Each task in its `Taskfile.yml` runs `task -t <preset>/Taskfile.project.yml <task>` |
| `src/python_preset_ianf_strict_2/ruff.toml` | ruff's rules and settings | The tasks pass it with `--config` |
| `src/python_preset_ianf_strict_2/pyrightconfig.json` | basedpyright's settings | The tasks pass it with `--project` |
| `src/python_preset_ianf_strict_2/guardrail-integrity.toml` | What must hold in a project for the preset's checks to apply to it, with the message for each failure, and which files are the project's Python files | `lint` passes it to [guardrail-integrity](https://github.com/ianflanagan1/guardrail-integrity)'s `check`, and the tasks that take the project's Python files to its `files` |
| `.github/workflows/check.yml` | CI: `task setup`, then `task check`, on each push and pull request, each action pinned by commit SHA | A reusable workflow: `uses: ianflanagan1/python-preset-ianf-strict-2/.github/workflows/check.yml@<commit SHA>`. It can't pass until the preset is published, since CI can't reach a path on this machine |

A project finds the preset's directory in its own `.venv`, with
`importlib.resources.files("python_preset_ianf_strict_2")`, once `task setup`
has run `uv sync`. cli-kit's `Taskfile.yml` is the example to copy. pytest's
settings are given on its command line, so a project needs none of its own.

A project can't add settings of its own for ruff, basedpyright, pytest or
vulture: `lint` refuses them, because the tasks pass the preset's on the command
line and would ignore a project's, or a project's would change what the checks
mean.

Every check reads the project's Python files that git tracks, or that are
untracked and not ignored, except those under a top-level `examples/`
directory. That directory holds code standing in for another project, such as
coupled's demo, which has a layout of its own and is broken on purpose in
places. No other path can be left out.

| Task | Runs |
|---|---|
| `fix` | Every fixer, fixes applied: `uv sync` (which brings `uv.lock` and `.venv` in line with `pyproject.toml`), ruff's safe fixes, `ruff format`, and the preset's `pre-commit-hook` copied to the project's `.githooks/pre-commit`, made executable. The hook only runs `task pre-commit`, so every project commits it byte for byte. It fails only when a tool errors, never on a finding it can't fix |
| `fix:check` | The same without fixing: `uv lock --check`, `ruff check --diff`, `ruff format --check`, and a comparison of `.githooks/pre-commit` with the preset's hook. It fails if any would change a file |
| `lint` | `guardrail-integrity`, which checks the pinned Python (devbox's, the release `plugin.json` pins, with `requires-python` at its minor release and no `.python-version`), the ban on comments that turn a check off, the ban on a project's own tool settings and, unless `CI=true`, that git looks for hooks in `.githooks`, which `task setup` sets in each clone: without it every commit skips `pre-commit`; and `coupled`, over the whole repository, which the project may be a directory of |
| `analyze` | ruff, basedpyright, vulture at 100% confidence and `uv audit` |
| `test:unit` | pytest, every test not marked `integration` |
| `test:all` (alias `test`) | pytest, every test, including those marked `integration`, which need real outside services |
| `pre-commit` | `fix`, `lint`, `analyze`, `test:unit`, in that order: the fast local gate a project's git pre-commit hook runs |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`: for CI, and changes nothing |
| `dead-code-report` | vulture down to its default 60% confidence. It checks nothing, so it's apart from `check` |

The tools run with `uv run --locked`, which fails if `uv.lock` is stale, so a
check never runs a tool the lock doesn't name. `fix` runs `uv sync` first, so
in `pre-commit` the lock is up to date before anything else runs.

devbox's Python plugin sets `UV_PROJECT_ENVIRONMENT` to the `.venv` beside the
`devbox.json` it runs from, so uv in a project always works on that project's
`.venv`, a pool worktree's on the pool worktree's own.

## Tools

### In use

| Tool | How |
|---|---|
| ruff | `analyze`, and its safe fixes in `fix`, with the rules `ruff.toml` selects: a broad curated set (see the file for each one left out, and why) |
| ruff format | `fix`, and with `--check` in `fix:check` |
| basedpyright | `analyze`, with `typeCheckingMode: "all"`, every report an error, and `# type: ignore` comments not honoured; run once as Darwin and once as Linux, since under `pythonPlatform: "All"` some stubs (psutil's memory tuples) fall back to `Any` |
| vulture | `analyze` at 100% confidence, the only level with no false positives; `dead-code-report` below it |
| `uv audit` | `analyze`: fails on a locked dependency with a known vulnerability |
| `uv sync` / `uv lock --check` | `fix` / `fix:check`: `uv.lock` follows `pyproject.toml` |
| pytest | `test:unit` and `test:all`, with `--strict-markers`, `--strict-config`, `xfail_strict` and `-W error`, so any Python warning fails, on a worker per CPU (pytest-xdist's `-n auto`); a skipped test passes, and `-rs` prints its reason |
| coupled | `lint`; pinned in `plugin.json` |
| guardrail-integrity | `lint`, with `guardrail-integrity.toml`, and to list the project's Python files; pinned in `plugin.json` |

### Decided against, for now

| Rule or tool | Why |
|---|---|
| ruff C901 and pylint's counts (PLR0911 to PLR0917, PLR0904) | They count each case of a `match`, so an exhaustive match over a large union fails them however simple it is |
| ruff T20, EM, and other rules that ban by place | What may print or do I/O depends on a declaration's role, which no ruff rule knows |
| ruff S603 and S310 | They report every subprocess call and every `urlopen` whose argument isn't a literal, however it was checked, so no code clears them but a suppression |
| ruff S607 | It reports every program started by its name, such as `["git", ...]`, though a tool means to run the one PATH gives it, which devbox puts first; only a hard-coded absolute path, which isn't portable, or code that hides the name from ruff would clear it |
| ruff ISC003 | It asks for implicit string concatenation, which basedpyright's `reportImplicitStringConcatenation` forbids |
| ruff N818, TRY003 | An exception's name is API and needn't end in `Error`; cli-kit's outcomes carry their message as an argument |
| mypy | basedpyright reports more (`reportAny`, `reportUnknown*`, `reportImplicitOverride`, `reportUnusedCallResult`) |
| vulture below 100% in `analyze` | It reports each command's `register` and many dataclass fields, and a whitelist would be a list of suppressions |

### Reading JSON and TOML

basedpyright reports every value `json.load` and `tomllib.load` return, since
it's `Any`, and every container `isinstance` narrows from `object`, since its
items are `Unknown`. A project decodes them with msgspec instead
(`msgspec.json.decode(data, type=...)`, `msgspec.toml.decode` or
`msgspec.convert`) into `@final` frozen dataclasses, catching
`msgspec.DecodeError`. ruff's `banned-api` reports the standard library's.

## Local development

The preset isn't published yet, so a project names it by absolute path,
editable, in `[tool.uv.sources]`: a change here reaches every project at once,
as a change to the Go preset does through the shared workspace. Once it's on
GitHub with a tag, each project names it by tag instead, as it does cli-kit.

## Developing

Run `devbox run -- task setup` once after cloning: it turns on the git
pre-commit hook in `.githooks/` and builds `.venv`. Before each commit the hook
runs `task pre-commit`, which gives this repository the checks it gives every
project, and adds the fixers' changes to the commit. Stage everything first
(`git add -A`): the hook refuses a commit that leaves changes unstaged or files
untracked. `devbox run -- task check` is CI's version. `devbox run -- task
--list` lists the rest.

To run parallel Claude Code sessions, each in its own worktree, start each with
`task pool:start` from the repository root. That needs the pool-worktrees
repository cloned at `~/projects/go/pool-worktrees`; the other tasks work
without it.
