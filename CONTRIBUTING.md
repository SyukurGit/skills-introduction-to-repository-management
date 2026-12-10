# Contributing to the Mergington High Extra-Curricular Activities Website

Thank you for your interest in helping improve our school's website!
Whether you want to add your club's activities, fix a bug, or suggest new features, this guide will help you get started.

## Development Setup

1. Clone the repository to your computer.
2. Create and activate a Python virtual environment.
3. Install Python requirements: `pip install -r requirements.txt`.
4. Run the development server: `python src/app.py`.
5. Visit `http://localhost:8000` in your browser to preview the website.

## Branching & Pull Request Workflow

1. Create a descriptive branch from `main` (e.g., `art-gallery-feature` or `fix-chess-signup`).
2. Keep changes focused and test locally before committing.
3. Push your branch and open a pull request targeting `main`.

### Pull Request Checklist

- [ ] Code follows PEP 8 for Python backend files and uses descriptive variable names.
- [ ] Sensitive files (`.env`, virtual environments, IDE cache) are excluded by `.gitignore`.
- [ ] Relevant documentation or comments are updated for new behavior.
- [ ] Any reviewers flagged by `CODEOWNERS` have been notified.

## Reporting Bugs or Suggesting Ideas

- Check existing open issues first; add a comment or reaction if already tracked.
- If not tracked yet, open a new issue using the Bug Report or Feature Request template with clear reproduction steps or context.
