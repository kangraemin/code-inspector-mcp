# Code Inspector MCP

An [MCP](https://modelcontextprotocol.io) server that lets Claude Code check a Kotlin or Android project. It runs Detekt, Ktlint and Android Lint together and turns their findings into one score out of 10, with a pass or fail.

**한국어 요약:** Claude Code에서 Kotlin/Android 프로젝트의 코드 품질을 검사하는 MCP 서버예요. Detekt·Ktlint·Android Lint를 동시에 돌려 10점 만점 점수로 합치고, 복잡도·중복·테스트 커버리지도 함께 보여 줘요. 아직 0.1.0 초기 버전이라 아래 [Known gaps](#known-gaps)를 먼저 읽어 주세요.

Ask Claude to inspect a project and the summary has this shape (made-up numbers):

```text
detekt: 8.5/10 ✅
ktlint: 9.2/10 ✅
android_lint: ⚠️ (not installed)
complexity: 2 violation(s)
duplication: 3.1%
coverage: 72.5%
overall: 8.8/10 PASS ✅
```

The full result also lists each issue with its file, line, rule, message and severity.

## What is interesting here

- **Three report formats, one issue model.** Detekt XML, Ktlint JSON and Android Lint XML are parsed into the same `Issue` type, so scoring and filtering do not care which tool found a problem. See [`models.py`](src/code_inspector/models.py) and [`inspectors/`](src/code_inspector/inspectors).
- **A tool that is not installed is left out of the score.** The checks run concurrently. A tool that is not found is marked unavailable, and the overall score is a weighted average of the rest. A tool that starts and then fails is different: it scores 0 (see [Known gaps](#known-gaps)). See `inspect` in [`server.py`](src/code_inspector/server.py).
- **The score accounts for project size.** Deductions are divided by the number of Kotlin files, so ten warnings cost a small project more than a large one. See [`scoring.py`](src/code_inspector/scoring.py).
- **Claude can write the config.** `inspect_init` returns the project's Kotlin sources, build files and hints such as "uses Compose" or "uses Hilt". Claude can read those, then save suitable settings through `inspect_config`.

## How it works

```mermaid
flowchart LR
  C[Claude Code] -->|inspect| S[MCP server]
  S --> D[Detekt]
  S --> K[Ktlint]
  S --> A[Android Lint]
  D --> I[Shared issue list]
  K --> I
  A --> I
  I --> O[Weighted score, pass or fail]
  S --> M[Complexity, duplication, coverage]
  M --> R[Result]
  O --> R
```

Each tool's score is `10 - (sum of deductions / Kotlin files × 10)`, never below 0. By default an error deducts 0.3, a warning 0.1 and an info 0.05. Ktlint issues all count as warnings.

Complexity, duplication and coverage are reported next to the score. They do not change it.

| Metric | How it is measured |
|---|---|
| Complexity | Regex count of branch keywords per function, plus one. The summary shows how many files have a function over the limit |
| Duplication | Hash comparison of every 5-line window, ignoring blank lines and lines that start a comment |
| Coverage | Line counters from an existing JaCoCo XML report. It does not run your tests |

## Quick start

You need [uv](https://docs.astral.sh/uv/) and **Python 3.13 or newer**. The package metadata says 3.10, but the ignore filter uses a `pathlib` method added in 3.13.

```bash
git clone https://github.com/kangraemin/code-inspector-mcp.git
claude mcp add code-inspector -- uv run --python 3.13 --directory /path/to/code-inspector-mcp code-inspector
```

Then install the checkers you want:

| Checker | What the server looks for |
|---|---|
| [Detekt](https://detekt.dev) | A `detekt-cli` command on your PATH. Homebrew's `detekt` formula installs it as `detekt`, so add a link or wrapper named `detekt-cli` |
| [Ktlint](https://github.com/ktlint/ktlint) | A `ktlint` command on your PATH (`brew install ktlint`) |
| Android Lint | An executable `gradlew` in the project root. The server runs `./gradlew lintDebug` |

## Tools

| Tool | Parameters | What it does |
|---|---|---|
| `inspect` | `path` (`"."`), `scope` (`"changed"` or `"all"`), `fix` (`false`), `threshold` (config value or `7.0`) | Runs the checks. With `fix=true`, a failing result also groups issues by rule. It never edits your code |
| `inspect_init` | `path` | Returns Kotlin files, root config files, modules and architecture hints. Files over 50,000 characters are listed without content |
| `inspect_config` | `path`, `action` (`"read"`, `"update"`, `"reset"`), `updates` | Reads or merges settings. `reset` deletes the config file |

`inspect_init` sends all that source text to Claude in one reply, so expect it to be large on a big project.

## Configuration

Settings live in `.code-inspector.json` at the root of the inspected project. Every field is optional. These are the defaults:

```json
{
  "threshold": 7.0,
  "inspectors": {
    "detekt": { "enabled": true, "weight": 0.4 },
    "ktlint": { "enabled": true, "weight": 0.3 },
    "android_lint": { "enabled": true, "weight": 0.3 }
  },
  "metrics": {
    "complexity": { "enabled": true, "max_per_function": 15 },
    "duplication": { "enabled": true },
    "coverage": { "enabled": true, "min_percent": 80.0 }
  },
  "severity_weights": { "error": 0.3, "warning": 0.1, "info": 0.05 },
  "ignore": ["**/generated/**", "**/build/**"]
}
```

If you write `inspectors` yourself, list all three tools with their weights. A tool or weight you leave out counts as `1.0`, not as the default above.

The schema also accepts `duplication.min_tokens`, the per-tool `config` and `disabled_rules`, and an `architecture` block. The checks do not use them yet.

## Known gaps

- **`scope="changed"` currently checks the whole project.** The path filter is passed to `git diff` in a form git rejects, and the server then falls back to a full scan.
- **The Gradle fallback for Detekt does not read Gradle's report.** Without `detekt-cli`, a successful `./gradlew detekt` is scored 10 with no issues listed. If the project has a `gradlew` but no `detekt` task, the command fails and Detekt scores 0.
- **A checker that starts but fails scores 0** and still counts toward the overall score.
- `&&` and `||` are counted toward complexity only when written without spaces around them.
- If no checker is available, the overall score is 0 and the result is a fail.
- Duplicate windows overlap, so the duplication figure is a rough signal and can exceed 100%.
- With several Android Lint or JaCoCo reports in a project, only the first one found is read.
- There is no automated test suite in the repository.

## Project layout

```text
src/code_inspector/
  server.py       the three MCP tools
  inspectors/     Detekt, Ktlint and Android Lint runners and parsers
  metrics/        complexity, duplication, coverage
  scoring.py      score formula
  config.py       settings and defaults
```
