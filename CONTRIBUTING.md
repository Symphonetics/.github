# Contributing to Symphonetics

Symphonetics builds hardware-verified audio metrology tools, clean-room DSP specifications, and console preservation research. Contributions are welcome across documentation, measurement tooling, test stimuli, and clean-room implementations.

Individual repositories may include their own `CONTRIBUTING.md`, `AGENTS.md`, or build documentation specifying language standards and test harnesses; those local rules take precedence over this general guide.

---

## Core Requirements

### 1. Strict Clean-Room & Zero Proprietary Material Policy
To keep Symphonetics legally safe for broad open-source adoption, **never commit or paste proprietary third-party material** into any repository, issue, or pull request. This includes:
* Console BIOSes, boot ROMs, or retail DSP/audio firmware images (e.g., Dolby P-ROMs or vendor codecs)
* Proprietary SDK headers, libraries, documentation, or decompiled vendor source code
* Copyrighted retail game assets, audio streams, or disc images

Clean-room implementations and hardware specifications must be derived from reproducible black-box hardware measurements, public technical standards, or independent clean-room documentation.

### 2. License Isolation (`MIT` vs. `GPL-2.0`)
Symphonetics enforces strict separation between permissively licensed tools (`MIT`: e.g., `Symphony-DAQ`, `libapucap`, `Symphony-MCPX-EP`) and copyleft repositories (`GPL-2.0`: e.g., `Symphony-Xbox-Probe`, `Xemu-Symphony`).
* **Do not copy or port GPL-licensed code into MIT-licensed repositories.**
* By submitting a pull request, you confirm you have the right to contribute the work under the target repository's license.

### 3. Measurement Over Speculation
Symphonetics exists to replace subjective guesswork with repeatable verification. Pull requests claiming hardware accuracy improvements or DSP behavior fixes should include concrete backing:
* Hardware capture comparisons (`symphony-daq/1` bundles, impulse/sweep plots, register traces), or
* Reproducible test cases demonstrating the exact failure mode and fix.

---

## Workflow & Hygiene

* **Keep diffs focused:** One logical change per pull request. Avoid unrelated formatting churn or unsolicited refactors of working code.
* **Check local build & lint rules:** Ensure your changes compile cleanly without new warnings and pass the repository's existing tests or CI checks before opening a PR.
* **Commit messages:** Use short, imperative headers under 72 characters prefixed by subsystem, followed by technical rationale in the body:
  ```text
  daq/metrics: align channel RMS windowing with AES17:2020 notch filter
  libapucap: flush pending SPSC frames on mid-session segment split

## Use of AI Tooling

AI-assisted coding and analysis tools are permitted when paired with strict human engineering ownership:

1.  **Full Technical Accountability:** You are responsible for every line you submit and must be able to explain and verify it against hardware measurements, specifications, or test results. Unreviewed autonomous diffs, hallucinated register shims, or unverifiable boilerplate will be closed.
    
2.  **Disclosure:** Briefly note any AI assistance and how the output was verified in your pull request description.
    

## Governance

*   Technical discussions, bug reports, and reviews take place publicly via GitHub Issues, Discussions, and Pull Requests.
    
*   Decisions optimize for hardware fidelity, verifiable measurements, clean scope boundaries, and low long-term maintenance overhead.
    
*   Project hub and published research live at [symphonetics.org](https://symphonetics.org).
