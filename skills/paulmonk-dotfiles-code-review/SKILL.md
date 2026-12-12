---
name: glab-code-review
description: Run a code review using specialised agents. Use when asked to review code, review a PR/MR, or check code quality.
allowed-tools: Bash, Read, Glob, Grep, Task
argument-hint: "[review-aspects] or [PR/MR number or URL]"
disable-model-invocation: true
---

# Code Review

Run a code review using multiple specialised agents, each
focusing on a different aspect of code quality.

## When to Use

- User asks to review code, a PR, or an MR
- Running quality checks before merging
- Auditing code for bugs, style, or test coverage

## When NOT to Use

- Reviewing a single line or trivial change (just read it)
- Linting or formatting only (run the linter directly)

## Arguments

`$ARGUMENTS`: optional. Review aspects (`tests`, `errors`,
`comments`, `types`, `simplify`, `all`), a PR/MR number, or a
URL. Defaults to all applicable aspects on the current diff.

## Usage

```text
/glab-code-review [aspects]           # Review local changes (git diff)
/glab-code-review [number-or-URL]     # Review a specific PR/MR
/glab-code-review tests errors        # Review specific aspects only
```

## Workflow

### 1. Detect Forge

Detect the forge from the git remote URL:

```bash
git remote get-url origin
```

| Remote pattern          | Forge  | CLI    | View command       |
| ----------------------- | ------ | ------ | ------------------ |
| `github.com`            | GitHub | `gh`   | `gh pr view`       |
| `gitlab.com` or custom  | GitLab | `glab` | `glab mr view`     |

Store the detected forge, CLI, and terminology (PR vs MR)
for use throughout the review.

### 2. Determine Review Scope

- If argument is a number or URL: fetch with the detected
  CLI (`gh pr view` or `glab mr view`)
- If not possible check for a git worktree (use wt) for the branch
- Otherwise: use `git diff` to identify changed files
- Parse arguments for specific review aspects

### 3. Available Review Aspects

| Aspect     | Agent Focus                              | When Applicable         |
| ---------- | ---------------------------------------- | ----------------------- |
| `code`     | Coding standards compliance, bugs, code quality | Always              |
| `tests`    | Test coverage quality and completeness   | Test files changed      |
| `errors`   | Silent failures, error handling          | Error handling code     |
| `comments` | Documentation accuracy                   | Comments added/modified |
| `types`    | Type design and invariants               | New types introduced    |
| `simplify` | Clarity and maintainability              | After passing review    |
| `all`      | Run all applicable reviews               | Default                 |

### 4. Launch Review Agents

For each applicable aspect, launch a specialised review
agent:

**Sequential approach** (default): Easier to understand,
each report completes before next
**Parallel approach** (add `parallel` argument): Faster
for comprehensive review

**Orchestration guidance:**

- **Sequential** when agents build on each other's output:
  code-reviewer, code-simplifier, comment-analyzer
  (each refines the previous)
- **Parallel** when agents analyse independently:
  type-design-analyzer + silent-failure-hunter
  (no shared context needed)
- After fixes, re-run code-reviewer to verify resolution
  before closing review

### 5. Review Agents

| Agent                        | Aspect     | When to Run             |
| ---------------------------- | ---------- | ----------------------- |
| `code-reviewer`              | `code`     | Always                  |
| `code-test-analyzer`         | `tests`    | Test files changed      |
| `code-silent-failure-hunter` | `errors`   | Error handling code     |
| `code-comment-analyzer`      | `comments` | Comments added/modified |
| `code-type-design-analyzer`  | `types`    | New types introduced    |
| `code-simplifier`            | `simplify` | After passing review    |

Each agent has detailed instructions in its file. Key outputs:

- **code-reviewer**: Confidence scores 0-100, only reports >= 80
- **code-test-analyzer**: Criticality ratings 1-10 (10 = essential)
- **code-silent-failure-hunter**: Severity levels CRITICAL/HIGH/MEDIUM
- **code-comment-analyzer**: Identifies comment rot and
  misleading elements
- **code-type-design-analyzer**: Rates 4 dimensions 1-10 each
- **code-simplifier**: Preserves functionality while improving clarity

### 6. Aggregate Results

After agents complete, summarise findings by severity:

```markdown
# Code Review Summary

## Critical Issues (X found)

- [agent]: Issue description [file:line]

## Important Issues (X found)

- [agent]: Issue description [file:line]

## Suggestions (X found)

- [agent]: Suggestion [file:line]

## Strengths

- What's well-done in this code

## Recommended Actions

1. Fix critical issues first
2. Address important issues
3. Consider suggestions
4. Re-run review after fixes
```

## Examples

**Full review of local changes:**

```text
/glab-code-review
```

**Review specific PR/MR:**

```text
/glab-code-review 123
/glab-code-review https://github.com/org/repo/pull/123
/glab-code-review https://gitlab.com/org/repo/-/merge_requests/123
```

**Specific aspects only:**

```text
/glab-code-review tests errors    # Test coverage and error handling only
/glab-code-review comments        # Documentation accuracy only
/glab-code-review simplify        # Code simplification only
```

**Parallel execution:**

```text
/glab-code-review all parallel    # Launch all agents in parallel
```

## Output Format

For PR reviews, post a comment back to the user
(NOT on the pull request itself) using this format:

```markdown
### Code Review

Found X issues:

1. **[CRITICAL]** Brief description (coding standards say "...")
   [file:line link with full SHA]

2. **[IMPORTANT]** Brief description
   [file:line link with full SHA]

---

Or if no issues:

### Code Review

No issues found.
```

## Notes

- Use the detected CLI (`gh` or `glab`) for forge
  interactions, not web fetch
- Never post comments to the gitlab MR, just print to the screen
- Agents filter output by confidence >= 80. See individual
  agent definitions for scoring details.
- Cite and link each issue (include coding standards
  reference if applicable)
- Links must use full SHA:
  - GitHub: `https://github.com/org/repo/blob/abc123.../file.ts#L13-L17`
  - GitLab: `https://gitlab.com/org/repo/-/blob/abc123.../file.ts#L13-17`
- Run early (before creating PR) rather than after
- Focus on changes, not entire codebase
- Re-run after fixes to verify resolution
