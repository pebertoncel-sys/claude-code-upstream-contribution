---
name: upstream-contribution
description: Prepare a small, evidence-based contribution to an existing open-source repository. Use when selecting or implementing a user-approved issue or preparing a maintainer-ready handoff. Read project policies first, preserve local changes, run focused checks, and never submit without explicit authorization.
---

# Upstream Contribution

Prepare a contribution that is useful to the target project and straightforward for its maintainers to evaluate. Favor correctness, project fit, and a small reviewable diff over activity or output volume.

## 1. Establish scope and permissions

- Confirm the target repository and the user's goal. Do not assume the user owns the repository or is authorized to change it.
- Do not create, sign, commit, push, or submit a pull request unless the user explicitly authorizes that specific action. The default output is an uncommitted local change and a handoff report.
- Never claim that a contribution will be accepted or will qualify the user for a program, grant, or maintainer role.
- If the user asks for broad cleanup or mass contributions, narrow the work to one well-supported, project-relevant change at a time. Do not generate trivial edits merely to increase contribution counts.

## 2. Inspect before editing

Before changing files:

1. Run `git status --short --branch` and inspect the diff. Preserve all existing user changes. Do not reset, clean, stash, or overwrite them.
2. Read relevant project guidance, including `CLAUDE.md`, `AGENTS.md`, `README`, `CONTRIBUTING`, code of conduct, security policy, and any AI-assistance policy. Check parent directories for applicable instructions.
3. Inspect the license. If no license is present, or the license does not clearly permit the proposed contribution, do not copy or submit code. Explain the concern and ask the user how to proceed. Do not treat a public repository as permission to reuse its code.
4. Identify the language, test/build commands, and conventions near the target code. Do not run destructive commands or install dependencies without a clear need.
5. If the working tree contains changes that could conflict with the task, stop before editing and explain the overlap.

## 3. Validate the contribution target

- If the user supplied an issue, verify that it exists, is open or otherwise actionable, is within scope, and has not already been resolved or superseded. Use current repository data when available. If network access is unavailable, label the status unverified rather than guessing.
- Read issue discussion and nearby code/tests for the underlying problem. Do not infer acceptance criteria from an issue title alone.
- If no issue was supplied, inspect only the requested area and propose up to three concrete opportunities supported by repository evidence. Ask the user to choose before implementing. Do not manufacture issue references or claim that a speculative improvement is a confirmed bug.
- Check for an existing fix or duplicate pull request when repository access permits. If this cannot be checked, disclose that limitation.
- Do not select formatting-only, naming-only, or broad refactoring work as an upstream contribution unless the project explicitly requests it.

### Optional strict shortlist mode

When the user asks to discover or compare multiple issues, apply any eligibility filters they specify before recommending candidates. Do not silently make a user's filters mandatory for other users.

- For each candidate, verify the current issue state and labels, assignment status, and related open pull requests when repository access permits. Check the project's contribution guidance and any policy on AI assistance before claiming that AI-assisted work is allowed.
- Apply recent project activity or a required label only when the user requests that filter. Treat a label as equivalent only when the project's own guidance supports that interpretation.
- Present a compact evidence record for each candidate: issue link, label(s), open/closed state, assignee state, related-PR check, AI-policy result, and the time of verification. Link each claim to its source.
- Mark unavailable evidence as unverified. If the user requires confirmed eligibility, exclude candidates with a required unknown field rather than guessing; otherwise show the uncertainty and ask how to handle it.

## 4. Implement narrowly

- State the intended behavior and the smallest change that could satisfy it before editing.
- Follow existing patterns and public APIs. Avoid unrelated refactors, dependency changes, generated files, drive-by formatting, and changes outside the agreed scope.
- For a bug, add or update a focused regression test when practical. For other work, add tests only when they verify a stated requirement.
- Do not weaken or delete tests to make a patch pass. Do not alter CI, security, licensing, or release configuration unless that is the specifically approved task.
- Keep secrets, credentials, private data, and unrelated files out of the diff.

## 5. Verify and report evidence

Run the smallest relevant test or check first, then broader project checks when practical. Use commands documented by the repository. If a check cannot run, report why. Never report a check as passing unless it actually completed successfully.

Before handoff, inspect `git diff --check`, `git diff --stat`, and the full diff. Confirm that only agreed files changed and that no user changes were lost.

Provide a concise report with:

- The requested problem and evidence supporting the change.
- Files changed and the behavior affected.
- Exact commands run and their actual results, including failures or skipped checks.
- Remaining uncertainty, unverified duplicate/issue status, or project-policy concerns.
- Confirmation that no commit, push, or pull request was made unless the user explicitly authorized it.

If the evidence does not support a safe, useful patch, do not edit. Explain what information or maintainer guidance is needed instead.
