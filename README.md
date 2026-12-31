# Firmicom Orchestrator releases

This repository distributes public binaries for Firmicom Orchestrator. Source code and installation scripts stay private.

## Downloads

- **[Windows x64 Client 1.1.0 (build 8)](https://github.com/AnRkey/orchestrator-releases/releases/tag/desktop-v1.1.0)** is the stable installer for Windows 10 or later. It requires the Microsoft Visual C++ x64 runtime.
- **[Linux Agent 1.1.4](https://github.com/AnRkey/orchestrator-releases/releases/tag/agent-v1.1.4)** is available for x86-64 and ARM64. The standalone binary does not install host login services or include Ansible support.
- **Rocky ISO key GUI** is a portable Windows executable that runs without an installer.

See the [version matrix (PDF)](Orchestrator-version-matrix.pdf) for remote console compatibility and host requirements. Choose the binary under **Assets** on the appropriate [release page](https://github.com/AnRkey/orchestrator-releases/releases). GitHub's automatic archives contain documentation only.

## Windows Client 1.1.0

Download `Firmicom-Orchestrator-Client-1.1.0-x64.exe`. The installer has no Authenticode signature. Follow your organization's approval process and verify its SHA-256 digest against a trusted copy before running it. Close the Client and run setup without elevation under the same Windows account.

With a compatible service, you can review playbook prerequisites in execution order. Shared prerequisites run once per sequence. GitHub imports require GitHub CLI and repository access for both you and the service. This build does not include GitHub App setup in Settings.

A managed Agent with desktop checks enabled can verify an existing base desktop so the Client can skip that step. Each package change still requires preview and approval.

## Commercial license notice

A paid license under a separate written agreement with Firmicom is required to use Firmicom Orchestrator. Downloading a binary does not grant a license. Third-party components remain subject to their respective licenses.

For licensing, contact [anrkey@gmail.com](mailto:anrkey@gmail.com) or visit [Firmicom](https://www.firmicom.com).