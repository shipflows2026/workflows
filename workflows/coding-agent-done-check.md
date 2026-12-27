# Let a script decide when a coding agent is done

Source page: https://shipflows.app/workflows/coding-agent-done-check

Run coding agents unattended, then have a short script check the report, the pull request, the review, and CI before anyone calls the task finished.

- Blueprint: BP-046
- Topic: Work & Ops
- Tools: Claude Code
- Difficulty: Advanced
- Original source: dev.to article: [Filippo Calabrese on dev.to](https://dev.to/dot_phil/my-coding-agent-doesnt-decide-when-its-done-a-9-line-script-does-and-it-has-two-holes-2og3)
- Page updated: 2026-12-26

## How it runs

1. **Trigger** (Developer): Written brief and a fresh worktree
2. **Automation** (Coding agent): Build, test, and open a pull request
3. **Automation** (Supervisor): Run the check after every session
4. **Output** (Status): Done, resumed, or handed to a person
5. **Human gate** (Developer): Read the diff and merge

Boundary: The agent cannot declare itself done, change the check, or merge.

## The problem

An agent can stop because it finished, because it hit a usage limit, or because it believes it finished. Filippo Calabrese runs headless Claude Code sessions and lets a small shell script check the work after each one. While writing about it, the author found that the script accepted a failing CI job and an unknown state for its interface screenshots. The version here is written to refuse both. The article's own fix was untested when it was published.

## Setup procedure

1. Give each task its own branch, worktree, and written brief. The agent may open a pull request but never merge it.
2. Write the goal as conditions a script can read: report written, clean working tree, open pull request, review on the latest commit, no open review threads, and CI finished.
3. Write a status script that asks GitHub for those facts and returns JSON. The author's own status script is not published, so you need your own.
4. Write the check as a second script that exits 0 only if every condition holds. Treat a missing or unknown value as not done.
5. Start the agent under a supervisor that runs the check after every session, even one that ended with an error.
6. If the check fails, resume the session and have the agent look at git and the pull request status before it continues. Set a limit on resumes.
7. Feed the check fake results: a failing job, a pending job, an empty status, and an old review. Each one must be refused.
8. Read the risk notes and the diff yourself, then merge.

## Failure modes and guardrails

| # | Failure mode | Guardrail | Where it comes from |
|---|---|---|---|
| 01 | The check accepts a failing CI job. | Require zero failing jobs as well as zero pending ones. | Problem, Blueprint |
| 02 | A status lookup fails and counts as a pass. | Treat unknown and missing values as not done. | Step 4, Blueprint |
| 03 | A session hits a usage limit after the work is finished. | Run the check whatever the exit code, before resuming. | Step 5, Blueprint |
| 04 | The agent loops on a task it cannot finish. | Limit resumes, then call a person. | Step 6, Blueprint |

Derived from this workflow's own problem, steps, and blueprint rules. Not incident data.

## Blueprint inputs

`{{brief_file}}`, `{{base_branch}}`, `{{report_file}}`, `{{max_resumes}}`

## Copyable blueprint (BP-046 prompt)

```text
Finish the task in {{brief_file}}. You are working in your own branch and worktree.

You are done when all of these are true:
1. The task is implemented, with tests.
2. The full test suite and static analysis pass.
3. A pull request is open from this branch to {{base_branch}}.
4. The review covers the latest commit, and every thread is resolved.
5. CI has finished on the latest commit and nothing failed.
6. git status is clean.
7. {{report_file}} says what changed, what you ran, and what could go wrong.

Rules:
- Do not merge, force push, or change the base branch.
- Do not edit the check script, the CI settings, or an existing test to make it pass.
- If you were restarted, look at git status, git log, and the pull request first. Do not redo finished work.
- If you are blocked, write the reason in the report and stop.

A separate script decides whether you are done. Your own statement does not count.

What the check script requires (exit 0 only if all hold):
- The report exists and is not empty.
- git status --porcelain prints nothing.
- The pull request is open and targets {{base_branch}}.
- The reviewed commit equals the latest commit.
- Unresolved review threads equal 0.
- Pending CI jobs equal 0.
- Failing CI jobs equal 0.
- Any other state you track equals true. Null and missing count as not done.

What the supervisor does:
- Run the check after every session, whatever its exit code.
- Stop when the check passes.
- Otherwise resume, up to {{max_resumes}} times, then call a person.
- Log the CI state at the moment of each check.
```

Full page, including cost and environment notes: https://shipflows.app/workflows/coding-agent-done-check

From Shipflows (https://shipflows.app). Copy it, then adapt it to your stack. Test it on sample data before you rely on it.
