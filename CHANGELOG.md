# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [6.7.0](https://github.com/globus/globus-sdk-javascript/compare/v6.6.0...v6.7.0) (2026-12-18)


### Features

* **Authorization:** support native applications (Node.js) with `AuthorizationManager` ([#962](https://github.com/globus/globus-sdk-javascript/issues/962)) ([c5cc5aa](https://github.com/globus/globus-sdk-javascript/commit/c5cc5aa4cbace2b671f91833f131b913644bcf89))
* **GCS:** adds Gfarm as a recognized connector ([#991](https://github.com/globus/globus-sdk-javascript/issues/991)) ([3b17d91](https://github.com/globus/globus-sdk-javascript/commit/3b17d913345765bb70e52701ee9e957e736bbd54))


### Bug Fixes

* **Authorization:** Restrict PKCE `code_challenge_method` to `S256` ([#995](https://github.com/globus/globus-sdk-javascript/issues/995)) ([0a96fec](https://github.com/globus/globus-sdk-javascript/commit/0a96fec98e0f4a1efc65259d5b6793c8b54a718f))

## [6.6.0](https://github.com/globus/globus-sdk-javascript/compare/v6.5.0...v6.6.0) (2026-11-24)


### Features

* **GCS:** Adds support for Stream Gateway methods ([#969](https://github.com/globus/globus-sdk-javascript/issues/969)) ([0d7255f](https://github.com/globus/globus-sdk-javascript/commit/0d7255fa8a074f5260679e77cb2978b105d68221))


### Bug Fixes

* **Authorization:** Address Storage-related issues in the AuthorizationManager ([#963](https://github.com/globus/globus-sdk-javascript/issues/963)) ([ac96a7f](https://github.com/globus/globus-sdk-javascript/commit/ac96a7fb1a1545240a31decdc01ddba3f4615a8a))
* **Authorization:** Authorization request and runtime config hardening ([#965](https://github.com/globus/globus-sdk-javascript/issues/965)) ([a6cdb9a](https://github.com/globus/globus-sdk-javascript/commit/a6cdb9a93db1176718b8504c837f9124876e649d))
* **Authorization:** enumerate stored tokens using the Storage API ([ac96a7f](https://github.com/globus/globus-sdk-javascript/commit/ac96a7fb1a1545240a31decdc01ddba3f4615a8a))
* **Authorization:** harden PKCE, `state` validation, and `PopupTransport` flows ([#964](https://github.com/globus/globus-sdk-javascript/issues/964)) ([4bc9088](https://github.com/globus/globus-sdk-javascript/commit/4bc9088f6413b9adf740110cfe0bf7c14cdb594f))
* **Downloads:** Addresses invalid `GcsVersionInfo.changelog_url` type. ([#950](https://github.com/globus/globus-sdk-javascript/issues/950)) ([6a247bf](https://github.com/globus/globus-sdk-javascript/commit/6a247bf6c3b322ab87da3935139f8be9f5d4e8d4))
* **Globus Connect Server:** Update utils to account for gaccess.io migration (and all well-known GCS domains) ([#957](https://github.com/globus/globus-sdk-javascript/issues/957)) ([b7190a3](https://github.com/globus/globus-sdk-javascript/commit/b7190a3d9d685075264fc7911474e58ae47bb7a6))
* **Search, Typescript:** adds content_last_modified_date to Search Index type ([#977](https://github.com/globus/globus-sdk-javascript/issues/977)) ([b1df859](https://github.com/globus/globus-sdk-javascript/commit/b1df8595e04517ee5eb14bf1fb6193a9c6990dd5))

## [6.5.0](https://github.com/globus/globus-sdk-javascript/compare/v6.4.0...v6.5.0) (2026-10-29)


### Features

* **Downloads:** add downloads service to barrel file and available ESM modules ([d581d19](https://github.com/globus/globus-sdk-javascript/commit/d581d190a96c0df151bf4de16a37f14925948bc9))
* **Downloads:** Adds integration for the downloads.globus.org metadata service ([#939](https://github.com/globus/globus-sdk-javascript/issues/939)) ([c45c210](https://github.com/globus/globus-sdk-javascript/commit/c45c2102355dc68941bf3966ac31c118b0547cdd))
* **Web:** Adds Web App URLs for Groups, Subscriptions, and Flows ([#933](https://github.com/globus/globus-sdk-javascript/issues/933)) ([3cef3a2](https://github.com/globus/globus-sdk-javascript/commit/3cef3a2bd0e942cb80c3e365a8e9aa3486b70980))


### Bug Fixes

* `downloads` type template literals missing `$` ([#948](https://github.com/globus/globus-sdk-javascript/issues/948)) ([22879f0](https://github.com/globus/globus-sdk-javascript/commit/22879f0aea0f1c0e3b76b63ac61d3dee943c074f))
* **downloads:** remove default export ([#947](https://github.com/globus/globus-sdk-javascript/issues/947)) ([def625b](https://github.com/globus/globus-sdk-javascript/commit/def625b3bec696fd075b7117867a38ee317821e4))

## [6.4.0](https://github.com/globus/globus-sdk-javascript/compare/v6.3.1...v6.4.0) (2026-08-31)


### Features

* **Flows:** add `flows.webInputs` methods ([#871](https://github.com/globus/globus-sdk-javascript/issues/871)) ([8ed7bf5](https://github.com/globus/globus-sdk-javascript/commit/8ed7bf53f6f3d6e463a7874ea7af8d32b5fb4fca))


### Bug Fixes

* **Flows:** Update `flows.webInputs.next.respond` method to use POST (incorrectly using GET) ([#881](https://github.com/globus/globus-sdk-javascript/issues/881)) ([d761f21](https://github.com/globus/globus-sdk-javascript/commit/d761f21bd1b07d16f1506bd7cdef558e724d0f5b))
* **Transfer,Tunnels:** id,type required fields ([#868](https://github.com/globus/globus-sdk-javascript/issues/868)) ([301e193](https://github.com/globus/globus-sdk-javascript/commit/301e193d66d8a0a51b38b5b4c6e89ba940d78506))

## [6.3.1](https://github.com/globus/globus-sdk-javascript/compare/v6.3.0...v6.3.1) (2026-06-03)


### Bug Fixes

* **GCS:** stop sending client info header on https requests ([#852](https://github.com/globus/globus-sdk-javascript/issues/852)) ([34be3d1](https://github.com/globus/globus-sdk-javascript/commit/34be3d179cae1da16fa2f5ed87f8af30113a9536))

## [6.3.0](https://github.com/globus/globus-sdk-javascript/compare/v6.2.0...v6.3.0) (2026-06-02)


### Features

* Adds 'next' exports for auth.identities ([#767](https://github.com/globus/globus-sdk-javascript/issues/767)) ([92c02f8](https://github.com/globus/globus-sdk-javascript/commit/92c02f83a89ba67a8fdd523aed39aec218320790))
* Adds remaining `next` export for `transfer` and `auth.developers` ([#770](https://github.com/globus/globus-sdk-javascript/issues/770)) ([1f05298](https://github.com/globus/globus-sdk-javascript/commit/1f05298400f40597a63b75e2aa2d9b6762e6caf9))
* **Auth:** adds 'next' exports to Developers resources ([#769](https://github.com/globus/globus-sdk-javascript/issues/769)) ([8376d22](https://github.com/globus/globus-sdk-javascript/commit/8376d22353df8c72cf18c6df5b6958aa12509b65))
* **Compute:** Adds `next` exports to Compute resources ([#760](https://github.com/globus/globus-sdk-javascript/issues/760)) ([ab6b2ab](https://github.com/globus/globus-sdk-javascript/commit/ab6b2abf8fadde982500e360948bdc9af4588845))
* **Developers:** Add support for Globus Auth Developer Resource API (https://docs.globus.org/api/auth/reference/#clients_and_scopes_api) ([#698](https://github.com/globus/globus-sdk-javascript/issues/698)) ([9181bc2](https://github.com/globus/globus-sdk-javascript/commit/9181bc252b9060ac79d75720a2d5a28b7ac040dd))
* **Flows:** Adds `next` exports to Flows resources ([#759](https://github.com/globus/globus-sdk-javascript/issues/759)) ([6686ec1](https://github.com/globus/globus-sdk-javascript/commit/6686ec19c6ed38cff1645c791c1c915b03ce1394))
* **Groups:** Adds `next` exports to Groups resources ([#757](https://github.com/globus/globus-sdk-javascript/issues/757)) ([89c16c3](https://github.com/globus/globus-sdk-javascript/commit/89c16c3322295de4fd382d74bcc989f407c40c9c))
* provides implementation for allowing `next` signatures with GCS ([#772](https://github.com/globus/globus-sdk-javascript/issues/772)) ([52863ec](https://github.com/globus/globus-sdk-javascript/commit/52863ec6666150f8f5885f58e7c6de5adc59f611))
* **Search:** adds (Search Index) Task-related methods ([#780](https://github.com/globus/globus-sdk-javascript/issues/780)) ([a176bff](https://github.com/globus/globus-sdk-javascript/commit/a176bff9ccd60b68870740577325778ccc2ade33))
* **Search:** Adds `next` exports to Search resources ([#756](https://github.com/globus/globus-sdk-javascript/issues/756)) ([ae9d4a2](https://github.com/globus/globus-sdk-javascript/commit/ae9d4a2aa9321fcd52262fe517cd9f09f80ddc2b))
* **Timers:** Adds `next` exports to Timers resources ([#758](https://github.com/globus/globus-sdk-javascript/issues/758)) ([d4a7773](https://github.com/globus/globus-sdk-javascript/commit/d4a7773a3950c909c056a11f2290f037f5262ad5))
* **Transfer:** adds 'next' export for Stream Access Points ([#764](https://github.com/globus/globus-sdk-javascript/issues/764)) ([8a8429d](https://github.com/globus/globus-sdk-javascript/commit/8a8429da971cbf44b6a917023e822c18d2f4eed1))
* **Transfer:** adds 'next' export for Task and Task Submission ([#765](https://github.com/globus/globus-sdk-javascript/issues/765)) ([1444707](https://github.com/globus/globus-sdk-javascript/commit/1444707c28f3da03c8824852f1d140cd8afae5b7))
* **Transfer:** Adds 'next' export to transfer.fileOperations ([#762](https://github.com/globus/globus-sdk-javascript/issues/762)) ([848eb37](https://github.com/globus/globus-sdk-javascript/commit/848eb37b9b7d138b1acc534cf5f3fe0fe613d0f9))
* **Transfer:** Adds 'next' exports to collection bookmarks, endpoints, and endpoint search ([#763](https://github.com/globus/globus-sdk-javascript/issues/763)) ([366d354](https://github.com/globus/globus-sdk-javascript/commit/366d3546bd982c122653b5ac326488eb95825c6a))
* **Transfer:** Adds `transfer.v2.bookmarks` integration ([#835](https://github.com/globus/globus-sdk-javascript/issues/835)) ([36d33f3](https://github.com/globus/globus-sdk-javascript/commit/36d33f3dc0d7173a403ae142adca25c7b8ccc443))


### Bug Fixes

* **Auth, Identities:** Update the 'next' return type key name for ([78c6781](https://github.com/globus/globus-sdk-javascript/commit/78c67817b255332a6cc15491f2a7257a35c0ab90))
* **Flows:** update service export paths ([#848](https://github.com/globus/globus-sdk-javascript/issues/848)) ([c6fcbf9](https://github.com/globus/globus-sdk-javascript/commit/c6fcbf92c43020d9aabede565403f4180b458cf1))
* Move token-related methods in auth to an separate file to avoid circular references in `src/services/shared.ts` ([#768](https://github.com/globus/globus-sdk-javascript/issues/768)) ([78c6781](https://github.com/globus/globus-sdk-javascript/commit/78c67817b255332a6cc15491f2a7257a35c0ab90))
* **Search, Typescript:** addresses issues with GFilter and GBucket types ([#779](https://github.com/globus/globus-sdk-javascript/issues/779)) ([0feb7d7](https://github.com/globus/globus-sdk-javascript/commit/0feb7d7ec5e46e8aea1725a7c1eb66d7c89b9bbb))
* **Search, Typescript:** Allow creating GSearchRequest without 'q' (but requiring 'filters') ([#777](https://github.com/globus/globus-sdk-javascript/issues/777)) ([79beaba](https://github.com/globus/globus-sdk-javascript/commit/79beabac616aaf044027d0b69d3d545e0a8996b5))
* **Search:** Updates `query.next` methods to Generics ([#766](https://github.com/globus/globus-sdk-javascript/issues/766)) ([e0e7959](https://github.com/globus/globus-sdk-javascript/commit/e0e79597231dfc24181ab2c0c20476f651f8f194))
* **Streams:** Ensures `payload` wrapper is not included in Tunnel RPC methods payload processing.  ([#721](https://github.com/globus/globus-sdk-javascript/issues/721)) ([8eef7eb](https://github.com/globus/globus-sdk-javascript/commit/8eef7eb533ed169a37a343d3f4c005dc46671c8e))
* **Transfer, Typescript:** Mark `fileOperations.stat` `query` parameter as required. ([#737](https://github.com/globus/globus-sdk-javascript/issues/737)) ([c051957](https://github.com/globus/globus-sdk-javascript/commit/c05195797f155fc28f738dcd6dc203ab6c486dac))
* **Transfer:** Updates Transfer API host to transfer.api.globus.org ([#732](https://github.com/globus/globus-sdk-javascript/issues/732)) ([2afde47](https://github.com/globus/globus-sdk-javascript/commit/2afde472d99808fde7d88e2e84342fdb25d913c5))
* **Typescript, Search:** `q_settings`,`advanced` mutual exclusivity ([#820](https://github.com/globus/globus-sdk-javascript/issues/820)) ([2af5e30](https://github.com/globus/globus-sdk-javascript/commit/2af5e3028925666065ee56a7635be42cf14d9b2c))
* **Typescript, Transfer:** fix marker pagination response ([#807](https://github.com/globus/globus-sdk-javascript/issues/807)) ([35f51e3](https://github.com/globus/globus-sdk-javascript/commit/35f51e3a649640dbc2d972d1d1c93f3d67f3e79c))
* **Typescript,Transfer:** getSuccessfulTransfers return type ([#819](https://github.com/globus/globus-sdk-javascript/issues/819)) ([a324049](https://github.com/globus/globus-sdk-javascript/commit/a3240492415670eb4f20806b65d3e92cedcbf36f))
* **Typescript:** fix and export IdentityResponse type ([5fa1dee](https://github.com/globus/globus-sdk-javascript/commit/5fa1dee20496710c61007b56a960689ee83ff79b))
* **Typescript:** use BaseServiceMethodOptions in ServiceMethodDynamicSegments ([#713](https://github.com/globus/globus-sdk-javascript/issues/713)) ([0fb2315](https://github.com/globus/globus-sdk-javascript/commit/0fb231578ed33d57f046e7eb6509cfb6c9e2139d))

## [6.2.0](https://github.com/globus/globus-sdk-javascript/compare/v6.1.0...v6.2.0) (2025-11-18)


### Features

* **Search, Typescript:** add type generic to search.query.post ([#647](https://github.com/globus/globus-sdk-javascript/issues/647)) ([94133f2](https://github.com/globus/globus-sdk-javascript/commit/94133f2815bb02c6290a01030a6fe836f93190a3))
* **Streams:** add methods and types for Streams ([#682](https://github.com/globus/globus-sdk-javascript/issues/682)) ([ee563ca](https://github.com/globus/globus-sdk-javascript/commit/ee563ca9ad0329ae68934c8bdb16495f679d4fac))


### Bug Fixes

* **Transfer, Typescript:** transfer.endpointSearch return type ([#664](https://github.com/globus/globus-sdk-javascript/issues/664)) ([f001164](https://github.com/globus/globus-sdk-javascript/commit/f001164a259fb7003566ca274091a392dded2c0d))
* Update Compute host for OpenAPI spec and documentation ([#659](https://github.com/globus/globus-sdk-javascript/issues/659)) ([d7f614f](https://github.com/globus/globus-sdk-javascript/commit/d7f614f7d8d26bbbf799debc9c34a767df421c80))

## [6.1.0](https://github.com/globus/globus-sdk-javascript/compare/v6.0.1...v6.1.0) (2025-09-11)


### Features

* **Groups:** Adds `groups.create`, `groups.update`, `groups.remove`, `groups.getStatuses`, and `policies.update` service methods. ([#632](https://github.com/globus/globus-sdk-javascript/issues/632)) ([9cac72e](https://github.com/globus/globus-sdk-javascript/commit/9cac72ecd79e4dbfc80bc5c7e70fb7ff3af83d59))
* **Search, Typescript:** Adds optional generics to search `query` types ([#634](https://github.com/globus/globus-sdk-javascript/issues/634)) ([1cb61df](https://github.com/globus/globus-sdk-javascript/commit/1cb61df6c041aace90c85cfdba896e8214b8f47d))

## [6.0.1](https://github.com/globus/globus-sdk-javascript/compare/v6.0.0...v6.0.1) (2025-09-05)


### Miscellaneous Chores

* disable Slack notification on release ([#630](https://github.com/globus/globus-sdk-javascript/issues/630)) ([73078cf](https://github.com/globus/globus-sdk-javascript/commit/73078cf034d017e92330b83b9364857273a13ba0))

## [6.0.0](https://github.com/globus/globus-sdk-javascript/compare/v5.8.0...v6.0.0) (2025-09-02)


### ⚠ BREAKING CHANGES

* **Timers:** Timer renamed to Timer*s*, Moves `timer.create` export to `timers.timer.create` to better reflect API. ([#533](https://github.com/globus/globus-sdk-javascript/issues/533))
* Drops support for Node.js 18 ([#520](https://github.com/globus/globus-sdk-javascript/issues/520))

### Features

* Allows passing `manager` as ServiceMethodOptions ([#597](https://github.com/globus/globus-sdk-javascript/issues/597)) ([d99703d](https://github.com/globus/globus-sdk-javascript/commit/d99703dbe4caad2d17dd7ec88a316477eba4e136))
* **Authorization:** adds experimental `PopupTransport` for AuthorizationManager ([#461](https://github.com/globus/globus-sdk-javascript/issues/461)) ([94d87fb](https://github.com/globus/globus-sdk-javascript/commit/94d87fb0b68e402dcaf2aa22d4104a5fd5ef7db8))
* **Compute:** Adds `endpoint.update` and `remove` methods ([#524](https://github.com/globus/globus-sdk-javascript/issues/524)) ([6ee61ff](https://github.com/globus/globus-sdk-javascript/commit/6ee61ffb64cdbc9c76615605bef5d6054f45e992))
* Drops support for Node.js 18 ([#520](https://github.com/globus/globus-sdk-javascript/issues/520)) ([ae67d68](https://github.com/globus/globus-sdk-javascript/commit/ae67d6836bf8e39405e19d653598ac68fdcd07de))
* **Flows:** add `runs.get` method for retrieving specific run details ([#534](https://github.com/globus/globus-sdk-javascript/issues/534)) ([64a28a2](https://github.com/globus/globus-sdk-javascript/commit/64a28a25f566a623fabd33b2c376a3738cbf65f5))
* **Flows:** Adds OpenAPI type generation and export for Flows service ([#548](https://github.com/globus/globus-sdk-javascript/issues/548)) ([6bdd0c4](https://github.com/globus/globus-sdk-javascript/commit/6bdd0c42b94a6d9082a425544773a8b70030560c))
* **Flows:** use `OpenAPI` specs for Run method types ([#556](https://github.com/globus/globus-sdk-javascript/issues/556)) ([4dac4d3](https://github.com/globus/globus-sdk-javascript/commit/4dac4d38e45e58d83d0aca1085ac5ddce84f26dc))
* **Timer:** add Timer Jobs methods ([#531](https://github.com/globus/globus-sdk-javascript/issues/531)) ([392035b](https://github.com/globus/globus-sdk-javascript/commit/392035b88e31931e1838429b9cc71e0169d67cca))
* **Transfer:** Adds support for roles operations. ([#537](https://github.com/globus/globus-sdk-javascript/issues/537)) ([1fc00e0](https://github.com/globus/globus-sdk-javascript/commit/1fc00e07a75fc693ac48fb9f1eeedf9936086442))
* **Typescript:** Use internal, OpenAPI-generated, types for Compute, GCS, Groups, and Timer. ([#447](https://github.com/globus/globus-sdk-javascript/issues/447)) ([7c98b08](https://github.com/globus/globus-sdk-javascript/commit/7c98b08d4ea6f684e46b40904f1a432a56b9d629))


### Bug Fixes

* **Flows:** Ensure OpenAPI types are included as return types to service methods ([#564](https://github.com/globus/globus-sdk-javascript/issues/564)) ([9e19a8e](https://github.com/globus/globus-sdk-javascript/commit/9e19a8ebc28e92db31926c85796552906c833343))
* **Transfer:** Updates `getDomainFromEndpoint` to ensure support for custom (sub)domains with dashes. ([#621](https://github.com/globus/globus-sdk-javascript/issues/621)) ([c10e24d](https://github.com/globus/globus-sdk-javascript/commit/c10e24d8ef489a2a069a9564446c6dae88d1df84))
* **Typescript, Flows:** Updates OpenAPI URL and regenerates types. ([#554](https://github.com/globus/globus-sdk-javascript/issues/554)) ([c960bad](https://github.com/globus/globus-sdk-javascript/commit/c960bad94e88441add92d007b8dbf23953012569))
* **Typescript:** Fix incorrect calls to `PaginatedResponse` and improve the generic. ([#550](https://github.com/globus/globus-sdk-javascript/issues/550)) ([294d9f4](https://github.com/globus/globus-sdk-javascript/commit/294d9f43fadc15f821331e6e1dc785ce23d90586))


### Code Refactoring

* **Timers:** Timer renamed to Timer*s*, Moves `timer.create` export to `timers.timer.create` to better reflect API. ([#533](https://github.com/globus/globus-sdk-javascript/issues/533)) ([d8fc964](https://github.com/globus/globus-sdk-javascript/commit/d8fc964e1d1883071854d1b552ba87bdf4477a2f))

## [5.8.0](https://github.com/globus/globus-sdk-javascript/compare/v5.7.0...v5.8.0) (2025-05-29)


### Features

* Adds `request` method for making generic service requests using similar signatures and authorization integration. ([#511](https://github.com/globus/globus-sdk-javascript/issues/511)) ([a77b488](https://github.com/globus/globus-sdk-javascript/commit/a77b48855496c3823747ba6fdb2797557ae0339d))
* **Flows:** adds `update` method ([#480](https://github.com/globus/globus-sdk-javascript/issues/480)) ([e7e9169](https://github.com/globus/globus-sdk-javascript/commit/e7e9169823a36d83c69a3dcc219e1a80b5e3dfab))

## [5.7.0](https://github.com/globus/globus-sdk-javascript/compare/v5.6.0...v5.7.0) (2025-04-02)


### Features

* **Flows:** Add Run `update`, `remove`, and `getDefinition` methods ([#473](https://github.com/globus/globus-sdk-javascript/issues/473)) ([0712eee](https://github.com/globus/globus-sdk-javascript/commit/0712eeeb57a94c3ef92b41d44607a7c83276ae5d))

## [5.6.0](https://github.com/globus/globus-sdk-javascript/compare/v5.5.0...v5.6.0) (2025-03-20)


### Features

* **Transfer:** adds `isGlobusHostname` utility ([#458](https://github.com/globus/globus-sdk-javascript/issues/458)) ([9d42388](https://github.com/globus/globus-sdk-javascript/commit/9d4238872eaf9036773dc30ad2bdfef1144d7843))


### Bug Fixes

* **Search, Typescript:** `SearchIndexRoleCreate` type no longer includes `principal_type` member. ([#428](https://github.com/globus/globus-sdk-javascript/issues/428)) ([0537ab9](https://github.com/globus/globus-sdk-javascript/commit/0537ab99c45ed0103ced19b7cac1c21453457ad9))

## [5.5.0](https://github.com/globus/globus-sdk-javascript/compare/v5.4.1...v5.5.0) (2025-02-06)


### Features

* **Search:** Adds support for Search Index Roles CRUD methods. ([#425](https://github.com/globus/globus-sdk-javascript/issues/425)) ([1b40d08](https://github.com/globus/globus-sdk-javascript/commit/1b40d08b53a9060a73760481ea5dc163d3bda8f2))


### Bug Fixes

* **Transfer, Typescript:** Adds TransferErrorDocument type and improves DirectoryListingError types. ([#420](https://github.com/globus/globus-sdk-javascript/issues/420)) ([aadfbdf](https://github.com/globus/globus-sdk-javascript/commit/aadfbdf9c89faa7653732dbe6d89419c4da1042c))
* **Typescript, Search:** Improve the GFacet Search type ([#426](https://github.com/globus/globus-sdk-javascript/issues/426)) ([1b245a5](https://github.com/globus/globus-sdk-javascript/commit/1b245a56e295e4e71e202d0e5e91f63a554a6b28))

## [5.4.1](https://github.com/globus/globus-sdk-javascript/compare/v5.4.0...v5.4.1) (2025-01-22)


### Bug Fixes

* **GCS, ESM:** ensure proper file extension is used for ESM imports ([00ec6dd](https://github.com/globus/globus-sdk-javascript/commit/00ec6ddbc2c081e9f490b57276f414c951b1d5d1))

## [5.4.0](https://github.com/globus/globus-sdk-javascript/compare/v5.3.0...v5.4.0) (2025-01-08)


### Features

* **Auth:** adds Globus Auth `utils`, including `auth.utils.hasConsentForScope` ([#406](https://github.com/globus/globus-sdk-javascript/issues/406)) ([4b35d06](https://github.com/globus/globus-sdk-javascript/commit/4b35d06460770d996deb2d6f728acba738f2a0eb))

## [5.3.0](https://github.com/globus/globus-sdk-javascript/compare/v5.2.0...v5.3.0) (2025-01-07)


### Features

* **Authorization:** adds support for includeConsentedScopes during token exchange methods ([#405](https://github.com/globus/globus-sdk-javascript/issues/405)) ([5dac9a4](https://github.com/globus/globus-sdk-javascript/commit/5dac9a48766c473429cbee1e8dfebe353ee3f745))


### Bug Fixes

* **Auth:** Ensure proper API paths for identity-related Globus Auth resources (e.g. GET /v2/api/identities) ([#403](https://github.com/globus/globus-sdk-javascript/issues/403)) ([9618792](https://github.com/globus/globus-sdk-javascript/commit/96187920ecadf9c61b0d3493cd1ff67f8987d703))

## [5.2.0](https://github.com/globus/globus-sdk-javascript/compare/v5.1.2...v5.2.0) (2025-01-06)


### Features

* **Auth:** Adds `auth.identities.consents.getAll` service method. ([#392](https://github.com/globus/globus-sdk-javascript/issues/392)) ([bd051cb](https://github.com/globus/globus-sdk-javascript/commit/bd051cba07fff3c39b1bd13acadc0e4531dab393))
* **GCS:** Adds `getGCSDomainFromURL` and `getEndpointIdFromURL` utility methods to `gcs` ([305ad33](https://github.com/globus/globus-sdk-javascript/commit/305ad333cf3dc8b11e9c00c4cfbc28ba267d1f8a))


### Bug Fixes

* Allow for unauthenticated service request definition for GCS. Updates `.info` to not require `endpoint_id` (can be accessed unauthenticated). ([305ad33](https://github.com/globus/globus-sdk-javascript/commit/305ad333cf3dc8b11e9c00c4cfbc28ba267d1f8a))

## [5.1.2](https://github.com/globus/globus-sdk-javascript/compare/v5.1.1...v5.1.2) (2024-12-04)


### Bug Fixes

* **Errors:** Ensure `required_scope` properties found in errors are properly serialized to the `scope` parameter (space-separated) ([#381](https://github.com/globus/globus-sdk-javascript/issues/381)) ([d1b6704](https://github.com/globus/globus-sdk-javascript/commit/d1b6704dc1af744ef1d2502068de67daaddd81a2))

## [5.1.1](https://github.com/globus/globus-sdk-javascript/compare/v5.1.0...v5.1.1) (2024-11-13)


### Bug Fixes

* **Authorization:** The value of the 'required_scopes' property of an AuthorizationError is now sent to Globus Auth as 'scope' parameter by default. ([#366](https://github.com/globus/globus-sdk-javascript/issues/366)) ([66e5c32](https://github.com/globus/globus-sdk-javascript/commit/66e5c32d335d612c69ae908821335b63d926e8af))

## [5.1.0](https://github.com/globus/globus-sdk-javascript/compare/v5.0.0...v5.1.0) (2024-11-11)


### Features

* **Flows:** Adds flows.create (also available as flows.deploy) service method ([#361](https://github.com/globus/globus-sdk-javascript/issues/361)) ([726ed52](https://github.com/globus/globus-sdk-javascript/commit/726ed5232ee8a82c2a3899ba0b26ecdbe936d2f8))

## [5.0.0](https://github.com/globus/globus-sdk-javascript/compare/v4.4.0...v5.0.0) (2024-10-28)


### ⚠ BREAKING CHANGES

* **Authorization:** AuthorizationManager uses in-memory storage by default.

### Features

* **Authorization:** AuthorizationManager uses in-memory storage by default. ([09f6839](https://github.com/globus/globus-sdk-javascript/commit/09f6839de85097d40cc8cc67e10d08fa0f2c72d6))


### Bug Fixes

* Deduplicate the "scope" parameter when configuration scopes are appended. ([#347](https://github.com/globus/globus-sdk-javascript/issues/347)) ([37f215c](https://github.com/globus/globus-sdk-javascript/commit/37f215c490894e1b00b594322e99f7bd574e7af0))

## [4.4.0](https://github.com/globus/globus-sdk-javascript/compare/v4.3.1...v4.4.0) (2024-10-22)


### Features

* **Authorization:** allow configuration of 'storage' used by AuthorizationManager instance. ([#337](https://github.com/globus/globus-sdk-javascript/issues/337)) ([07b7ffd](https://github.com/globus/globus-sdk-javascript/commit/07b7ffd07be3886132d8c15344d02b08562456eb))


### Bug Fixes

* **Authorization:** updates handleCodeRedirect to return the transport response ([#333](https://github.com/globus/globus-sdk-javascript/issues/333)) ([82883d7](https://github.com/globus/globus-sdk-javascript/commit/82883d77bcd9889d04f5d91d226a5708af832f1b))
* **Search, Types:** `status` `delete_pending` -&gt; `delete-pending` ([#331](https://github.com/globus/globus-sdk-javascript/issues/331)) ([718833d](https://github.com/globus/globus-sdk-javascript/commit/718833d3544e00de287ffb3e5aaf0dda920d030b))

## [4.3.1](https://github.com/globus/globus-sdk-javascript/compare/v4.3.0...v4.3.1) (2024-09-30)


### Bug Fixes

* **Authorization:** ensure caller-provided "state" is stored on OAuth dispatch ([#319](https://github.com/globus/globus-sdk-javascript/issues/319)) ([32a71f7](https://github.com/globus/globus-sdk-javascript/commit/32a71f753a1f51fc9fd961008761c171b8650cb7))
* **Search, Typescript:** add field `status` to `GSearchIndex` and `IndexWithPermissions` ([#313](https://github.com/globus/globus-sdk-javascript/issues/313)) ([e69803e](https://github.com/globus/globus-sdk-javascript/commit/e69803e0c68f642428aafe1b52b9ab8d73fcad77))
* **Search, Typescript:** updates the `gmeta` property in `GSearchResult` type ([#320](https://github.com/globus/globus-sdk-javascript/issues/320)) ([0cd9404](https://github.com/globus/globus-sdk-javascript/commit/0cd9404e12cbb4e09f93173d9c9ab0097147cda6))

## [4.3.0](https://github.com/globus/globus-sdk-javascript/compare/v4.2.0...v4.3.0) (2024-09-24)


### Features

* **Authorization:** `AuthorizationManager` enhancements. ([#310](https://github.com/globus/globus-sdk-javascript/issues/310)) ([644c263](https://github.com/globus/globus-sdk-javascript/commit/644c263f5db7b5366c0a63dfc84ac8918501deec))


### Bug Fixes

* **Search, Typescript:** updates return type for `search.index.getAll` and exports service types. ([#306](https://github.com/globus/globus-sdk-javascript/issues/306)) ([7fcebbe](https://github.com/globus/globus-sdk-javascript/commit/7fcebbef0e07f7d9d81a79347607cca84e6b989a))

## [4.2.0](https://github.com/globus/globus-sdk-javascript/compare/v4.1.0...v4.2.0) (2024-09-18)


### Features

* **Flows:** adds flows.validate service method ([#305](https://github.com/globus/globus-sdk-javascript/issues/305)) ([51071c1](https://github.com/globus/globus-sdk-javascript/commit/51071c1a98a3ddc93889496964fb685555a79f53))


### Bug Fixes

* **Authorization:** ensures the proper token is returned when accessing `AuthorizationManager.tokens.flows` ([#304](https://github.com/globus/globus-sdk-javascript/issues/304)) ([e6e7c65](https://github.com/globus/globus-sdk-javascript/commit/e6e7c65442ade575ce01fbf1e49004c9b9511e30))
* **Core, Info:** addresses issue causing trailing `VERSION` updates. ([3d3da91](https://github.com/globus/globus-sdk-javascript/commit/3d3da9164c67b21818e0789b3dcc7868cf4efa5f))

## [4.1.0](https://github.com/globus/globus-sdk-javascript/compare/v4.0.0...v4.1.0) (2024-09-17)


### Features

* **GCS:** added get, getAll, create, remove, update and patch method for Nodes ([#301](https://github.com/globus/globus-sdk-javascript/issues/301)) ([5b833c1](https://github.com/globus/globus-sdk-javascript/commit/5b833c145c4217ae8b5273712599494c193c5c5e))


### Bug Fixes

* ensure proper exported VERSION constant ([1d7c9f4](https://github.com/globus/globus-sdk-javascript/commit/1d7c9f49b0d5b02f42e354942b3522925640036e))

## [4.0.0](https://github.com/globus/globus-sdk-javascript/compare/v3.9.0...v4.0.0) (2024-09-16)


### ⚠ BREAKING CHANGES

* removes the `lib` directory.
* addresses issues found in the ESM bundle that prevented proper bundling in nested dependencies ([#282](https://github.com/globus/globus-sdk-javascript/issues/282))

### Bug Fixes

* addresses issues found in the ESM bundle that prevented proper bundling in nested dependencies ([#282](https://github.com/globus/globus-sdk-javascript/issues/282)) ([ba3214f](https://github.com/globus/globus-sdk-javascript/commit/ba3214f8b59fae14e4634e68b7e87699329005ec))
* **Authorization:** include file extensions in RedirectTransport for ESM ([#296](https://github.com/globus/globus-sdk-javascript/issues/296)) ([a418cd7](https://github.com/globus/globus-sdk-javascript/commit/a418cd7f592222bd6fc91fb79e939403206b9333))
* **Authorization:** updates PKCE integration to use native API (drops js-pkce package) ([#287](https://github.com/globus/globus-sdk-javascript/issues/287)) ([3a3c83d](https://github.com/globus/globus-sdk-javascript/commit/3a3c83db106a28ab7213f386d3923317f4f28ccb))


### Miscellaneous Chores

* removes the `lib` directory. ([ba3214f](https://github.com/globus/globus-sdk-javascript/commit/ba3214f8b59fae14e4634e68b7e87699329005ec))

## [3.9.0](https://github.com/globus/globus-sdk-javascript/compare/v3.8.1...v3.9.0) (2024-08-27)


### Features

* **Search, Typescript:** Moves Globus Search types internal to the SDK (previously sourced from `@globus/types`) ([3a1387a](https://github.com/globus/globus-sdk-javascript/commit/3a1387a7988bf39d6921867f47b265384d8c536e))
* **Search:** Adds methods for interaction and management of Globus Search indicies (e.g. `search.index.create()`, `search.index.ingest()`) ([#275](https://github.com/globus/globus-sdk-javascript/issues/275)) ([3a1387a](https://github.com/globus/globus-sdk-javascript/commit/3a1387a7988bf39d6921867f47b265384d8c536e))

## [3.8.1](https://github.com/globus/globus-sdk-javascript/compare/v3.8.0...v3.8.1) (2024-08-23)


### Bug Fixes

* **Authorization:** Ensures PKCE state is reset before initiating a new OAuth flow ([b9efa13](https://github.com/globus/globus-sdk-javascript/commit/b9efa13eaa59533bfe46ebfaa0de420bf136d817))
* **Authorization:** The RedirectTransport (used by the AuthorizationManager), will now call `location.assign` instead of `location.replace` on the initialization of the OAuth process. This will ensure users can use the "back" button from the Globus Auth page. ([#271](https://github.com/globus/globus-sdk-javascript/issues/271)) ([b9efa13](https://github.com/globus/globus-sdk-javascript/commit/b9efa13eaa59533bfe46ebfaa0de420bf136d817))

## [3.8.0](https://github.com/globus/globus-sdk-javascript/compare/v3.7.0...v3.8.0) (2024-08-08)


### Features

* adds `transfer.utils.getDomainFromEndpoint()` ([cb0834b](https://github.com/globus/globus-sdk-javascript/commit/cb0834b0b524b7fd7a459f80c7caa102fe1f2789))
* adds `transfer.utils.isDirectory()` and `transfer.utils.isFileDocument()` ([cb0834b](https://github.com/globus/globus-sdk-javascript/commit/cb0834b0b524b7fd7a459f80c7caa102fe1f2789))
* adds `transfer.utils.readableBytes()` ([cb0834b](https://github.com/globus/globus-sdk-javascript/commit/cb0834b0b524b7fd7a459f80c7caa102fe1f2789))
* adds Transfer utilities ([#255](https://github.com/globus/globus-sdk-javascript/issues/255)) ([cb0834b](https://github.com/globus/globus-sdk-javascript/commit/cb0834b0b524b7fd7a459f80c7caa102fe1f2789))

## [3.7.0](https://github.com/globus/globus-sdk-javascript/compare/v3.6.0...v3.7.0) (2024-08-05)


### Features

* **Authorization:** updates SDK methods to automatically attempt to refresh tokens when 401 errors are encountered. ([#251](https://github.com/globus/globus-sdk-javascript/issues/251)) ([8d91cea](https://github.com/globus/globus-sdk-javascript/commit/8d91cead9b5eac1c8b059012391058eb5ee34644))

## [3.6.0](https://github.com/globus/globus-sdk-javascript/compare/v3.5.1...v3.6.0) (2024-07-31)


### Features

* **Flows:** adds support for `flows.flow.run()`, `flows.runs.getLog()`, and `flows.runs.cancel()` ([#246](https://github.com/globus/globus-sdk-javascript/issues/246)) ([93abc5e](https://github.com/globus/globus-sdk-javascript/commit/93abc5e6addad2977bccbd69bd5f4ba5624cc7f3))
* **GCS:** Add support for `endpoint.updateOwner`, `endpoint.updateOwnerString`, and `endpoint.resetOwnerString` ([#252](https://github.com/globus/globus-sdk-javascript/issues/252)) ([689f87f](https://github.com/globus/globus-sdk-javascript/commit/689f87fcd3d9cbb5591cceeeef5d2a325be732fd))

## [3.5.1](https://github.com/globus/globus-sdk-javascript/compare/v3.5.0...v3.5.1) (2024-07-29)


### Bug Fixes

* **Authorization:** Automatic silent refresh of tokens (on instantiation) is now controlled via configuration (disabled by default). ([#245](https://github.com/globus/globus-sdk-javascript/issues/245)) ([7525431](https://github.com/globus/globus-sdk-javascript/commit/75254317cf6d98578ea24699d8ea92951782cc55))

## [3.5.0](https://github.com/globus/globus-sdk-javascript/compare/v3.4.3...v3.5.0) (2024-07-22)


### Features

* **Transfer:** adds transfer.fileOperations.stat support ([#238](https://github.com/globus/globus-sdk-javascript/issues/238)) ([dea8195](https://github.com/globus/globus-sdk-javascript/commit/dea8195499eb37956703b57401e1194aaf925f4e))


### Bug Fixes

* `GLOBUS_SDK_ENVIRONMENT` environment variable will now take precedence over `GLOBUS_SDK_OPTIONS` ([#237](https://github.com/globus/globus-sdk-javascript/issues/237)) ([94acd33](https://github.com/globus/globus-sdk-javascript/commit/94acd336fde626156a8c1c2bf59b74112a95efa0))

## [3.4.3](https://github.com/globus/globus-sdk-javascript/compare/v3.4.2...v3.4.3) (2024-07-15)


### Bug Fixes

* **Errors:** updates isAuthorizationRequirementsError method to not require "message" or "code" ([#227](https://github.com/globus/globus-sdk-javascript/issues/227)) ([100417e](https://github.com/globus/globus-sdk-javascript/commit/100417eefb05259f63ee63432ae74e23caeeecf1))

## [3.4.2](https://github.com/globus/globus-sdk-javascript/compare/v3.4.1...v3.4.2) (2024-06-20)


### Bug Fixes

* **errors, Typescript:** adds `session_required_policies` to `AuthorizatonRequirementsError` type ([#209](https://github.com/globus/globus-sdk-javascript/issues/209)) ([2336eed](https://github.com/globus/globus-sdk-javascript/commit/2336eedb5869c86e69c7a1f98c827528a9b0e4dd))

## [3.4.1](https://github.com/globus/globus-sdk-javascript/compare/v3.4.0...v3.4.1) (2024-06-12)


### Bug Fixes

* **Authorization:** improves AuthorizationRequirementsError type and related utilities. ([#206](https://github.com/globus/globus-sdk-javascript/issues/206)) ([eff53c4](https://github.com/globus/globus-sdk-javascript/commit/eff53c48185ff261cc81e92359a4dd43a67e6fb6))
* **Core:** updates client information header name ([#199](https://github.com/globus/globus-sdk-javascript/issues/199)) ([010f572](https://github.com/globus/globus-sdk-javascript/commit/010f572f1f50ac844676793561d37a6586704395))
* **Transfer, Typescript:** updates return type of `transfer.endpointManager.getPauseInfo` (PauseInfoLimitedDocument) ([#201](https://github.com/globus/globus-sdk-javascript/issues/201)) ([021e46a](https://github.com/globus/globus-sdk-javascript/commit/021e46ab7fe6d07bd9fa6b1ea3d983fa0a1ebb2e))

## [3.4.0](https://github.com/globus/globus-sdk-javascript/compare/v3.3.1...v3.4.0) (2024-06-03)


### Features

* **Authorization:** adds "additionalParams" option to allow passing arbitrary query parameters through OAuth redirects. ([#170](https://github.com/globus/globus-sdk-javascript/issues/170)) ([754b508](https://github.com/globus/globus-sdk-javascript/commit/754b508c81b5a5e235dc52ffbd411eb4e5519fed))
* **GCS:** adds HTTPS Access service methods to GCS ([#182](https://github.com/globus/globus-sdk-javascript/issues/182)) ([a258082](https://github.com/globus/globus-sdk-javascript/commit/a2580829c4feb092c5de280f54e949ea195b30bd))

## [3.3.1](https://github.com/globus/globus-sdk-javascript/compare/v3.3.0...v3.3.1) (2024-05-17)


### Bug Fixes

* **ESM:** addresses missing file extension in generated ESM build ([#177](https://github.com/globus/globus-sdk-javascript/issues/177)) ([69fe19c](https://github.com/globus/globus-sdk-javascript/commit/69fe19ca7ebd5502b06b624486a60369dbf48898))

## [3.3.0](https://github.com/globus/globus-sdk-javascript/compare/v3.2.0...v3.3.0) (2024-05-14)


### Features

* The `errors` module is now exposed as part of the default entry. This includes various utilities (and type guards) for interacting with responses from services. ([#166](https://github.com/globus/globus-sdk-javascript/issues/166)) ([0c178b9](https://github.com/globus/globus-sdk-javascript/commit/0c178b92c4b8eaddf746225c584493850e93b824))

## [3.2.0](https://github.com/globus/globus-sdk-javascript/compare/v3.1.1...v3.2.0) (2024-05-09)


### Features

* **Authorization:** adds ability to look up GCS tokens (and tokens for arbitrary resource servers) managed by the AuthoirzationManager (client). ([#162](https://github.com/globus/globus-sdk-javascript/issues/162)) ([e1cb6b3](https://github.com/globus/globus-sdk-javascript/commit/e1cb6b3b7a41ef5a8f1380a415351b002a968009))


### Bug Fixes

* **Authorization:** allow creation of AuthorizationManager without a `scope` parameter ([#161](https://github.com/globus/globus-sdk-javascript/issues/161)) ([25d0649](https://github.com/globus/globus-sdk-javascript/commit/25d06498c0aeefabb4fdbc0f1fb0b263ed73ad63))
* disable importHelpers to avoid peerDependency of tslib for consumers ([#157](https://github.com/globus/globus-sdk-javascript/issues/157)) ([e25946b](https://github.com/globus/globus-sdk-javascript/commit/e25946ba2a8743da554341872463b3b3403f971c))

## [3.1.1](https://github.com/globus/globus-sdk-javascript/compare/v3.1.0...v3.1.1) (2024-05-03)


### Bug Fixes

* **Authorization:** ensure AuthorizationManager.reset only clears values from storage that are prefixed with "&lt;client_id&gt;:" ([#154](https://github.com/globus/globus-sdk-javascript/issues/154)) ([84942fb](https://github.com/globus/globus-sdk-javascript/commit/84942fb894185972a55bde5c0455b58c820f988b))

## [3.1.0](https://github.com/globus/globus-sdk-javascript/compare/v3.0.0...v3.1.0) (2024-05-01)


### Features

* adds application-based utilities structure; adds support for obtaining Globus Web App URLs (`sdk.webapp.host()`, `sdk.webapp.url()`, `sdk.webapp.urlFor()`) ([#152](https://github.com/globus/globus-sdk-javascript/issues/152)) ([1be5481](https://github.com/globus/globus-sdk-javascript/commit/1be5481ccbabc3ecaa01a1b7d13ae0aafb953545))

## [3.0.0](https://github.com/globus/globus-sdk-javascript/compare/v2.7.1...v3.0.0) (2024-04-24)


### ⚠ BREAKING CHANGES

* adds support for Authorization and Globus (Auth) token management ([#120](https://github.com/globus/globus-sdk-javascript/issues/120))

### Features

* adds support for Authorization and Globus (Auth) token management ([#120](https://github.com/globus/globus-sdk-javascript/issues/120)) ([202e416](https://github.com/globus/globus-sdk-javascript/commit/202e416aa79d5bbeac23e00c1271f255789c8761))

## [2.7.1](https://github.com/globus/globus-sdk-javascript/compare/v2.7.0...v2.7.1) (2024-04-24)


### Bug Fixes

* **Types:** adds missing endpoint record fields ([#148](https://github.com/globus/globus-sdk-javascript/issues/148)) ([eed68af](https://github.com/globus/globus-sdk-javascript/commit/eed68afbe267187847b2609e34489c5ee45be703))

## [2.7.0](https://github.com/globus/globus-sdk-javascript/compare/v2.6.0...v2.7.0) (2024-04-19)


### Features

* **Transfer:** Add support for collection bookmark methods. ([#146](https://github.com/globus/globus-sdk-javascript/issues/146)) ([a5567d1](https://github.com/globus/globus-sdk-javascript/commit/a5567d1f2e6577ed1435d7464a35f814e4e39517))
* **Transfer:** adds resource support for creation and update of GCP collections ([#144](https://github.com/globus/globus-sdk-javascript/issues/144)) ([d3ef97a](https://github.com/globus/globus-sdk-javascript/commit/d3ef97a0d464c8b9c3f544dd856211b7d5724389))

## [2.6.0](https://github.com/globus/globus-sdk-javascript/compare/v2.5.0...v2.6.0) (2024-04-08)


### Features

* **Compute:** adds endpoint.getStatus function to Compute service. ([#139](https://github.com/globus/globus-sdk-javascript/issues/139)) ([998bb21](https://github.com/globus/globus-sdk-javascript/commit/998bb21e8773c252820074b6bf690f9dbdc0070f))

## [2.5.0](https://github.com/globus/globus-sdk-javascript/compare/v2.4.1...v2.5.0) (2024-04-05)


### Features

* **Compute:** adds initial support for Globus Compute ([#135](https://github.com/globus/globus-sdk-javascript/issues/135)) ([1923674](https://github.com/globus/globus-sdk-javascript/commit/1923674ecf9beccbb29ef45ceb30dd23ea7bc65e))

## [2.4.1](https://github.com/globus/globus-sdk-javascript/compare/v2.4.0...v2.4.1) (2024-02-22)


### Bug Fixes

* **Typescript, Endpoint Manager, Transfer:** updates the types returned by endpointManager.task.getSuccessfulTransfers and getSkippedErrors ([#113](https://github.com/globus/globus-sdk-javascript/issues/113)) ([63fc263](https://github.com/globus/globus-sdk-javascript/commit/63fc263a132e64f202fa2ef1c114dfd09f930736))

## [2.4.0](https://github.com/globus/globus-sdk-javascript/compare/v2.3.4...v2.4.0) (2024-02-21)


### Features

* **GCS:** adds `CONNECTORS` constant ([#108](https://github.com/globus/globus-sdk-javascript/issues/108)) ([8eea7b8](https://github.com/globus/globus-sdk-javascript/commit/8eea7b845c507deefb7af82d646e0a462b843933))

## [2.3.4](https://github.com/globus/globus-sdk-javascript/compare/v2.3.3...v2.3.4) (2024-02-13)


### Bug Fixes

* **core:** ensure proper context when a fetch __callable is used ([#106](https://github.com/globus/globus-sdk-javascript/issues/106)) ([098e924](https://github.com/globus/globus-sdk-javascript/commit/098e924399761b10ebaf4d9f9784d068f754a7b1))

## [2.3.3](https://github.com/globus/globus-sdk-javascript/compare/v2.3.2...v2.3.3) (2024-02-06)


### Bug Fixes

* **GCS:** ensure all Globus Connect Server service resource methods are available on `getClient` ([#101](https://github.com/globus/globus-sdk-javascript/issues/101)) ([8bdd5a8](https://github.com/globus/globus-sdk-javascript/commit/8bdd5a86b6663de0e6c2209c30a583b5f1d39757))

## [2.3.2](https://github.com/globus/globus-sdk-javascript/compare/v2.3.1...v2.3.2) (2024-02-02)


### Bug Fixes

* **Transfer, Typescript:** updates Transfer marker pagination Query and Response type to number. ([#96](https://github.com/globus/globus-sdk-javascript/issues/96)) ([492cd28](https://github.com/globus/globus-sdk-javascript/commit/492cd2834a9d4a58e2e292bdff54856dd681b73e))
* **Typescript:** allow non-string types for query properties ([#94](https://github.com/globus/globus-sdk-javascript/issues/94)) ([7bf9e9b](https://github.com/globus/globus-sdk-javascript/commit/7bf9e9be1179e6602dbbf670440eb08bee1b03b7))

## [2.3.1](https://github.com/globus/globus-sdk-javascript/compare/v2.3.0...v2.3.1) (2024-01-31)


### Bug Fixes

* **Transfer, Typescript:** specify query types for Transfer task methods ([#92](https://github.com/globus/globus-sdk-javascript/issues/92)) ([e762271](https://github.com/globus/globus-sdk-javascript/commit/e762271939b730a8389fca27b1c58b925172c106))

## [2.3.0](https://github.com/globus/globus-sdk-javascript/compare/v2.2.0...v2.3.0) (2024-01-29)


### Features

* **GCS:** adds resource support for setting endpoint subscription_id ([#90](https://github.com/globus/globus-sdk-javascript/issues/90)) ([aeb1c3c](https://github.com/globus/globus-sdk-javascript/commit/aeb1c3cc4199e04d13fb497e9f40824a502f5965))

## [2.2.0](https://github.com/globus/globus-sdk-javascript/compare/v2.1.0...v2.2.0) (2024-01-22)


### Features

* **Transfer:** adds support for Endpoint ACL Management (access) and Advanced Endpoint Management (endpointManager) resources. ([#82](https://github.com/globus/globus-sdk-javascript/issues/82)) ([fabc088](https://github.com/globus/globus-sdk-javascript/commit/fabc08867f9ef45d89a640350e7770f49bb30b7b))

## [2.1.0](https://github.com/globus/globus-sdk-javascript/compare/v2.0.1...v2.1.0) (2024-01-18)


### Features

* **Search:** adds support for Get Entry and Get Subject resources ([#78](https://github.com/globus/globus-sdk-javascript/issues/78)) ([6ea1d55](https://github.com/globus/globus-sdk-javascript/commit/6ea1d55d0c0825aa12ee9920dcab3388e9208dbe))


### Bug Fixes

* **Authorization:** attempting to access storage ("getStorage") before instantiation no longer throws an error, instead a default storage system is created. ([#77](https://github.com/globus/globus-sdk-javascript/issues/77)) ([7e468db](https://github.com/globus/globus-sdk-javascript/commit/7e468db7ddab2629a4a91a721a83f312af151d38)), closes [#76](https://github.com/globus/globus-sdk-javascript/issues/76)
* **Typescript, Transfer:** fix improper DATA_TYPE type references for transfer.fileOperations.mkdir and transfer.fileOperations.rename ([#69](https://github.com/globus/globus-sdk-javascript/issues/69)) ([78578f1](https://github.com/globus/globus-sdk-javascript/commit/78578f1015845e96cc2492b3a72f6958a678fffd))

## [2.0.1](https://github.com/globus/globus-sdk-javascript/compare/v2.0.0...v2.0.1) (2024-01-04)


### Bug Fixes

* **Auth:** addresses an issue causing auth.oauth2 methods from making proper requests. ([#63](https://github.com/globus/globus-sdk-javascript/issues/63)) ([ab64d8a](https://github.com/globus/globus-sdk-javascript/commit/ab64d8a2834b17c4c2debf119b234a054f2bc9ef))

## [2.0.0](https://github.com/globus/globus-sdk-javascript/compare/v1.18.1...v2.0.0) (2024-01-04)


### ⚠ BREAKING CHANGES

* updates @globus/types requirement to 0.0.6 ([#61](https://github.com/globus/globus-sdk-javascript/issues/61))
* **Flows:** Removes `flows.destroy` alias, replaced by `flows.remove` in 1.15.0 ([#60](https://github.com/globus/globus-sdk-javascript/issues/60))
* Drops support for Node.js 16 (Gallium) ([#58](https://github.com/globus/globus-sdk-javascript/issues/58))

### Features

* Drops support for Node.js 16 (Gallium) ([#58](https://github.com/globus/globus-sdk-javascript/issues/58)) ([4c7e062](https://github.com/globus/globus-sdk-javascript/commit/4c7e062e80c9ed4f78ec0158aa4751dc95a74b23)), closes [#14](https://github.com/globus/globus-sdk-javascript/issues/14)


### Bug Fixes

* **Auth:** Improves auth.oauth.token Typescript types and payload/body serialization ([#62](https://github.com/globus/globus-sdk-javascript/issues/62)) ([8b430d9](https://github.com/globus/globus-sdk-javascript/commit/8b430d94cfe51f1e1b35994cfc313af3b2e4ccd1))


### Miscellaneous Chores

* **Flows:** Removes `flows.destroy` alias, replaced by `flows.remove` in 1.15.0 ([#60](https://github.com/globus/globus-sdk-javascript/issues/60)) ([fe3ca8a](https://github.com/globus/globus-sdk-javascript/commit/fe3ca8a57e605ce48642bff27227693fb4120a94)), closes [#16](https://github.com/globus/globus-sdk-javascript/issues/16)
* updates @globus/types requirement to 0.0.6 ([#61](https://github.com/globus/globus-sdk-javascript/issues/61)) ([d01581b](https://github.com/globus/globus-sdk-javascript/commit/d01581ba4a666a95a9e6968d665cd46fe9c8f876))

## [1.18.1](https://github.com/globus/globus-sdk-javascript/compare/v1.18.0...v1.18.1) (2023-12-13)


### Bug Fixes

* **Transfer:** fix incorrect API hostname for sandbox environment ([#50](https://github.com/globus/globus-sdk-javascript/issues/50)) ([edb11eb](https://github.com/globus/globus-sdk-javascript/commit/edb11eb859b7135328d649de791dece5c24cd08f))

## [1.18.0](https://github.com/globus/globus-sdk-javascript/compare/v1.17.0...v1.18.0) (2023-12-12)


### Features

* **Auth:** adds oauth2.token resources to Globus Auth service. ([#47](https://github.com/globus/globus-sdk-javascript/issues/47)) ([401526d](https://github.com/globus/globus-sdk-javascript/commit/401526d4ff812b80b1cd976d4a51d3949e5c3618))

## [1.17.0](https://github.com/globus/globus-sdk-javascript/compare/v1.16.0...v1.17.0) (2023-12-08)


### Features

* **GCS:** added create, delete, update, and patch methods for User Credentials. ([#41](https://github.com/globus/globus-sdk-javascript/issues/41)) ([966efb5](https://github.com/globus/globus-sdk-javascript/commit/966efb5e0954c651ad72f93615c8ee2c75229099))
* **GCS:** added create, remove, update and patch methods for Storage Gateways ([#42](https://github.com/globus/globus-sdk-javascript/issues/42)) ([bf25771](https://github.com/globus/globus-sdk-javascript/commit/bf2577130bf7271d363640f9a02be165a575376a))
* **Transfer:** adds Task-related service methods, endpoint.remove, and updates to shared scope constant. ([#32](https://github.com/globus/globus-sdk-javascript/issues/32)) ([d4c7c3c](https://github.com/globus/globus-sdk-javascript/commit/d4c7c3c60d81eb1ec53f07613da6a06cbce4d600))

## [1.16.0](https://github.com/globus/globus-sdk-javascript/compare/v1.15.1...v1.16.0) (2023-12-05)


### Features

* **GCS:** adds collections.create, update, patch, and {reset,update}OwnerString ([#37](https://github.com/globus/globus-sdk-javascript/issues/37)) ([5b10343](https://github.com/globus/globus-sdk-javascript/commit/5b103430a71641e229865c1b6a5dddbfdff70231))

## [1.15.1](https://github.com/globus/globus-sdk-javascript/compare/v1.15.0...v1.15.1) (2023-11-10)


### Bug Fixes

* **Flows:** flows.destory has been replaced by flows.remove ([#15](https://github.com/globus/globus-sdk-javascript/issues/15)) ([9498076](https://github.com/globus/globus-sdk-javascript/commit/9498076501dc80fc78db4dd9fc0878846e7d54ac))

## [1.15.0](https://github.com/globus/globus-sdk-javascript/compare/v1.14.0...v1.15.0) (2023-11-07)

### Features

- **GCS:** adds collections.remove() support ([#10](https://github.com/globus/globus-sdk-javascript/issues/10)) ([f12e516](https://github.com/globus/globus-sdk-javascript/commit/f12e516fd8754735d9cb694cfb1f9c3df78e287d))

## [1.14.0](https://github.com/globus/globus-sdk-javascript/compare/v1.13.0...v1.14.0) (2023-11-07)

### Features

- adds Node.js lts/iron to test matrix; Node.js 20 is now officially supported. ([#8](https://github.com/globus/globus-sdk-javascript/issues/8)) ([66b4fb2](https://github.com/globus/globus-sdk-javascript/commit/66b4fb2d58194860fd941f02bd0d90de31287d97))
- **Globus Auth:** adds support for the Identities resources in the Globus Auth API ([#7](https://github.com/globus/globus-sdk-javascript/issues/7)) ([b56667d](https://github.com/globus/globus-sdk-javascript/commit/b56667dbc26f779ddefb55deef4e2676c7591cd0))

## 1.13.0 (2023-11-04)

### Bug Fixes

- updates file paths to include '.js' and directories to use explicit 'index.js' for proper ESM support. ([#3](https://github.com/globusonline/globus-sdk-javascript/issues/3)) ([2b9b3cc](https://github.com/globusonline/globus-sdk-javascript/commit/2b9b3ccfbc10729cddd6d59f35cd944a7a1b4530))

### Miscellaneous Chores

- **internal:** updates release-please configuration ([8641488](https://github.com/globusonline/globus-sdk-javascript/commit/86414886549da7271d445a5cf4d7bc290f3ab789))

## [1.12.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.11.0-alpha...@globus/sdk@1.12.0-alpha) (2023-10-30)

### Bug Fixes

- **@globus/sdk:** addresses bad 'types' reference in generated package.json ([f1b6c91](https://github.com/globusonline/globus-js/commit/f1b6c91c3b8248e84539c7ec59b68e54ed26b7ef))

## [1.11.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.10.0-alpha...@globus/sdk@1.11.0-alpha) (2023-10-30)

### Bug Fixes

- **@globus/sdk,GCS,Transfer,Groups,Flows:** fix "never" types for service methods to ensure passing "headers" is allowed. ([3f8746e](https://github.com/globusonline/globus-js/commit/3f8746e10b507eed950c7ea64a162b9a9f6b12af))

## [1.10.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.9.0-alpha...@globus/sdk@1.10.0-alpha) (2023-10-23)

### Features

- **@globus/sdk:** adds endpoint update and patch operations to GCS client. ([#189](https://github.com/globusonline/globus-js/issues/189)) ([2536505](https://github.com/globusonline/globus-js/commit/2536505dde51af07399d20740b97ee861e474601))

## [1.9.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.8.0-alpha...@globus/sdk@1.9.0-alpha) (2023-10-17)

### Features

- **@globus/sdk:** adds support for global GLOBUS_SDK_OPTIONS ([#187](https://github.com/globusonline/globus-js/issues/187)) ([19539dc](https://github.com/globusonline/globus-js/commit/19539dc2719bd8d92c11a2f70fa5a1f25f9c824a))

## [1.8.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.7.0-alpha...@globus/sdk@1.8.0-alpha) (2023-10-16)

### Features

- **@globus/sdk:** allow passing 'environment' as a SDKOption to methods ([#184](https://github.com/globusonline/globus-js/issues/184)) ([105f9bc](https://github.com/globusonline/globus-js/commit/105f9bc7ff5c3c33c18bd62a3069be033e8ef5bb))

### Bug Fixes

- **@globus/sdk:** ensure "headers" can be passed with service method options and Typescript ([#183](https://github.com/globusonline/globus-js/issues/183)) ([5d1e416](https://github.com/globusonline/globus-js/commit/5d1e416cdc1a995b3b8b5206b6c165ff1f212749))

## [1.7.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.6.0-alpha...@globus/sdk@1.7.0-alpha) (2023-10-12)

### Features

- **GCS:** adds update and patch methods for GCS Manager API ([#182](https://github.com/globusonline/globus-js/issues/182)) ([778d7d9](https://github.com/globusonline/globus-js/commit/778d7d9bbb695d0bf6310950f19311d079d395e9))

## [1.6.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.5.3-alpha...@globus/sdk@1.6.0-alpha) (2023-10-12)

### Features

- **@globus/sdk:** add Globus Search POST Query service method. ([0ebd76e](https://github.com/globusonline/globus-js/commit/0ebd76e1ba4962d4c9db7a352323bdbda4a65b86))
- **Timers:** Add Timer service and `create` method ([#180](https://github.com/globusonline/globus-js/issues/180)) ([58837d0](https://github.com/globusonline/globus-js/commit/58837d01350268cca5202f6254acd44bf967ea83))

## [1.5.3-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.5.2-alpha...@globus/sdk@1.5.3-alpha) (2023-09-25)

**Note:** Version bump only for package @globus/sdk

## [1.5.2-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.5.1-alpha...@globus/sdk@1.5.2-alpha) (2023-09-25)

**Note:** Version bump only for package @globus/sdk

## [1.5.1-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.5.0-alpha...@globus/sdk@1.5.1-alpha) (2023-09-25)

**Note:** Version bump only for package @globus/sdk

## [1.5.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.4.1-alpha...@globus/sdk@1.5.0-alpha) (2023-09-25)

### Features

- **@globus/sdk:** allow headers as service method options ([#174](https://github.com/globusonline/globus-js/issues/174)) ([894575b](https://github.com/globusonline/globus-js/commit/894575b0d5e93768555df1676873f8eaed4b2290))

## [1.4.1-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.4.0-alpha...@globus/sdk@1.4.1-alpha) (2023-09-22)

### Bug Fixes

- updates README and LICENSE references for SDK published package ([c0f87c7](https://github.com/globusonline/globus-js/commit/c0f87c71ee5899142ba56b245ac5d4a82468c5ab))

## [1.4.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.3.0-alpha...@globus/sdk@1.4.0-alpha) (2023-09-22)

**Note:** Version bump only for package @globus/sdk

## [1.3.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.2.5-alpha...@globus/sdk@1.3.0-alpha) (2023-09-21)

### Features

- **@globus/sdk:** allow passing of a fetch callable ([#172](https://github.com/globusonline/globus-js/issues/172)) ([5b9a129](https://github.com/globusonline/globus-js/commit/5b9a129f1face6c7d29591aef677f487fa468bde))

## [1.2.5-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.2.4-alpha...@globus/sdk@1.2.5-alpha) (2023-09-21)

### Bug Fixes

- **@globus/sdk:** remove "exports" and conditional package references. ([46ee4e2](https://github.com/globusonline/globus-js/commit/46ee4e286d31c2dba3cf3d6523ed04779bbcdfa6))

## [1.2.4-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.2.3-alpha...@globus/sdk@1.2.4-alpha) (2023-09-20)

### Bug Fixes

- **@globus/sdk:** add 'services/\*' to module exports ([9058f13](https://github.com/globusonline/globus-js/commit/9058f13f4e51d71a12ef614aa38534d725e8fc62))

## [1.2.3-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.2.1-alpha...@globus/sdk@1.2.3-alpha) (2023-09-18)

**Note:** Version bump only for package @globus/sdk

## [1.2.1-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.2.0-alpha...@globus/sdk@1.2.1-alpha) (2023-09-18)

### Bug Fixes

- **@globus/sdk:** ensure tslib is listed as a dependency for the CommonJS entry ([5c82fd8](https://github.com/globusonline/globus-js/commit/5c82fd81fa4537a807ebd3c6c16438e03c5de7e2))

## [1.2.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.1.0-alpha...@globus/sdk@1.2.0-alpha) (2023-09-18)

### Bug Fixes

- **@globus/sdk:** add types and package.json files to esm and commonjs entries ([5f41d95](https://github.com/globusonline/globus-js/commit/5f41d95e8f8518e09973ce29210384a445bab4a4))
- **@globus/sdk:** adds unbundled commonjs in addition to AMD ([fb5cfbd](https://github.com/globusonline/globus-js/commit/fb5cfbd3cb01d6fd30f76c320d47e8882b939adf))

## [1.1.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.0.0-alpha...@globus/sdk@1.1.0-alpha) (2023-09-13)

**Note:** Version bump only for package @globus/sdk

## [1.0.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@1.0.0-alpha...@globus/sdk@1.0.0-alpha) (2023-09-13)

**Note:** Version bump only for package @globus/sdk

## [1.0.0-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.7.3...@globus/sdk@1.0.0-alpha) (2023-09-13)

### Bug Fixes

- **@globus/sdk:** updates build targets, adds UMD dist, updates ember-3 example ([#164](https://github.com/globusonline/globus-js/issues/164)) ([e3dbc59](https://github.com/globusonline/globus-js/commit/e3dbc595d8c6cbf27b04955b6ce7e6c288d5c444))

## [0.7.3](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.7.2...@globus/sdk@0.7.3) (2023-08-25)

### Bug Fixes

- **@globus/sdk:** bump @globus/types version ([#158](https://github.com/globusonline/globus-js/issues/158)) ([a81572b](https://github.com/globusonline/globus-js/commit/a81572b944611e032dfa818680f6bfea7e78f799))

## [0.7.2](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.7.1...@globus/sdk@0.7.2) (2023-08-25)

### Bug Fixes

- **globus/sdk:** ensure **mocks** and other Jest-related files are removed from built package. ([#157](https://github.com/globusonline/globus-js/issues/157)) ([bdb6b21](https://github.com/globusonline/globus-js/commit/bdb6b21cd23be042522ffba2aa9e30d2300aa54e))

## [0.7.1](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.7.0...@globus/sdk@0.7.1) (2023-08-24)

### Bug Fixes

- **@globus/sdk:** if a `payload` (request `body`) is provided, without a `Content-Type` header, "application/json" is used. ([#154](https://github.com/globusonline/globus-js/issues/154)) ([130a457](https://github.com/globusonline/globus-js/commit/130a457dd8e7c8201e182754295dc29c79bce416))

## [0.7.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.6.1...@globus/sdk@0.7.0) (2023-08-22)

### Features

- **@globus/sdk, GCS:** adds Role creation and deletion for GCS Manager API ([#152](https://github.com/globusonline/globus-js/issues/152)) ([6e23dcf](https://github.com/globusonline/globus-js/commit/6e23dcfa2730ccc19c7a540ecf893f6bfee71c05))

## [0.6.1](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.6.0...@globus/sdk@0.6.1) (2023-08-17)

### Bug Fixes

- **sdk:** ensure proper path for 'browser' bundle ([6e5c16c](https://github.com/globusonline/globus-js/commit/6e5c16c68078230cce67266a4a89b8afce9ed081))

# [0.6.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.5.0...@globus/sdk@0.6.0) (2023-08-17)

### Features

- **@globus/sdk:** adds browser-based bundle of SDK ([#150](https://github.com/globusonline/globus-js/issues/150)) ([bd1033e](https://github.com/globusonline/globus-js/commit/bd1033e96198631c5650d520be30db1c68c3abf3))

# [0.5.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.4.2-alpha.0...@globus/sdk@0.5.0) (2023-08-11)

- refactor(@globus-sdk)!: all service methods require the same options argument shape. (#148) ([fd2ed56](https://github.com/globusonline/globus-js/commit/fd2ed560a028a46c45ce0837732da2d1a9da1614)), closes [#148](https://github.com/globusonline/globus-js/issues/148)

### BREAKING CHANGES

- All service methods use the same options shape regardless of HTTP verb.

## [0.4.2-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.4.1-alpha.0...@globus/sdk@0.4.2-alpha.0) (2023-08-09)

### Bug Fixes

- **GCS:** use query params in collections.getAll ([#146](https://github.com/globusonline/globus-js/issues/146)) ([1e96e61](https://github.com/globusonline/globus-js/commit/1e96e614e49cf360d9862ffed4e2a2284d494e09))

## [0.4.1-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.4.0-alpha.0...@globus/sdk@0.4.1-alpha.0) (2023-08-09)

### Bug Fixes

- update @globus/types peerDependency ([4a3ef03](https://github.com/globusonline/globus-js/commit/4a3ef037ea128870403a9bd0189e3937d99a2a05))

# [0.4.0-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.3.0-alpha.0...@globus/sdk@0.4.0-alpha.0) (2023-08-09)

### Bug Fixes

- **GCS:** proper export for version service methods ([8ae054d](https://github.com/globusonline/globus-js/commit/8ae054d0fdaeb6423d517f555b21988dca55642e))

### Features

- **Groups:** adds basic Groups (v2) service support ([#144](https://github.com/globusonline/globus-js/issues/144)) ([a913840](https://github.com/globusonline/globus-js/commit/a9138405520d99cc4702d5ce96b72820040f1a77))

# [0.3.0-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.2.0-alpha.0...@globus/sdk@0.3.0-alpha.0) (2023-08-01)

### Features

- **GCS Manager API, core:** adds Roles, Storage Gateway and User Credential support. ([#143](https://github.com/globusonline/globus-js/issues/143)) ([93cbf16](https://github.com/globusonline/globus-js/commit/93cbf160f3997304b90f298e06d53d4b57b9acc9))

# [0.2.0-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.9-alpha.0...@globus/sdk@0.2.0-alpha.0) (2023-07-14)

### Features

- **GCS:** adds (basic) Globus Connect Manager API support. ([#131](https://github.com/globusonline/globus-js/issues/131)) ([b02896f](https://github.com/globusonline/globus-js/commit/b02896f16daf8d4111a24c2ab13f0ceb3ed50af2))

## [0.1.9-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.8-alpha.0...@globus/sdk@0.1.9-alpha.0) (2023-06-13)

**Note:** Version bump only for package @globus/sdk

## [0.1.8-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.7-alpha.0...@globus/sdk@0.1.8-alpha.0) (2023-06-12)

**Note:** Version bump only for package @globus/sdk

## [0.1.7-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.6-alpha.0...@globus/sdk@0.1.7-alpha.0) (2023-06-12)

**Note:** Version bump only for package @globus/sdk

## [0.1.6-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.5-alpha...@globus/sdk@0.1.6-alpha.0) (2023-06-12)

### Bug Fixes

- remove esbuild ([45ddee0](https://github.com/globusonline/globus-js/commit/45ddee007c8c7722cbc92951ed65a5f9d5308aba))

## [0.1.5-alpha](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.4-alpha.0...@globus/sdk@0.1.5-alpha) (2023-06-12)

### Bug Fixes

- npm bundle (typescript) ([#125](https://github.com/globusonline/globus-js/issues/125)) ([ad8e5e5](https://github.com/globusonline/globus-js/commit/ad8e5e596258cb075c0e3ea55530b55131f36b3b))

## [0.1.4-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.3-alpha.0...@globus/sdk@0.1.4-alpha.0) (2023-06-09)

### Bug Fixes

- remove types from package (for now) ([65abce5](https://github.com/globusonline/globus-js/commit/65abce5b1e4bc768b44365593c7c91e9d174ce92))

### Reverts

- remove [@sdk](https://github.com/sdk) alias, upgrade type dependencies ([#123](https://github.com/globusonline/globus-js/issues/123)) ([111c4bb](https://github.com/globusonline/globus-js/commit/111c4bb29d8d7775545bc81899ea43b36dcfefc2))

## [0.1.3-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.2-alpha.0...@globus/sdk@0.1.3-alpha.0) (2023-06-09)

**Note:** Version bump only for package @globus/sdk

## [0.1.2-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.1-alpha.0...@globus/sdk@0.1.2-alpha.0) (2023-06-08)

**Note:** Version bump only for package @globus/sdk

## [0.1.1-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.0-alpha.0...@globus/sdk@0.1.1-alpha.0) (2023-06-08)

**Note:** Version bump only for package @globus/sdk

## [0.1.0-alpha.0](https://github.com/globusonline/globus-js/compare/@globus/sdk@0.1.0-alpha.0...@globus/sdk@0.1.0-alpha.0) (2023-06-08)

### Features

- **@globus/sdk, @globus/examples-ember-3:** adds incremental authorization handling and Ember 3 example ([#78](https://github.com/globusonline/globus-js/issues/78)) ([6c2cab8](https://github.com/globusonline/globus-js/commit/6c2cab81116591ed121ab324e7612198b37b0d97))
- **@globus/sdk, @globus/examples-ember-3:** adds PKCE integration to the ember@3 example ([#75](https://github.com/globusonline/globus-js/issues/75)) ([92c8c67](https://github.com/globusonline/globus-js/commit/92c8c676e42f3a0290e72d88afb4e6857a985de7))
- **@globus/sdk:** adds initial implementations of Transfer File Operations and Task Submission ([#51](https://github.com/globusonline/globus-js/issues/51)) ([5ca2691](https://github.com/globusonline/globus-js/commit/5ca269158c6f421e9a23efa7c145dd9de173095e))
- **@globus/sdk:** adds startTransfer and more complete types ([#65](https://github.com/globusonline/globus-js/issues/65)) ([897a087](https://github.com/globusonline/globus-js/commit/897a0877ed271bef1d21f164db4b8f8af726afa3))
- **@globus/sdk, Search:** adds scaffold for Globus Search service, adds GET Query support. ([#121](https://github.com/globusonline/globus-js/issues/121)) ([20a3107](https://github.com/globusonline/globus-js/commit/20a3107aca53032ffb45008d55a55a8ce38ebdd6))

### Bug Fixes

- **@globus/sdk:** improves service method generics ([#111](https://github.com/globusonline/globus-js/issues/111)) ([cd63553](https://github.com/globusonline/globus-js/commit/cd6355326a233eb7c5b66ea9f7707bda43597183))
