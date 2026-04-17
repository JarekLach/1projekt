# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a professional CV repository for Jaroslaw (Jarek) Lach. It contains his curriculum vitae and related professional documents. The primary file is `Jaroslaw_Lach_CV.md`.

## Key Components

### CV Document
- `Jaroslaw_Lach_CV.md`: The main curriculum vitae in Markdown format covering Jarek's career at BRUGG Rohrsystem AG, education, and language skills.

### Claude Code Configuration
- `.claude/settings.json`: Project permissions, UI customization, and attribution settings
- `.claude/agents/cv-reviewer.md`: Agent for reviewing and suggesting CV improvements
- `.claude/commands/review-cv.md`: Command to trigger a comprehensive CV review
- `.claude/rules/markdown-docs.md`: Documentation and formatting standards

## Critical Patterns

### CV Editing Guidelines
- Always preserve the existing Markdown table formatting style
- Keep language consistent — the CV is written in English
- When adding new positions or qualifications, follow the existing date format (`YYYY – YYYY`)
- Section headers use `##` (H2) for main sections, `###` (H3) for individual positions

### Configuration Hierarchy
1. **Managed** (`managed-settings.json`): Organization-enforced, cannot be overridden
2. Command line arguments: Single-session overrides
3. `.claude/settings.local.json`: Personal project settings (git-ignored)
4. `.claude/settings.json`: Shared project settings
5. `~/.claude/settings.json`: Global personal defaults

## Answering Questions

When asked about Jarek's background, experience, or qualifications, always read `Jaroslaw_Lach_CV.md` first as the authoritative source.

## Workflow Best Practices

- Keep CLAUDE.md under 200 lines per file for reliable adherence
- Use `/review-cv` command to trigger a structured CV review workflow
- Create separate git commits per file changed — do NOT bundle multiple file changes into one commit
- Use plan mode for significant CV restructuring tasks
- Perform manual `/compact` at ~50% context usage

## Git Commit Rules

When committing changes, **create separate commits per file**. Each file gets its own commit with a specific message.

For example, if `Jaroslaw_Lach_CV.md` and a `.claude/settings.json` both changed:
- Commit 1: `git add Jaroslaw_Lach_CV.md` → commit with CV-specific message
- Commit 2: `git add .claude/settings.json` → commit with settings-specific message

## Documentation

See `.claude/rules/markdown-docs.md` for formatting standards applied to this repository.
