# DSBE Research Membership

**USD 25 per month · GitHub Sponsors · Research source-code membership**

**Launch status: information page published; membership activation pending.**
The private source repository has been registered. The Sponsors tier update and
access tests are still pending. Do not subscribe on the assumption that membership
access is already live. Only designated paid products are included; existing
free public OSS remains free under its unchanged licenses.

[Membership terms](MEMBERSHIP.md) · [Full commercial license](DSBE-COMMERCIAL-LICENSE.md)
· [特定商取引法に基づく表記 / Seller disclosure](LEGAL_DISCLOSURE.md)
· [Cancellation and refunds](CANCELLATION-AND-REFUNDS.md)
· [Known limitations](KNOWN_LIMITATIONS.md) · [日本語案内](README.ja.md)

## Current product lineup

**DSBE Splat Editor — source code.** This is the first and only product in the
launch catalog. No additional paid product is currently offered or promised as
available. Access starts only after the approved launch, successful payment and
acceptance of the qualifying GitHub invitation.

The editor is **Experimental Research Software / Source Code Distribution** for
developers, researchers and professional creators, not a completed consumer app.
It edits Gaussian splat scenes with PLY import/export, selection/deletion,
Undo/Redo, Floater Cleanup, Smart Cleanup (density/isolation controls), Connected
Component Cleanup, Shadow Correction, AI Object Selection, Multi-View Selection,
Volumetric Selection/Refinement and Automatic Surface Repair.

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

## Measured environment

Windows 11 Home x64/build 26300; NVIDIA GeForce RTX 5080/16GB VRAM; 64GB RAM;
Chrome 158.0.8127.88; NVIDIA driver 610.88. Node.js 24.19.0/npm 11.17.0;
Python 3.12.7; PyTorch 2.7.1+cu128/torchvision 0.22.1+cu128; PyTorch CUDA runtime 12.8.
Ordinary editing does not need the Python AI backend/models; AI selection adds
the local CUDA backend. The prior candidate was reported working by the owner.
Post-localization full GPU workflow acceptance remains separately recorded.
These capacities describe the measured machine, not a universal minimum.
AMD/Intel GPUs, macOS/Linux and lower-VRAM environments are not certified.

## Membership and permitted use

Active membership gives access to the designated paid products and updates
actually made available during the active period. Lawfully obtained versions
remain usable under their license after cancellation; future repo/update access
ends. There is no one-time purchase plan.

Commercial work, source modification, AI-assisted analysis/modification/feature
additions, sale of creative outputs and commissioned production are permitted.
Unauthorized DSBE source sharing, redistribution or resale is prohibited. External
software/services incorporating DSBE Code require separate permission. Upstream
OSS rights are unchanged. Read the full license before paying.

Each developer accessing DSBE source must acquire an individual license. A
company-affiliated developer joins from their own personal GitHub account and
can use the software for permitted company work. An organization sponsorship
does not automatically invite employees, grant developer licenses or allocate
seats. Do not use organization sponsorship expecting this plan's source access.

## Joining after the approved launch

1. Read the linked full terms, seller disclosure and refund/cancellation rules.
   Request any omitted proprietor information and obtain it before deciding to apply.
2. Sign in with the developer's personal GitHub account and choose the USD 25
   **monthly** membership tier on [GitHub Sponsors](https://github.com/sponsors/Nippar-DSBE).
   A custom amount/other tier is not represented as equivalent membership access.
3. Check the recurring amount, billing date, provider fees/taxes and final
   confirmation, then complete payment only when the offer is live.
4. Accept the invitation to `DSbutterflyEffect/DSBE-Research-Membership`, then follow
   its product INSTALL.md and USER_GUIDE.md in a local working copy.

No DSBE-imposed minimum commitment or additional DSBE fees. Platform/provider
conditions apply. Cancel through GitHub Sponsors before the next charge; the
platform documents effectiveness on the next billing date. Normally provided
periods are generally not refunded for voluntary cancellation; DSBE reviews
non-provision/duplicate charges and provides required/appropriate remedies.
Mandatory rights remain. See the full cancellation/refund document.

## Support, contact and this public repository

Individual technical support, universal GPU/OS compatibility, suitability for a
particular purpose and a future feature schedule are not guaranteed. Membership
access and contractual inquiries: [dsbe2023@gmail.com](mailto:dsbe2023@gmail.com), trade name
**Design Studio Butterfly Effect** (sole proprietor; statutory identity/contact
details are handled through the linked disclosure process).

This public repository contains **information and terms only**. It contains no
product source, models, client data or product binaries. References to source-file
paths in the commercial license refer to the private product delivery; they do
not imply that source is included here. This page does not alter existing free OSS.

## Access delivery

Normally, access is provided through GitHub Sponsors' automatic repository invitation after payment. If automatic invitation fails, DSBE aims to provide access within three business days after payment. The user must accept the repository invitation before accessing the source. Report missing invitations to dsbe2023@gmail.com. This is a service target, not a guaranteed delivery deadline.
