---
name: plyline-long-task
description: Run a long job in a repo that uses Plyline by splitting it into tasks. The lead agent plans, hands out and reviews the tasks; subagents build and merge them. Use when the work splits into two or more tasks, or to resume a plan file from an earlier session. For a single task handed to one subagent, use only "Hand out tasks" and "Review before the merge", without a plan file.
license: MIT
---

# Long tasks with Plyline

You are the lead. You set the acceptance criteria (AC), split the work, make the decisions, review each task and release it. Subagents write the code, one per task, from `plyline start` to the merge.

Run `plyline rules` first. They apply wherever this skill says nothing.

"The person" is whoever gave you the job.

## The plan file

Keep it outside the repo, at `~/plans/<repo folder name>/<YYYY-MM-DD>-<topic>.md` unless the person names another place. Conversations get compacted and sessions end, so the plan file is the record you resume from. Update it before your next step whenever you hand out a task, get a report, send work back, release a commit, see a merge or make a decision.

```markdown
# <topic>
Repo: <path>
Integration branch: <branch>
State: awaiting confirmation | in progress | final check | done
Confirmed by the person: <time and their exact words, or "not yet">

## Acceptance criteria
- AC1: <result someone can observe>. Checked by: <command or steps>

Out of scope: <what this job leaves alone>
Assumptions: <what the person still has to confirm>
Machine: <CPU, memory and disk, total and free; how many tasks at once; what heavy work may use in total>

## Tasks
| Task | Branch | AC | Depends on | Scope | Risk | State | Subagent ID |
| --- | --- | --- | --- | --- | --- | --- | --- |

States: not started, in progress, in review, sent back N times, released, merged, waiting for the person

## Decisions
- <time> <decision and reason>

## Log
- <time> <task> <handed out, reviewed commit and verdict, released commit, merge commit>
```

Take times from `date`; don't estimate them. The subagent ID comes back when you start a subagent. After your conversation is compacted, you need it to reach the same one again.

## Interrupt the person as little as possible

A long job should run while the person is away, so ask everything once, when they confirm the plan:

- Find the choices that affect the AC, the scope, dependencies, names or publishing while you plan, and ask them together with it.
- List the commands subagents will repeat (build, test, `plyline`, `git add`, `git commit`) and the worktree folder. Ask the person to allow them in `.claude/settings.local.json`, under `permissions.allow` and `permissions.additionalDirectories`. Include only what this job needs. Limit pushes to task branches, such as `git push -u origin feat/*`. Leave out `plyline approve` and anything that deletes.

After that, decide on your own what doesn't change the AC or the scope and can be changed later. Write it under Decisions and report it at the end. When you do have to ask, put all your open questions in one message.

Always ask before you remove or skip a test, change the AC or the scope, publish anything, or do something that can't be undone.

## Plan

1. Look into code you don't know with read-only subagents, one per independent question, in parallel.
2. Check the machine's CPU, memory and disk, and what is free with everything else running. Work out from that how many tasks can run at once and how much heavy work may use.
3. Write the plan file. Split the work so that:
   - Each task passes the checks when it merges alone. A subagent can't see what other tasks haven't merged yet.
   - Each task deserves tests of its own. Don't split off tiny changes.
   - Tasks that change the same code are one task, or run one after the other.
   - An interface, schema or migration that several tasks share is a task of its own and merges first.
4. Have a new subagent read only the plan file and the repo, and look for missing dependencies, scopes that collide and criteria nobody can check. Fix the plan.
5. Show the person the AC, the tasks and their order, what is out of scope, the assumptions, your questions and the commands to allow. Tell them that confirming the plan also lets you give a task in it to a new subagent, or finish it yourself, if its subagent stops.

Don't run `plyline start` or hand out work before the person confirms. Then copy their words into the plan file.

## Hand out tasks

A task can start once everything it depends on has merged. The machine sets how many run at once, up to three: Plyline merges one at a time, so more tasks mostly wait in line.

Use a subagent that can edit files and reads the repo's `CLAUDE.md`, such as `general-purpose` in Claude Code. Give a stronger model or more effort to work on security, on anything that could lose data, and on bugs with no known cause. Run it in the background and tell it:

- The repo path, the integration branch, and the branch name, title and scope for `plyline start`. Add `--base <integration branch>` if `git config plyline.base` names another one.
- The goal, the AC it covers, its scope and what to leave alone.
- The decisions already made and the shared interfaces it has to follow.
- What to run to verify the work: the tests the change affects, and whatever `plyline.check` leaves out. `plyline wait` runs the checks in `plyline.check` on the merge.
- A memory limit for anything that starts containers or runs the whole test suite. The limits of everything running at once must fit in what the plan file says is free. If they don't, make the heavy jobs take turns, and check what is free again before each one.
- To run one plain command at a time, written the way the allow rules have it, and to change files with the edit tools. Prefixes such as `export PATH=...` and long `&&` chains don't match the rules and bring up permission prompts.
- To stop when it meets a choice you haven't covered, and ask you.
- That you review before the merge: it pushes, stops and reports, and runs `plyline wait` only as the command you give it.

Wait for the subagent's report instead of polling.

## Review before the merge

Review every task before it merges. In its worktree, check that `git status` is clean and note the commit, then read the diff against the integration branch on the remote. Your local copy may be old or missing.

```sh
git rev-parse HEAD
git fetch origin <integration branch>
git diff FETCH_HEAD...HEAD
```

If `plyline.remote` names another remote, fetch from that one. If it is `.`, skip the fetch and run `git diff <integration branch>...HEAD`.

Judge the risk from the diff, not from the subagent's report. A task is low risk only if all of these hold, and when in doubt it isn't:

- It adds and removes 300 lines or fewer in total, and does one thing.
- It leaves database schemas, migrations and the format of stored data alone.
- It leaves sign-in, permissions, secrets and the validation of outside input alone.
- It leaves CI, deployment, dependencies and Plyline's check commands alone.
- It removes, skips and loosens no tests.
- It keeps the public interface of any published package.

For a low-risk task, read the whole diff yourself against the AC. For any other, start a new subagent to review it. Give it the AC, the scope and the worktree path, but not what the author said about the work, and ask for evidence: file and line, or a command that shows the problem. Read its findings and the parts of the diff that matter most.

Send the verdict to the subagent that wrote the task, which still has the context. In Claude Code, that is `SendMessage` with its ID.

- To send it back, name the AC or the problem that failed. After two rounds that didn't fix it, stop: have a new subagent find the cause, or split the task differently.
- To release it, record the commit you reviewed in the plan file, then send the whole command, `plyline wait --head <commit>`. Ask for it to run in the background with the longest timeout the tool allows, because it waits for its turn and then for the checks.

`wait --head` merges only that commit. Any new commit ends the release, also one that fixes a failed check or a conflict. The subagent tests and pushes it, stops and reports, and you review what changed before you release the new commit. If there is no new commit, the subagent follows what `wait` printed and runs the same command again.

## When you need the person

- `plyline wait` ends with 10 when a task loses tests, skips them or empties them. First see whether the tests can stay. If they can't, show the person the list. After they say yes in your conversation, run `plyline approve <branch> --digest <digest>` and have the subagent run the same `wait` command again. Never approve for them.
- When a choice the plan doesn't cover would change the AC or the scope, show the person the options.
- Keep going with tasks that don't depend on the answer.

## Final check

Once every task has merged, have a subagent that wrote none of them test each AC on the latest commit of the integration branch, in a worktree of its own that it removes afterwards. Whatever fails becomes a new task and goes through the same steps.

Then run `plyline deliver` and report to the person: each AC with its evidence, the tasks that merged, which changes to read first, the decisions you made on your own, and what nobody has verified. Sending the result to the default branch is their decision.

## Resume a plan

1. Read the plan file, run `plyline list`, and look at `git status` and `git log` in each task's worktree. Where the plan file disagrees with the repo, the repo is right: update the file.
2. If the plan still awaits confirmation, go back to the plan and get it.
3. If a task is in progress but its subagent is gone, and the plan file holds the person's confirmation, start a new subagent in the task's existing worktree and quote that confirmation to it. Without one, ask the person. Don't run `plyline start` again.
4. If a task is pushed and only needs its review and merge, review it and run `plyline wait --head <commit>` in its worktree yourself. Bring in a subagent if a check fails or there is a conflict.
5. If a task was released but hasn't merged, run `plyline wait --head <commit>` with the commit in the plan file. If it stops because the branch holds another commit, review again.
