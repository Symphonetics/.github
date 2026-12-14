# Symphonetics

[**Symphonetics** is an open-source research organization](https://symphonetics.org) dedicated to hardware-verified digital audio acquisition, clean-room DSP modeling, and software preservation for video game console architectures.

Emulation of legacy audio processors has historically relied on subjective listening tests and ad-hoc debugging. Symphonetics develops standardized stimulus suites, deterministic capture interfaces, and automated signal-analysis tools so that emulated audio pipelines can be measured directly against retail silicon.

## Verification Pipeline

```mermaid
flowchart LR
    subgraph Stimulus["1. Stimulus"]
        P["symphony-xbox-probe<br/>Deterministic Test Suite"]
    end

    subgraph Target["2. Device Under Test"]
        HW["Retail Console Hardware<br/>24-bit Silicon DMA / S/PDIF"]
        EMU["Target Emulator<br/>xemu-symphony and others"]
        ROM["symphony-mcpx-ep<br/>Clean-Room EP Micro-Kernel"]
        ROM -.-> EMU
    end

    subgraph Capture["3. Acquisition"]
        CAP["libapucap<br/>Lock-Free SPSC Shim"]
        EXT["Loopback / External Capture"]
    end

    subgraph Analysis["4. Analysis"]
        DAQ["symphony-daq<br/>AES17:2020 Metrics and Reports"]
    end

    P --> HW
    P --> EMU
    HW --> DAQ
    HW --> EXT
    EMU --> CAP
    CAP --> DAQ
    EXT --> DAQ
```

Deterministic stimulus binaries drive both retail hardware and target emulators through identical audio states. Captured waveforms and timing telemetry are then aligned and evaluated against hardware baselines using standardized signal metrics.

## Repositories

| Repository          | Role                         | Scope                  | License  | Status      |
|---------------------|------------------------------|------------------------|----------|-------------|
| Symphony-DAQ        | Analysis & Reporting         | Cross-platform         | MIT      | Scaffolding |
| libapucap           | Emulator Capture Shim        | Cross-platform         | MIT      | Scaffolding |
| Symphony-MCPX-EP    | Clean-Room Micro-Kernel      | Original Xbox (MCPX)   | MIT      | Scaffolding |
| Symphony-Xbox-Probe | Hardware & Emulator Stimulus | Original Xbox (MCPX)   | GPL-2.0  | Scaffolding |
| Xemu-Symphony       | Reference Emulator Fork      | Original Xbox (MCPX)   | GPL-2.0  | Active      |
| ghidra-xtensa-flix  | Binary Analysis Extension    | Xtensa FLIX / HiFi DSP | Upstream | Scaffolding |

## Licensing Policy

Symphonetics maintains strict license separation across repositories to allow adoption by any preservation or emulation project without legal conflict:

*   **Measurement Tooling and Clean-Room Specifications (`MIT`):** Core analysis software (`Symphony-DAQ`), capture interfaces (`libapucap`), and original clean-room firmware (`Symphony-MCPX-EP`) are permissively licensed for integration into projects under any open-source or source-available license.
    
*   **Platform Probes and Reference Forks (`GPL-2.0`):** Console hardware test suites (`Symphony-Xbox-Probe`) and emulator reference branches (`Xemu-Symphony`) adhere to the copyleft terms of their underlying SDKs and upstream codebases.
    

## Research Program

*   **Original Xbox (MCPX APU):** Establishing a complete hardware-validated reference suite covering Voice Processor gain staging, 3D HRTF decoding, Motorola DSP56362 execution, and clean-room 5.1 surround pipelines.
    
*   **Subsequent Console Architectures:** Extending static analysis tooling (`ghidra-xtensa-flix`) to support Tensilica Xtensa FLIX and HiFi VLIW audio DSP firmware, with the goal of applying the same hardware-to-emulator verification methodology to later console generations.
    
---
