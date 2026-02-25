# CLAUDE.md

This file provides context and conventions for AI assistants working in this repository.

## Repository Overview

This is a **GitHub profile repository** for `@jamesgillesp`. GitHub uses the `README.md` in a user's personal repository (same name as their username) to display a custom profile on their GitHub profile page.

- **Repository type:** GitHub profile README
- **Primary file:** `README.md`
- **Purpose:** Personal introduction and professional networking

## Repository Structure

```
jamesgillesp/
└── README.md   # GitHub profile display content
```

There are no source code files, build systems, dependencies, or tests.

## Content of README.md

The profile currently contains:
- Personal introduction
- Interests: data, analytics, and amazing facts
- Learning goals: delivering data products
- Collaboration interests: data engineering projects and best practices
- Contact: [LinkedIn profile](https://www.linkedin.com/in/jamesgillesp/)

## Conventions

### Editing the README

- Keep the tone personal and friendly
- Use GitHub-flavored Markdown
- Emoji are appropriate here — they match the existing style and are common in GitHub profile READMEs
- Keep content concise; profile READMEs are meant to be a quick introduction

### Commits

- Commit messages should be short and descriptive (e.g., `"Update README.md"`)
- No CI, linting, or build steps to run before committing

## Development Workflow

Since this is a single-file profile repository, the workflow is simple:

1. Edit `README.md` directly
2. Commit the change
3. Push to `master` (the default branch for this repo)

```bash
git add README.md
git commit -m "Update README.md"
git push origin master
```

## Notes for AI Assistants

- There are **no tests, no build scripts, and no dependencies** to manage
- Do not create additional files unless explicitly requested
- Any changes should be limited to `README.md` unless the user asks for something else
- When suggesting improvements, keep the personal, approachable tone of the existing content
