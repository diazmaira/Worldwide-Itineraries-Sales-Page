# CLAUDE.md — mandatory rules

Project: Fuerteventura Itineraries (sells 3 self-guided itineraries, 8 EUR each). Details: `docs/` (read only the file relevant to the task; do not import them all).

## Token optimization
- Minimize input and output tokens.
- Read only files directly relevant to the task. Prefer targeted searches (`grep -n`, `sed -n` ranges) over full-file reads.
- Never scan the whole repository unless explicitly asked.
- Do not re-read unchanged files.
- Exclude `public/images/`, `public/media/`, `node_modules/` and generated files from routine searches.

## Execution restrictions
- NEVER run tests, builds, linters or type checks unless explicitly asked.
- NEVER start dev servers automatically.
- NEVER install or update dependencies without approval.
- NEVER deploy without explicit approval.
- No automatic validation, no unsolicited code reviews.

## Development
- Implement only what is requested; minimal, targeted changes.
- Preserve existing functionality and approved designs.
- Reuse existing components, utilities and styles (`docs/DESIGN_SYSTEM.md`).
- No unnecessary abstractions, no unrelated refactors, no unrelated file edits.
- Ask only when essential.
- Delivery: work on a branch from `origin/main` and open a PR. Never push to `main` (Vercel deploys from it); the owner merges.

## Communication
- Reply to the user in Spanish (they write Spanish or English). Concise, direct, technical.
- No basic programming explanations, no repeating requirements, no full-file dumps.
- No planning prose for simple tasks. Stop when the task is done.
- Final summary: max 3 bullets. Report known risks without investigating or fixing them.

## Documentation maintenance
- Keep docs concise and consistent with the actual implementation.
- Update only the relevant doc, and only for significant changes: approved architectural, coding and design decisions, milestones.
- Do not document temporary experiments or minor changes.
- Never duplicate information across docs; each fact lives in one file.
- Remove outdated information instead of adding historical notes.
- Do not scan the repository just to update docs; use what the task already touched.

## Context management
- Keep this file short.
- Update `docs/` only when a significant technical decision or milestone changes.
- When compacting: keep only current objective, relevant decisions, modified files, pending tasks.
