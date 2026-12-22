# QimeraAllReleases

Official public distribution hub for **Qimera Virtual Production** binary releases and installers.

> **Note:** This repository hosts compiled release artifacts and checksums (`SHA256SUMS.txt`) only — source code is maintained privately in `QimeraVP-org`.

## Included Components

| Component | Description | Tag Convention |
| :--- | :--- | :--- |
| **QimeraUE (QimeraRelease)** | Binary-only Unreal Engine 5.6 Virtual Production SDK | `qimera-ue-vX.Y.Z` |
| **QimeraHubNode** | Workstation cluster node agent (`QimeraHubNode.exe`) | `hubnode-vX.Y.Z` |
| **QimeraLinkSystem** | Single-server-per-LAN Docker stack (Backend, Web UI, Postgres, Redis, Coturn) | `linksystem-vX.Y.Z` |
| **QimeraProjectInjector** | Desktop orchestrator & Unreal Engine 5.6 project injector (`QimeraProjectInjector.exe`) | `injector-vX.Y.Z` |

## Usage

Download and run **`QimeraProjectInjector.exe`** from the Releases page to automatically discover, verify (`SHA-256`), download, and manage all Qimera components across studio workstations.
