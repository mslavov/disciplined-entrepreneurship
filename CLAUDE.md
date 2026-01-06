# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is a Claude skill that guides users through Bill Aulet's 24-step Disciplined Entrepreneurship framework. Skills are markdown-based prompts that extend Claude's capabilities.

## Repository Structure

- `SKILL.md` - Main skill definition with workflow, triggers, and behavior
- `references/` - Supporting documentation loaded by the skill:
  - `24-steps-reference.md` - Detailed guidance for each of the 24 steps
  - `templates-and-worksheets.md` - Templates for step deliverables
  - `step-dependencies.md` - Framework connections and iteration loops
  - `ai-assisted-workflow.md` - AI prompting patterns and best practices

## Development

**Releases**: Automated via GitHub Actions on push to `main`. Creates a `.skill` archive excluding repo-specific files (README.md, .github/, .gitignore, CLAUDE.md).

**Testing**: Install locally by symlinking to `~/.claude/skills/` and trigger with phrases like "validate my idea" or "help me with DE step 5".

## Skill Architecture

The skill follows a three-phase workflow:
1. **Setup** - Collect output directory, starting point, and business context
2. **Execution** - Work through steps sequentially, loading reference files as needed
3. **Checkpoints** - Validate at critical points (Steps 5, 9, 13, 19, 23)

Reference files are loaded on-demand rather than all at once to keep context focused.
