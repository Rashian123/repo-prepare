---
name: prepare-repository
description: Sanitizes and prepares a project for GitHub (secrets, .gitignore, dependencies, one-command setup, README, license). Use when the user asks to "sanitize", "clean up", "organize" or "publish" a project, push it to GitHub, or make it easy for someone else to run the repository at home.
---

# Prepare repository

Goal: someone who has never seen the project clones it, runs one command and can use it.

## Safety rules
- Do not delete files from disk. To remove them from git, use `git rm --cached`.
- Do not rewrite history, push or change the repository visibility unless asked.
- Never show secret values in your reply, only the file and the variable name.

## 1. Assessment
Identify languages, package managers, versions, database, external services and how the project is started today. Show a short plan before making changes.

## 2. Secrets
- Look for keys, tokens, passwords and URLs with credentials in the code and in the history (use gitleaks, if available).
- Move them to `.env` and read them from environment variables.
- Create `.env.example` with every name, no real values, and a comment explaining where to get each one.
- If anything was already committed, warn that the key must be rotated.
- Variables that reach the browser or app (`VITE_`, `NEXT_PUBLIC_`, `EXPO_PUBLIC_`) are not secret. Real secrets stay on the server.

## 3. .gitignore
Include only what makes sense for the stack:
- Libraries: `node_modules/`, `.venv/`, `venv/`, `vendor/` (unless it is versioned on purpose)
- Generated: `dist/`, `build/`, `target/`, `__pycache__/`, `.next/`, `.expo/`, `coverage/`
- Local: `.env`, `.env.*`, `!.env.example`, `*.log`, `.DS_Store`, `Thumbs.db`
- Large or private: local databases, uploads, AI models, certificates and keys

Then remove from the index anything that was already versioned and is now ignored.

## 4. Dependencies
- Declare all of them in the manifest (`package.json`, `pyproject.toml` or `requirements.txt` etc.).
- **Commit the lockfile** (`package-lock.json`, `uv.lock`, `poetry.lock`). It does not go in `.gitignore`.
- Pin the language version (`.nvmrc`, `.python-version`).

## 5. Quick setup
- Create `setup.sh` (Linux/Mac) and `setup.ps1` (Windows).
- The scripts must: check prerequisites with a clear message, install from the lockfile, copy `.env.example` to `.env` without overwriting, set up the database if there is one and say how to start the project.
- They must be safe to run twice.
- If there are several services (database, queue etc.), add `docker-compose.yml`.

## 6. GitHub files
- `README.md`: what it is, prerequisites, setup in a few commands, how to run, environment variables, common problems.
- `LICENSE`: ask which one before creating it.
- `.gitattributes`: consistent line endings (`.sh` always LF).
- `.github/workflows/ci.yml`: installs and runs build and tests, if they exist.
- `CONTRIBUTING.md`: only if the user wants to accept contributions.

## 7. Final test
Clone the repository into a temporary folder, follow only the README and fix whatever fails. Commit locally first, if the user allows it; otherwise, copy only the versioned files and the new ones that are not ignored.

## Report
End with: what changed, what was tested, what could not be tested, keys to rotate and open items.
