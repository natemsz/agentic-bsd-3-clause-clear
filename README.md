# Agentic Clear BSD 3-Clause License

**Version:** 1.0  
**SPDX identifier:** `LicenseRef-Agentic-BSD-3-Clause-Clear-1.0`  
**Immutable v1.0 text:** [`blob/v1.0/LICENSE`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.0/LICENSE)

The **Agentic Clear BSD 3-Clause License** is a custom software license based on The Clear BSD License (`BSD-3-Clause-Clear`). It keeps Clear BSD's permissive redistribution terms and explicit non-grant of patent rights, and adds a fourth condition covering AI scraping, model training, and AI coding agents.

## Summary (non-binding)

This summary is for convenience only; the full text in [LICENSE](LICENSE) controls.

- **Permissive source and binary use:** You may use, modify, and redistribute source and binary forms, provided you keep the copyright notice, conditions, and disclaimer, and do not use the copyright holder's or contributors' names for endorsement without written permission.
- **No patent license:** No express or implied patent rights are granted. Projects that want to grant patent rights (for example, limited to a specific field of use) should publish a separate `PATENTS` document.
- **No AI scraping or training:** Scraping, harvesting, or ingesting the software to train, fine-tune, distill, evaluate, or build AI/ML models, weights, or datasets is prohibited, with an explicit reservation of Text and Data Mining (TDM) rights (including EU Directive 2019/790 Article 4(3)).
- **Non-commercial agentic assistance allowed with credit:** Non-commercial developers may use AI coding agents or assistants to read, debug, extend, modify, enhance, or contribute to the software, their local or hosted installations, or derivative works, provided they do not authorize training/retention on the code (and keep training controls off where available) and give clear, prominent credit to the copyright holder and original project.
- **Commercial agentic use:** Requires separate written permission from the copyright holder.

## Classification and SPDX note

Because this license restricts AI training and limits the AI agent carve-out to non-commercial development, it is a custom permissive-plus-AI-restriction license, not an OSI-approved open source license.

- Do **not** label files using this license with the unmodified `BSD-3-Clause-Clear` SPDX identifier.
- Use `SPDX-License-Identifier: LicenseRef-Agentic-BSD-3-Clause-Clear-1.0` and include the pure license text at `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.0.txt` (FSFE REUSE layout) so SPDX and SBOM scanners resolve the custom license cleanly.

## How to adopt it in your project

1. Copy [LICENSE](LICENSE) into the root of your repository, replacing `<YEAR>` and `<COPYRIGHT HOLDER>` with your own copyright year and holder name.
2. Copy the pure license text into `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.0.txt` so automated SPDX/REUSE tools can resolve `LicenseRef-Agentic-BSD-3-Clause-Clear-1.0`.
3. If your project has separate patent terms, place them in a separate `PATENTS` file rather than editing the core license text.
4. For publicly hosted web apps or docs, pair the license with a machine-readable TDM opt-out (for EU DSM Directive Article 4(3)) at `/.well-known/tdmrep.json`:

```json
[
  {
    "location": "/",
    "tdm-reservation": 1
  }
]
```
