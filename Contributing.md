<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🤝 Contributing to DevAid</span></h1><p><span>Thank you for your interest in contributing to DevAid!</span></p><p><span>DevAid is an open-source, local-first developer toolkit. Contributions from developers help make it more reliable, useful, and accessible.</span></p><p><span>Whether you're fixing a bug, improving documentation, adding tests, or proposing a feature, every meaningful contribution is welcome.</span></p><h2><span>1. Ways to Contribute</span></h2><p><span>You can contribute in several ways:</span></p><ul><li><p><span>Report bugs.</span></p></li><li><p><span>Suggest new features.</span></p></li><li><p><span>Improve existing functionality.</span></p></li><li><p><span>Add automated tests.</span></p></li><li><p><span>Improve documentation.</span></p></li><li><p><span>Review pull requests.</span></p></li><li><p><span>Help other community members.</span></p></li></ul><p><span>You don't need to build a major feature to make a valuable contribution.</span></p><h2><span>2. Before You Start</span></h2><p><span>Before making changes:</span></p><ol start="1"><li><p><span>Read the </span><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a><span>.</span></p></li><li><p><span>Check existing GitHub issues.</span></p></li><li><p><span>Look for related pull requests.</span></p></li><li><p><span>Discuss major proposed changes before implementation.</span></p></li></ol><p><span>Useful links:</span></p><ul><li><p><a href="https://github.com/11kzpk-1906/DevAid"><span>GitHub Repository</span></a></p></li><li><p><a href="https://github.com/11kzpk-1906/DevAid/issues"><span>GitHub Issues</span></a></p></li><li><p><a href="https://github.com/11kzpk-1906/DevAid/discussions"><span>GitHub Discussions</span></a></p></li></ul><h2><span>3. Reporting Bugs</span></h2><p><span>Found something that isn't working correctly?</span></p><p><span>Open an issue on GitHub.</span></p><p><span>Include:</span></p><ul><li><p><span>A clear title.</span></p></li><li><p><span>A description of the problem.</span></p></li><li><p><span>Steps to reproduce it.</span></p></li><li><p><span>Expected behaviour.</span></p></li><li><p><span>Actual behaviour.</span></p></li><li><p><span>Operating system.</span></p></li><li><p><span>Python version, if applicable.</span></p></li><li><p><span>Relevant error messages.</span></p></li></ul><p><span>Avoid including API keys, passwords, private files, or other sensitive information.</span></p><h2><span>4. Suggesting Features</span></h2><p><span>Have an idea that could improve DevAid?</span></p><p><span>Open a discussion in the Ideas category.</span></p><p><span>A useful feature proposal explains:</span></p><ol start="1"><li><p><span>What problem exists?</span></p></li><li><p><span>Who experiences the problem?</span></p></li><li><p><span>What solution do you suggest?</span></p></li><li><p><span>How would it benefit developers?</span></p></li></ol><p><span>For major changes, discuss the proposal before beginning implementation.</span></p><h2><span>5. Setting Up Your Environment</span></h2><p><span>Clone the repository:</span></p><pre><code><span>git clone https://github.com/11kzpk-1906/DevAid.git
cd DevAid</span></code></pre><p><span>Install dependencies:</span></p><pre><code><span>uv sync</span></code></pre><p><span>Verify the installation:</span></p><pre><code><span>uv run devaid --help</span></code></pre><h2><span>6. Creating a Feature Branch</span></h2><p><span>Create a separate branch for your work:</span></p><pre><code><span>git switch -c feature/your-feature-name</span></code></pre><p><span>For bug fixes:</span></p><pre><code><span>git switch -c fix/your-bug-name</span></code></pre><p><span>Avoid making unrelated changes in the same branch.</span></p><h2><span>7. Coding Standards</span></h2><p><span>Contributions should follow DevAid's development principles:</span></p><ul><li><p><span>Keep code readable.</span></p></li><li><p><span>Use meaningful names.</span></p></li><li><p><span>Prefer modular implementations.</span></p></li><li><p><span>Handle errors clearly.</span></p></li><li><p><span>Avoid unnecessary dependencies.</span></p></li><li><p><span>Maintain cross-platform compatibility.</span></p></li><li><p><span>Add tests for new functionality.</span></p></li><li><p><span>Preserve existing behaviour unless intentionally changing it.</span></p></li></ul><p><span>Run Ruff:</span></p><pre><code><span>uv run ruff check .</span></code></pre><p><span>Format the code:</span></p><pre><code><span>uv run ruff format .</span></code></pre><p><span>Run tests:</span></p><pre><code><span>uv run pytest</span></code></pre><h2><span>8. Commit Messages</span></h2><p><span>Use clear commit message prefixes.</span></p>
Prefix | Purpose
-- | --
feat: | New features
fix: | Bug fixes
docs: | Documentation
test: | Tests
refactor: | Code restructuring
chore: | Maintenance
ci: | Workflow changes

<div><hr></div><p><strong><span>Thank you for helping make DevAid better!</span></strong></p><p><strong><span>DevAid — Built for developers. Open to everyone.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🤝 Contributing to DevAid

Thank you for your interest in contributing to DevAid!

DevAid is an open-source, local-first developer toolkit. Contributions from developers help make it more reliable, useful, and accessible.

Whether you're fixing a bug, improving documentation, adding tests, or proposing a feature, every meaningful contribution is welcome.

## 1. Ways to Contribute

You can contribute in several ways:

- Report bugs.
- Suggest new features.
- Improve existing functionality.
- Add automated tests.
- Improve documentation.
- Review pull requests.
- Help other community members.

You don't need to build a major feature to make a valuable contribution.

## 2. Before You Start

Before making changes:

1. Read the [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide).
2. Check existing GitHub issues.
3. Look for related pull requests.
4. Discuss major proposed changes before implementation.

Useful links:

- [[GitHub Repository](https://github.com/11kzpk-1906/DevAid)](https://github.com/11kzpk-1906/DevAid)
- [[GitHub Issues](https://github.com/11kzpk-1906/DevAid/issues)](https://github.com/11kzpk-1906/DevAid/issues)
- [[GitHub Discussions](https://github.com/11kzpk-1906/DevAid/discussions)](https://github.com/11kzpk-1906/DevAid/discussions)

## 3. Reporting Bugs

Found something that isn't working correctly?

Open an issue on GitHub.

Include:

- A clear title.
- A description of the problem.
- Steps to reproduce it.
- Expected behaviour.
- Actual behaviour.
- Operating system.
- Python version, if applicable.
- Relevant error messages.

Avoid including API keys, passwords, private files, or other sensitive information.

## 4. Suggesting Features

Have an idea that could improve DevAid?

Open a discussion in the Ideas category.

A useful feature proposal explains:

1. What problem exists?
2. Who experiences the problem?
3. What solution do you suggest?
4. How would it benefit developers?

For major changes, discuss the proposal before beginning implementation.

## 5. Setting Up Your Environment

Clone the repository:

```bash
git clone https://github.com/11kzpk-1906/DevAid.git
cd DevAid
```

Install dependencies:

```bash
uv sync
```

Verify the installation:

```bash
uv run devaid --help
```

## 6. Creating a Feature Branch

Create a separate branch for your work:

```bash
git switch -c feature/your-feature-name
```

For bug fixes:

```bash
git switch -c fix/your-bug-name
```

Avoid making unrelated changes in the same branch.

## 7. Coding Standards

Contributions should follow DevAid's development principles:

- Keep code readable.
- Use meaningful names.
- Prefer modular implementations.
- Handle errors clearly.
- Avoid unnecessary dependencies.
- Maintain cross-platform compatibility.
- Add tests for new functionality.
- Preserve existing behaviour unless intentionally changing it.

Run Ruff:

```bash
uv run ruff check .
```

Format the code:

```bash
uv run ruff format .
```

Run tests:

```bash
uv run pytest
```

## 8. Commit Messages

Use clear commit message prefixes.

| Prefix | Purpose |
|---|---|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `docs:` | Documentation |
| `test:` | Tests |
| `refactor:` | Code restructuring |
| `chore:` | Maintenance |
| `ci:` | Workflow changes |

Examples:

```text
feat: add project dependency insights
fix: improve backup verification
docs: update installation guide
test: expand snapshot coverage
```

## 9. Submitting a Pull Request

After completing your changes:

```bash
git add .
git commit -m "feat: describe your change"
git push -u origin feature/your-feature-name
```

Open a pull request on GitHub.

Your pull request should include:

- A descriptive title.
- The problem being addressed.
- A summary of changes.
- Relevant issue references.
- Testing performed.
- Screenshots or terminal output when useful.

## 10. Pull Request Checklist

Before submitting:

- [ ] Changes solve a clear problem.
- [ ] Tests are added or updated.
- [ ] All relevant tests pass.
- [ ] Ruff checks pass.
- [ ] Documentation is updated.
- [ ] No secrets are included.
- [ ] Cross-platform compatibility is considered.
- [ ] Changes are focused and understandable.

## 11. Community Guidelines

When participating in DevAid:

- Be respectful.
- Give constructive feedback.
- Explain technical disagreements clearly.
- Avoid personal attacks.
- Welcome new contributors.
- Keep discussions relevant and helpful.

## 12. Security Contributions

If you discover a security vulnerability, avoid publishing sensitive technical details in a public issue.

Follow the repository's security reporting process:

[[DevAid Security Policy](https://github.com/11kzpk-1906/DevAid/security/policy)](https://github.com/11kzpk-1906/DevAid/security/policy)

## 13. Our Development Philosophy

DevAid values:

| Principle | Commitment |
|---|---|
| Open Source | Accessible under the MIT License |
| Privacy | Local-first functionality |
| Safety | Predictable behaviour |
| Quality | Tested and maintainable code |
| Accessibility | Useful to developers at different experience levels |
| Community | Open and constructive collaboration |

---

**Thank you for helping make DevAid better!**

**DevAid — Built for developers. Open to everyone.**