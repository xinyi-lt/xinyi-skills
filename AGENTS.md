# xinyi-skills repository instructions

## Purpose

This public repository stores portable AI skills. Each skill lives in its own kebab-case directory and uses `SKILL.md` as its entrypoint.

## Structure

- `<skill-name>/SKILL.md`: runtime entrypoint.
- `<skill-name>/references/`: method and safety references loaded on demand.
- `<skill-name>/evals/`: portable evaluation fixtures and assertions.
- Root `README.md`: repository index and installation guidance.

## Rules

- Do not publish private user data, local evaluation runs, source transcripts, credentials, or machine-specific paths.
- Keep skill frontmatter limited to supported fields and keep internal links relative.
- Do not invent probabilities, citations, or professional authority.
- Do not add a license without the repository owner's explicit approval.
- Validate JSON, local Markdown links, and critical adversarial cases before publishing changes.
