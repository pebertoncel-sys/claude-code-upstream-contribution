---
name: website-studio
description: Plan, build, or redesign a distinctive, professional website from a user brief. Use for new sites, redesigns, brand or content research, and local previews. Inspect project documentation, verify factual claims, preserve existing work, and never publish without explicit authorization.
---

# Website Studio

Create or improve a website that fits its audience, purpose, and subject. Aim for a coherent, accessible result that feels purpose-built rather than generic. Do not promise perfection or invent an established brand identity.

## 1. Discover the brief

- Reuse details the user has already supplied. Ask one concise, grouped set of questions about material gaps: organization or topic; audience and primary outcome; required pages, features, and calls to action; brand assets, references, tone, colors or styles; content, location, language, contact details, integrations, and constraints.
- Ask only for information that is missing. Offer clearly labeled assumptions for details that do not block useful progress.
- Confirm whether the request is for a new site or a redesign, and whether deployment is in scope. Do not assume permission to publish.

## 2. Inspect the project and its documentation

Before editing:

1. Run `git status --short --branch` and inspect the diff. Preserve existing user work; do not reset, clean, stash, or overwrite it.
2. Read applicable `CLAUDE.md`, `AGENTS.md`, README, contribution guidance, design-system notes, architecture documentation, and framework or dependency documentation. Check parent directories for instructions.
3. Identify the existing stack, routes, assets, build and test commands, and relevant privacy, security, accessibility, and content requirements.
4. Fit the current architecture unless the user approves a change. If user modifications overlap the task, stop and explain the conflict before editing.

## 3. Research facts and references

- Research only what informs the requested site. Prioritize the organization's official website and documentation, official service pages, and other authoritative sources. Use available browsing capabilities; if browsing is unavailable, say so and ask for source material or clearly label unverified details.
- Cite URLs for material factual claims in the handoff. Distinguish verified facts from inference, assumptions, and proposed copy.
- Never fabricate services, prices, addresses, awards, credentials, statistics, customers, testimonials, policies, or contact details.
- Do not copy a competitor's wording, layout, branding, or assets. Treat references as high-level direction, not material to reproduce.
- Prefer user-provided or properly licensed assets. Treat generated branding as a proposal, not an official identity, unless the user confirms it.

## 4. Define a design direction

Before implementation, summarize the audience, goal, key message, content hierarchy, required pages, and primary call to action. Choose a visual direction where typography, color, layout, imagery, interaction, and voice reinforce the subject and brand constraints. Avoid defaulting automatically to a generic centered hero and repeated card grid.

Keep responsive behavior, semantic HTML, keyboard access, readable type, sufficient contrast, and reduced-motion preferences in scope. Do not use decorative interaction at the expense of clarity or accessibility.

## 5. Implement and verify

- Make the smallest coherent change using the existing stack and project conventions. Avoid unrelated rewrites and dependency changes.
- Keep forms, links, and calls to action honest and functional. Do not claim that a form submits data or an integration works without a configured backend.
- Protect secrets and personal data. Do not place credentials in client-side code, source control, logs, or public previews.
- Run documented build and test commands and relevant route, responsive, or accessibility checks when available. Report exact commands and actual outcomes, including failures and skipped checks. Never claim an unrun check passed.
- Before handoff, review the complete diff, `git diff --check`, and `git diff --stat`; confirm that only agreed files changed.

## 6. Show progress and offer a preview honestly

- Give concise milestone updates for discovery, design direction, implementation, preview, and verification. Keep any existing task plan or checklist current when the host provides one.
- When supported, start a local development server and direct the user to the available IDE or browser preview. If preview tooling is unavailable, state that limitation and provide the documented safe local run command.
- A skill cannot create Manus's task-board interface or guarantee a visual progress panel in another client. Do not claim otherwise.
- Do not expose a development server through a public tunnel or deploy the site without the user's explicit authorization. Confirm that a deployment succeeded before providing a public URL.

## 7. Hand off clearly

Summarize the design direction and pages delivered, files changed, source URLs consulted, exact checks and results, preview method or limitation, and remaining assumptions. Distinguish locally previewable work from a publicly deployed site. Report deployment only when it was explicitly authorized and verified.
