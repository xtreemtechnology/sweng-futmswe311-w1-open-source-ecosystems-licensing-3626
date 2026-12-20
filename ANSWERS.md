# Written answers

## Lab Exercise 1.1: License Compliance Audit

The direct dependencies selected for this audit—Express, Lodash, and mysql2—are MIT-licensed. MIT permits commercial and proprietary use, provided the copyright and license notices are preserved when redistributing the software. The transitive dependency summary and the full license comparison are recorded in [LICENSE_AUDIT.md](./LICENSE_AUDIT.md).

Apache-2.0 also permits proprietary commercial use. Redistribution requires providing the license, retaining applicable notices, marking modified files, and reproducing required NOTICE attributions; it also includes an express patent grant subject to the license terms. GPLv3 and AGPLv3 can create incompatibilities with a closed-source product if the product is determined to be a covered derivative or combined work: distribution may require licensing that covered work under the applicable license and providing its corresponding source. Independent aggregation is not automatically a single covered work, so the specific design and use matter.

AGPLv3 adds a network-use obligation: users interacting remotely with a modified AGPLv3 program must be offered access to its corresponding source. Before adopting an AGPLv3 library, the organization should review its exact license and dependencies and obtain legal advice. If the commercial product must remain proprietary, possible approaches include choosing a permissively licensed alternative, obtaining a separate commercial license or exception, or operating the component as an independent service through a documented interface. Architectural separation can reduce coupling, but does not by itself guarantee that the components are legally independent.

The repository includes an Apache-2.0 `LICENSE` and `NOTICE`; the JavaScript source is marked with `SPDX-License-Identifier: Apache-2.0`. These identifiers document the project’s declared license and do not replace the license text or third-party notice obligations.

