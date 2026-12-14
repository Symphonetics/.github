# Security Policy

## Threat Model & Non-Sandbox Disclaimer

Symphonetics develops open-source audio metrology tools, hardware test probes, binary analysis extensions, and reference emulation code for video game console preservation. **These projects are research and measurement tools, not security sandboxes.**

* **Emulators, Console Probes, and Binary Analysis Plugins** (`Xemu-Symphony`, `Symphony-Xbox-Probe`, `ghidra-xtensa-flix`, and future architecture modules): Assume that loading untrusted executables, disc images, firmware dumps, or malformed binaries can result in crashes or arbitrary code execution on the host. Only analyze or execute files from trusted sources.
* **Host Capture & Analysis Tooling** (`libapucap`, `Symphony-DAQ`): Parsing untrusted capture bundles (`bundle.json`, `.wav`, `.csv`) or linking `libapucap` into a host process should not cause memory corruption, path traversal, or arbitrary file writes. Vulnerabilities in those parsers or memory-safety bugs in capture shims are in scope.

---

## Reporting a Vulnerability

Please report security issues privately rather than opening a public GitHub Issue:

1. **Preferred (Per-Repository):** Use GitHub's **Private Vulnerability Reporting** under the **Security → Advisories** tab of the affected repository.
2. **Fallback (Org-Wide / Cross-Repo):** Email **symphony@symphonetics.org** with the affected repository, commit hash or release tag, reproduction steps, and minimal proof-of-concept inputs.

**Do not send copyrighted material:** Never attach retail game dumps, console BIOSes, proprietary firmware blobs, or commercial SDK files to a security report. Use minimal synthetic inputs or redacted metadata wherever possible.

### Upstream Routing
If a vulnerability originates in an upstream dependency or parent project (such as QEMU, Xemu, Ghidra, SDL, or Python/C++ libraries) rather than Symphonetics-authored code, please report it directly to the upstream maintainers.

---

## Response Expectations

Symphonetics is an independent, non-commercial volunteer research effort. Reports are triaged on a best-effort basis, and there is no paid bug bounty program. Confirmed fixes will be published in the affected repository with credit to the reporter unless anonymity is requested.

*Individual repositories may define stricter threat models, supported version tables, or subsystem-specific routing in their own `SECURITY.md`, which supersedes this policy.*
