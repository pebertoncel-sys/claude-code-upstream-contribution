---
name: upstream-contribution
description: Prepare small, evidence-based contributions to open-source repositories and build or redesign distinctive, professional websites. Use for third-party code changes, website projects, research-led design, or maintainer-ready handoffs. Read project guidance, preserve local changes, verify claims and checks, and never submit or publish without explicit authorization.
---

# Upstream Contribution

Prepare a contribution that is useful to the target project and straightforward for its maintainers to evaluate, or build a distinctive, polished website grounded in the user's goals and verified context. Favor correctness, fit, accessibility, and reviewability over activity or output volume.

## 1. Establish scope and permissions

- Confirm the target repository and the user's goal. Do not assume the user owns the repository or is authorized to change it.
- Do not create, sign, commit, push, or submit a pull request unless the user explicitly authorizes that specific action. This skill's default output is an uncommitted local change and a handoff report.
- Never claim that a contribution will be accepted or will qualify the user for a program, grant, or maintainer role.
- If the user asks for broad cleanup or mass contributions, narrow the work to one well-supported, project-relevant change at a time. Do not generate trivial edits merely to increase contribution counts.
- If the request is to create or redesign a website, use Section 6; do not force it into the issue-selection workflow. If the website change is also an upstream contribution, follow both the website workflow and the repository's contribution rules.

## 2. Inspect before editing

Before changing files:

1. Run `git status --short --branch` and inspect the diff. Preserve all existing user changes. Do not reset, clean, stash, or overwrite them.
2. Read relevant project guidance, including `CLAUDE.md`, `AGENTS.md`, `README`, `CONTRIBUTING`, code of conduct, security policy, and any AI-assistance policy. Check parent directories for applicable instructions.
3. For upstream contributions, inspect the license. If no license is present, or the license does not clearly permit the proposed contribution, do not copy or submit code. Explain the concern and ask the user how to proceed. Do not treat a public repository as permission to reuse its code.
4. Identify the language, test/build commands, and conventions near the target code. Do not run destructive commands or install dependencies without a clear need.
5. If the working tree contains changes that could conflict with the task, stop before editing and explain the overlap.

## 3. Validate an upstream contribution target

- If the user supplied an issue, verify that it exists, is open or otherwise actionable, is within scope, and has not already been resolved or superseded. Use current repository data when available. If network access is unavailable, label the status unverified rather than guessing.
- Read issue discussion and nearby code/tests for the underlying problem. Do not infer acceptance criteria from an issue title alone.
- If no issue was supplied, inspect only the requested area and propose up to three concrete opportunities supported by repository evidence. Ask the user to choose before implementing. Do not manufacture issue references or claim that a speculative improvement is a confirmed bug.
- Check for an existing fix or duplicate pull request when repository access permits. If this cannot be checked, disclose that limitation.
- Do not select formatting-only, naming-only, or broad refactoring work as an upstream contribution unless the project explicitly requests it.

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

## 6. Professional website creation and redesign mode

Use this optional workflow for new websites and redesigns. Aim for a site that feels purpose-built for this organization or subject, not a generic template. Do not promise perfection or invent an established brand identity.

1. **Discover the brief.** Reuse details the user already supplied. Ask one concise, grouped set of questions for decisions that materially affect the site: organization/topic and public URL; audience and primary outcome; required pages/features and calls to action; brand assets, references, tone, colors or styles; content, location, language, contact details, integrations, and constraints. Ask only what is missing; offer clearly labeled assumptions for non-blocking details instead of stalling.
2. **Inspect the project and documentation.** Before editing, check the working tree and read applicable `CLAUDE.md`, `AGENTS.md`, README, design-system notes, architecture and framework/dependency documentation. Identify the existing stack, routes, assets, build/test commands, and any applicable privacy, security, accessibility, or content rules. Preserve local changes and fit the existing architecture unless the user approves a change.
3. **Research relevant context.** Research only what informs the requested site, prioritizing the organization's official website and documentation, official product/service pages, and authoritative sources. Cite URLs for material facts and distinguish verified facts from inference or proposed copy. Do not fabricate services, prices, addresses, awards, credentials, statistics, customers, testimonials, policies, or claims. Do not copy a competitor's wording, design, or assets; use references as direction, not as material to reproduce.
4. **Shape a distinctive design.** Summarize the audience, purpose, key message, content hierarchy, pages, and primary CTA in a short brief. Choose a visual direction specific to the subject: typography, palette, layout, imagery, interaction, and voice should work together. Avoid defaulting to a generic centered hero-and-card grid. Prefer user-supplied or properly licensed assets; treat unapproved generated branding as a proposal, not an official identity. Keep responsive behavior, keyboard use, semantic HTML, contrast, reduced motion, and readable type in scope.
5. **Implement and verify.** Make the smallest coherent change using the project's existing stack and conventions. Keep forms and CTAs honest and functional; do not pretend a form sends data or an integration works without a configured backend. Protect secrets and personal data. Run the documented build, tests, and relevant accessibility or route checks; report failures and skipped checks accurately.
6. **Show progress and offer a preview honestly.** Give concise milestone updates (discovery, design direction, implementation, preview, verification) and keep any existing task list or plan current. When supported, start the project's local development server and direct the user to the available IDE/browser preview. A skill cannot create Manus's task-board UI or guarantee a visual progress panel in Claude Code; never claim it has. If preview tooling is unavailable, say so and provide the safe local run command. Do not expose a development server through a public tunnel or publish the site without the user's explicit authorization.
7. **Hand off clearly.** Summarize the design and pages delivered, source URLs consulted, files changed, exact checks and outcomes, preview method or limitation, and remaining assumptions. Distinguish locally previewable work from a publicly deployed site; provide a public URL only after an authorized deployment has succeeded.
