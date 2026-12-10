# Original Project, Provenance & License Review
# أصل المشروع، مصدر الشيفرة ومراجعة الترخيص

**Review date:** 2026-12-10  
**Scope:** Repository metadata, `main` commit lineage, root LICENSE, root/package manifests, submodule declaration, and visible contributor-agreement files.  
**Not legal advice:** This is a technical provenance review. Obtain specialist legal advice before redistribution, relicensing, or commercial launch.

## 1. Provenance / مصدر المشروع

| Field | Verified result |
|---|---|
| Original project | Postiz |
| Original repository | https://github.com/gitroomhq/postiz-app |
| Original organization | GitRoomHQ |
| Original contributors | GitRoomHQ and upstream contributors; the list changes over time |
| Maintainer / contributor reference | Upstream commit history includes Gilad Resisi as author; not an exhaustive authorship statement |
| Local GitHub repository metadata | `fork: false` |
| Local `main` head inspected | `207eee0dae442a642844c1de9bd7a1574d17c95e` |
| Matching upstream commit | Same commit SHA exists in `gitroomhq/postiz-app` |
| Commit date | 2026-11-02 |
| Local `version.txt` | `v1.47.0` |
| Upstream head checked 2026-12-10 | `630f52f10510a713390281c2767f8bc776834000` |

**Repository classification:** The GitHub repository is not marked as a Fork, but the commit identity and history establish that the inspected `main` snapshot is copied from the upstream Postiz repository. Use “upstream-derived copy/clone with preserved history” rather than “independently authored M.GH.AL code.”

## 2. Original project acknowledgment

Postiz is maintained in the GitHub organization [GitRoomHQ](https://github.com/gitroomhq). The upstream project repository is [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app). The original project website is [postiz.com](https://postiz.com/), and documentation is at [docs.postiz.com](https://docs.postiz.com/).

Attribution notice to retain in public documentation:

> This repository contains source code derived from Postiz, originally published by GitRoomHQ and its contributors at https://github.com/gitroomhq/postiz-app. The upstream source is licensed under GNU AGPL v3.0. Copyright, license, and contributor notices remain with their respective rights holders. M.GH.AL changes, if any, must be identified separately and must not imply exclusive ownership of upstream code.

## 3. License evidence

- Root `LICENSE`: GNU Affero General Public License, Version 3, 19 November 2007.
- GitHub repository license metadata: `AGPL-3.0`.
- Root `package.json`: `"license": "AGPL-3.0"`.
- Local source tree includes upstream `CCLA.md` and `ICLA.md`.
- `.gitmodules` declares `libraries/plugins/src/list/public-api` as a separate Git submodule at `git@github.com:gitroomhq/public-api.git`; its own source and license must be inventoried separately.

### AGPL-3.0 obligations to account for

This is a concise operational summary, not a substitute for reading the full license:

1. Preserve the license and copyright notices and provide a copy of the license with covered source distributions.
2. When conveying modified source versions, identify modifications and relevant dates and keep the covered work under AGPL-3.0 subject to the license terms.
3. When conveying object code, meet the corresponding-source requirements in the applicable AGPL section.
4. Under Section 13, if a modified version supports remote network interaction, users interacting with it remotely must be offered access to the Corresponding Source of that modified version.
5. Do not impose additional restrictions that prevent downstream recipients from exercising AGPL rights.
6. Commercial use is permitted, but it does not turn AGPL-covered code into exclusively proprietary code.

Primary reference: https://www.gnu.org/licenses/agpl-3.0.html

## 4. Package metadata discrepancy — legal review required

The root license is AGPL-3.0, while the following inspected package manifests declare `ISC`:

- `apps/backend/package.json`
- `apps/frontend/package.json`
- `apps/orchestrator/package.json`
- `apps/commands/package.json`

This discrepancy must not be resolved by guessing. Determine the origin, authorship, file-level notices, package boundaries, and whether each package is part of the AGPL-covered work. A package metadata field does not by itself prove independent ownership or a valid separate license. Do not publish an exclusive ISC or commercial license for these components without written rights confirmation and specialist legal review.

## 5. Modification history

The inspected `main` commit is the same upstream commit SHA `207eee0...` and its commit message references upstream PR #1644. No independently authored M.GH.AL application module was verified in this inspected snapshot. The configured repository default branch is a Dependabot branch rather than `main`; this repository setting was not changed.

This review did not compare every file against every upstream historical revision. It therefore does not certify that every byte in every branch is upstream-identical.

## 6. Component ownership register

| Component class | Current evidence | Ownership / license handling |
|---|---|---|
| Original Open-Source Components | Postiz app and shared libraries in the inspected tree | Retain upstream attribution and AGPL obligations |
| Modified Upstream Components | No M.GH.AL-specific modifications confirmed on inspected `main` | Record exact file, diff, author, date, and license before claiming modification |
| Independently Developed Components | None verified in this audit | No separate M.GH.AL license claim yet |
| New Original Modules | Future work only | Keep clean-room provenance, author records, tests, and dependency review |
| Third-Party Dependencies | Large pnpm dependency tree and a Git submodule | Generate full direct/transitive license inventory before release |

## 7. Contributor agreements and notices

The repository contains upstream `CCLA.md` and `ICLA.md` documents referring to GitRoomHQ's contributor process. Their presence is not evidence that the current repository owner has accepted or signed those terms. Do not remove or rewrite them as part of rebranding. Obtain legal guidance before submitting contributions under an agreement or accepting rights terms.

## 8. Required legal and technical gates before commercial release

- [ ] Generate an SBOM and full direct/transitive dependency license inventory.
- [ ] Review all file-level copyright/license notices and retained assets.
- [ ] Determine legal status and license of the `public-api` Git submodule.
- [ ] Resolve root AGPL versus nested ISC metadata discrepancy with evidence.
- [ ] Map every M.GH.AL change to its author, commit, provenance, and license.
- [ ] Determine whether each proposed independent module is genuinely separable from the AGPL work.
- [ ] Prepare source-offer and Section 13 compliance workflow for any network-operated modified version.
- [ ] Obtain specialist open-source/IP legal review before selecting a commercial license or launch model.

## 9. Official references

- Original repository: https://github.com/gitroomhq/postiz-app
- Original license file: https://github.com/gitroomhq/postiz-app/blob/main/LICENSE
- GitRoomHQ organization: https://github.com/gitroomhq
- Postiz documentation: https://docs.postiz.com/
- GNU AGPL-3.0 full text: https://www.gnu.org/licenses/agpl-3.0.html
