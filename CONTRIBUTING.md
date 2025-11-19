# Contributing to Flitchen's Profile

Thank you for your interest in contributing! This document provides guidelines for contributing to this profile repository.

## Table of Contents

- [How to File Issues](#how-to-file-issues)
- [Branching Model](#branching-model)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Testing and Linting](#testing-and-linting)
- [Pull Request Process](#pull-request-process)
- [Code Review Expectations](#code-review-expectations)

## How to File Issues

### Bug Reports

When reporting a bug, please include:

- **Clear title**: Brief description of the issue
- **Description**: Detailed explanation of what went wrong
- **Steps to reproduce**: Numbered list of steps to recreate the issue
- **Expected behavior**: What should have happened
- **Actual behavior**: What actually happened
- **Screenshots**: If applicable
- **Environment**: Browser, OS, or other relevant details

Use the bug report template when creating a new issue.

### Feature Requests

When suggesting a feature, please include:

- **Clear title**: Brief description of the feature
- **Use case**: Why this feature would be valuable
- **Proposed solution**: How you envision it working
- **Alternatives considered**: Other approaches you've thought about
- **Benefits**: Who would benefit and how

Use the feature request template when creating a new issue.

## Branching Model

We follow a simple branching strategy:

- **main**: Production-ready code
- **feature/\***: New features (e.g., `feature/update-projects`)
- **fix/\***: Bug fixes (e.g., `fix/broken-link`)
- **docs/\***: Documentation updates (e.g., `docs/update-readme`)

### Creating a Branch

```bash
# Create and switch to a new branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/issue-description
```

## Commit Message Guidelines

Write clear, concise commit messages following these conventions:

### Format

```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Formatting, missing semicolons, etc. (no code change)
- **refactor**: Code restructuring without changing behavior
- **test**: Adding or updating tests
- **chore**: Maintenance tasks, dependency updates

### Examples

```
docs: update project list with new repository

feat: add new tech stack badges

fix: correct broken link to Movie Hub repository
```

### Best Practices

- Use present tense ("add feature" not "added feature")
- Use imperative mood ("move cursor to..." not "moves cursor to...")
- Keep the subject line under 50 characters
- Capitalize the subject line
- Don't end the subject line with a period
- Add detailed description in body if needed

## Testing and Linting

This repository contains primarily documentation. Before submitting:

### Manual Testing

1. **Preview Markdown locally**:
   ```bash
   # Use a Markdown previewer or GitHub's preview feature
   # Ensure all formatting renders correctly
   ```

2. **Validate links**:
   ```bash
   # Check all links are functional
   # Verify external links open correctly
   # Confirm internal anchors work
   ```

3. **Check rendering**:
   - View the README on your profile page
   - Verify badges display correctly
   - Confirm images load properly

### Linting (If Applicable)

If markdown linting is added to the repository:

```bash
# Run markdown linter
npm run lint:md

# Or
markdownlint README.md CONTRIBUTING.md
```

## Pull Request Process

### Before Submitting

- [ ] Review your changes for typos and formatting
- [ ] Test all links and verify they work
- [ ] Ensure changes follow the style of existing content
- [ ] Verify images and badges render correctly
- [ ] Update relevant documentation if needed

### Creating a Pull Request

1. **Push your branch**:
   ```bash
   git push origin your-branch-name
   ```

2. **Open a Pull Request** on GitHub

3. **Fill out the PR template** with:
   - Description of changes
   - Related issue number (if applicable)
   - Screenshots (if UI changes)
   - Checklist of completed items

### Pull Request Checklist

When submitting a PR, ensure:

- [ ] PR title clearly describes the changes
- [ ] Description explains what and why (not just how)
- [ ] All links have been tested and work correctly
- [ ] Markdown renders properly (preview checked)
- [ ] No merge conflicts with main branch
- [ ] Referenced any related issues (e.g., "Closes #123")
- [ ] Added yourself to contributors list (if applicable)
- [ ] Updated documentation if needed

### PR Title Format

Use the same format as commit messages:

```
docs: update contributing guidelines
feat: add new project to portfolio
fix: correct formatting in README
```

## Code Review Expectations

### For Contributors

- **Be responsive**: Address review comments promptly
- **Be open**: Consider feedback objectively
- **Be clear**: Explain your reasoning if you disagree
- **Be patient**: Reviews may take time

### Review Process

1. **Automated checks**: PRs must pass any configured CI checks
2. **Maintainer review**: A maintainer will review your PR
3. **Feedback**: You may receive requests for changes
4. **Approval**: Once approved, your PR will be merged

### What Reviewers Look For

- **Accuracy**: Information is correct and up-to-date
- **Clarity**: Content is clear and easy to understand
- **Consistency**: Style matches existing documentation
- **Completeness**: All necessary information is included
- **Quality**: Professional tone and proper formatting

## Questions?

If you have questions about contributing:

- Open an issue with the label "question"
- Email: abdulkarimabbas088@gmail.com

Thank you for contributing! 🎉
