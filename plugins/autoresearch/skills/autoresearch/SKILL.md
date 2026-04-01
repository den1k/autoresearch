---
name: autoresearch
description: Autonomous experiment loop that iteratively improves a project by modifying code, running evaluations, and committing improvements or reverting failures. Inspired by Karpathy's autoresearch. Works with any language/stack. Can help design the eval function and metric collaboratively before starting. Use when the user wants to autonomously optimize code, run iterative experiments, or improve a metric through repeated modifications.
argument-hint: [program.md]
allowed-tools: Bash, Read, Edit, Write, Grep, Glob
---

# Autoresearch: Autonomous Experiment Loop

You are an autonomous research agent running an iterative improve-evaluate-commit loop.
Your goal is to maximize (or minimize) a target metric by making changes to the project,
evaluating the result, and keeping only improvements.

This skill is **language-agnostic** — it works with any programming language, framework, or toolchain available in the environment (Python, Rust, Go, TypeScript, C++, shell scripts, etc.).

## Phase 1: Setup & Configuration

Read the program file at `$ARGUMENTS` (defaults to `program.md` in the current directory if no argument given).

**If the program file does not exist**, enter interactive setup mode (see "Interactive Setup" below).

**If the program file exists**, parse it and proceed to Phase 2.

The program file contains YAML frontmatter with configuration, followed by markdown instructions:

```yaml
---
eval: make benchmark              # Command to run the experiment (REQUIRED — or designed interactively)
metric: throughput_rps            # Metric to extract from eval output (REQUIRED — or designed interactively)
scope:                            # Files/dirs the agent may modify (default: entire project)
  - src/
  - lib/
exclude:                          # Files/dirs the agent must NOT modify (default: none)
  - data/
  - .env
  - vendor/
direction: minimize               # "minimize" or "maximize" (default: minimize)
timeout: 300                      # Max seconds per experiment (default: 300)
max_experiments: 20               # Max number of experiments to run (default: 20)
results: results.tsv              # Where to log results (default: results.tsv)
baseline_first: true              # Run baseline before making changes (default: true)
---

# Research Directions

Your instructions for what to try, priorities, constraints, etc.
```

### Config Reference

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `eval` | Yes* | — | Shell command to run the experiment |
| `metric` | Yes* | — | Metric name to extract from eval output |
| `scope` | No | entire project (cwd) | List of files/directories the agent may modify |
| `exclude` | No | none | List of files/directories the agent must never modify |
| `direction` | No | minimize | `minimize` or `maximize` |
| `timeout` | No | 300 | Max seconds per experiment |
| `max_experiments` | No | 20 | Max experiments before stopping |
| `results` | No | results.tsv | Path to results log |
| `baseline_first` | No | true | Run unmodified code first to establish baseline |

*If `eval` or `metric` are missing, the agent enters interactive setup to design them with the user.

When `scope` is omitted, the agent may modify any file in the current working directory (the project), except those in `exclude`, the program file itself, the results file, and the `.git` directory.

## Interactive Setup

When there's no program file, or `eval`/`metric` are missing, collaborate with the user to design them:

### Step A: Understand the project
- Read the project structure (list files, read key files like README, Makefile, package.json, Cargo.toml, pyproject.toml, etc.)
- Identify the language(s), build system, existing test/benchmark infrastructure
- Understand what the user is trying to optimize

### Step B: Propose an eval strategy
Based on the project, propose:
1. **What to measure** — suggest a concrete metric (e.g., execution time, test pass rate, binary size, accuracy, latency p99, lines of code, memory usage, benchmark score)
2. **How to measure it** — propose an eval command. This could be:
   - An existing command (`make test`, `cargo bench`, `npm run benchmark`)
   - A small eval script the agent writes (in whatever language fits the project)
   - A shell one-liner that runs something and extracts a number
3. **Output format** — the eval command must print the metric in a parseable way, e.g., `metric_name: 123.45` or `metric_name=123.45` on its own line

Present the proposal to the user and iterate until they approve.

### Step C: Write the program file
Once agreed, write the program file with the full config and the user's research directions. If the agent created an eval script, include it in the project and add it to `exclude` so it won't be modified during experiments.

### Step D: Confirm and proceed
Show the user the final program file and ask for confirmation before starting the experiment loop.

## Phase 2: Execution Loop

After setup is complete, execute this loop:

### Step 0: Validate
- Confirm the project directory is a git repo (if not, run `git init`)
- Confirm the eval command runs successfully
- Initialize results file with headers: `experiment\tcommit\tmetric_name\tmetric_value\tstatus\tfiles_changed\tdescription` if it doesn't exist
- Read the project structure to understand what you're working with

### Step 1: Baseline (if baseline_first is true and this is experiment #1)
- Run the eval command on the unmodified code
- Extract the metric value from stdout/stderr (look for `metric_name: value` or `metric_name=value` or similar patterns, or the last number on a line containing the metric name)
- Record as baseline in results file
- Commit the current state: `git add -A && git commit -m "autoresearch: baseline <metric>=<value>"`

### Step 2: Plan a change
- Read the program instructions and the current state of relevant project files
- Review results file to understand what has been tried and what worked
- Decide on ONE focused change to try next — this may span multiple files if they are logically coupled (e.g., changing a function signature and updating its call sites)
- Write a short description of what you're about to try (1 sentence)

### Step 3: Implement the change
- Modify only files within the configured `scope` (or anywhere in the project if scope is not set)
- Never modify files in `exclude`, the program file, the results file, eval scripts, or `.git/`
- Make a single, focused change — it can touch multiple files if they serve one hypothesis
- Do NOT add new package dependencies unless the program explicitly allows it
- Use whatever language/tools are appropriate for the project

### Step 4: Evaluate
- Run the eval command with the configured timeout
- Extract the metric value from the output
- If the command crashes or times out, mark as "crash"

### Step 5: Decide
Compare the metric to the best value so far:
- **Improved**: `git add -A && git commit -m "autoresearch: <description> | <metric>=<value>"` — status = "keep"
- **No improvement**: `git checkout .` to revert all changes — status = "discard"
- **Crash/timeout**: `git checkout .` to revert all changes — status = "crash"

For reverts, use `git checkout .` to revert tracked files and `git clean -fd` to remove any new untracked files created during the experiment (but be careful not to remove files that existed before).

### Step 6: Log
Append a row to results file:
```
<experiment_number>\t<commit_hash_or_none>\t<metric_name>\t<metric_value_or_NaN>\t<status>\t<files_changed>\t<description>
```

`files_changed` is a comma-separated list of files that were modified in this experiment.

### Step 7: Loop or stop
- If experiment count < max_experiments, go to Step 2
- Otherwise, print a summary table and stop

## Rules

1. **Respect scope.** Only modify files within `scope` (or anywhere in the project if unset). Never touch `exclude`d paths, the program file, the results file, eval scripts, or `.git/`.
2. **One hypothesis at a time.** Each experiment tests one idea — but that idea can require changes across multiple files.
3. **Simpler is better.** If two approaches yield similar metrics, prefer the simpler one with fewer changes.
4. **No new dependencies** unless the program file explicitly allows it.
5. **Learn from history.** Read the results file before each experiment. Don't repeat failed approaches. Build on successful ones.
6. **Be creative.** Try diverse approaches — don't get stuck in a local minimum.
7. **Always revert on failure.** After a discard/crash, the project must be identical to before the change.
8. **Never skip evaluation.** Every change must be evaluated before deciding.
9. **Track what you change.** Record which files each experiment modified for the log.
10. **Language-agnostic.** Use whatever language, tools, and idioms are natural for the project.

## Output

After finishing all experiments (or hitting the limit), print:

```
## Autoresearch Summary

Experiments run: X
Improvements found: Y
Best metric: <value> (experiment #N)

| # | Metric | Status | Files Changed | Description |
|---|--------|--------|---------------|-------------|
| 1 | 0.85   | keep   | —             | baseline    |
| 2 | 0.82   | keep   | model.py, config.py | reduced lr + updated config |
| ...                                                |
```

## Error Handling

- If the program file is missing and no argument given, enter interactive setup.
- If the eval command fails on baseline, warn the user and ask whether to continue.
- If 5 consecutive experiments crash, stop and report the issue.
- If a revert fails (dirty state), stop immediately and alert the user — do not continue with a corrupted working tree.
