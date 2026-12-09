# DSBE Research Membership

**One membership. Two products.**

**USD 25 per month · GitHub Sponsors · Source Code & Research Updates**

Independent research and development in 3D Gaussian Splatting,
spatial computing, and AI-powered creative tools.

DSBE Research Membership provides access to the source code
of two actively developed research products:

- **DSBE Splat Editor**
- **Spatial Modeling for Apple Vision Pro**

[Join DSBE Research Membership — $25/month](https://github.com/sponsors/Nippar-DSBE)

Both products are distributed through a private GitHub repository.
Automatic repository invitations are configured through GitHub Sponsors.
End-to-end access verification with an actual sponsor is still pending.

Existing free public OSS remains free under its unchanged licenses.

[Membership terms](MEMBERSHIP.md) · [Full commercial license](DSBE-COMMERCIAL-LICENSE.md)
· [特定商取引法に基づく表記 / Seller disclosure](LEGAL_DISCLOSURE.md)
· [Cancellation and refunds](CANCELLATION-AND-REFUNDS.md)
· [Known limitations](KNOWN_LIMITATIONS.md) · [日本語案内](README.ja.md)

---

## 01 — DSBE Splat Editor

Advanced editing tools for 3D Gaussian Splatting.

DSBE Splat Editor is designed for developers, researchers,
and professional creators working with Gaussian splat scenes.

### Demo

<

https://github.com/user-attachments/assets/00f5dfe4-e522-4053-ad1d-e729b8eae530

>

### Features

- PLY import and export
- Selection and deletion
- Undo / Redo
- Floater Cleanup
- Smart Cleanup (density and isolation controls)
- Connected Component Cleanup
- Shadow Correction
- AI Object Selection
- Multi-View Selection
- Volumetric Selection and Refinement
- Automatic Surface Repair

### AI Object Selection — Experimental

AI-powered object selection, including Multi-View and Volumetric Selection, is
experimental. Accuracy varies with scene complexity, geometry, occlusion and
Gaussian density; manual refinement may be needed. Improvements to selection
accuracy, processing speed and volumetric coverage are planned, without a promised
release date. These are existing functions, not a guarantee of complete selection.

### Automatic Surface Repair

Uses neighboring or manually selected Gaussian attributes to estimate missing
approximately planar surface regions. Geometry, structured textures, point
density and reference quality affect results and may require manual editing.
It is not generative-AI recovery of an entire background or restoration of
measured ground truth. Inspect previews and keep original data.

### Measured environment

- Windows 11 Home x64 / build 26300
- NVIDIA GeForce RTX 5080 / 16GB VRAM
- 64GB RAM
- Chrome 158.0.8127.88
- NVIDIA driver 610.88
- Node.js 24.19.0 / npm 11.17.0
- Python 3.12.7
- PyTorch 2.7.1+cu128
- torchvision 0.22.1+cu128
- PyTorch CUDA runtime 12.8

Ordinary editing does not need the Python AI backend/models; AI selection adds
the local CUDA backend. The prior candidate was reported working by the owner.
Post-localization full GPU workflow acceptance remains separately recorded.
These capacities describe the measured machine, not a universal minimum.
AMD/Intel GPUs, macOS/Linux and lower-VRAM environments are not certified.

---

## 02 — Spatial Modeling

**Native spatial mesh and CAD modeling for Apple Vision Pro.**

Built with SwiftUI, RealityKit, and SolidCore.

Spatial Modeling enables direct manipulation of 3D geometry
in physical space, combining Mesh and CAD modeling workflows
in a native visionOS application.

**Current membership release: v0.2.0**

### Demo

<!-- SPATIAL MODELING DEMO VIDEO -->

### Features

- Native visionOS application
- Mesh and CAD modeling modes
- Box, Sphere, Cylinder, and Cone primitives
- Object / Vertex / Edge / Face editing
- Gaze & Pinch interaction
- Direct manipulation of imported 3D meshes
- Mesh and CAD conversion for supported geometry
- CAD Boolean and Face Push/Pull operations
- Object translation, rotation, and scaling
- Undo / Redo
- GLB import and export in Mesh Mode
- STL export in Mesh and CAD Modes
- Solid / Solid + Wireframe / Wireframe display modes
- Mesh analysis and Adaptive Wireframe
- Tripo AI-powered Editable Mesh generation
- Local storage of original generated models
- Experimental Smart Mesh topology
- Experimental Direct Touch interaction

### Generate. Grab. Edit.

Generate 3D models from text prompts using Tripo,
import them into Spatial Modeling, and directly edit
their geometry in spatial computing on Apple Vision Pro.

Original generated models are stored locally
and can be retained and reimported.

**A personal Tripo API key is required (BYOK).**
Tripo API usage fees are separate and are not included
in DSBE Research Membership.

### Development environment

- Apple Vision Pro
- macOS and Xcode for building and deployment
- SwiftUI
- RealityKit
- SolidCore (Rust)

Spatial Modeling is distributed as source code,
not as a prebuilt App Store application.

### Known limitations

- Smart Mesh and Direct Touch remain experimental.
- Dense meshes may affect selection accuracy and editing performance.
- AI-generated model topology may vary.
- Unsupported or unsafe GLB geometry may be rejected.
- CAD editing and conversion are limited to supported geometry.
- Not all models, input methods, and display combinations
  have been verified on-device.
- Full post-hotfix export and reimport workflows
  require further on-device verification.

### Free open-source version

The original Spatial Modeling v0.1.0 remains freely
available under the MIT license.

[Spatial Modeling — Free Open Source Version](https://github.com/Nippar-DSBE/Spatial-Modeling)

---

## DSBE Research Membership

**$25/month — One membership. Two products.**

Membership includes:

- DSBE Splat Editor source code
- Spatial Modeling source code
- Available product documentation
- Available research updates during active membership
- Commercial use under the applicable licenses
- Internal source-code modification
- AI-assisted development and feature additions

Both products are **Experimental Research Software /
Source Code Distribution** for developers, researchers,
and professional creators, not completed consumer apps.

[Join DSBE Research Membership](https://github.com/sponsors/Nippar-DSBE)

## Membership and permitted use

Active membership gives access to the designated paid products and updates
actually made available during the active period. Lawfully obtained versions
remain usable under their license after cancellation; future repo/update access
ends. There is no one-time purchase plan.

Commercial work, source modification, AI-assisted analysis/modification/feature
additions, sale of creative outputs and commissioned production are permitted
under the applicable licenses.

Unauthorized sharing, redistribution or resale of proprietary DSBE source code
is prohibited. External software/services incorporating proprietary DSBE Code
require separate permission. Existing MIT and third-party OSS rights are
unchanged. Read the full applicable licenses before paying.

Each developer accessing proprietary DSBE source must acquire an individual
license. A company-affiliated developer joins from their own personal GitHub
account and can use the software for permitted company work. An organization
sponsorship does not automatically invite employees, grant developer licenses
or allocate seats. Do not use organization sponsorship expecting this plan's
source access.

## How to join

1. Read the linked full terms, seller disclosure and refund/cancellation rules.
   Request any omitted proprietor information and obtain it before deciding to apply.
2. Sign in with the developer's personal GitHub account and choose the USD 25
   **monthly** membership tier on [GitHub Sponsors](https://github.com/sponsors/Nippar-DSBE).
   A custom amount/other tier is not represented as equivalent membership access.
3. Check the recurring amount, billing date, provider fees/taxes and final
   confirmation before completing payment.
4. Accept the invitation to `DSbutterflyEffect/DSBE-Research-Membership`.
5. Access the product directories and follow the included installation
   and user documentation in a local working copy.

No DSBE-imposed minimum commitment or additional DSBE fees. Platform/provider
conditions apply. External services, including Tripo, may require separate
accounts, API keys and usage fees.

Cancel through GitHub Sponsors before the next charge; the
platform documents effectiveness on the next billing date. Normally provided
periods are generally not refunded for voluntary cancellation; DSBE reviews
non-provision/duplicate charges and provides required/appropriate remedies.
Mandatory rights remain. See the full cancellation/refund document.

## License and legal information

- [Membership terms](MEMBERSHIP.md)
- [Full commercial license](DSBE-COMMERCIAL-LICENSE.md)
- [Seller disclosure / 特定商取引法に基づく表記](LEGAL_DISCLOSURE.md)
- [Cancellation and refunds](CANCELLATION-AND-REFUNDS.md)
- [Known limitations](KNOWN_LIMITATIONS.md)
- [日本語案内](README.ja.md)

Product-specific license scopes and third-party notices
are included with the respective source-code distributions.

## Support, contact and this public repository

Individual technical support, universal GPU/OS compatibility, suitability for a
particular purpose and a future feature schedule are not guaranteed. Membership
access and contractual inquiries: [dsbe2023@gmail.com](mailto:dsbe2023@gmail.com), trade name
**Design Studio Butterfly Effect** (sole proprietor; statutory identity/contact
details are handled through the linked disclosure process).

This public repository contains **product information,
demonstrations and membership terms only**.

It contains no product source, models, client data or product binaries.
References to source-file paths in the commercial license refer to the
private product delivery; they do not imply that source is included here.
This page does not alter existing free OSS.

## Access delivery

Normally, access is provided through GitHub Sponsors' automatic repository
invitation after payment. If automatic invitation fails, DSBE aims to provide
access within three business days after payment. The user must accept the
repository invitation before accessing the source. Report missing invitations to
[dsbe2023@gmail.com](mailto:dsbe2023@gmail.com). This is a service target,
not a guaranteed delivery deadline.

---

**Design Studio Butterfly Effect**

Independent Research & Development

3D Gaussian Splatting / Spatial Computing / AI-powered Creative Tools
