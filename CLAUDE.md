# CLAUDE.md

This file provides guidance to AI assistants working in this repository.

## Repository Purpose

This is a **GitHub profile repository** (`LelandJin/LelandJin`). GitHub treats this as a special repository: its `README.md` is displayed directly on the owner's GitHub profile page at `github.com/LelandJin`.

## Repository Structure

```
LelandJin/
├── README.md    # GitHub profile page content (the only tracked file)
└── CLAUDE.md    # This file
```

There is no application code, build system, test suite, or CI/CD pipeline. This repository is documentation-only.

## README.md Content

The profile README currently contains:

- A greeting header (`### Hi there 👋`)
- A dynamic **GitHub stats card** powered by `github-readme-stats.vercel.app`
- A dynamic **Top Languages** card from the same service
- Both badges use the `tokyonight` theme

The dynamic badges are rendered by a third-party service and require no local build step — they update automatically on GitHub.

## Development Workflow

Since this is a Markdown-only repository, the entire workflow is:

1. Edit `README.md` with the desired profile content
2. Commit and push to `main`
3. GitHub automatically renders the updated README on the profile page

No build, lint, or test commands exist or are needed.

## Key Conventions

- **Single source of truth**: `README.md` is the only file that matters for the profile display
- **Theme consistency**: Use `tokyonight` for any additional `github-readme-stats` badges to keep visual consistency
- **Markdown quality**: Keep Markdown valid and well-formed; avoid raw HTML unless necessary for layout
- **No commented-out placeholder content**: The default GitHub template suggestions remain as an HTML comment block — remove or fill them in rather than leaving placeholder text visible

## Making Changes

When asked to update this profile, consider:

- Adding or updating sections about the owner's current projects, skills, or interests
- Swapping or adding `github-readme-stats` badge configurations (stats cards, streak cards, trophy cards, etc.)
- Ensuring all external image/badge URLs are from trusted services
- Keeping the profile concise and readable — shorter profiles with clear content tend to be more effective than dense ones

## Branch

Active feature development happens on `claude/add-claude-documentation-bcX28`. Stable content lives on `main`.
