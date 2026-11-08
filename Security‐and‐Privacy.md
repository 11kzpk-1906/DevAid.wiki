<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🔐 Security and Privacy</span></h1><p><span>DevAid is designed as a local-first developer toolkit with an emphasis on privacy, transparency, and safe project inspection.</span></p><p><span>This page explains its security principles and important precautions when using its features.</span></p><h2><span>1. Privacy Philosophy</span></h2><p><span>DevAid follows three core principles:</span></p><ul><li><p><strong><span>Local-first:</span></strong><span> Core development and diagnostic operations run locally.</span></p></li><li><p><strong><span>Privacy-focused:</span></strong><span> Avoid unnecessary transmission of project information.</span></p></li><li><p><strong><span>Transparency:</span></strong><span> Make it clear when a feature requires network access or interacts with project files.</span></p></li></ul><p><span>DevAid does not require a paid AI service or mandatory external API for its core functionality.</span></p><h2><span>2. Local Data Handling</span></h2><p><span>DevAid can inspect project files and configuration to perform diagnostics.</span></p><p><span>Examples include:</span></p><ul><li><p><span>Project manifests.</span></p></li><li><p><span>Dependency lockfiles.</span></p></li><li><p><span>Git metadata.</span></p></li><li><p><span>Docker configuration.</span></p></li><li><p><span>Python source files.</span></p></li><li><p><span>HTML files.</span></p></li><li><p><span>GitHub Actions workflows.</span></p></li></ul><p><span>Always review the files being inspected when working with sensitive projects.</span></p><h2><span>3. Secret Handling</span></h2><p><span>Projects may contain sensitive information, including:</span></p><ul><li><p><span>API keys.</span></p></li><li><p><span>Access tokens.</span></p></li><li><p><span>Database credentials.</span></p></li><li><p><span>Private keys.</span></p></li><li><p><span>Environment variables.</span></p></li><li><p><span>Authentication configuration.</span></p></li></ul><p><span>DevAid excludes common secret files from backups, but automated exclusions cannot guarantee detection of every sensitive file.</span></p><p><strong><span>Best practices:</span></strong></p><ol start="1"><li><p><span>Never commit secrets to Git.</span></p></li><li><p><span>Keep credentials in appropriate environment variables or secret managers.</span></p></li><li><p><span>Review backup archives before sharing.</span></p></li><li><p><span>Avoid pasting sensitive values into bug reports.</span></p></li><li><p><span>Rotate credentials if they are accidentally exposed.</span></p></li></ol><h2><span>4. Backup Security</span></h2><p><span>DevAid's backup functionality includes:</span></p><ul><li><p><span>ZIP archive creation.</span></p></li><li><p><span>SHA-256 integrity information.</span></p></li><li><p><span>Backup verification.</span></p></li><li><p><span>Safe restoration to a separate destination.</span></p></li></ul><p><span>Integrity verification helps detect changes to archived files.</span></p><p><span>However, a checksum does not prove who created an archive or guarantee that its contents are trustworthy.</span></p><p><span>Only restore backups from sources you trust.</span></p><h2><span>5. Snapshot Privacy</span></h2><p><span>DevAid snapshots record file metadata rather than file contents.</span></p><p><span>They can include:</span></p><ul><li><p><span>Relative file paths.</span></p></li><li><p><span>File sizes.</span></p></li><li><p><span>SHA-256 hashes.</span></p></li></ul><p><span>Snapshots should still be reviewed before sharing because filenames and directory structures can reveal project information.</span></p><h2><span>6. Diagnostic Safety</span></h2><p><span>DevAid is designed to make diagnostic operations predictable.</span></p><p><span>Recommended safety principles:</span></p><ul><li><p><span>Inspect before modifying.</span></p></li><li><p><span>Avoid unnecessary filesystem changes.</span></p></li><li><p><span>Handle invalid input safely.</span></p></li><li><p><span>Provide clear error messages.</span></p></li><li><p><span>Require explicit user intent for potentially destructive operations.</span></p></li></ul><p><span>Some commands may interact with external services or perform network requests. Check command documentation before using them.</span></p><h2><span>7. Network Access</span></h2><p><span>Most core analysis functionality is intended to work locally.</span></p><p><span>Some features may require internet access, including:</span></p><ul><li><p><span>Checking GitHub for newer releases.</span></p></li><li><p><span>Explicitly running an HTTP API inspection command.</span></p></li><li><p><span>Downloading DevAid releases.</span></p></li></ul><p><span>Network-dependent commands should make their behaviour clear.</span></p><h2><span>8. Plugin Security</span></h2><p><span>Plugins can execute code within the environment in which they run.</span></p><p><span>Therefore:</span></p><ul><li><p><span>Install plugins only from trusted sources.</span></p></li><li><p><span>Review plugin documentation.</span></p></li><li><p><span>Understand what permissions the plugin may have.</span></p></li><li><p><span>Avoid executing unknown plugins on sensitive projects.</span></p></li></ul><p><span>A plugin should never automatically be assumed safe simply because it works with DevAid.</span></p><h2><span>9. Responsible Security Reporting</span></h2><p><span>Found a security vulnerability?</span></p><p><span>Please avoid publishing sensitive exploit details or private information in a public issue.</span></p><p><span>Use the repository's official security reporting process:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/security/policy"><span>DevAid Security Policy</span></a></p><p><span>Include enough information for maintainers to understand and investigate the issue safely.</span></p><h2><span>10. Security Limitations</span></h2><p><span>DevAid is a developer toolkit, not a complete security platform.</span></p><p><span>Its diagnostic checks:</span></p><ul><li><p><span>Cannot guarantee that a project is secure.</span></p></li><li><p><span>May produce false positives or miss issues.</span></p></li><li><p><span>Do not replace professional security reviews.</span></p></li><li><p><span>Do not replace dependency vulnerability scanners.</span></p></li><li><p><span>Do not guarantee that backups are free of sensitive information.</span></p></li></ul><p><span>Always use appropriate security practices for your project.</span></p><h2><span>11. Security Best Practices</span></h2>
Practice | Recommendation
-- | --
Credentials | Never commit secrets.
Backups | Verify archives before restoration.
Plugins | Use trusted plugins only.
Dependencies | Keep dependencies updated.
Diagnostics | Review findings rather than blindly accepting them.
Updates | Download releases from official sources.
Snapshots | Review metadata before sharing.

<h2><span>12. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup and Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li><li><p><a href="https://chatgpt.com/c/Architecture"><span>Architecture</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Your code. Your machine. Your control.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🔐 Security and Privacy

DevAid is designed as a local-first developer toolkit with an emphasis on privacy, transparency, and safe project inspection.

This page explains its security principles and important precautions when using its features.

## 1. Privacy Philosophy

DevAid follows three core principles:

- **Local-first:** Core development and diagnostic operations run locally.
- **Privacy-focused:** Avoid unnecessary transmission of project information.
- **Transparency:** Make it clear when a feature requires network access or interacts with project files.

DevAid does not require a paid AI service or mandatory external API for its core functionality.

## 2. Local Data Handling

DevAid can inspect project files and configuration to perform diagnostics.

Examples include:

- Project manifests.
- Dependency lockfiles.
- Git metadata.
- Docker configuration.
- Python source files.
- HTML files.
- GitHub Actions workflows.

Always review the files being inspected when working with sensitive projects.

## 3. Secret Handling

Projects may contain sensitive information, including:

- API keys.
- Access tokens.
- Database credentials.
- Private keys.
- Environment variables.
- Authentication configuration.

DevAid excludes common secret files from backups, but automated exclusions cannot guarantee detection of every sensitive file.

**Best practices:**

1. Never commit secrets to Git.
2. Keep credentials in appropriate environment variables or secret managers.
3. Review backup archives before sharing.
4. Avoid pasting sensitive values into bug reports.
5. Rotate credentials if they are accidentally exposed.

## 4. Backup Security

DevAid's backup functionality includes:

- ZIP archive creation.
- SHA-256 integrity information.
- Backup verification.
- Safe restoration to a separate destination.

Integrity verification helps detect changes to archived files.

However, a checksum does not prove who created an archive or guarantee that its contents are trustworthy.

Only restore backups from sources you trust.

## 5. Snapshot Privacy

DevAid snapshots record file metadata rather than file contents.

They can include:

- Relative file paths.
- File sizes.
- SHA-256 hashes.

Snapshots should still be reviewed before sharing because filenames and directory structures can reveal project information.

## 6. Diagnostic Safety

DevAid is designed to make diagnostic operations predictable.

Recommended safety principles:

- Inspect before modifying.
- Avoid unnecessary filesystem changes.
- Handle invalid input safely.
- Provide clear error messages.
- Require explicit user intent for potentially destructive operations.

Some commands may interact with external services or perform network requests. Check command documentation before using them.

## 7. Network Access

Most core analysis functionality is intended to work locally.

Some features may require internet access, including:

- Checking GitHub for newer releases.
- Explicitly running an HTTP API inspection command.
- Downloading DevAid releases.

Network-dependent commands should make their behaviour clear.

## 8. Plugin Security

Plugins can execute code within the environment in which they run.

Therefore:

- Install plugins only from trusted sources.
- Review plugin documentation.
- Understand what permissions the plugin may have.
- Avoid executing unknown plugins on sensitive projects.

A plugin should never automatically be assumed safe simply because it works with DevAid.

## 9. Responsible Security Reporting

Found a security vulnerability?

Please avoid publishing sensitive exploit details or private information in a public issue.

Use the repository's official security reporting process:

[[DevAid Security Policy](https://github.com/11kzpk-1906/DevAid/security/policy)](https://github.com/11kzpk-1906/DevAid/security/policy)

Include enough information for maintainers to understand and investigate the issue safely.

## 10. Security Limitations

DevAid is a developer toolkit, not a complete security platform.

Its diagnostic checks:

- Cannot guarantee that a project is secure.
- May produce false positives or miss issues.
- Do not replace professional security reviews.
- Do not replace dependency vulnerability scanners.
- Do not guarantee that backups are free of sensitive information.

Always use appropriate security practices for your project.

## 11. Security Best Practices

| Practice | Recommendation |
|---|---|
| Credentials | Never commit secrets. |
| Backups | Verify archives before restoration. |
| Plugins | Use trusted plugins only. |
| Dependencies | Keep dependencies updated. |
| Diagnostics | Review findings rather than blindly accepting them. |
| Updates | Download releases from official sources. |
| Snapshots | Review metadata before sharing. |

## 12. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Backup and Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)
- [[Architecture](https://chatgpt.com/c/Architecture)](Architecture)

---

**DevAid — Your code. Your machine. Your control.**