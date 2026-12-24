# Agentic Clear BSD 3-Clause License

**Version:** 1.2  
**SPDX identifier:** `LicenseRef-Agentic-BSD-3-Clause-Clear-1.2`  
**Immutable v1.2 text:** [`blob/v1.2/LICENSE`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.2/LICENSE)  
**Earlier versions:** [`v1.1`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.1/LICENSE), [`v1.0`](https://github.com/natemsz/agentic-bsd-3-clause-clear/blob/v1.0/LICENSE)

The **Agentic Clear BSD 3-Clause License** is a custom software license based on The Clear BSD License (`BSD-3-Clause-Clear`). It keeps Clear BSD's permissive redistribution terms and explicit non-grant of patent rights, and adds a fourth condition covering AI scraping, model training, and AI coding agents.

## Summary (non-binding)

This summary is for convenience only; the full text in [LICENSE](LICENSE) controls.

- **Permissive source and binary use:** You may use, modify, and redistribute source and binary forms, provided you keep the copyright notice, conditions, and disclaimer, and do not use the copyright holder's or contributors' names for endorsement without written permission.
- **No patent license:** No express or implied patent rights are granted. Projects that want to grant patent rights (for example, limited to a specific field of use) should publish a separate `PATENTS` document.
- **No AI scraping or training:** Scraping, harvesting, or ingesting the software, its documentation, data files, prompts, tests, or images to develop or improve AI/ML models is prohibited. That includes training, fine-tuning, distillation, evaluation, benchmarking, and synthetic training data, with an explicit reservation of Text and Data Mining (TDM) rights (including EU Directive 2019/790 Article 4(3)).
- **Non-commercial agentic assistance allowed with credit:** Non-commercial developers may use AI coding agents or assistants to read, debug, extend, modify, enhance, or contribute to the software, their local or hosted installations, or derivative works, provided they use a tool or service tier whose terms rule out training on it or keeping it beyond the short-term limits below, keep training and training data retention off, and give clear, prominent credit to the copyright holder and original project. Accepting voluntary donations or sponsorships for a freely available project does not by itself make a use commercial.
- **Commercial agentic use:** Requires separate written permission from the copyright holder. An AI-enabled editor may index the unmodified software as a dependency.
- **No rights for AI providers:** When a developer uses an AI tool with the software, the tool's provider gets no right to train on it, or to keep it beyond short-term caching and abuse or legal logs of at most 30 days.
- **Carried forward:** Copies, modified versions, and derivative works stay under the AI condition, as do any datasets or model weights made from the software.
- **Hosting is not a breach:** Publishing the software in a public repository is fine, even if a third party scrapes it there.
- **Breach and cure:** A breach ends the permission of the party in breach only. An unintentional one can be cured within 30 days of written notice.

## Classification and SPDX note

Because this license restricts AI training and limits the AI agent carve-out to non-commercial development, it is a custom permissive-plus-AI-restriction license. The source is open to read, use, change, and share under these terms, but the license is not approved by the Open Source Initiative (OSI).

- Do **not** label files using this license with the unmodified `BSD-3-Clause-Clear` SPDX identifier.
- Use `SPDX-License-Identifier: LicenseRef-Agentic-BSD-3-Clause-Clear-1.2` and include the pure license text at `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.2.txt` (FSFE REUSE layout) so SPDX and SBOM scanners resolve the custom license cleanly.

## What changed in 1.2

Only the fourth condition changed. It defines a non-commercial purpose, asks for AI tools whose terms rule out training and long retention, sets a 30-day limit on a provider's logs, and lets AI-enabled editors index the unmodified software as a dependency. The section that gave companies developing general-purpose AI models no permission at all is gone: the same conditions now apply to everyone. Software released under an earlier version stays under it unless its copyright holder moves it to 1.2.

## What changed in 1.1

Only the fourth condition changed. It now covers documentation, data, prompts, tests, and images as well as code, names more kinds of AI development, gives AI tool providers no rights through their users, excludes companies that develop general-purpose AI models, carries the condition forward to derivative works, and adds hosting, termination, and severability terms. Software released under 1.0 stays under 1.0 unless its copyright holder moves it to 1.1.

## How to adopt it in your project

1. Copy [LICENSE](LICENSE) into the root of your repository, replacing `<YEAR>` and `<COPYRIGHT HOLDER>` with your own copyright year and holder name.
2. Copy the pure license text into `LICENSES/LicenseRef-Agentic-BSD-3-Clause-Clear-1.2.txt` so automated SPDX/REUSE tools can resolve `LicenseRef-Agentic-BSD-3-Clause-Clear-1.2`.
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
