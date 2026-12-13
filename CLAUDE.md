# python-preset-ianf-strict-2

See README.md.

## Checks

Every linter, analyzer and unit test runs from the git pre-commit hook,
`.githooks/pre-commit`, which `task setup` turns on. It runs `task
pre-commit`, the fast local gate, which adds what the fixers changed to the
commit. That task refuses to run while the working tree has unstaged changes
or untracked files, so commit with `git add -A && git commit -m "…"`, and
stage everything before running it by hand. No Claude
Code hook checks this project: static-checks leaves alone a project with a
`pre-commit` task.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix` | Every fixer, fixes applied: `uv sync`, ruff's safe fixes and `ruff format`. Fails only when a tool errors, never on a finding it can't fix |
| `fix:check` | The same without fixing: `uv lock --check`, `ruff check --diff`, `ruff format --check`; fails if any would change a file |
| `lint` | The project's own rules: the pinned Python, no comment that turns a check off, no tool settings of the project's own, and `coupled` |
| `analyze` | ruff, basedpyright (`typeCheckingMode: "all"`), vulture at 100% confidence and `uv audit` |
| `test:unit` | pytest, every test not marked `integration` |
| `test:all` (alias `test`) | pytest, every test |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, in that order, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI, and changes nothing |

Each task in `Taskfile.yml` runs the one of the same name in
`src/python_preset_ianf_strict_2/Taskfile.project.yml`, so this repository gets
the checks it gives every project.

## Tools and layout

- This repository is a preset: it pins tools and holds their settings and the shared tasks. It holds no check of its own and no code a project calls. A check a tool can't provide belongs in a repository of its own, which the preset then pins.
- The files projects use are in `src/python_preset_ianf_strict_2/`, so they reach a project inside the installed package: `Taskfile.project.yml`, `ruff.toml`, `pyrightconfig.json` and `plugin.json`. `Taskfile.yml`, `devbox.json` and `pyproject.toml`'s own settings are this repository's. A tool's pin is in `pyproject.toml`'s `dependencies`; Python, uv, go-task and coupled are in `plugin.json`.
- Projects name this checkout by absolute path, editable, until it is published, so a change to a project-facing file takes effect in every project at once: run `devbox run -- task check` in cli-kit after one.
- When a rule is left out or a tool decided against, record why in the file that leaves it out and in README.md's "Decided against" table.

Parallel agent sessions each work in a slot of the agent worktree pool
(`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by
`.agent-worktrees.toml`. A slot is at `~/agent-worktrees/python/presets/python-preset-ianf-strict-2/slot-NN`,
so a path to anything outside the repository must not be relative. Each slot
builds its own `.venv` from `uv.lock`. Projects use the main checkout's copy, so
a change made in a slot reaches them only when it lands.

@~/projects/agent-worktrees/AGENT.md
