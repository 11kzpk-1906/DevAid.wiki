<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🌍 Platform Compatibility</span></h1><p><span>DevAid aims to provide a consistent developer experience across major desktop operating systems.</span></p><p><span>This page explains its compatibility goals, runtime requirements, and platform-specific considerations.</span></p><h2><span>1. Supported Platforms</span></h2><p><span>DevAid is designed with cross-platform compatibility in mind.</span></p>
Platform | Compatibility goal
-- | --
Windows | Supported
Linux | Supported
macOS | Supported

<p><span>Actual compatibility depends on the installed DevAid version, Python environment, dependencies, and available system tools.</span></p><h2><span>2. Python Requirements</span></h2><p><span>For source installations:</span></p><ul><li><p><span>Python 3.11 or newer is required.</span></p></li><li><p><span>A working Python environment is recommended.</span></p></li><li><p><code><span>uv</span></code><span> is supported for dependency management.</span></p></li></ul><p><span>Check your Python version:</span></p><pre><code><span>python --version</span></code></pre><p><span>Check uv:</span></p><pre><code><span>uv --version</span></code></pre><h2><span>3. Windows</span></h2><p><span>DevAid development and testing include Windows environments.</span></p><p><span>Recommended checks:</span></p><ul><li><p><span>Use an up-to-date PowerShell terminal.</span></p></li><li><p><span>Verify Python availability.</span></p></li><li><p><span>Ensure the project directory is accessible.</span></p></li><li><p><span>Check PATH configuration if commands are not recognised.</span></p></li></ul><p><span>Example:</span></p><pre><code><span>devaid version
devaid doctor</span></code></pre><p><span>If running from the source repository:</span></p><pre><code><span>uv run devaid version</span></code></pre><h2><span>4. Linux</span></h2><p><span>For Linux environments:</span></p><ul><li><p><span>Install a compatible Python version.</span></p></li><li><p><span>Ensure the required dependencies are available.</span></p></li><li><p><span>Check file permissions.</span></p></li><li><p><span>Verify that the executable is accessible through PATH.</span></p></li></ul><p><span>Run:</span></p><pre><code><span>python3 --version
devaid version</span></code></pre><p><span>For source installations:</span></p><pre><code><span>uv run devaid version</span></code></pre><h2><span>5. macOS</span></h2><p><span>For macOS environments:</span></p><ul><li><p><span>Install a compatible Python version.</span></p></li><li><p><span>Ensure the required dependencies are available.</span></p></li><li><p><span>Check terminal permissions.</span></p></li><li><p><span>Verify that the executable is accessible through PATH.</span></p></li></ul><p><span>Run:</span></p><pre><code><span>python3 --version
devaid version</span></code></pre><p><span>For source installations:</span></p><pre><code><span>uv run devaid version</span></code></pre><h2><span>6. Standalone Releases</span></h2><p><span>DevAid's release workflow has built standalone binaries for:</span></p><ul><li><p><span>Windows x64</span></p></li><li><p><span>Linux x64</span></p></li><li><p><span>macOS ARM64</span></p></li></ul><p><span>Availability of downloadable binaries depends on the published release assets.</span></p><p><span>Check the official Releases page before downloading:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/releases"><span>https://github.com/11kzpk-1906/DevAid/releases</span></a></p><h2><span>7. Compatibility Considerations</span></h2><p><span>Some DevAid features may depend on external system tools or operating-system behaviour.</span></p><p><span>Keep in mind:</span></p><ul><li><p><span>File paths differ across operating systems.</span></p></li><li><p><span>File permissions may vary.</span></p></li><li><p><span>Some diagnostic checks may behave differently.</span></p></li><li><p><span>Available system utilities may differ.</span></p></li><li><p><span>Network access may be required for update checks.</span></p></li></ul><p><span>An unavailable optional system tool should not automatically be treated as a DevAid installation failure.</span></p><h2><span>8. Reporting Compatibility Problems</span></h2><p><span>If DevAid behaves differently on your platform:</span></p><ol start="1"><li><p><span>Record your operating system and version.</span></p></li><li><p><span>Run </span><code><span>devaid version</span></code><span>.</span></p></li><li><p><span>Run relevant diagnostic commands.</span></p></li><li><p><span>Record the exact error message.</span></p></li><li><p><span>Open an issue with reproduction steps.</span></p></li></ol><p><span>Remove private information from logs before sharing them.</span></p><p><strong><span>Report compatibility issues:</span></strong></p><p><a href="https://github.com/11kzpk-1906/DevAid/issues"><span>https://github.com/11kzpk-1906/DevAid/issues</span></a></p><h2><span>9. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Installation-and-Updates"><span>Installation and Updates</span></a></p></li><li><p><a href="https://chatgpt.com/c/Troubleshooting"><span>Troubleshooting</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li></ul><div><hr></div><h2><span>💜 One Toolkit. Multiple Platforms.</span></h2><p><span>DevAid aims to make useful developer tools accessible across operating systems without unnecessary complexity.</span></p><p><strong><span>DevAid — Built for developers, wherever they develop.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🌍 Platform Compatibility

DevAid aims to provide a consistent developer experience across major desktop operating systems.

This page explains its compatibility goals, runtime requirements, and platform-specific considerations.

## 1. Supported Platforms

DevAid is designed with cross-platform compatibility in mind.

| Platform | Compatibility goal |
|---|---|
| Windows | Supported |
| Linux | Supported |
| macOS | Supported |

Actual compatibility depends on the installed DevAid version, Python environment, dependencies, and available system tools.

## 2. Python Requirements

For source installations:

- Python 3.11 or newer is required.
- A working Python environment is recommended.
- `uv` is supported for dependency management.

Check your Python version:

```powershell
python --version
```

Check uv:

```powershell
uv --version
```

## 3. Windows

DevAid development and testing include Windows environments.

Recommended checks:

- Use an up-to-date PowerShell terminal.
- Verify Python availability.
- Ensure the project directory is accessible.
- Check PATH configuration if commands are not recognised.

Example:

```powershell
devaid version
devaid doctor
```

If running from the source repository:

```powershell
uv run devaid version
```

## 4. Linux

For Linux environments:

- Install a compatible Python version.
- Ensure the required dependencies are available.
- Check file permissions.
- Verify that the executable is accessible through PATH.

Run:

```bash
python3 --version
devaid version
```

For source installations:

```bash
uv run devaid version
```

## 5. macOS

For macOS environments:

- Install a compatible Python version.
- Ensure the required dependencies are available.
- Check terminal permissions.
- Verify that the executable is accessible through PATH.

Run:

```bash
python3 --version
devaid version
```

For source installations:

```bash
uv run devaid version
```

## 6. Standalone Releases

DevAid's release workflow has built standalone binaries for:

- Windows x64
- Linux x64
- macOS ARM64

Availability of downloadable binaries depends on the published release assets.

Check the official Releases page before downloading:

https://github.com/11kzpk-1906/DevAid/releases

## 7. Compatibility Considerations

Some DevAid features may depend on external system tools or operating-system behaviour.

Keep in mind:

- File paths differ across operating systems.
- File permissions may vary.
- Some diagnostic checks may behave differently.
- Available system utilities may differ.
- Network access may be required for update checks.

An unavailable optional system tool should not automatically be treated as a DevAid installation failure.

## 8. Reporting Compatibility Problems

If DevAid behaves differently on your platform:

1. Record your operating system and version.
2. Run `devaid version`.
3. Run relevant diagnostic commands.
4. Record the exact error message.
5. Open an issue with reproduction steps.

Remove private information from logs before sharing them.

**Report compatibility issues:**

https://github.com/11kzpk-1906/DevAid/issues

## 9. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Installation and Updates](https://chatgpt.com/c/Installation-and-Updates)](Installation-and-Updates)
- [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)

---

## 💜 One Toolkit. Multiple Platforms.

DevAid aims to make useful developer tools accessible across operating systems without unnecessary complexity.

**DevAid — Built for developers, wherever they develop.**