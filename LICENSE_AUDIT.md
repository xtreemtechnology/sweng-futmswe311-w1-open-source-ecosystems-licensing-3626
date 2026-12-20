# License Compliance Audit — Lab 1.1

**Audit date:** 2026-12-20  
**Project:** `swe311-lab01`  
**Repository:** https://github.com/xtreemtechnology/sweng-futmswe311-w1-open-source-ecosystems-licensing-3626

## Dependency license summary

Installed direct dependencies and their declared licenses:

| Direct dependency | Resolved version | License |
|---|---:|---|
| express | 5.3.0 | MIT |
| lodash | 4.18.1 | MIT |
| mysql2 | 3.27.0 | MIT |

`npx license-checker --summary` was run in `swe311-lab01` against the complete installed tree, including the `license-checker` development dependency and its dependencies. The summary contained 128 package entries (the root project itself is not counted):

| License expression | Packages |
|---|---:|
| MIT | 98 |
| ISC | 19 |
| Apache-2.0 | 4 |
| BSD-3-Clause | 2 |
| BlueOak-1.0.0 | 1 |
| BSD-2-Clause | 1 |
| CC-BY-3.0 | 1 |
| CC0-1.0 | 1 |
| MIT AND CC-BY-3.0 | 1 |
| **Total** | **128** |

The production-only check (`npx license-checker --production --summary`) reported MIT: 69, ISC: 4, Apache-2.0: 2, and BSD-3-Clause: 1 (76 entries). All three direct libraries are MIT-licensed. Preserve each dependency's copyright and license notices when redistributing it; review transitive packages and their license texts as part of release compliance rather than relying solely on the aggregate counts.

## License compatibility matrix

| License | May be used in a proprietary commercial product? | Main obligations when redistributing | Network-service implication |
|---|---|---|---|
| MIT | Generally yes, including proprietary products. | Include the copyright and permission notices in copies or substantial portions. | No source-disclosure requirement solely for operating a service. |
| Apache-2.0 | Generally yes, including proprietary products. | Provide the license, mark modified files, preserve applicable notices, and reproduce any required NOTICE attributions. Includes an express contributor patent grant, subject to its terms. | No source-disclosure requirement solely for operating a service. |
| GPLv3 | Not as a closed-source distributed derivative or combined work, absent another permission or exception. | For covered works distributed to others, provide Corresponding Source under GPLv3 and preserve required notices and freedoms. Mere independent aggregation is not automatically a single covered work. | No special network-use source offer merely because the program is run as a service. |
| AGPLv3 | Not as a closed-source distributed derivative or combined work, absent another permission or exception. | Covered modified/combined works distributed to others must comply with AGPLv3, including Corresponding Source obligations. | Users interacting remotely with a modified AGPLv3 program must be given the AGPLv3 opportunity to obtain its Corresponding Source. |

These are high-level compatibility observations, not legal advice. Whether separately running components form one covered work depends on the facts and requires qualified legal review.

## AGPLv3 integration: legal and architectural consequences

The current direct dependencies are permissive MIT components and can generally be incorporated in a proprietary product if their notices are retained. Introducing an AGPLv3 library changes the risk: if the product is determined to be a covered combined or derivative work, proprietary distribution may conflict with AGPLv3 unless the organization is willing and able to comply with its source-licensing obligations or obtains another license from the copyright holder. A modified AGPLv3 service can also trigger a source-offer obligation for users interacting with it over a network, even when the service is not distributed as a binary.

Before adoption, identify the exact library version and notices, inspect its license and dependency tree, and have counsel assess how it is used. If a proprietary product must remain closed-source, consider an alternative permissive/commercially licensed library, obtaining a separate commercial license or exception, or isolating the AGPL component as a genuinely independent service accessed through a documented protocol. Process or network separation is a risk-management measure, not a guarantee that the works are legally independent.

## SPDX and repository verification

The repository root contains the Apache-2.0 `LICENSE` and `NOTICE`. The JavaScript source file is marked with a machine-readable identifier:

| File | Verified header |
|---|---|
| `index.js` | `// SPDX-License-Identifier: Apache-2.0` |

The package metadata in `swe311-lab01/package.json` also declares `Apache-2.0`. The source-header check found the identifier at the first line of the only JavaScript source file in this repository. Repository URL: https://github.com/xtreemtechnology/sweng-futmswe311-w1-open-source-ecosystems-licensing-3626

> **Additional note:** `npm install` reported four moderate-severity audit advisories. Those vulnerability findings are separate from this license audit and were not investigated here.
