<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>❓ Frequently Asked Questions</span></h1><p><span>Welcome to the DevAid FAQ!</span></p><p><span>This page answers common questions about installation, commands, diagnostics, backups, snapshots, privacy, and development.</span></p><h2><span>1. General Questions</span></h2><h3><span>What is DevAid?</span></h3><p><span>DevAid is a free, open-source, local-first developer toolkit designed to help developers inspect, diagnose, understand, and improve software projects.</span></p><h3><span>Is DevAid free?</span></h3><p><span>Yes. DevAid is released under the MIT License.</span></p><h3><span>Does DevAid require an AI API?</span></h3><p><span>No. Its core functionality does not require a paid AI service or mandatory AI API.</span></p><h3><span>Does DevAid work offline?</span></h3><p><span>Most core diagnostic and project-inspection features are designed to work locally. Features that check GitHub releases or access external APIs require internet access.</span></p><h3><span>Which operating systems are supported?</span></h3><p><span>DevAid provides support for Windows, Linux, and macOS, with platform-specific binary builds.</span></p><h2><span>2. Installation Questions</span></h2><h3><span>Do I need Python?</span></h3><p><span>Not if you use a compatible prebuilt binary.</span></p><p><span>Python 3.11 or newer is required when running DevAid through its Python development installation.</span></p><h3><span>How do I install DevAid?</span></h3><p><span>Visit the official releases page:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/releases"><span>https://github.com/11kzpk-1906/DevAid/releases</span></a></p><p><span>Download the archive matching your operating system and architecture.</span></p><h3><span>Why is </span><code><span>devaid</span></code><span> not recognised?</span></h3><p><span>Possible reasons:</span></p><ul><li><p><span>The executable is not in your current directory.</span></p></li><li><p><span>Its location is not configured in PATH.</span></p></li><li><p><span>You are using the wrong executable for your operating system.</span></p></li><li><p><span>The archive was not extracted correctly.</span></p></li></ul><h3><span>How do I check my installed version?</span></h3><pre><code><span>devaid version</span></code></pre><h2><span>3. Command Questions</span></h2><h3><span>How do I see all available commands?</span></h3><pre><code><span>devaid --help</span></code></pre><h3><span>How do I see command-specific help?</span></h3><pre><code><span>devaid COMMAND --help</span></code></pre><h3><span>What does </span><code><span>devaid doctor</span></code><span> do?</span></h3><p><span>It runs a collection of diagnostic checks to assess project health and identify potential issues.</span></p><h3><span>Does DevAid automatically modify my project?</span></h3><p><span>Core diagnostic operations are designed to be read-only by default. Commands that create backups, snapshots, or configuration files perform their documented file operations.</span></p><p><span>Always check command help before running an unfamiliar command.</span></p><h2><span>4. Backup and Restore</span></h2><h3><span>How do I create a backup?</span></h3><pre><code><span>devaid backup . --output project-backup.zip</span></code></pre><h3><span>How do I verify a backup?</span></h3><pre><code><span>devaid backup-verify project-backup.zip</span></code></pre><h3><span>How do I restore a backup?</span></h3><pre><code><span>devaid restore project-backup.zip --destination ./restored-project</span></code></pre><h3><span>Does backup include everything?</span></h3><p><span>No. DevAid excludes common sensitive and generated files. Review the archive to understand exactly what it contains.</span></p><h3><span>Can I restore over an existing directory?</span></h3><p><span>DevAid requires a new destination directory rather than overwriting an existing project.</span></p><h2><span>5. Project Snapshots</span></h2><h3><span>What is a snapshot?</span></h3><p><span>A snapshot records project file metadata and SHA-256 hashes so that project states can be compared later.</span></p><h3><span>Does a snapshot store my source code?</span></h3><p><span>No. Snapshots store metadata and hashes, not file contents.</span></p><h3><span>How do I compare two snapshots?</span></h3><pre><code><span>devaid snapshot-compare before.json after.json</span></code></pre><h3><span>Are snapshots replacements for Git?</span></h3><p><span>No. Snapshots complement version control but do not replace Git commits, branches, or history.</span></p><h2><span>6. Privacy and Security</span></h2><h3><span>Does DevAid upload my project files?</span></h3><p><span>Core local analysis is designed to run locally. Some commands interact with external services. Check individual command documentation before using network-dependent features.</span></p><h3><span>Is DevAid a complete security scanner?</span></h3><p><span>No. It provides selected security and project-hygiene checks, not a guarantee of security.</span></p><h3><span>Are backups encrypted?</span></h3><p><span>Do not assume ZIP backups are encrypted. Protect backup files and avoid sharing them unless you have reviewed their contents.</span></p><h3><span>Are plugins safe?</span></h3><p><span>Only use plugins you trust. Plugins can execute code in your environment.</span></p><h2><span>7. Development Questions</span></h2><h3><span>How do I contribute?</span></h3><p><span>Read the </span><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a><span>.</span></p><h3><span>How do I run tests?</span></h3><pre><code><span>uv run pytest</span></code></pre><h3><span>How do I check code quality?</span></h3><pre><code><span>uv run ruff check .
uv run ruff format .</span></code></pre><h3><span>Where can I report bugs?</span></h3><p><span>Visit:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/issues"><span>https://github.com/11kzpk-1906/DevAid/issues</span></a></p><h3><span>Where can I suggest features?</span></h3><p><span>Visit:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/discussions"><span>https://github.com/11kzpk-1906/DevAid/discussions</span></a></p><h2><span>8. Troubleshooting</span></h2><h3><span>DevAid crashes or reports an unexpected error</span></h3><ol start="1"><li><p><span>Record the command you ran.</span></p></li><li><p><span>Check the error message.</span></p></li><li><p><span>Confirm your operating system and Python version if applicable.</span></p></li><li><p><span>Try reproducing the problem with a small test project.</span></p></li><li><p><span>Report the issue on GitHub.</span></p></li></ol><p><span>Do not include private credentials or sensitive project data in reports.</span></p><h3><span>Update checking does not work</span></h3><p><span>Check your internet connection and try again later.</span></p><h3><span>A diagnostic reports an issue that does not seem valid</span></h3><p><span>Diagnostic tools can produce false positives. Review the finding and its context before changing your project.</span></p><h2><span>9. Useful Links</span></h2>
Resource | Link
-- | --
GitHub Repository | https://github.com/11kzpk-1906/DevAid
Releases | https://github.com/11kzpk-1906/DevAid/releases
Issues | https://github.com/11kzpk-1906/DevAid/issues
Discussions | https://github.com/11kzpk-1906/DevAid/discussions
Security Policy | https://github.com/11kzpk-1906/DevAid/security/policy

<div><hr></div><p><strong><span>Still have questions?</span></strong><span> Start a discussion or open an issue on GitHub.</span></p><p><strong><span>DevAid — Built for developers. Open to everyone.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># ❓ Frequently Asked Questions

Welcome to the DevAid FAQ!

This page answers common questions about installation, commands, diagnostics, backups, snapshots, privacy, and development.

## 1. General Questions

### What is DevAid?

DevAid is a free, open-source, local-first developer toolkit designed to help developers inspect, diagnose, understand, and improve software projects.

### Is DevAid free?

Yes. DevAid is released under the MIT License.

### Does DevAid require an AI API?

No. Its core functionality does not require a paid AI service or mandatory AI API.

### Does DevAid work offline?

Most core diagnostic and project-inspection features are designed to work locally. Features that check GitHub releases or access external APIs require internet access.

### Which operating systems are supported?

DevAid provides support for Windows, Linux, and macOS, with platform-specific binary builds.

## 2. Installation Questions

### Do I need Python?

Not if you use a compatible prebuilt binary.

Python 3.11 or newer is required when running DevAid through its Python development installation.

### How do I install DevAid?

Visit the official releases page:

https://github.com/11kzpk-1906/DevAid/releases

Download the archive matching your operating system and architecture.

### Why is `devaid` not recognised?

Possible reasons:

- The executable is not in your current directory.
- Its location is not configured in PATH.
- You are using the wrong executable for your operating system.
- The archive was not extracted correctly.

### How do I check my installed version?

```bash
devaid version
```

## 3. Command Questions

### How do I see all available commands?

```bash
devaid --help
```

### How do I see command-specific help?

```bash
devaid COMMAND --help
```

### What does `devaid doctor` do?

It runs a collection of diagnostic checks to assess project health and identify potential issues.

### Does DevAid automatically modify my project?

Core diagnostic operations are designed to be read-only by default. Commands that create backups, snapshots, or configuration files perform their documented file operations.

Always check command help before running an unfamiliar command.

## 4. Backup and Restore

### How do I create a backup?

```bash
devaid backup . --output project-backup.zip
```

### How do I verify a backup?

```bash
devaid backup-verify project-backup.zip
```

### How do I restore a backup?

```bash
devaid restore project-backup.zip --destination ./restored-project
```

### Does backup include everything?

No. DevAid excludes common sensitive and generated files. Review the archive to understand exactly what it contains.

### Can I restore over an existing directory?

DevAid requires a new destination directory rather than overwriting an existing project.

## 5. Project Snapshots

### What is a snapshot?

A snapshot records project file metadata and SHA-256 hashes so that project states can be compared later.

### Does a snapshot store my source code?

No. Snapshots store metadata and hashes, not file contents.

### How do I compare two snapshots?

```bash
devaid snapshot-compare before.json after.json
```

### Are snapshots replacements for Git?

No. Snapshots complement version control but do not replace Git commits, branches, or history.

## 6. Privacy and Security

### Does DevAid upload my project files?

Core local analysis is designed to run locally. Some commands interact with external services. Check individual command documentation before using network-dependent features.

### Is DevAid a complete security scanner?

No. It provides selected security and project-hygiene checks, not a guarantee of security.

### Are backups encrypted?

Do not assume ZIP backups are encrypted. Protect backup files and avoid sharing them unless you have reviewed their contents.

### Are plugins safe?

Only use plugins you trust. Plugins can execute code in your environment.

## 7. Development Questions

### How do I contribute?

Read the [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide).

### How do I run tests?

```bash
uv run pytest
```

### How do I check code quality?

```bash
uv run ruff check .
uv run ruff format .
```

### Where can I report bugs?

Visit:

https://github.com/11kzpk-1906/DevAid/issues

### Where can I suggest features?

Visit:

https://github.com/11kzpk-1906/DevAid/discussions

## 8. Troubleshooting

### DevAid crashes or reports an unexpected error

1. Record the command you ran.
2. Check the error message.
3. Confirm your operating system and Python version if applicable.
4. Try reproducing the problem with a small test project.
5. Report the issue on GitHub.

Do not include private credentials or sensitive project data in reports.

### Update checking does not work

Check your internet connection and try again later.

### A diagnostic reports an issue that does not seem valid

Diagnostic tools can produce false positives. Review the finding and its context before changing your project.

## 9. Useful Links

| Resource | Link |
|---|---|
| GitHub Repository | https://github.com/11kzpk-1906/DevAid |
| Releases | https://github.com/11kzpk-1906/DevAid/releases |
| Issues | https://github.com/11kzpk-1906/DevAid/issues |
| Discussions | https://github.com/11kzpk-1906/DevAid/discussions |
| Security Policy | https://github.com/11kzpk-1906/DevAid/security/policy |

---

**Still have questions?** Start a discussion or open an issue on GitHub.

**DevAid — Built for developers. Open to everyone.**