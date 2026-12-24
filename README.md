# Agentic Clear BSD 3-Clause License

**Version:** 1.1  
**SPDX identifier:** `LicenseRef-Agentic-BSD-3-Clause-Clear-1.1`  
**Immutable v1.1 text:** [`blob/v1.1/LICENSE`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.1/LICENSE)  
**Earlier version:** [`blob/v1.0/LICENSE`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.0/LICENSE)

The **Agentic Clear BSD 3-Clause License** is a custom software license based on The Clear BSD License (`BSD-3-Clause-Clear`). It keeps Clear BSD's permissive redistribution terms and explicit non-grant of patent rights, and adds a fourth condition covering AI scraping, model training, and AI coding agents.

## Summary (non-binding)

This summary is for convenience only; the full text in [LICENSE](LICENSE) controls.

- **Permissive source and binary use:** You may use, modify, and redistribute source and binary forms, provided you keep the copyright notice, conditions, and disclaimer, and do not use the copyright holder's or contributors' names for endorsement without written permission.
- **No patent license:** No express or implied patent rights are granted. Projects that want to grant patent rights (for example, limited to a specific field of use) should publish a separate `PATENTS` document.
- **No AI scraping or training:** Scraping, harvesting, or ingesting the software, its documentation, data files, prompts, tests, or images to develop or improve AI/ML models is prohibited. That includes training, fine-tuning, distillation, evaluation, benchmarking, and synthetic training data, with an explicit reservation of Text and Data Mining (TDM) rights (including EU Directive 2019/790 Article 4(3)).
- **Non-commercial agentic assistance allowed with credit:** Non-commercial developers may use AI coding agents or assistants to read, debug, extend, modify, enhance, or contribute to the software, their local or hosted installations, or derivative works, provided they do not authorize training/retention on the code (and keep training controls off where available) and give clear, prominent credit to the copyright holder and original project.
- **Commercial agentic use:** Requires separate written permission from the copyright holder.
- **No rights for AI providers:** When a developer uses an AI tool with the software, the tool's provider gets no right to train on it or to keep it longer than needed to answer that developer.
- **Excluded parties:** Companies that develop general-purpose AI models for release or sale, their affiliates, and anyone acting on their behalf get no permission at all. Developers outside those companies may still use their tools as described above.
- **Carried forward:** Copies, modified versions, and derivative works stay under the AI condition, as do any datasets or model weights made from the software.
- **Hosting is not a breach:** Publishing the software in a public repository is fine, even if a third party scrapes it there.
- **Breach and cure:** A breach ends the permission of the party in breach only. An unintentional one can be cured within 30 days of written notice.

## Classification and SPDX note

Because this license restricts AI training, limits the AI agent carve-out to non-commercial development, and gives no permission to companies that develop general-purpose AI models, it is a custom permissive-plus-AI-restriction license. The source is open to read, use, change, and share under these terms, but the license is not approved by the Open Source Initiative (OSI).

- Do **not** label files using this license with the unmodified `BSD-3-Clause-Clear` SPDX identifier.
- Use `SPDX-License-Identifier: LicenseRef-Agentic-BSD-3-Clause-Clear-1.1` and include the pure license text at `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.1.txt` (FSFE REUSE layout) so SPDX and SBOM scanners resolve the custom license cleanly.

## What changed in 1.1

Only the fourth condition changed. It now covers documentation, data, prompts, tests, and images as well as code, names more kinds of AI development, gives AI tool providers no rights through their users, excludes companies that develop general-purpose AI models, carries the condition forward to derivative works, and adds hosting, termination, and severability terms. Software released under 1.0 stays under 1.0 unless its copyright holder moves it to 1.1.

## How to adopt it in your project

1. Copy [LICENSE](LICENSE) into the root of your repository, replacing `<YEAR>` and `<COPYRIGHT HOLDER>` with your own copyright year and holder name.
2. Copy the pure license text into `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.1.txt` so automated SPDX/REUSE tools can resolve `LicenseRef-Agentic-BSD-3-Clause-Clear-1.1`.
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
