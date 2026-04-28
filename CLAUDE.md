# CLAUDE.md

This file provides context for AI assistants (e.g. Claude Code) working in this repository.

## Repository Purpose

This is a personal document repository for **Jaroslaw (Jarek) Lach**. Its sole purpose is version-controlling a professional curriculum vitae. There is no application code, no build system, and no test suite.

## Repository Structure

```
1projekt/
├── CLAUDE.md               # This file
└── Jaroslaw_Lach_CV.md     # The CV document
```

### File: `Jaroslaw_Lach_CV.md`

A Markdown-formatted CV for Jarek Lach (Head of Sales EECA at BRUGG Rohrsystem AG, Switzerland). It covers:

- Key qualifications and professional profile
- Education history
- Employment record
- Further training
- Language skills

## Document Conventions

When editing `Jaroslaw_Lach_CV.md`, preserve the existing formatting style:

- **Section headings**: `##` for major sections, `###` for job entries
- **Structured data**: Markdown tables (`| Col | Col |`)
- **Section dividers**: `---` horizontal rules between sections
- **Job entries**: `### YYYY – YYYY | Title` followed by bold employer line
- **Lists**: Unordered (`-`) for bullet points within sections
- **Language**: Professional English throughout

## Git Conventions

- **Commit messages**: May be in Polish or English; be descriptive
- **Commit signing**: All commits are SSH-signed (configured in git)
- **Author**: Jarek Lach (`jaroslaw.lach@gmail.com`)
- **AI committer**: Claude (`noreply@anthropic.com`)
- **Branch naming for AI work**: `claude/<short-description>-<session-id>`
- **No `.gitignore`**: The repository intentionally tracks only the CV and this file

## Workflow for AI Assistants

1. **Edit** `Jaroslaw_Lach_CV.md` as requested, preserving formatting conventions above
2. **No build or test step** — changes are ready to commit immediately after editing
3. **Commit** with a clear message describing what changed and why
4. **Push** to the designated `claude/` branch: `git push -u origin <branch-name>`
5. **Do not push** directly to `main` or `master` — open a pull request instead

## Out of Scope

- No code to write, debug, or refactor
- No dependencies to install or update
- No tests to run
- No CI/CD pipelines to configure
