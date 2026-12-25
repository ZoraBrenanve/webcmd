# Changelog

## Unreleased

### Added

- `webcmd setup --mode local --browser chrome` detects and reuses an installed normal Google Chrome with an isolated `~/.webcmd/chrome/profiles` directory.
- Hosted mode can negotiate and run core validation, diagnostics, adapter lifecycle, profile lifecycle, and catalog-list commands advertised by Webcmd Cloud.
- `@agentrhq/webcmd/adapter-analysis` exposes platform-neutral validation and convention-audit rules for trusted hosted command inventories.
- `@agentrhq/webcmd/hosted/core-commands` exposes the `hosted-core-commands-v1` capability contract and canonical command IDs.
- `webcmd profile use` now stores a validated hosted profile preference locally.

### Changed

- Installed Google Chrome now uses a Webcmd-owned explicit nonzero loopback CDP port instead of Playwright's debugging pipe. Normal headed Chrome therefore retains its native `navigator.webdriver === false` value; Cloak, SLAB, and custom executables are unchanged.
- `WEBCMD_BROWSER_BINARY_PATH` can select a compatible Chromium executable for local browser Sessions; it takes precedence over the existing `CLOAKBROWSER_BINARY_PATH` override and isolates each browser build's profile data from managed Cloak profiles.
- Hosted help and completion advertise Cloud-owned core commands only when the authenticated manifest advertises them.
- Hosted command lists retain excluded commands as `LOCAL` rows and return a local-only error instead of plugin-install guidance.
- Local auth commands initialize user CLI compatibility shims, and hosted auth uses the same native grammar, flags, choices, and help as local mode.

## [0.8.2](https://github.com/ZoraBrenanve/webcmd/compare/webcmd-v0.8.4...webcmd-v0.8.2) (2026-12-25)


### ⚠ BREAKING CHANGES

* webcmd doctor now exits 78 on an unhealthy machine.
* **cli:** `webcmd browser fork` is removed. Use `webcmd adapter override <site>/<command>`.

### doctor

* exit CONFIG_ERROR when a required check fails ([#456](https://github.com/ZoraBrenanve/webcmd/issues/456)) ([32e7def](https://github.com/ZoraBrenanve/webcmd/commit/32e7def1e9cd40438f2293666a7a4fd5cd81a0de))


### Features

* add adapter override and hosted fixture export ([9ec7e1b](https://github.com/ZoraBrenanve/webcmd/commit/9ec7e1b1af8440588cc61b52c999cfdf22b24a36))
* add Amazon India adapter ([b6a28de](https://github.com/ZoraBrenanve/webcmd/commit/b6a28dec13b4e898f7e256f58e84344c0b2105bd))
* add Amazon India adapter ([9c65f60](https://github.com/ZoraBrenanve/webcmd/commit/9c65f60dc3feed775a1099c851665b4efeade864))
* add BMWBLOG read-only adapter ([#140](https://github.com/ZoraBrenanve/webcmd/issues/140)) ([50fe3f9](https://github.com/ZoraBrenanve/webcmd/commit/50fe3f99f4818672df183a57d11b13e468ff41ec))
* add Claude Code plugin marketplace manifest ([#273](https://github.com/ZoraBrenanve/webcmd/issues/273)) ([ac05202](https://github.com/ZoraBrenanve/webcmd/commit/ac05202a81451f80f3a2f17749f74a7349bb4fc6))
* add command tags and keywords ([8b1fd7a](https://github.com/ZoraBrenanve/webcmd/commit/8b1fd7a92cf4ed1373e0a9c2a3684d5f9b434dee))
* add grayscale color palette variables to root stylesheet ([9d3d02c](https://github.com/ZoraBrenanve/webcmd/commit/9d3d02cc781930ff2fc6e27250ca9b319412f1bd))
* add hosted builder profile commands ([afdea12](https://github.com/ZoraBrenanve/webcmd/commit/afdea123a5efeba52b3922a64290432d836106db))
* add Instagram, ChatGPT, Google Images, and Trip updates ([333433d](https://github.com/ZoraBrenanve/webcmd/commit/333433dcb24c7025652c9488ad0da9a79fa8fe9b))
* add local auth handoff protocol ([33a2721](https://github.com/ZoraBrenanve/webcmd/commit/33a27216ae05c9cf7496e9995db07921168138f7))
* add payment handoff to UPI QR scanner for District checkout and improve seat selection reliability ([015d76e](https://github.com/ZoraBrenanve/webcmd/commit/015d76e7e59cf2943ab1d4b64a6fe33b4c1872bf))
* add payment handoff to UPI QR scanner for District checkout and… ([bee80a1](https://github.com/ZoraBrenanve/webcmd/commit/bee80a1a0442cfb14eca7d3f21a20cd9a93ed5ec))
* add PyPI community plugin ([05abd58](https://github.com/ZoraBrenanve/webcmd/commit/05abd580aa64c17039650e18b794d03fd5fe9c70))
* add PyPI community plugin ([7aca711](https://github.com/ZoraBrenanve/webcmd/commit/7aca711f1ca96c9a8d54141ebfceabfa6b6bb3ed))
* add readable session identifiers ([#443](https://github.com/ZoraBrenanve/webcmd/issues/443)) ([d91810f](https://github.com/ZoraBrenanve/webcmd/commit/d91810f29d977d62e724978b21e761911ebfefe7))
* add skills add and remove commands ([8c4792c](https://github.com/ZoraBrenanve/webcmd/commit/8c4792c6f191056ca4079cf09a43e8971db51c8f))
* add skills add and remove commands ([7e175a4](https://github.com/ZoraBrenanve/webcmd/commit/7e175a45762541b7f025705245f7e38afb05d26e))
* add structured output to report and status built-ins ([a5206ee](https://github.com/ZoraBrenanve/webcmd/commit/a5206ee18bec5e133993f1d77e61334c764f4551))
* add structured output to report and status built-ins ([#306](https://github.com/ZoraBrenanve/webcmd/issues/306)) ([71ba055](https://github.com/ZoraBrenanve/webcmd/commit/71ba0554e6637a49ffcf86a0752a99cb7bcf5768))
* add the override provenance store and merge-base copies ([1221bfa](https://github.com/ZoraBrenanve/webcmd/commit/1221bfad35fe9973b4f0b309bad02fa34958bf62))
* add tiered local web fetch ([7dedb28](https://github.com/ZoraBrenanve/webcmd/commit/7dedb28394ee58dc169ff4fc49cee5d3e8d6f1c8))
* add webcmd adapter override to fork a plugin command with provenance ([71082ff](https://github.com/ZoraBrenanve/webcmd/commit/71082ff7e46ab488b409996f0e2ad0fae8e57f3e))
* add Webcmd Codex plugin marketplace ([673fcf9](https://github.com/ZoraBrenanve/webcmd/commit/673fcf995af5d0502e0e54132281ed60a43666e5))
* add webcmd update command ([19020b9](https://github.com/ZoraBrenanve/webcmd/commit/19020b9e02eb5514674bfdd9ada156fa4c0560e7))
* add webcmd update command ([e48b0a6](https://github.com/ZoraBrenanve/webcmd/commit/e48b0a6b656d60279225101758fe6216656ef962))
* added luma plugin ([#195](https://github.com/ZoraBrenanve/webcmd/issues/195)) ([401cf1a](https://github.com/ZoraBrenanve/webcmd/commit/401cf1aebfbd4a3514aef55f55b05670017f4932))
* arbitrate persistent writes in Cloak daemon ([2a3dbe6](https://github.com/ZoraBrenanve/webcmd/commit/2a3dbe64a1a9cd2bd8888cb2319657012627fa8c))
* attribute registered commands to plugin, override, or local origin ([310d320](https://github.com/ZoraBrenanve/webcmd/commit/310d3207a8e192758eb9f27c973fd2df2811ce9e))
* bootstrap Webcmd CLI from Codex skill ([8de77f0](https://github.com/ZoraBrenanve/webcmd/commit/8de77f0fc0b6c883e9ee776dc0f6bd1170ae88af))
* bridge core CLI commands to hosted mode ([#458](https://github.com/ZoraBrenanve/webcmd/issues/458)) ([f68a2f3](https://github.com/ZoraBrenanve/webcmd/commit/f68a2f3bcfc57995eb1ff1d584395ba8ab4bdeb6))
* browser run playwright sandbox ([345764b](https://github.com/ZoraBrenanve/webcmd/commit/345764b212e5d50ec0b13dc682d45dc5d4984436))
* **browser:** import Chrome cookies during local setup ([#485](https://github.com/ZoraBrenanve/webcmd/issues/485)) ([acb592e](https://github.com/ZoraBrenanve/webcmd/commit/acb592ebd0d48473cd91d78bddc0a069fd7e3d17))
* **browser:** restore runtime rollout with SLAB reuse ([#479](https://github.com/ZoraBrenanve/webcmd/issues/479)) ([0e49774](https://github.com/ZoraBrenanve/webcmd/commit/0e4977418eeb1a34ab3c7e9ac5d28b5fed332906))
* **browser:** support custom Chromium binaries with isolated profiles ([#462](https://github.com/ZoraBrenanve/webcmd/issues/462)) ([16a085d](https://github.com/ZoraBrenanve/webcmd/commit/16a085dc0efdeb7f9970c0d18dc9484304a65d8c))
* **chatgpt:** add GPT-5.6 Pro model target ([6424845](https://github.com/ZoraBrenanve/webcmd/commit/64248451db4274b08862016dc4e590e404c14646))
* **chrome:** export webcmd Chrome profiles to native Chrome ([#500](https://github.com/ZoraBrenanve/webcmd/issues/500)) ([4f7f030](https://github.com/ZoraBrenanve/webcmd/commit/4f7f0308d6c21aa5c13a2852052ee3d77a52ca62))
* **cli:** add --format to profile list and report disconnected profiles ([#341](https://github.com/ZoraBrenanve/webcmd/issues/341)) ([354e7ae](https://github.com/ZoraBrenanve/webcmd/commit/354e7ae51c06977e7ac0ea55bfd7892928929fb5))
* **cli:** add -f/--format to browser verify ([c20243d](https://github.com/ZoraBrenanve/webcmd/commit/c20243d1329c49c744dd4bff75ae3fb7772e62a4))
* **cli:** add -f/--format to browser verify ([#351](https://github.com/ZoraBrenanve/webcmd/issues/351)) ([15fce10](https://github.com/ZoraBrenanve/webcmd/commit/15fce10e97af777db2314fd2efb34158659e37c1))
* default browser windows to background ([716f558](https://github.com/ZoraBrenanve/webcmd/commit/716f558a66e8d5f21ae34e4d33075bc93d6ea2c1))
* default browser windows to background ([cf1dcac](https://github.com/ZoraBrenanve/webcmd/commit/cf1dcacd3525feeef096f7ae62adfb8b583338ee))
* drop hosted mode from webcmd setup ([#493](https://github.com/ZoraBrenanve/webcmd/issues/493)) ([d5f2b46](https://github.com/ZoraBrenanve/webcmd/commit/d5f2b467b680dbd690ce42198a63d83ef8a274b8))
* enhance screenshot functionality to restore viewport size and support CDP overrides ([1822f5d](https://github.com/ZoraBrenanve/webcmd/commit/1822f5d917aba9c609a076c1e6d1142bae18e49c))
* enhance screenshot functionality to restore viewport size and support CDP overrides ([49b3ae7](https://github.com/ZoraBrenanve/webcmd/commit/49b3ae790d0b5730dfea30a082a57ed70b52dd6b))
* export AX snapshot helpers ([eb033ec](https://github.com/ZoraBrenanve/webcmd/commit/eb033ec2c7ad446ecc418be259514553f0b7ffd6))
* export the verify fixture evaluator for hosted consumers ([1b10ca6](https://github.com/ZoraBrenanve/webcmd/commit/1b10ca6e5f9b0d50e83d75e8ddefddaad00e0446))
* expose local web fetch and smart search skill ([604b2de](https://github.com/ZoraBrenanve/webcmd/commit/604b2de42a1923defbd429361f9c24e20d3dff8f))
* **fetch:** add --raw to web fetch for selector discovery ([#419](https://github.com/ZoraBrenanve/webcmd/issues/419)) ([6a87c51](https://github.com/ZoraBrenanve/webcmd/commit/6a87c51353d1fda8bf493df449e916a38df14431))
* filter command list by tag ([27f5acf](https://github.com/ZoraBrenanve/webcmd/commit/27f5acf5e1414cfbbb8ef1c082a8fb49444f0d5b))
* **google:** add images search adapter ([68a036d](https://github.com/ZoraBrenanve/webcmd/commit/68a036dff99621b6ad00ad2d7baea30e299ce322))
* hold session lease for logical adapter runs ([0143f58](https://github.com/ZoraBrenanve/webcmd/commit/0143f58f470c590da2eb2f8aa41f98cb7993e41e))
* **hosted:** add authenticated artifact download command ([#438](https://github.com/ZoraBrenanve/webcmd/issues/438)) ([2c42d52](https://github.com/ZoraBrenanve/webcmd/commit/2c42d52dd9c9e86fbb5bdeef56e343901cb007b7))
* **hosted:** add programmatic runner and MCP skill distribution ([#434](https://github.com/ZoraBrenanve/webcmd/issues/434)) ([2286da7](https://github.com/ZoraBrenanve/webcmd/commit/2286da75b0685be6c6beb4878e13ad21c30a9640))
* **hosted:** remove profile create/get and --user-id, keep list/delete ([fed749a](https://github.com/ZoraBrenanve/webcmd/commit/fed749a8b84951c218aefc671938dbe27a2a6e15))
* **hosted:** send sessionless browser init/verify to authoring route ([#439](https://github.com/ZoraBrenanve/webcmd/issues/439)) ([b0c9123](https://github.com/ZoraBrenanve/webcmd/commit/b0c91239f4c6e42bfb3f68a357b415d720e0f245))
* **hosted:** workspace env/flag transport via X-Webcmd-Workspace ([dcc3aa6](https://github.com/ZoraBrenanve/webcmd/commit/dcc3aa6d9c1248988970bded0a2c007e7d9cc039))
* **hosted:** workspace-scoped profiles CLI transport ([de39b71](https://github.com/ZoraBrenanve/webcmd/commit/de39b71ec8b842ce326a31ee59e89d61dd02b1e9))
* implement site memory invariants for local mode ([54b7d50](https://github.com/ZoraBrenanve/webcmd/commit/54b7d50d3d10504ff194f2f6bbe4feab043014c9))
* manage hosted profiles from cli ([811d085](https://github.com/ZoraBrenanve/webcmd/commit/811d085f85342a3dbf1f39c935152d592913ac3d))
* migrate release tooling to openai ([#256](https://github.com/ZoraBrenanve/webcmd/issues/256)) ([d6de5ab](https://github.com/ZoraBrenanve/webcmd/commit/d6de5ab065352b36805df6516978316719e3c897))
* **npm:** add versions command ([eca08ea](https://github.com/ZoraBrenanve/webcmd/commit/eca08ea59e59c84307205f5c40933d550f236237))
* package Webcmd as a Codex plugin ([db6e3a2](https://github.com/ZoraBrenanve/webcmd/commit/db6e3a2bb272360b9a1f2dbabcc32eb775e60aed))
* persist per-SLAB-profile agent behavior and route humanizer input ([#499](https://github.com/ZoraBrenanve/webcmd/issues/499)) ([e149c5e](https://github.com/ZoraBrenanve/webcmd/commit/e149c5e4e64158baf3b335ce45cc0cef5446e9d3))
* **plugin:** add TechCrunch latest news ([#157](https://github.com/ZoraBrenanve/webcmd/issues/157)) ([1ede3b8](https://github.com/ZoraBrenanve/webcmd/commit/1ede3b86362fefe5c1f6284cee23734e6928b2f8))
* **plugin:** add Y Combinator startup directory ([#155](https://github.com/ZoraBrenanve/webcmd/issues/155)) ([a0856d8](https://github.com/ZoraBrenanve/webcmd/commit/a0856d82404190a505555a52a0625e838c29fc6d))
* remove bundled skill links ([79ce51e](https://github.com/ZoraBrenanve/webcmd/commit/79ce51e7b21cbbd11543250a798d8e5928de90ba))
* report overrides needing reconciliation after a plugin update ([200ae67](https://github.com/ZoraBrenanve/webcmd/commit/200ae671b41e87e841db1c516f12774628770b4f))
* return local login handoffs immediately ([9120bb3](https://github.com/ZoraBrenanve/webcmd/commit/9120bb360657932a125a6071fcee87a2cb5a3736))
* **site-memory:** add local self-learning browser memory ([#475](https://github.com/ZoraBrenanve/webcmd/issues/475)) ([cdae519](https://github.com/ZoraBrenanve/webcmd/commit/cdae519e27139e71729084f698dad5bffbc896e1))
* **skills:** carry the learning loop in the browser skill ([cbe42c8](https://github.com/ZoraBrenanve/webcmd/commit/cbe42c8e4ad220d934d0e06b6469e0de6e2014c9))
* support hosted plugin search and install ([52a7683](https://github.com/ZoraBrenanve/webcmd/commit/52a768309043e78bb3a533f33886169f8a9eb856))
* surface Cloak runtime update notice in webcmd update ([9dc510f](https://github.com/ZoraBrenanve/webcmd/commit/9dc510f41cf81f2528f0f92d35dc1570dd445e87))
* surface override state in plugin list, webcmd list, and adapter status ([4cc5f1d](https://github.com/ZoraBrenanve/webcmd/commit/4cc5f1deacdca28e815135b272c42f6fac8faf65))
* tag search commands ([f5a06c5](https://github.com/ZoraBrenanve/webcmd/commit/f5a06c52ab5e9783426404c98bf5a6e207843f50))
* **trip:** add international adapter ([eb911a6](https://github.com/ZoraBrenanve/webcmd/commit/eb911a6bc56948998e39b84ca6a14d771a67ff00))
* update documentation theme with custom styling, typography, and site logo ([a712ae0](https://github.com/ZoraBrenanve/webcmd/commit/a712ae05c67784722bf6d26f46b0115721cd6fa5))
* **youtube:** added video frame capture command ([#297](https://github.com/ZoraBrenanve/webcmd/issues/297)) ([6282093](https://github.com/ZoraBrenanve/webcmd/commit/628209379fb2b02331cd3bf0afdb01752cbc9ebb))


### Bug Fixes

* accept command search metadata in manifests ([a28ca54](https://github.com/ZoraBrenanve/webcmd/commit/a28ca54997a49e7828a334b3ab042e6e36d641eb))
* **adapters,output:** repair site drift and markdown/console output bugs ([60dbef8](https://github.com/ZoraBrenanve/webcmd/commit/60dbef8c9d7ed5091e35affc96b6632f84ac44fd))
* add structured adapter status reporting ([4919b6c](https://github.com/ZoraBrenanve/webcmd/commit/4919b6c78999868a92f9cc9e534d59659c39f8a5))
* agent-browser and playwright cli support added for benchmarks ([#430](https://github.com/ZoraBrenanve/webcmd/issues/430)) ([a0858c7](https://github.com/ZoraBrenanve/webcmd/commit/a0858c73b7ede37f23e29f6eee0f32fcb36ffeb3))
* align Codex plugin publisher metadata ([6a08068](https://github.com/ZoraBrenanve/webcmd/commit/6a080680912538c53cf1cb8f924c5ea980a9ed04))
* allow docs sync review to comment on pull requests ([606142f](https://github.com/ZoraBrenanve/webcmd/commit/606142fe51c6e5f0670b30de659d0f44316b38cd))
* allow overriding the verify row-shape top-level key cap ([#230](https://github.com/ZoraBrenanve/webcmd/issues/230)) ([1101f66](https://github.com/ZoraBrenanve/webcmd/commit/1101f66ad4884347016ca3bd15b1cd28ee49690c)), closes [#218](https://github.com/ZoraBrenanve/webcmd/issues/218)
* allow publishing an existing release tag ([bbcc3e2](https://github.com/ZoraBrenanve/webcmd/commit/bbcc3e27cf22b5d381355a31cf9486225caa365c))
* benchmark setup and report updated  ([#395](https://github.com/ZoraBrenanve/webcmd/issues/395)) ([04920c8](https://github.com/ZoraBrenanve/webcmd/commit/04920c8740f48651d77f74500440f0fe4a09c8f7))
* bound AX tree traversal ([bc00980](https://github.com/ZoraBrenanve/webcmd/commit/bc0098070fc9132cf23c4a00aab056c1cced9ee2))
* **browser:** add btoa/atob/TextEncoder/TextDecoder to the run sandbox ([#344](https://github.com/ZoraBrenanve/webcmd/issues/344)) ([e9ae6ff](https://github.com/ZoraBrenanve/webcmd/commit/e9ae6ff700511169690a97d2f60a0f6d27e7a96c))
* **browser:** decode response bodies as UTF-8 text in the run sandbox ([#357](https://github.com/ZoraBrenanve/webcmd/issues/357)) ([4608679](https://github.com/ZoraBrenanve/webcmd/commit/46086797e7197c115b7784b0db64546a5c4ae0c5))
* **browser:** default every daemon command to a background window ([#328](https://github.com/ZoraBrenanve/webcmd/issues/328)) ([afe21ab](https://github.com/ZoraBrenanve/webcmd/commit/afe21ab8da1b0191e6f3e26b113dcd4764cd9be1))
* **browser:** don't reuse a dead page/context lease in browser run ([#324](https://github.com/ZoraBrenanve/webcmd/issues/324)) ([7303597](https://github.com/ZoraBrenanve/webcmd/commit/7303597a906d256057c27963189d3dbc8f681db6))
* **browser:** improve run agent ergonomics ([#409](https://github.com/ZoraBrenanve/webcmd/issues/409)) ([e93cae8](https://github.com/ZoraBrenanve/webcmd/commit/e93cae8ed392611c349780e3c0d0a910e657d79f))
* **browser:** isolate persistent session pages ([#312](https://github.com/ZoraBrenanve/webcmd/issues/312)) ([110e6c2](https://github.com/ZoraBrenanve/webcmd/commit/110e6c2a4e8158089a32d81d321c7c0c50fa02e1))
* **browser:** keep background Chromium profile alive ([#308](https://github.com/ZoraBrenanve/webcmd/issues/308)) ([055f458](https://github.com/ZoraBrenanve/webcmd/commit/055f458a03f3a1d8e9107803df5f3b33cb688cf5))
* **browser:** keep installed Chrome profile loaded on macOS ([#487](https://github.com/ZoraBrenanve/webcmd/issues/487)) ([df0df1c](https://github.com/ZoraBrenanve/webcmd/commit/df0df1c9e417917bc08afa99b56ab8f97b3d37f5))
* **browser:** name the Cloak setContent hang instead of advising a longer timeout ([#448](https://github.com/ZoraBrenanve/webcmd/issues/448)) ([#528](https://github.com/ZoraBrenanve/webcmd/issues/528)) ([7655390](https://github.com/ZoraBrenanve/webcmd/commit/7655390b24276439de0071776b9f755d8ea96b3b))
* **browser:** name the CloakBrowser session cap instead of "target closed" ([#225](https://github.com/ZoraBrenanve/webcmd/issues/225)) ([#467](https://github.com/ZoraBrenanve/webcmd/issues/467)) ([140456f](https://github.com/ZoraBrenanve/webcmd/commit/140456f7a47396ec3a4ed35788c1367755b63453))
* **browser:** name the supported alternative in unsupported-API errors ([#343](https://github.com/ZoraBrenanve/webcmd/issues/343)) ([dda3666](https://github.com/ZoraBrenanve/webcmd/commit/dda3666dabeaa251c7d677507daa465d4b85f71b))
* **browser:** repair doctor session and first cloak window ([#298](https://github.com/ZoraBrenanve/webcmd/issues/298)) ([d3f222f](https://github.com/ZoraBrenanve/webcmd/commit/d3f222f8e39515d3ceabb363288015dafdc65265))
* **browser:** report the caller's line and column for browser-run compile errors ([#356](https://github.com/ZoraBrenanve/webcmd/issues/356)) ([2ea49b5](https://github.com/ZoraBrenanve/webcmd/commit/2ea49b5f65da4344f6ebf7ec8ab6ee27a7f9c70d))
* **browser:** serialize undefined run results as null ([#278](https://github.com/ZoraBrenanve/webcmd/issues/278)) ([21bc5e5](https://github.com/ZoraBrenanve/webcmd/commit/21bc5e5e838614ce47751c7acf095d9ff23394c0))
* **browser:** tolerate pages closing during session cleanup ([#329](https://github.com/ZoraBrenanve/webcmd/issues/329)) ([ec7fe49](https://github.com/ZoraBrenanve/webcmd/commit/ec7fe4966cebb2df0baf9883bdb159bfaecb65c9))
* **browser:** use monotonic capture timeout ([#488](https://github.com/ZoraBrenanve/webcmd/issues/488)) ([0b249bd](https://github.com/ZoraBrenanve/webcmd/commit/0b249bdab2ab7259e8c2e4c13c030dab7a05f06a))
* bump js-yaml to 4.3.2 for GHSA-2883-xcg3-v3hh ([358ce88](https://github.com/ZoraBrenanve/webcmd/commit/358ce88476b9fe58ec82118dbc537cf5e85a017e))
* bump LinkedIn plugin runtime floor for 0.6.0 ([334c3f9](https://github.com/ZoraBrenanve/webcmd/commit/334c3f997bfe9f9e113d932d13d1312dc7494a11))
* **chrome:** debounce sync-to-chrome export and set the exported profile's display name ([#504](https://github.com/ZoraBrenanve/webcmd/issues/504)) ([c08d754](https://github.com/ZoraBrenanve/webcmd/commit/c08d75433a26dbb134dccf29a99d35b4c3a1c239))
* clear override provenance and merge base on adapter reset ([6b2ccbd](https://github.com/ZoraBrenanve/webcmd/commit/6b2ccbd2416e4d583441fae830c2800ff1ba10bb))
* **cli:** accept -f/--format and --json on every command ([#425](https://github.com/ZoraBrenanve/webcmd/issues/425)) ([bd03062](https://github.com/ZoraBrenanve/webcmd/commit/bd030628cf119b50cdaa6e0ec4c42fe9e29ee0d4))
* **cli:** add recovery hints for common misguesses ([#410](https://github.com/ZoraBrenanve/webcmd/issues/410)) ([044751b](https://github.com/ZoraBrenanve/webcmd/commit/044751ba59e10d66fb519da4092e01d8cff49ebc))
* **cli:** clarify adapter authoring help ([#408](https://github.com/ZoraBrenanve/webcmd/issues/408)) ([e683ff9](https://github.com/ZoraBrenanve/webcmd/commit/e683ff9c630c1f460bae33665d55c55fd442ed9e))
* **cli:** close eval gaps for formats, profiles, and plugins ([bd512ad](https://github.com/ZoraBrenanve/webcmd/commit/bd512ad5b9e2d1a8e51c226e840659d1f4178adc))
* **cli:** discover adapters authored with registerCommand ([#423](https://github.com/ZoraBrenanve/webcmd/issues/423)) ([98f8b8b](https://github.com/ZoraBrenanve/webcmd/commit/98f8b8b4853b1dedb4a90d9f2349396b4b0bf39c))
* **cli:** do not report a cross-Profile session close as already closed ([#431](https://github.com/ZoraBrenanve/webcmd/issues/431)) ([ad19937](https://github.com/ZoraBrenanve/webcmd/commit/ad199372b2f4d3bff576596f8a1b18a19f037088))
* **cli:** download wait timeout must not tell agents to invent file contents ([#398](https://github.com/ZoraBrenanve/webcmd/issues/398)) ([d3944d1](https://github.com/ZoraBrenanve/webcmd/commit/d3944d14ed012b488fac4b0485eec81142b0bdbb))
* **cli:** fail validate on unknown target instead of PASS ([#366](https://github.com/ZoraBrenanve/webcmd/issues/366)) ([1dafb25](https://github.com/ZoraBrenanve/webcmd/commit/1dafb257ef7ac4ff9380b079cf5765f8e4810f84))
* **cli:** give every site command a description and structured help ([#422](https://github.com/ZoraBrenanve/webcmd/issues/422)) ([5d7c5b0](https://github.com/ZoraBrenanve/webcmd/commit/5d7c5b0557296b6700b1458a3194e760b296e8f8))
* **cli:** honour -f json on the error envelope ([#368](https://github.com/ZoraBrenanve/webcmd/issues/368)) ([0a108b8](https://github.com/ZoraBrenanve/webcmd/commit/0a108b83f1eb2a4002731fac5d66f5c5527c8f0a))
* **cli:** label plugin search as catalog discovery, not web search ([#396](https://github.com/ZoraBrenanve/webcmd/issues/396)) ([59e3211](https://github.com/ZoraBrenanve/webcmd/commit/59e3211eea80cd0294c4d08bce347ecb14faa426))
* **cli:** make session close accept --session and be idempotent ([#420](https://github.com/ZoraBrenanve/webcmd/issues/420)) ([fe70621](https://github.com/ZoraBrenanve/webcmd/commit/fe7062165f0804a8035a163de6cd43ada24efcc0))
* **cli:** name the owning Profile when a Session lookup misses ([#406](https://github.com/ZoraBrenanve/webcmd/issues/406)) ([4c7158c](https://github.com/ZoraBrenanve/webcmd/commit/4c7158cdc0e735f7efa094a0ce27198d05275a0f))
* **cli:** name the removed setup flags instead of a generic unknown-flag error ([#509](https://github.com/ZoraBrenanve/webcmd/issues/509)) ([3fa4280](https://github.com/ZoraBrenanve/webcmd/commit/3fa4280c9a74a8d56b0c8ed212dda12da33fdd1a))
* **cli:** never prompt in webcmd setup when stdin is not a TTY ([#369](https://github.com/ZoraBrenanve/webcmd/issues/369)) ([3173c35](https://github.com/ZoraBrenanve/webcmd/commit/3173c3517c83959f64c8283fcb6214d86782dfc0))
* **cli:** one error envelope and exit 2 for every usage error ([#424](https://github.com/ZoraBrenanve/webcmd/issues/424)) ([8436f42](https://github.com/ZoraBrenanve/webcmd/commit/8436f42e5eded67ec4cd49b50de68767910dd45a))
* **cli:** point EMPTY_RESULT at adapter repair, not login ([#401](https://github.com/ZoraBrenanve/webcmd/issues/401)) ([40c8c97](https://github.com/ZoraBrenanve/webcmd/commit/40c8c97cc99b5ba88858801840aa04984babed66))
* **cli:** popup wait timeout must not tell agents to page.goto the opener ([#397](https://github.com/ZoraBrenanve/webcmd/issues/397)) ([e0dedd9](https://github.com/ZoraBrenanve/webcmd/commit/e0dedd9562cf42cdf874ebd94943a48c9de4cd05))
* **cli:** reject unknown profile use instead of poisoning the default ([#367](https://github.com/ZoraBrenanve/webcmd/issues/367)) ([6e72c11](https://github.com/ZoraBrenanve/webcmd/commit/6e72c11b9ae43ec1aebbc9393330973dbb1d9e3d))
* **cli:** remove browser fork, add adapter override to hosted mode ([#361](https://github.com/ZoraBrenanve/webcmd/issues/361)) ([5f120d7](https://github.com/ZoraBrenanve/webcmd/commit/5f120d7e86d54d85701daf228870ce55a8e91e0b))
* **cli:** report built-in command errors instead of crashing ([#363](https://github.com/ZoraBrenanve/webcmd/issues/363)) ([5cc2b2e](https://github.com/ZoraBrenanve/webcmd/commit/5cc2b2effe73206fd4406d0e2fa25d0b2bfb7292))
* **cli:** resolve installSource from the catalog and name the data: popup block ([#429](https://github.com/ZoraBrenanve/webcmd/issues/429)) ([847283c](https://github.com/ZoraBrenanve/webcmd/commit/847283c256d75a0641e37281757028e75b183026))
* **cli:** route unknown subcommands through the shared error envelope ([#427](https://github.com/ZoraBrenanve/webcmd/issues/427)) ([39fef34](https://github.com/ZoraBrenanve/webcmd/commit/39fef34c92eeb3429f4d2ccb54b1513e775aa90a))
* **cli:** suggest the real command instead of a plugin that does not exist ([#421](https://github.com/ZoraBrenanve/webcmd/issues/421)) ([013f1a2](https://github.com/ZoraBrenanve/webcmd/commit/013f1a2d7572ea4e796020a6bbb66f889d57a959))
* **cli:** unknown flags exit 2 and list valid flags ([#370](https://github.com/ZoraBrenanve/webcmd/issues/370)) ([10b5f7a](https://github.com/ZoraBrenanve/webcmd/commit/10b5f7a94c5b546374de431f28b6947534bf66fa))
* **cli:** update help text formatting and structure ([#486](https://github.com/ZoraBrenanve/webcmd/issues/486)) ([4a1e405](https://github.com/ZoraBrenanve/webcmd/commit/4a1e40532c318afa0c57a75c24e3e520b185dd79))
* close plugin override review gaps ([451ba8d](https://github.com/ZoraBrenanve/webcmd/commit/451ba8dec136e32d3456ac0fa79b4cb0d2184980))
* coalesce concurrent page leases ([e6f7e1e](https://github.com/ZoraBrenanve/webcmd/commit/e6f7e1e9258f030991060351a4096ee61719a0c0))
* condition autofix auth handoff ([0afbdc0](https://github.com/ZoraBrenanve/webcmd/commit/0afbdc04c57c4e256f348ac04ccd1e51d6e3a984))
* copy sibling plugin files when creating an adapter override ([#533](https://github.com/ZoraBrenanve/webcmd/issues/533)) ([d9e8371](https://github.com/ZoraBrenanve/webcmd/commit/d9e83714d894ee3636e9012cb15becf063dec82e))
* correct layer numbering in README for clarity ([#205](https://github.com/ZoraBrenanve/webcmd/issues/205)) ([76526cc](https://github.com/ZoraBrenanve/webcmd/commit/76526ccd49939b29bb41fa1b540b2e6f2f7a9caa))
* detect overrides against installed plugins instead of the removed bundled clis ([9408507](https://github.com/ZoraBrenanve/webcmd/commit/9408507bc37cd09ff1bb5d7d524899231c909636))
* **docs-review:** constrain the advisory review with the schema it already defines ([#466](https://github.com/ZoraBrenanve/webcmd/issues/466)) ([f34dc3c](https://github.com/ZoraBrenanve/webcmd/commit/f34dc3c25340ccabdd92af6e6e9e42022a7687b6))
* **docs:** show navigation logo ([031e334](https://github.com/ZoraBrenanve/webcmd/commit/031e3343ee45873920b38f972c39838e7c23cd5f))
* **docs:** show navigation logo ([36e1e91](https://github.com/ZoraBrenanve/webcmd/commit/36e1e9102377225b75e5bf22012481aa6fc7a5c1))
* **doctor:** honor background window mode ([18c248e](https://github.com/ZoraBrenanve/webcmd/commit/18c248e51a6189f3db3d1a9090df6d48e5c92ef9))
* **doctor:** honor background window mode ([f07a6f0](https://github.com/ZoraBrenanve/webcmd/commit/f07a6f07367410551665559438dd8f821bff841f))
* **doctor:** install browser before live timeout ([#237](https://github.com/ZoraBrenanve/webcmd/issues/237)) ([7dc8179](https://github.com/ZoraBrenanve/webcmd/commit/7dc8179c0035209070bb34e6c8ef7808d42e01f8))
* don't let doctor crash when adapter override detection fails ([fcf3686](https://github.com/ZoraBrenanve/webcmd/commit/fcf3686901ffc029feddcc17d14762015c0eb6ee))
* **download:** isolate temp files and reject duplicate download targets ([#333](https://github.com/ZoraBrenanve/webcmd/issues/333)) ([11341fa](https://github.com/ZoraBrenanve/webcmd/commit/11341fa4939dab7185455d27d832ea599708fc19))
* extend docs sync review model timeout ([d6bf2aa](https://github.com/ZoraBrenanve/webcmd/commit/d6bf2aa4588273d115086f99b50ea8c66df851ad))
* forward waitUntil through navigate so adapters can skip the load-event wait ([d29f19b](https://github.com/ZoraBrenanve/webcmd/commit/d29f19bbc6706d843279c726995875b21510be84))
* forward waitUntil through navigate so adapters can skip the load-event wait ([8e95092](https://github.com/ZoraBrenanve/webcmd/commit/8e9509214183eb9a22b9672aa0f56079f064aaf5)), closes [#106](https://github.com/ZoraBrenanve/webcmd/issues/106)
* harden docs review structured output ([#259](https://github.com/ZoraBrenanve/webcmd/issues/259)) ([0b3126c](https://github.com/ZoraBrenanve/webcmd/commit/0b3126c5b21dc610f795079b84670adc47133e33))
* harden local auth handoff ([5449cd3](https://github.com/ZoraBrenanve/webcmd/commit/5449cd32e2d27d5d404d8a283ee0181df46281c6))
* harden local site memory filesystem reads ([18ec064](https://github.com/ZoraBrenanve/webcmd/commit/18ec06425dc42b7bc303bdbb1c27c4876930142e))
* honor waitUntil none in direct CDP navigation ([a1590aa](https://github.com/ZoraBrenanve/webcmd/commit/a1590aa533819b7aac1f18a31f7f2cdd71078ffb))
* honour the web fetch timeout budget end to end ([#249](https://github.com/ZoraBrenanve/webcmd/issues/249)) ([#265](https://github.com/ZoraBrenanve/webcmd/issues/265)) ([1355fbe](https://github.com/ZoraBrenanve/webcmd/commit/1355fbe8d03c8658f60d25cd6d16907d63009674))
* **hosted:** accept expiresAt in browser run responses ([b896490](https://github.com/ZoraBrenanve/webcmd/commit/b896490d17102db1636139e5599a95ee6090bff0))
* **hosted:** accept expiresAt in browser run responses ([bc6e645](https://github.com/ZoraBrenanve/webcmd/commit/bc6e64518f8cfdab98b2a4a31a7d51b5d4b93a5c))
* **hosted:** accept object error.details from Cloud ([#440](https://github.com/ZoraBrenanve/webcmd/issues/440)) ([caa38d9](https://github.com/ZoraBrenanve/webcmd/commit/caa38d99bb0bcf1901d84ae7da2a407652258332))
* **hosted:** resolve --workspace= form and drop dead profile client code ([e435815](https://github.com/ZoraBrenanve/webcmd/commit/e4358155083586802c67c2a410ffdf6e276f3bba))
* **hosted:** stop duplicating usage errors and align the subcommand list ([#428](https://github.com/ZoraBrenanve/webcmd/issues/428)) ([460d407](https://github.com/ZoraBrenanve/webcmd/commit/460d407a67bf788a6e7e829c7ff42ff2c772fa28))
* **instagram:** fetch user feed by username ([1155a51](https://github.com/ZoraBrenanve/webcmd/commit/1155a51a56725e538ccd750bc4a81f12b6462ad8))
* isolate logical adapter run contexts ([8cc8e97](https://github.com/ZoraBrenanve/webcmd/commit/8cc8e97bb4d3a65853d69dd79c324a2d1785695e))
* keep auth handoff skills mode neutral ([eebd137](https://github.com/ZoraBrenanve/webcmd/commit/eebd137d43738db8eeba80a0fce2cd31cd8d2fcf))
* keep background tabs from stealing focus ([9d1f351](https://github.com/ZoraBrenanve/webcmd/commit/9d1f351a317d07c92558688a2ae18f6631ed04b5))
* keep background tabs from stealing focus ([e47d46c](https://github.com/ZoraBrenanve/webcmd/commit/e47d46ca429521889aa9f91957c1bd62cf6befb0))
* keep cloak wrapper on latest free chromium line ([af0670c](https://github.com/ZoraBrenanve/webcmd/commit/af0670c8f395141a53dd11d0ddae50d102af7ffc))
* keep hosted commands on cloud ([ec6c4ff](https://github.com/ZoraBrenanve/webcmd/commit/ec6c4ff0076597d602bb7cda965079c44f0bb159))
* keep hosted tests compatible with release version ([5514cac](https://github.com/ZoraBrenanve/webcmd/commit/5514cac8c4e509d7f97675749efcacc5ea7cf9ee))
* keep override tests portable on windows ([eb1cbe8](https://github.com/ZoraBrenanve/webcmd/commit/eb1cbe8073ce4268475b9cbc6e97ee502f0d6996))
* keep pack JSON stdout clean ([4411778](https://github.com/ZoraBrenanve/webcmd/commit/44117789761f7693f6e51a80b238679ad791b7fd))
* let ~/.webcmd/clis override installed plugins ([c7f712d](https://github.com/ZoraBrenanve/webcmd/commit/c7f712d58978b4f31608356b05b171dd74593e3f))
* **linkedin:** bump webcmd peer-dependency floor to &gt;=0.7.4 ([#371](https://github.com/ZoraBrenanve/webcmd/issues/371)) ([c5fa78b](https://github.com/ZoraBrenanve/webcmd/commit/c5fa78bc39c23357edf60b8e3eed6b56d1c0dbd9))
* load plugin from marketplace snapshot ([37cc224](https://github.com/ZoraBrenanve/webcmd/commit/37cc224f45c971b4b97a0b8bb44cd1bfee84e3b2))
* **local-cloak:** honour waitUntil when opening a tab with a url ([6c3d8b8](https://github.com/ZoraBrenanve/webcmd/commit/6c3d8b87bdfd8f502e36ee4d8242f246330d84a6)), closes [#210](https://github.com/ZoraBrenanve/webcmd/issues/210)
* **local-cloak:** honour waitUntil when opening a tab with a url ([#316](https://github.com/ZoraBrenanve/webcmd/issues/316)) ([2981a87](https://github.com/ZoraBrenanve/webcmd/commit/2981a87a72d95578ad82febbddc3ecf508d1e4c6))
* **logger:** reuse normalized verbose gating ([1b10210](https://github.com/ZoraBrenanve/webcmd/commit/1b102104c99c0b75acfc485d9bc547c2b9beae86))
* make -v effective in hosted, browser, and auth commands ([615e07b](https://github.com/ZoraBrenanve/webcmd/commit/615e07b4afd3fe6ece5862421e2afdc3c9bb055d)), closes [#174](https://github.com/ZoraBrenanve/webcmd/issues/174)
* make -v effective in hosted, browser, and auth commands ([#315](https://github.com/ZoraBrenanve/webcmd/issues/315)) ([c013fb0](https://github.com/ZoraBrenanve/webcmd/commit/c013fb0b091d01d42739205f49c2697a868f7572))
* make session release best effort ([fc9cd8f](https://github.com/ZoraBrenanve/webcmd/commit/fc9cd8f24f0d53fa1a9e66dda1b70b9b8e88c21f))
* make webcmd discovery truncation-safe ([c5068db](https://github.com/ZoraBrenanve/webcmd/commit/c5068db920782fdc1fa267416d0df6b35c53888b))
* make Webcmd discovery truncation-safe ([bdda47e](https://github.com/ZoraBrenanve/webcmd/commit/bdda47e7b9d657e011f0a106b06c5d6233a45031))
* narrow adapter status missing directory handling ([464fc62](https://github.com/ZoraBrenanve/webcmd/commit/464fc62c648bcce3b20c7793c75e125f71436485))
* normalize Hacker News job URLs ([67432bb](https://github.com/ZoraBrenanve/webcmd/commit/67432bb13c744379b97eded8e1c8a01c9b178d2a))
* **observation:** redact Basic/Negotiate/NTLM auth credentials in raw text, not just Bearer ([#426](https://github.com/ZoraBrenanve/webcmd/issues/426)) ([628745a](https://github.com/ZoraBrenanve/webcmd/commit/628745a92c61257b29019d8e3199b8ce1d92b10c))
* omit links for internal plugin authors ([#214](https://github.com/ZoraBrenanve/webcmd/issues/214)) ([f4e0e8a](https://github.com/ZoraBrenanve/webcmd/commit/f4e0e8a4f0353a8d751c10b0ef84135f452bcc0e))
* parse fenced docs review json ([#260](https://github.com/ZoraBrenanve/webcmd/issues/260)) ([b492190](https://github.com/ZoraBrenanve/webcmd/commit/b492190483ef4755daad74702f6537e22a1d3a39))
* preserve cloud parity for blocked sites and fresh pages ([dcbd206](https://github.com/ZoraBrenanve/webcmd/commit/dcbd2066e9a9f96398aa6fc4fd4fda0dec3b2bd3))
* preserve hosted routing for local-only commands ([8b03616](https://github.com/ZoraBrenanve/webcmd/commit/8b03616f83fe2a629c6af3059a2e73717b8ec80a))
* prevent adapter option collisions from bricking the CLI ([#529](https://github.com/ZoraBrenanve/webcmd/issues/529)) ([d64d6e6](https://github.com/ZoraBrenanve/webcmd/commit/d64d6e61a2636d413336c1e24967384a176bfb13))
* prune stale stable-root skill symlinks on add/update ([#495](https://github.com/ZoraBrenanve/webcmd/issues/495)) ([7717829](https://github.com/ZoraBrenanve/webcmd/commit/7717829408c3a2c68a05e281a7e0c82f686220a1))
* recover Cloak sessions and arbitrate persistent writes ([96b5428](https://github.com/ZoraBrenanve/webcmd/commit/96b54280a2e3f0728247b5fc107aac517fbb7070))
* reject symlinked site memory path segments ([32990a7](https://github.com/ZoraBrenanve/webcmd/commit/32990a7eab194d321e78a39ed9502c917ed7ad5c))
* release safe late adapter outcomes ([5af5db9](https://github.com/ZoraBrenanve/webcmd/commit/5af5db94d758ff0ed25fd1edb4a713e533cabf19))
* release standalone plugin compatibility as 0.7.11 ([#473](https://github.com/ZoraBrenanve/webcmd/issues/473)) ([062f92d](https://github.com/ZoraBrenanve/webcmd/commit/062f92d981cb2abb11d2f84dcb9cd5bd2fc1087f))
* **release:** restore dependency versions ([1507c9d](https://github.com/ZoraBrenanve/webcmd/commit/1507c9d72423ac08ac209a5921738b4c7fe2247c))
* require auth handoff verification ([10b7b70](https://github.com/ZoraBrenanve/webcmd/commit/10b7b709a4ebdb366796db7a029bf303c9738aec))
* require OpenAI-generated release notes ([#307](https://github.com/ZoraBrenanve/webcmd/issues/307)) ([8de2b56](https://github.com/ZoraBrenanve/webcmd/commit/8de2b562124221981afc3ea3dbf1622d2914ec8d))
* resolve cloak browser version in LocalCloakRuntimeProvider and CloakSessionManager ([#102](https://github.com/ZoraBrenanve/webcmd/issues/102)) ([419f85d](https://github.com/ZoraBrenanve/webcmd/commit/419f85d8f4ece4b18aac35bdd6c6ecd524229f56))
* restrict Windows diagnostic artifacts ([276f71f](https://github.com/ZoraBrenanve/webcmd/commit/276f71f8a7504cc16c68d74c6e2180c8e6a7fecd))
* retain daemon liveness after response timeout ([34c8602](https://github.com/ZoraBrenanve/webcmd/commit/34c86024c9c55ebf7675aa81ff99bae7ce37f630))
* retry background Chromium launch via lsregister ([#302](https://github.com/ZoraBrenanve/webcmd/issues/302)) ([87cffca](https://github.com/ZoraBrenanve/webcmd/commit/87cffca8e036af0457f1b375b44fab90f207f289))
* return empty adapter status as json ([f3cb33f](https://github.com/ZoraBrenanve/webcmd/commit/f3cb33f7cdfe2a2ca42dc9755b180611ee5795a1))
* run install lifecycle scripts on Windows ([#483](https://github.com/ZoraBrenanve/webcmd/issues/483)) ([d797415](https://github.com/ZoraBrenanve/webcmd/commit/d7974156e84cea3c6f3f21a13c762cd06c30378b))
* run package bin checks through Windows shell ([536a470](https://github.com/ZoraBrenanve/webcmd/commit/536a470ee39c923bd3288d95319969a92a796a59))
* run src/browser unit tests in CI and stabilize the vendor digest ([#238](https://github.com/ZoraBrenanve/webcmd/issues/238)) ([4e1e193](https://github.com/ZoraBrenanve/webcmd/commit/4e1e19360887554e97ba287cd3420d3e8c87fb0a))
* run verify fixture export contract in unit tests ([eecbf9f](https://github.com/ZoraBrenanve/webcmd/commit/eecbf9f1dd164303560f88e8a1ee1a7bd1c84d17))
* scope commitHash lookup to homeDir in adapter override provenance ([79382ec](https://github.com/ZoraBrenanve/webcmd/commit/79382ec4710858862858e74727dedf95319a66d4))
* scope override reconciliation to updated plugins ([aaa5828](https://github.com/ZoraBrenanve/webcmd/commit/aaa5828764ac5c9c735183a343eb7d3a73d54636))
* scope skills remove to one provider/scope, like skills add ([#492](https://github.com/ZoraBrenanve/webcmd/issues/492)) ([0955e77](https://github.com/ZoraBrenanve/webcmd/commit/0955e771d6ccd454ba7990bbcf089b20fc209526))
* serialize background page creation ([6cc482d](https://github.com/ZoraBrenanve/webcmd/commit/6cc482d23c542241a4687486e4454afc742d2c0a))
* settle popup and download event handles without deadlock ([#463](https://github.com/ZoraBrenanve/webcmd/issues/463)) ([cab4e54](https://github.com/ZoraBrenanve/webcmd/commit/cab4e54e53f8f5dc3c2c244d18985d9fd61cf3e4))
* show disconnected profiles in plain output, offer sync-to-chrome interactively ([#502](https://github.com/ZoraBrenanve/webcmd/issues/502)) ([15904b5](https://github.com/ZoraBrenanve/webcmd/commit/15904b5008516872986c824057e53612ff249908))
* **site-memory:** lock site memory writes across processes ([#321](https://github.com/ZoraBrenanve/webcmd/issues/321)) ([be7694a](https://github.com/ZoraBrenanve/webcmd/commit/be7694a9de45adc2178527b31cd296b2ae2df293))
* **site-memory:** retry transient Windows lock opens ([#446](https://github.com/ZoraBrenanve/webcmd/issues/446)) ([70bd65b](https://github.com/ZoraBrenanve/webcmd/commit/70bd65b8de435a0667ec7860483cd234dacf782c))
* **site-memory:** stop a stale file lock from being stolen while the owner is still alive ([#496](https://github.com/ZoraBrenanve/webcmd/issues/496)) ([dc12de8](https://github.com/ZoraBrenanve/webcmd/commit/dc12de8fb8ea112e5466ac9f34e42348e9c9bbeb)), closes [#432](https://github.com/ZoraBrenanve/webcmd/issues/432)
* **skill:** add a site-named fast path to smart-search ([#248](https://github.com/ZoraBrenanve/webcmd/issues/248)) ([#269](https://github.com/ZoraBrenanve/webcmd/issues/269)) ([ec57f7b](https://github.com/ZoraBrenanve/webcmd/commit/ec57f7b094d4390bea4cd52b8d9cd064c0a20a1e))
* **skills:** correct candidate qualification and completion rules ([e03ec86](https://github.com/ZoraBrenanve/webcmd/commit/e03ec86a3b5b1ec5e2a9b3e05f1331d1d6e393e0))
* **skills:** keep failed learning recoverable, not rolled back ([9eb1f99](https://github.com/ZoraBrenanve/webcmd/commit/9eb1f99a639cb6e02f9363d5c680ba6c17512168))
* **skills:** keep learning failures out of normal output ([af05395](https://github.com/ZoraBrenanve/webcmd/commit/af0539534e84e783261285d1c3186b0612e02dd4))
* **skills:** keep recurrence capture behind the qualification bar ([753778e](https://github.com/ZoraBrenanve/webcmd/commit/753778e733ac6b3adbfd3fe48d5cbe9b0c95e3f3))
* stop the plugin update guard firing on npm install artifacts ([#267](https://github.com/ZoraBrenanve/webcmd/issues/267)) ([65b4f04](https://github.com/ZoraBrenanve/webcmd/commit/65b4f0468a0c7b8b08a95f2f9e75cf183b5c037b))
* support multi-word plugin search ([#285](https://github.com/ZoraBrenanve/webcmd/issues/285)) ([f225924](https://github.com/ZoraBrenanve/webcmd/commit/f2259243f27f0bcfbbfe17bee91dc106224c9c5c))
* surface adapter status json errors ([d5ebb55](https://github.com/ZoraBrenanve/webcmd/commit/d5ebb55a0b7891be38397331317afff943eda2be))
* surface workspace, origin, and browser-init in hosted help ([#464](https://github.com/ZoraBrenanve/webcmd/issues/464)) ([96f4f25](https://github.com/ZoraBrenanve/webcmd/commit/96f4f25b679fce6af3fab640c87e598422f135e8))
* sync hosted profile docs for completion ([4f46920](https://github.com/ZoraBrenanve/webcmd/commit/4f46920c90fb39b13da123f4535dac272d3f45c9))
* traverse ignored AX intermediaries ([aedf557](https://github.com/ZoraBrenanve/webcmd/commit/aedf557953834af670ead56df92a8f310afb2a74))
* typos ([51e9119](https://github.com/ZoraBrenanve/webcmd/commit/51e91190a370d470119bfe7f7134cb03d80ec68d))
* use a lighter review model ([#257](https://github.com/ZoraBrenanve/webcmd/issues/257)) ([f4a19b8](https://github.com/ZoraBrenanve/webcmd/commit/f4a19b811cadd5d5184965fcb5a993cffe353aa9))
* use Impit fetch clients ([88e435c](https://github.com/ZoraBrenanve/webcmd/commit/88e435cc04f4465d55d232f9251484b674650170))
* validate each override record and assert sha256 stability in tests ([aaf7e83](https://github.com/ZoraBrenanve/webcmd/commit/aaf7e839450f0d9b5b49ccd2656bb22bc175c582))
* validate provenance before empty reset ([3af9d0e](https://github.com/ZoraBrenanve/webcmd/commit/3af9d0e06c82305c8463c052821162a2fa07a389))
* validate session lease process ids ([5de2e81](https://github.com/ZoraBrenanve/webcmd/commit/5de2e81e02603a262d653b8d9ad50c44b4911089))


### Performance Improvements

* cache the resolved cloakbrowser version instead of re-reading it per status call ([#213](https://github.com/ZoraBrenanve/webcmd/issues/213)) ([145fc13](https://github.com/ZoraBrenanve/webcmd/commit/145fc132432b8b5d694198aa2653b19538b8f28d))


### Miscellaneous Chores

* force release version to 0.8.2 ([c4849ad](https://github.com/ZoraBrenanve/webcmd/commit/c4849ad066e8a87edd376a086c9957ca40a3f48e))
* release 0.7.4 ([6bbd50b](https://github.com/ZoraBrenanve/webcmd/commit/6bbd50b84168753d4de343b6dfbaf222f549e226))
* release webcmd 0.8.1 ([48f0285](https://github.com/ZoraBrenanve/webcmd/commit/48f028546ef337ed75efd9c01a6c9024f2b44abc))

## [0.8.4](https://github.com/agentrhq/webcmd/compare/webcmd-v0.8.3...webcmd-v0.8.4) (2026-09-08)

### Improvements
- `webcmd setup` now offers interactive Chrome profile syncing when Chrome is selected. The new prompt defaults to disabled and does not appear when the option was already specified.

### Fixes
- `webcmd profile list` now shows saved but disconnected profiles in plain-text output, even when no runtime profiles are currently connected.
- Chrome profile exports now run shortly after command activity, even when tabs remain open. Rapid commands are debounced into a single export without closing browsers or pages.
- Exported Chrome profiles now use their webcmd alias as the display name when registration succeeds. This naming update is best-effort when Chrome is already running.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.8.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.8.2...webcmd-v0.8.3) (2026-09-08)

### Highlights
- Added `webcmd setup --browser chrome --sync-to-chrome` to automatically copy profile cookies into a webcmd-managed native Chrome profile when the browser runtime closes. The profile is registered with Chrome in the background and can then be opened directly in Chrome.
- Added persistent, versioned agent behavior settings for each native SLAB profile, providing consistent humanized browser interactions across daemon sessions.

### Improvements
- Humanized input now avoids intentional mistypes in sensitive fields such as passwords, payment fields, and one-time-code inputs.
- Disposing an agent page now cancels in-progress humanized input and delays immediately.
- Playwright tracing snapshots are disabled on agent-controlled pages.

### Fixes
- Browser network-capture waits now use monotonic elapsed time, preventing premature timeouts when the system clock changes.

### Contributors
[@AcidicSoil](https://github.com/AcidicSoil) | [@ankitranjan7](https://github.com/ankitranjan7) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.8.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.8.1...webcmd-v0.8.2) (2026-09-07)

### Improvements
- `webcmd setup` now exclusively configures local browser mode. The hosted/local prompt and the `--mode` and `--api-key` options have been removed. Browser selection, Chrome cookie import, status reporting, and daemon restart behavior remain available.
- On first access to a product without local site memory, Webcmd now requests a seed from `https://api.webcmd.dev` by default. The unauthenticated request sends only the resolved product/domain, uses a two-second timeout, and is not retried. Set `WEBCMD_GLOBAL_MEMORY=off` to disable lookups; `WEBCMD_GLOBAL_MEMORY_URL` remains available as a developer or test override.

### Fixes
- `webcmd skills remove` now removes skills from only one provider and scope—or one custom `--path`—instead of scanning every supported location. It supports `--provider` and `--scope`, prompts for them interactively when needed, and includes them in JSON output. Stable links under `~/.webcmd/skills` are no longer removed by this command.
- `webcmd skills add` and `webcmd skills update` now prune stale symlinks from `~/.webcmd/skills` while preserving user-owned entries that are not symlinks.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.8.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.8.0...webcmd-v0.8.1) (2026-09-04)

### Highlights
- Local Chrome setup can now import cookies from installed Chrome profiles, allowing Webcmd to start with existing sign-ins. Setup maps Chrome’s default profile to Webcmd’s `default` profile and creates stable names for additional profiles.
- Use `--chrome-profile` to import one Chrome profile, or `--import-chrome-cookies` and `--no-import-chrome-cookies` to control cookie import in non-interactive setup.

### Improvements
- Redesigned `webcmd --help` with an ASCII banner, clearer command groups, global options, examples, agent guidance, and dynamic site/external CLI lists. Structured JSON and YAML help remain unchanged.
- Browser readiness messages now identify the configured runtime and provide relevant guidance for SLAB, Cloak, Chrome, and custom runtimes.

### Fixes
- Improved SLAB session orchestration:
  - Native profile IDs such as `Profile 1` are now supported.
  - `session list` exposes unbound SLAB windows as temporary `discovered` sessions.
  - `browser tabs` discovers pages without focusing or claiming them.
  - `browser bind --page <page-id>` claims the page’s complete window, including sibling tabs.
  - Closing an adopted human session detaches Webcmd while leaving the window open.
  - `browser close --page <page-id>` can close an exact tab; `--force` permits closing adopted human tabs.
  - Explicit session closure now cleans up SLAB session records correctly.
  - The initial blank page is claimed instead of leaving an unowned tab behind.
- Fixed installed Chrome on macOS unloading its profile or terminating after the last visible probe window closes.
- Browser daemon startup no longer inherits caller-owned temporary-directory environment variables, improving reliability when launched from short-lived environments.

### Contributors
[@rajarshidattapy](https://github.com/rajarshidattapy) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.8.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.11...webcmd-v0.8.0) (2026-09-02)


### Features

* **browser:** restore runtime rollout with SLAB reuse ([#479](https://github.com/agentrhq/webcmd/issues/479)) ([ae87b4a](https://github.com/agentrhq/webcmd/commit/ae87b4a8aae700c57af8dc5f1a41684d6aa5b160))
* **browser:** support custom Chromium binaries with isolated profiles ([#462](https://github.com/agentrhq/webcmd/issues/462)) ([fde64e2](https://github.com/agentrhq/webcmd/commit/fde64e295575b02ccfaed15dfd78156d642c3806))
* **site-memory:** add local self-learning browser memory ([#475](https://github.com/agentrhq/webcmd/issues/475)) ([018b723](https://github.com/agentrhq/webcmd/commit/018b7239ceb413691034497c35a3016a4a2654b5))

## [0.7.11](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.10...webcmd-v0.7.11) (2026-08-31)

### Fixes
- Hosted help now includes `--workspace <id>`, `WEBCMD_WORKSPACE`, and the `session` and `site` command groups.
- Unknown site commands now suggest using `webcmd browser init <site>/<command>` to author the missing command.
- Hosted `webcmd list` output now reports command origins consistently as `builtin`, `plugin:<name>`, `local`, or `override:<plugin>`.
- Fixed browser runs hanging after popup or download events fired. `page.waitForEvent('popup')` and `page.waitForEvent('download')` now resolve correctly, while event-specific timeouts are honored when no event occurs.

### Adapters
- Moved 123 community adapters to the standalone [`agentrhq/webcmd-plugins`](https://github.com/agentrhq/webcmd-plugins) repository without behavioral changes.
- Preserved compatibility for existing official source identifiers by normalizing legacy `agentrhq/webcmd` sources to the new repository.
- The standalone community plugin catalog requires Webcmd 0.7.11 or newer.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.7.10](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.9...webcmd-v0.7.10) (2026-08-28)

### Highlights
- Hosted mode can now negotiate and run core commands advertised by Webcmd Cloud, including diagnostics, profile lifecycle, and plugin catalog commands. Help, completion, and execution only expose capabilities supported by the connected Cloud service.
- Registered external CLIs can now run locally while Webcmd is configured for hosted mode. Arguments and child exit codes are preserved, and hosted sites take precedence if names collide.

### Improvements
- Hosted help and shell completion now advertise locally handled `skills`, `update`, and `external` commands.
- Hosted root help now includes `session`, `site`, and `--workspace <id>`, including the `WEBCMD_WORKSPACE` environment-variable alternative.
- Hosted authentication commands now use the same grammar, flags, choices, and help as local mode.
- `webcmd profile use` now stores a validated hosted profile preference locally.
- Hosted command lists retain unavailable commands as `LOCAL` entries and report origins consistently as `builtin`, `plugin:<name>`, `local`, or `override:<plugin>`.
- Unknown site subcommands now suggest the corresponding authoring command, such as `webcmd browser init <site>/<command>`.
- Added public package exports for the hosted core-command capability contract.

### Fixes
- **Breaking:** `webcmd doctor` now exits with code 78 (`CONFIG_ERROR`) when a required readiness check fails. Its stdout report is unchanged, and soft warnings do not affect the exit code.
- Fixed browser runs hanging after popup or download events fired. `waitForEvent('popup')` and `waitForEvent('download')` now resolve correctly, while event-specific timeouts take effect before the outer run timeout.
- `external install` now returns a nonzero exit code when installation fails.
- External CLI registrations using explicit executable paths are now detected without an unnecessary `PATH` lookup.

### Adapters
- Hosted mode can run Cloud-advertised adapter workflows including `validate`, `verify`, `convention-audit`, `adapter status`, and `adapter reset`.
- Added the public `@agentrhq/webcmd/adapter-analysis` export for platform-neutral adapter validation and convention auditing.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.7.9](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.8...webcmd-v0.7.9) (2026-08-28)

### Highlights
- Hosted mode can now negotiate and run Cloud-advertised core commands for validation, diagnostics, adapter and profile lifecycle management, and plugin catalog listings. Commands appear in help and completion only when supported by the authenticated Cloud manifest.

### Improvements
- Registered external CLIs such as `gh`, `docker`, and user-defined passthrough commands now run in hosted mode. Hosted site commands take precedence when names overlap, arguments such as `--version` are forwarded correctly, and child exit codes are preserved.
- Hosted help and shell completion now include the locally handled `skills` and `update` commands.
- Root-level options such as `--profile`, `--workspace`, and `--session` now route correctly when placed before `skills` or `update`.
- `webcmd profile use` now saves a validated hosted profile preference locally.
- Hosted auth commands now use the same grammar, flags, choices, and help as local auth commands.
- Hosted command listings retain unavailable commands as `LOCAL` entries and return local-only guidance instead of suggesting plugin installation.
- Added public package exports for platform-neutral adapter analysis and the `hosted-core-commands-v1` capability contract.

### Fixes
- `webcmd doctor` now exits with code 78 (`CONFIG_ERROR`) when the daemon, runtime connection, or a performed connectivity check fails. Its stdout report remains unchanged, and soft warnings do not cause failure.
- Failed `webcmd external install` operations now return a nonzero service-unavailable exit code.
- External CLI executable paths containing directory separators are now checked directly instead of using a `PATH` lookup.

### Adapters
- Hosted mode now supports Cloud-advertised adapter validation, verification, convention auditing, status, and reset workflows.
- Adapter analysis can now validate trusted hosted command inventories and audit adapter source conventions without local registry discovery.
- Convention auditing now prevents manifest source paths from escaping the project root and avoids treating unrelated object literals as emitted adapter rows.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.7.8](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.7...webcmd-v0.7.8) (2026-08-27)

### Highlights
- Browser Sessions now use readable, Profile-scoped IDs. Creating a Session requires a name, which is normalized and given a two-character suffix—for example, `webcmd --profile work session create "Work Project"` may return `work-project-k7`.
- Raw browser commands require an explicit readable Session selector at the root, such as `webcmd --profile work --session work-project-k7 browser tabs`.
- Adapter commands without `--session` now consistently reuse the Profile’s fixed `adapter-default` Session.
- Opaque Session IDs and cross-Profile owner discovery have been removed. Continue using the same Profile and immutable ID throughout a Session’s lifetime.

### Improvements
- Updated the CLI reference, troubleshooting guidance, agent documentation, and generated skills for the new Session workflow.

### Contributors
[@rishabhraj36](https://github.com/rishabhraj36)

## [0.7.7](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.6...webcmd-v0.7.7) (2026-08-26)

### Improvements
- Added `webcmd artifact download <download-url> --output <local-path>` for authenticated downloads of hosted execution artifacts. Download URLs are restricted to the configured Webcmd Cloud API origin to prevent credentials from being sent elsewhere.
- Published the full 100-task BU Bench V1 report, including accuracy, token usage, estimated controller cost, agent turns, category results, methodology, limitations, and reproduction steps.

### Fixes
- Hosted Cloud failures with object-valued `error.details` now preserve their original error code and include those details in the CLI error envelope instead of being reported as `HOSTED_PROTOCOL`.
- Site-memory writes on Windows now retry transient `EPERM` errors when creating lock files.

### Adapters
- Hosted `webcmd browser init <site>/<command>` and `webcmd browser verify <site>/<command>` now use the dedicated authoring route and no longer require—or accept—`--session`.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax)

## [0.7.6](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.5...webcmd-v0.7.6) (2026-08-24)

### Highlights
- Added a published programmatic hosted runner through the new `./hosted/programmatic` package export, enabling Webcmd Cloud and other hosted integrations to invoke Webcmd directly.
- Added virtual in-memory file, stdin, and stdout handling for hosted runs while preserving real-filesystem security protections.
- Webcmd packages now include MCP-oriented skill documents covering usage, smart search, browser workflows, adapter authoring and repair, and sitemap workflows.

### Contributors
[@ngaurav](https://github.com/ngaurav)

## [0.7.5](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.4...webcmd-v0.7.5) (2026-08-24)

### Improvements
- Standardized output formatting across built-in command leaves. `-f/--format` and `--json` are now consistently accepted, and action commands return structured results when a machine-readable format is requested.
- Expanded `browser run` guidance with examples for navigation, uploads, downloads, popups, data URLs, and sandbox limits. Empty runs now warn when they capture no result, logs, artifacts, or snapshot changes, and Node-only `require`/`fs` attempts return actionable guidance.
- Clarified that `webcmd plugin search` searches the installable plugin catalog—not the web. Results now include catalog metadata, and empty results suggest an appropriate `webcmd web fetch` command for web research.
- `webcmd plugin install <name>` now resolves exact catalog matches to their real `installSource`, or directs you to `webcmd plugin search` when no exact match is available.
- Reduced startup noise for help and machine-readable built-in output by suppressing maintenance, update, and compatibility-shim messages on those paths. Plugin startup hooks still run during actual plugin command execution.
- Added `WEBCMD_DAEMON_PORT` support for configuring the daemon port, with invalid values falling back to port 9777.
- Updated agent guidance to use `webcmd web fetch --url <url>` before browser escalation or non-Webcmd HTTP clients. Browser fallback remains gated on `FETCH_BLOCKED` or `FETCH_REQUIRES_BROWSER`.
- Refreshed the Pi BU Bench report and reproducibility instructions. The benchmark harness now also supports browser-use, agent-browser, and playwright-cli against dedicated CloakBrowser sessions.

### Fixes
- Standardized common CLI usage failures—including unknown commands or options, missing arguments or required options, excess arguments, and invalid arguments—to exit with code 2. Explicit JSON or YAML requests now receive one structured error envelope; human output receives one error with relevant help.
- Unknown commands now suggest nearby registered commands and canonical alternatives, such as `webcmd adapters` → `webcmd adapter` and `webcmd fetch` → `webcmd web fetch`. Unknown namespace subcommands also list valid choices without writing misleading help output to stdout.
- Fixed duplicate usage-error output in hosted mode and aligned hosted subcommand lists with local CLI behavior.
- `session close` now accepts either `webcmd session close <session-id>` or the root `--session <session-id>` selector. Closing an unknown or already-closed Session is idempotent, while malformed IDs still return a usage error.
- Cross-Profile Session lookups now identify the owning Profile and provide an exact retry command. Cross-Profile closes are no longer incorrectly reported as already completed, and `session list` displays its Profile scope.
- Download wait timeouts no longer encourage callers to invent file contents. They now recommend saving the actual download event with `download.saveAs(download.suggestedFilename())`, or reporting that no event occurred.
- Popup and new-tab waits now use a short default timeout and provide safer recovery guidance using `context.newPage()` rather than navigating the opener. Diagnostics also explain that Chrome blocks top-level `data:` popups even when `window.open()` returns a Window object.
- Raw observation text now redacts Basic, Negotiate, and NTLM authorization credentials in addition to Bearer tokens.

### Adapters
- Added `webcmd reddit draft-comment`, which opens a Reddit post and inserts text into a fresh, persistent visible composer without submitting the comment.
- Added `--raw` to `webcmd web fetch` for retrieving the original response body, supporting CSS selector discovery, meta tags, and inline script inspection. Raw output reports byte length and explicit truncation metadata while preserving existing fetch safety and challenge handling.
- Improved adapter repair guidance for `EMPTY_RESULT`, selector failures, and related errors. JSON error envelopes now direct users to `webcmd adapter path <site>/<command>`, the `webcmd-autofix` skill, and `--trace retain-on-failure` instead of suggesting login or an unrelated API.
- `webcmd adapter path` now accepts either `site/command` or two positional tokens, such as `webcmd adapter path quotes list`.
- Hardened the REST Countries adapter’s handling of retired v3.1 responses. Deprecation envelopes are now reported as command execution failures with adapter-repair guidance rather than empty results.
- Improved local adapter discovery by detecting runtime imports instead of matching call-like source text. Adapter load failures now surface their file and cause, and `adapter status` reports failed files. `cli()` is the supported adapter-authoring entry point.
- Clarified adapter authoring workflows across `browser init`, `adapter override`, `adapter path`, plugin scaffolds, and site-memory commands, including when to create a private adapter versus override an installed command.
- Added descriptions, argument and option guidance, examples, grammar notes, and structured YAML/JSON help throughout the `webcmd site` command tree.

### Contributors
[@Agnik47](https://github.com/Agnik47) | [@ankitranjan7](https://github.com/ankitranjan7) | [@arzaanxeng](https://github.com/arzaanxeng) | [@beubax](https://github.com/beubax) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.7.4](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.3...webcmd-v0.7.4) (2026-08-19)


### ⚠ BREAKING CHANGES

* **cli:** `webcmd browser fork` is removed. Use `webcmd adapter override <site>/<command>`.

### Features

* add structured output to report and status built-ins ([#306](https://github.com/agentrhq/webcmd/issues/306)) ([0ee02ce](https://github.com/agentrhq/webcmd/commit/0ee02ce432ed45d866c6b7ace6d2bcbf22cebcc3))
* **cli:** add -f/--format to browser verify ([2dc8ae0](https://github.com/agentrhq/webcmd/commit/2dc8ae0ccd39994bac4e2de795d8e58f4a6feef3))
* **cli:** add -f/--format to browser verify ([#351](https://github.com/agentrhq/webcmd/issues/351)) ([ccfc04f](https://github.com/agentrhq/webcmd/commit/ccfc04f022ffbc499722ac5cb60e3fe31a319de9))


### Bug Fixes

* **browser:** decode response bodies as UTF-8 text in the run sandbox ([#357](https://github.com/agentrhq/webcmd/issues/357)) ([65d31cd](https://github.com/agentrhq/webcmd/commit/65d31cd78a3eabc15d2872b77028517d1692f2b7))
* **browser:** don't reuse a dead page/context lease in browser run ([#324](https://github.com/agentrhq/webcmd/issues/324)) ([ef4fda7](https://github.com/agentrhq/webcmd/commit/ef4fda76c321cba3efcb70ca428ffc1b0158488d))
* **browser:** report the caller's line and column for browser-run compile errors ([#356](https://github.com/agentrhq/webcmd/issues/356)) ([44f1c5f](https://github.com/agentrhq/webcmd/commit/44f1c5f64d07c24cdd13d8c9581005648f16cc4f))
* **cli:** fail validate on unknown target instead of PASS ([#366](https://github.com/agentrhq/webcmd/issues/366)) ([5d8e289](https://github.com/agentrhq/webcmd/commit/5d8e28988211791670d6b778f03b0e18a46590d7))
* **cli:** honour -f json on the error envelope ([#368](https://github.com/agentrhq/webcmd/issues/368)) ([bc102a9](https://github.com/agentrhq/webcmd/commit/bc102a980e501e4b4cbbd6ffa4e5060fb2eed4cd))
* **cli:** never prompt in webcmd setup when stdin is not a TTY ([#369](https://github.com/agentrhq/webcmd/issues/369)) ([51eb2d1](https://github.com/agentrhq/webcmd/commit/51eb2d10137cd729e25353fb513aa03e3177baa3))
* **cli:** reject unknown profile use instead of poisoning the default ([#367](https://github.com/agentrhq/webcmd/issues/367)) ([2419b01](https://github.com/agentrhq/webcmd/commit/2419b01b2f1e6c6dce37396aa520ac93c21d4b54))
* **cli:** remove browser fork, add adapter override to hosted mode ([#361](https://github.com/agentrhq/webcmd/issues/361)) ([3919f6f](https://github.com/agentrhq/webcmd/commit/3919f6fe678878c9ab802ab772dc5f75f198ecea))
* **cli:** report built-in command errors instead of crashing ([#363](https://github.com/agentrhq/webcmd/issues/363)) ([ef149b1](https://github.com/agentrhq/webcmd/commit/ef149b145b41c5a1034cd6798c9a3f6f85d4675c))
* **cli:** unknown flags exit 2 and list valid flags ([#370](https://github.com/agentrhq/webcmd/issues/370)) ([9cd0d5a](https://github.com/agentrhq/webcmd/commit/9cd0d5a453fe4718604443214e04203090fb5da7))
* **download:** isolate temp files and reject duplicate download targets ([#333](https://github.com/agentrhq/webcmd/issues/333)) ([4c9c322](https://github.com/agentrhq/webcmd/commit/4c9c322963c1048a4b88301081c787c167d9f24a))
* **local-cloak:** honour waitUntil when opening a tab with a url ([#316](https://github.com/agentrhq/webcmd/issues/316)) ([5a65936](https://github.com/agentrhq/webcmd/commit/5a659367c37c06ad00881068ff27576547a993bf))
* make -v effective in hosted, browser, and auth commands ([#315](https://github.com/agentrhq/webcmd/issues/315)) ([7a72596](https://github.com/agentrhq/webcmd/commit/7a72596d8c3e4166f1877cab3271a80edc7279d2))
* **site-memory:** lock site memory writes across processes ([#321](https://github.com/agentrhq/webcmd/issues/321)) ([a740cbe](https://github.com/agentrhq/webcmd/commit/a740cbe3b08379ab08c61a59f9f81da1729398f1))


### Miscellaneous Chores

* release 0.7.4 ([bb6f7b3](https://github.com/agentrhq/webcmd/commit/bb6f7b3257820034b168f875998fe924b3512fff))

## [0.7.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.2...webcmd-v0.7.3) (2026-08-18)

### Improvements
- `webcmd profile list` now supports `-f, --format` for structured output.
  - Saved but disconnected profiles are included with their connection status.
  - Structured output now reports `DAEMON_UNAVAILABLE` instead of returning an empty list when the daemon is stopped or stale.
- Expanded browser skill guidance to clearly describe the `browser run` QuickJS sandbox, including available globals, DOM access through `page.evaluate()`, file uploads, blocked APIs, and local/hosted behavior.
- Updated file-upload examples to use the supported `TextEncoder` with `Uint8Array` payloads.

### Fixes
- Added standard encoding APIs to the `browser run` sandbox: `btoa`, `atob`, `TextEncoder`, and `TextDecoder`.
- Unsupported Playwright API errors now suggest supported alternatives where available, such as using `webcmd session close`, creating a new session, using `page.request`, or driving the page without raw CDP.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@ngaurav](https://github.com/ngaurav) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.7.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.1...webcmd-v0.7.2) (2026-08-18)


### Bug Fixes

* **browser:** default every daemon command to a background window ([#328](https://github.com/agentrhq/webcmd/issues/328)) ([40a7b82](https://github.com/agentrhq/webcmd/commit/40a7b82213174ef845f015a8c1c1a2c14334cbc5))
* **browser:** tolerate pages closing during session cleanup ([#329](https://github.com/agentrhq/webcmd/issues/329)) ([87131f5](https://github.com/agentrhq/webcmd/commit/87131f503b1c5d1a0b30b4d06a88f942fd35a89a))

## [0.7.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.7.0...webcmd-v0.7.1) (2026-08-14)

### Improvements
- Expanded Webcmd Cloud parity with mutable `input-output` file arguments and corrected filename mapping for commands that produce multiple files.
- Added hosted support for `browser init`, `browser verify`, adapter source management, and site-memory workflows, enabling adapter authoring and validation in hosted environments.
- Added marketplace availability metadata to distinguish `hosted`, `mixed`, and `local-only` plugins.

### Fixes
- Improved `webcmd doctor` browser diagnostics:
  - Browser installation now completes before the timed connectivity probe begins, preventing first-use downloads from being reported as 8-second browser command timeouts.
  - A dedicated **Browser binary** status identifies missing, invalid, or non-executable Chromium binaries separately from daemon/runtime connectivity.
  - Missing binaries now report their expected path, download URL, and actionable `CLOAKBROWSER_BINARY_PATH` guidance.
- On macOS, Webcmd now repairs stale LaunchServices registrations for managed Chromium bundles and retries background launch once. If remediation fails, `doctor` displays the exact manual `lsregister` command.
- Prevented background Chromium profiles on macOS from crashing after `webcmd doctor` closes its probe window.
- Fixed persistent browser Sessions so `browser run` cannot access pages owned by sibling Sessions.

### Adapters
- Added hosted file contracts across the official plugin catalog, including support for mutable files and commands with multiple outputs.
- Removed local-only filesystem and binary assumptions from affected plugin commands to improve hosted execution compatibility.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@ayushsingh82](https://github.com/ayushsingh82) | [@beubax](https://github.com/beubax) | [@Sarfraz-droid](https://github.com/Sarfraz-droid)

## [0.7.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.6.2...webcmd-v0.7.0) (2026-08-14)

_webcmd v0.7.0: The Multiverse of Agents Is Here._

### Highlights

Webcmd 0.7.0 is the multi-agent browser runtime release.

Browser work is no longer organized around one shared window. Agents can create explicit, persistent Sessions inside a profile, work concurrently in isolated Cloak windows, carry authentication state safely, recover stale leases, and close their workspaces deterministically. Authentication handoffs are scoped to the Session that started them, so humans can complete login, MFA, or CAPTCHA challenges without one agent disrupting another.

```bash
webcmd --profile work session create
webcmd --session session_abc browser run --stdin
webcmd --session session_abc browser snapshot --snapshot-mode read
webcmd session list
webcmd session close session_abc
```

The agent multiverse now extends across development environments. Webcmd adds a native Claude Code plugin marketplace alongside Codex, carrying the same seven bundled authoring and browser skills. Onboarding was rewritten across Claude Code, Codex, Cursor, Hermes, OpenCode, OpenClaw, and Pi so agents can install Webcmd, understand which existing tools to keep, and route compatible browser work through one deterministic command surface.

Research workflows also become agent-native. The new OmniSearch plugin searches seven public communities without login, while Smart Search now recognizes site-specific requests and goes directly to an installed adapter instead of wasting time on generic search engines.

### Improvements

- Added explicit browser Sessions with `session create`, `session list`, and `session close`, plus the root-level `--session` selector. Agents sharing one profile can now work concurrently in separate browser workspaces. [#291](https://github.com/agentrhq/webcmd/pull/291)
- Added session isolation across Cloak windows, browser actions, dialogs, adapter execution, authentication handoffs, leases, cancellation, and daemon disconnects.
- Brought the Session model to hosted browser execution with local/hosted contract and command parity.
- Made `web fetch` a client-owned core command. It now follows a deterministic HTTP-only ladder before any explicit browser fallback: plain HTTP, Chrome TLS impersonation, then Firefox TLS impersonation.
- Added a site-named fast path to Smart Search. Requests naming Hacker News, Reddit, or another supported site now try that site's adapter before a generic search engine. [#269](https://github.com/agentrhq/webcmd/pull/269)
- Improved plugin search so spaced, hyphenated, punctuated, concatenated, and reordered multi-word queries can find the intended plugin while still requiring every search term. [#285](https://github.com/agentrhq/webcmd/pull/285)
- Added a native Claude Code marketplace and synchronized Claude Code, Codex, and npm package version metadata. [#273](https://github.com/agentrhq/webcmd/pull/273)
- Streamlined copyable onboarding prompts and restored the manual quick start for users who prefer direct CLI installation. [#272](https://github.com/agentrhq/webcmd/pull/272) [#275](https://github.com/agentrhq/webcmd/pull/275)
- Reworked tool-routing guidance across seven agent harnesses. Webcmd now distinguishes tools that should be replaced from native search or development tools that should remain available.
- Made plugin updates ignore only untracked npm-generated artifacts such as `node_modules` and `package-lock.json`, while continuing to protect genuine user changes. [#267](https://github.com/agentrhq/webcmd/pull/267)
- Added an explicit confirmation boundary before promoting private adapters into the public repository, plus CI protection against unrelated changes in new-plugin pull requests. [#234](https://github.com/agentrhq/webcmd/pull/234) [#304](https://github.com/agentrhq/webcmd/pull/304)
- **Breaking:** invalid `-f` or `--format` values now fail consistently with exit code 2 instead of silently falling back to a table. Supported formats are `table`, `plain`, `json`, `yaml`, `md`, and `csv`. [#190](https://github.com/agentrhq/webcmd/pull/190)

### Fixes

- Enforced `web fetch --timeout` across the complete request lifecycle, including proxy teardown, DNS resolution, keep-alive tunnels, and late socket errors. A timed-out request now exits at its declared deadline with a structured `TIMEOUT` error. [#265](https://github.com/agentrhq/webcmd/pull/265)
- Fixed browser-run commands returning JavaScript `undefined`; deterministic output now serializes it as `null`. [#278](https://github.com/agentrhq/webcmd/pull/278)
- Repaired `webcmd doctor` session cleanup and first-window selection so diagnostic probes do not leak into normal browser work. [#298](https://github.com/agentrhq/webcmd/pull/298)
- Made the verify row-shape top-level key limit configurable for commands with legitimately wide structured output. [#230](https://github.com/agentrhq/webcmd/pull/230)
- Restored 44 browser test files containing 596 tests to CI coverage, and made the Playwright vendor digest stable across Windows and POSIX paths. [#238](https://github.com/agentrhq/webcmd/pull/238)
- Replaced a real 31 MB test write with a sparse file, preserving coverage while avoiding Windows CI timeouts. [#268](https://github.com/agentrhq/webcmd/pull/268)
- Corrected plugin promotion documentation, repository paths, community-sync guidance, and Hermes formatting.

### Adapters

- Added **OmniSearch**, a no-login research plugin spanning Hacker News, Stack Overflow, GitHub, arXiv, Dev.to, Lobsters, and Bluesky. Its `research` command aggregates evidence, while `verdict` distills community reception for agent workflows. [#270](https://github.com/agentrhq/webcmd/pull/270)

```bash
webcmd omnisearch research "browser agents" -f json
webcmd omnisearch verdict "browser agents" -f json
```

- Added `youtube frames` for capturing timestamped PNG frames at exact timestamps or evenly across a video. [#297](https://github.com/agentrhq/webcmd/pull/297)

```bash
webcmd youtube frames "<video-url>" --timestamps 30,90,150
webcmd youtube frames "<video-url>" --count 5
```

- Added authenticated Amazon India cart inspection and guarded cart additions, including explicit product-variant verification. [#241](https://github.com/agentrhq/webcmd/pull/241)

```bash
webcmd amazon-in cart
webcmd amazon-in cart-add
```

### Contributors

[@adot-7](https://github.com/adot-7) | [@Agnik47](https://github.com/Agnik47) | [@ankitranjan7](https://github.com/ankitranjan7) | [@anshula-100](https://github.com/anshula-100) | [@ayushsingh82](https://github.com/ayushsingh82) | [@beubax](https://github.com/beubax) | [@ngaurav](https://github.com/ngaurav) | [@Rishet11](https://github.com/Rishet11) | [@rishabhraj36](https://github.com/rishabhraj36) | [@Sneh30](https://github.com/Sneh30) | [@yashkhatri012](https://github.com/yashkhatri012)

## [0.6.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.6.1...webcmd-v0.6.2) (2026-08-12)

### Highlights
- Added explicit browser Sessions for local and hosted browser workflows.
- Added the `browser run` code executor path, including hosted routing and file transfer support.
- Moved CLI surfaces into plugins, with marketplace search/install and command discovery metadata.
- Added plugin override precedence and reconciliation: local `~/.webcmd/clis` overrides installed plugins, update detection is content-based, and override status is actionable.
- Expanded Webcmd Cloud parity for browser commands, hosted manifests, profiles/workspaces, auth handoff, and verify fixture evaluation.

### Fixes
- Hardened session admission/cancellation, background tab focus, Cloak process matching, and browser run timeout behavior.
- Fixed plugin discovery/install edge cases, adapter status output, hosted output flushing, and local override reconciliation.
- Restored and hardened adapter behavior across Amazon, Facebook, Twitter, TikTok, YouTube, and others.

## [0.6.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.6.0...webcmd-v0.6.1) (2026-08-12)

### Highlights
- Added explicit raw browser Sessions for parallel agents.
- Kept adapter commands on an adapter-default Session unless `--session` is supplied.
- Isolated local Cloak Session windows and pages, and fixed page/admission partitioning by adapter site.
- Scoped auth handoff and Session close behavior so active work is not interrupted.
- Updated bundled documentation and skills for Session usage.

## [0.6.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.5.4...webcmd-v0.6.0) (2026-08-10)

_webcmd v0.6.0: Code Is All You Need._

### Highlights
Webcmd 0.6.0 is the plugin architecture release. Site CLIs now live as independently installable plugins instead of being bundled into the core package, so the CLI runtime can stay small while adapters evolve on their own cadence. Agents should search the catalog first with `webcmd plugin search <site> -f json`, then install the returned `installSource`.

The new browser-run executor turns browser automation into code. `webcmd browser <session> run` executes sandboxed Playwright-style JavaScript against a real Webcmd browser session, letting agents inspect pages, reuse state, collect artifacts, and verify UI behavior without hand-assembling brittle one-off commands.

Plugin overrides are safer and more deterministic. Local command overrides in `~/.webcmd/clis` take precedence over installed plugin commands, override update detection is content-based, and installing a newly added monorepo sub-plugin refreshes stale local catalog state instead of incorrectly reporting that the plugin does not exist.

### Improvements
- Added `webcmd update` to upgrade the CLI and refresh linked skills from one command.
- Added `webcmd adapter override <site>/<command>` for forking an installed plugin command into an editable local override.
- Moved the core `web` adapter into the new command layout and kept fetch/read workflows available through the same runtime surface.
- Reworked agent onboarding docs around the new plugin-first flow, including Codex, Claude Code, Cursor, Hermes, OpenCode, Pi, OpenClaw, and custom SDK setup.
- Migrated enhanced release-note generation to OpenAI-backed tooling and hardened the structured docs-review flow.

### Fixes
- Fixed stale monorepo plugin installs so a new sub-plugin added to `agentrhq/webcmd` can be found and installed without manually refreshing local cache state.
- Repaired adapter drift and markdown/console output escaping issues across affected site commands.
- Hardened docs-review parsing for fenced JSON and switched it to a lighter review model.
- Hosted browser responses now tolerate additional cloud fields such as `expiresAt`.
- Cached browser runtime version checks to make status and doctor-style commands faster.

### Adapters
- All site adapters now install through the plugin catalog instead of shipping inside the npm package.
- Added postgraduate course export plugins for University of Cincinnati, Concordia University, University of Gottingen, Heidelberg University, HFT Stuttgart, Illinois Institute of Technology, Johns Hopkins University, University of Alberta, and Yale University.
- Added a `luma` plugin for events, guests, and registration-question workflows.
- Updated Skyscanner docs with required flags and current examples.
- Moved and repaired web/social adapter coverage touched by the plugin migration, including Amazon, Facebook, TikTok, Twitter/X, and the built-in web fetch commands.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@anshula-100](https://github.com/anshula-100) | [@askadityapandey](https://github.com/askadityapandey) | [@beubax](https://github.com/beubax) | [@ngaurav](https://github.com/ngaurav) | [@rajarshidattapy](https://github.com/rajarshidattapy) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.5.4](https://github.com/agentrhq/webcmd/compare/webcmd-v0.5.3...webcmd-v0.5.4) (2026-08-09)

### Highlights
- All site adapters are now independent plugins and are no longer bundled with the core `webcmd` package. This major architectural change allows adapters to be updated individually without requiring a new `webcmd` release. Previously bundled commands can be installed using `webcmd plugin install github:agentrhq/webcmd/plugins/<site-name>`. (#216)

### Improvements
- A new `webcmd update` command allows you to upgrade `webcmd` to the latest version and refresh bundled skill links directly from the CLI. (#224)
- The new `webcmd adapter override <site>/<command>` command lets you create a local, editable copy of a command from an installed plugin, making it easier to customize or iterate on existing adapters. (#245)
- The `browser run` command now uses a sandboxed Playwright environment, improving the reliability and capability of browser-based automations. (#196)
- Documentation has been updated to:
    - Add the `webcmd skills` subcommands to the CLI reference. (#200)
    - Document the `-f plain` output format and aliases for `yaml` and `md`. (#202)
    - Improve the clarity and correctness of the main README file. (#205, #207)

### Fixes
- Hosted browser commands will no longer fail when the Webcmd Cloud API includes an `expiresAt` field in its response. (#194)
- Improved the performance of status-checking commands like `webcmd doctor` by caching the browser runtime version, reducing unnecessary file reads. (#213)

### Adapters
- Nine new adapters have been added for exporting postgraduate course data from the following universities: University of Cincinnati, Concordia University, University of Göttingen, Heidelberg University, HFT Stuttgart, Illinois Institute of Technology, Johns Hopkins University, University of Alberta, and Yale University. (#192)
- A new `luma` adapter allows you to manage Luma events, guests, and registration questions. (#195)
- The documentation for the `skyscanner` adapter has been updated to include required flags and provide current examples. (#209)

### Reverts
- Reverted the addition of the one-click "Copy prompt" feature for AI agent setup from the documentation homepage. (#221)

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@askadityapandey](https://github.com/askadityapandey) | [@beubax](https://github.com/beubax) | [@rajarshidattapy](https://github.com/rajarshidattapy) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.5.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.5.2...webcmd-v0.5.3) (2026-08-03)

### Fixes
- Keep the local Cloak wrapper on `0.4.5`, which targets the latest free stealth Chromium release (`146.0.7680.177.5`) on supported platforms.

### Contributors
[@beubax](https://github.com/beubax)

## [0.5.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.5.1...webcmd-v0.5.2) (2026-07-31)

### Improvements
-   Commands running in the background will no longer cause the browser window to steal focus.

### Adapters
-   **District**: Fixed an issue where the `district/login` command could fail to open the site's login modal. The command is now more resilient to site loading delays.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax)

## [0.5.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.5.0...webcmd-v0.5.1) (2026-07-30)

### Adapters
*   The `district checkout` adapter now automatically proceeds to the payment page to open the UPI QR scanner. A new `--payment` argument can be set to `review` to stop on the order review page instead. New output columns have been added to report payment status (`paymentMethod`, `paymentState`, `upiQrVisible`, `paymentAmount`).
*   The seat selection logic for the `district checkout` adapter has been hardened to handle cases where the site hides selected seat labels, making the command more reliable.

### Contributors
[@beubax](https://github.com/beubax)

## [0.5.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.4.3...webcmd-v0.5.0) (2026-07-30)

_webcmd v0.5.0: A Native Codex Plugin and Expanded Discovery_

### Highlights
Webcmd is now available as a native plugin for Codex. In Codex, open **Plugins**, choose **Add plugin marketplace**, and enter `agentrhq/webcmd` to find and install the new plugin. It bundles all seven core Webcmd skills for a seamless agent setup and, on first use, will help install the Webcmd CLI if it is missing.

### Improvements
- The `smart-search` skill has been updated with improved guidance, helping agents make better use of Webcmd's expanding set of search adapters.

### Fixes
- `webcmd doctor` no longer brings the browser window to the foreground on startup, respecting the background window mode.
- Verbose logging is now correctly disabled when the `WEBCMD_VERBOSE` environment variable is set to `0`, `false`, or other "false-y" values.

### Adapters
- A new `pypi` adapter has been added to inspect public Python package metadata. Use `webcmd pypi package <name>` for project details and `webcmd pypi releases <name>` to list recent release files.
- The new `web fetch` command provides a fast, non-browser way to retrieve the content of a URL.
- The browser-based `web read` command has been renamed to `web fetch-browser` to distinguish it from the new non-browser fetch command.
- Over 70 existing commands have been tagged as `search` adapters, improving command discovery and the effectiveness of the `smart-search` skill.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax) | [@ngaurav](https://github.com/ngaurav) | [@Savyasachi-2005](https://github.com/Savyasachi-2005) | [@yoldaolmak](https://github.com/yoldaolmak)

## [0.4.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.4.2...webcmd-v0.4.3) (2026-07-27)

### Improvements
*   Browser-based commands now run in a background window by default. Use the `--window foreground` flag to show a visible browser for interactive workflows.

### Adapters
*   **ChatGPT**: The `chatgpt model` command adds support for selecting the `GPT-5.6 Pro` model.
*   **Google**: Adds the new `google images` command to perform public, browser-based image searches.
*   **Instagram**: The `instagram user` command can now fetch a user's feed directly by username.
*   **Trip.com**: Adds a new `trip` adapter with twelve commands for searching flights, hotels, attractions, trains, cars, packages, and deals.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7)

## [0.4.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.4.1...webcmd-v0.4.2) (2026-07-27)

### Improvements
*   **Workspace-Scoped Profiles for Webcmd Cloud**: Hosted commands can now be scoped to a workspace using the new `--workspace <id>` flag or the `WEBCMD_WORKSPACE` environment variable. This allows for better isolation of user data, especially in multi-tenant applications. Within a workspace, profiles are created lazily on first use.
*   **Simplified Hosted Profile Management**: The `webcmd profile` command for hosted mode has been simplified. It now only supports `list` and `delete` subcommands, as profile creation is now handled automatically within the ambient workspace.

### Adapters
*   **Amazon India (`amazon-in`)**: Adds a new adapter for Amazon.in with support for product search, viewing product details, managing wishlists, and a guarded checkout process. New commands include `amazon-in search`, `product`, `wishlist`, `login`, `whoami`, `checkout`, and `checkout-status`.
*   **BMWBLOG (`bmwblog`)**: Adds a new read-only adapter to search and read articles from BMWBLOG. New commands are `bmwblog latest`, `search`, and `article`.
*   **TechCrunch (`techcrunch`)**: Adds a new read-only adapter for TechCrunch. New commands `techcrunch search` and `article` allow you to find and read the latest tech news.
*   **Y Combinator (`ycombinator`)**: Adds a new read-only adapter for browsing the Y Combinator startup directory. New commands include `ycombinator companies` to search for startups and `ycombinator company` to view a specific company's profile.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax)

## [0.4.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.4.0...webcmd-v0.4.1) (2026-07-24)

### Highlights
- **Hosted Profile Management**: The `webcmd profile` command now manages hosted browser profiles in Webcmd Cloud.
  - Create named profiles with `webcmd profile create <name>`. You can also associate a public external user ID using the `--user-id` flag.
  - View profiles with `webcmd profile list` and `webcmd profile get <selector>`. Profiles can be looked up by their immutable ID, name, or external user ID.
  - Delete profiles with `webcmd profile delete <id>`. Deletion requires the profile's immutable ID to prevent accidental data loss.
  - Unlike in local mode, custom hosted profiles must be created before use. An unknown `--profile` selector will fail instead of creating a new profile on the fly.

### Contributors
[@beubax](https://github.com/beubax)

## [0.4.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.3.4...webcmd-v0.4.0) (2026-07-23)


### Features

* add grayscale color palette variables to root stylesheet ([7fc2b0a](https://github.com/agentrhq/webcmd/commit/7fc2b0ae3a8b6777a5c7b4e812241569de0e4df2))
* add local auth handoff protocol ([ea93b63](https://github.com/agentrhq/webcmd/commit/ea93b630a1835fbd65478ae28050a714ca770510))
* enhance screenshot functionality to restore viewport size and support CDP overrides ([0ba71d6](https://github.com/agentrhq/webcmd/commit/0ba71d66dcfebde9d0ab70d1ecb8491ec417e714))
* enhance screenshot functionality to restore viewport size and support CDP overrides ([6caae1b](https://github.com/agentrhq/webcmd/commit/6caae1b8924da5f5821a21db7f31fa2d9fe5d128))
* return local login handoffs immediately ([9749f3f](https://github.com/agentrhq/webcmd/commit/9749f3fcef5ea9a65f0312d8edb52be956b61bb0))
* update documentation theme with custom styling, typography, and site logo ([b51153b](https://github.com/agentrhq/webcmd/commit/b51153b6e5559c3a2f545853844b00a8ba4261a2))


### Bug Fixes

* condition autofix auth handoff ([423966e](https://github.com/agentrhq/webcmd/commit/423966ed2232db915184fd0f8c5990d7f8bbeb84))
* **docs:** show navigation logo ([bffe1e5](https://github.com/agentrhq/webcmd/commit/bffe1e5f49856f2515f477ca78b57c2a48865f40))
* **docs:** show navigation logo ([1b9fad7](https://github.com/agentrhq/webcmd/commit/1b9fad74fe0e343c6e193f644090a8b47416c36b))
* harden local auth handoff ([f08ce77](https://github.com/agentrhq/webcmd/commit/f08ce7702c64a8b507e7eca299052e5683cfb462))
* keep auth handoff skills mode neutral ([60dc2f5](https://github.com/agentrhq/webcmd/commit/60dc2f58c7d38a7d459d69260464261463bfcba5))
* keep pack JSON stdout clean ([087a398](https://github.com/agentrhq/webcmd/commit/087a3984c155f1fb577bbb5b3dff002cb9cf5353))
* normalize Hacker News job URLs ([98ca921](https://github.com/agentrhq/webcmd/commit/98ca921a177a046594df9fe28c4688647fe71c4e))
* require auth handoff verification ([79fc72f](https://github.com/agentrhq/webcmd/commit/79fc72fe9d5cc900be456b3548c2546ea6a3677b))

## [0.3.4](https://github.com/agentrhq/webcmd/compare/webcmd-v0.3.3...webcmd-v0.3.4) (2026-07-17)

### Improvements
*   The accessibility tree snapshot now reveals actionable elements even when their parent containers are ignored by assistive technologies, providing a more complete view of the page.
*   Documentation has been updated with safer patterns for adapter discovery, recommending that users filter the `webcmd list` command to prevent incomplete results from truncated output.
*   Accessibility snapshot helpers are now exported for developers using `webcmd` as a library.

### Fixes
*   The accessibility tree snapshot is now more robust and will no longer hang when processing malformed pages that contain cycles or very deep chains of ignored elements.

### Contributors
[@beubax](https://github.com/beubax)

## [0.3.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.3.2...webcmd-v0.3.3) (2026-07-16)

### Highlights
*   Skill management has been improved with new and renamed commands. Use `webcmd skills add` (formerly `install`) to add bundled skills to your agent environment, and the new `webcmd skills remove` to safely remove them.

### Improvements
*   Browser sessions are now more robust. `webcmd` can recover sessions after an unexpected closure and will prevent multiple commands from writing to the same persistent session at the same time. Blocked commands will now exit with a status code of 75 to signal that the session is busy.
*   Commands can now be authored with `freshPage: true` metadata, allowing them to run in a new, clean browser tab while preserving an existing login session.
*   The project's `README.md` now includes prominent links to the full documentation site at [webcmd.dev/docs](https://webcmd.dev/docs).
*   Corrected the adapter authoring documentation for `webcmd browser init` to remove a non-existent `--strategy` flag.

### Fixes
*   The `webcmd doctor` command now correctly reports the installed version of the Cloak browser runtime instead of "version unknown".
*   Local-only commands, such as `webcmd skills`, now run correctly when `webcmd` is configured for hosted (cloud) mode.

### Adapters
*   The `producthunt` adapter now correctly detects and reports security verification pages, preventing commands from failing unexpectedly.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax) | [@rajarshidattapy](https://github.com/rajarshidattapy)

## [0.3.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.3.1...webcmd-v0.3.2) (2026-07-15)

### Adapters
*   The `spotify` adapter has been restored. All `spotify` commands are now available for use again.
*   The `producthunt hot` command is now more reliable.

### Contributors
[@beubax](https://github.com/beubax)

## [0.3.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.3.0...webcmd-v0.3.1) (2026-07-15)

### Improvements
* The `webcmd plugin create` command now prompts for an author name and GitHub handle to include in the new plugin's metadata.
* The `webcmd-autofix` skill for AI agents has been updated with a workflow to report unresolved, reproducible `webcmd` failures to the development team.

### Fixes
* On macOS, running a browser-based command with `--window background` will no longer bring the browser to the foreground on its first launch.

### Adapters
* **LinkedIn**: Two new adapters have been added:
    * `linkedin company`: Reads a company's profile page for details like industry, size, headquarters, and follower count.
    * `linkedin connections`: Lists your first-degree connections with their names, headlines, and profile URLs.
* **ChatGPT**:
    * `chatgpt deep-research-result`: This command can now report the progress of an ongoing Deep Research task, not just the final completed report.
    * `chatgpt ask`: Improved reliability when waiting for a response to finish generating.
* **Facebook**:
    * `facebook search`: The reliability of the search workflow has been improved.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.3.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.5...webcmd-v0.3.0) (2026-07-13)

### Highlights
- Introduces a new hosted execution mode, allowing `webcmd` to operate as a thin client against the Webcmd Cloud API. This offloads command execution and browser automation to the cloud service and can be configured with a new `setup` command.

### Improvements
- Agent skill documentation has been updated to improve command discovery and error handling:
  - Adds a fallback to search for installable plugins (`webcmd plugin search`) when a command is not found locally.
  - Clarifies that running `webcmd` with no arguments lists all available commands.
  - Provides better guidance on handling network errors during `webcmd plugin search`, prompting users to retry if a fetch fails.

### Fixes
- The `--window background` flag now correctly prevents browser-backed commands from stealing focus.

### Adapters
- Authentication commands (like `whoami` and `login`) that use the shared site-auth helper now correctly wrap their JSON output in an array, making them compatible with agent workflows expecting structured rows.
- The `antigravity` adapter no longer incorrectly registers itself as an installable agent skill.

### Contributors
[@ankitranjan7](https://github.com/ankitranjan7) | [@beubax](https://github.com/beubax) | [@ngaurav](https://github.com/ngaurav) | [@rishabhraj36](https://github.com/rishabhraj36)

## [0.2.5](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.4...webcmd-v0.2.5) (2026-07-10)

### Improvements
- Added new commands for plugin discovery and management. Use `webcmd plugin search` to find new community plugins, and `webcmd plugin catalog` subcommands to manage the marketplace sources where `webcmd` searches.
- Documentation has been updated to explain the new plugin monorepo model, where community adapters can be promoted directly into the main repository. This makes them easier to discover and install.

### Adapters
- The BikeWale adapter has been promoted to the main repository as a community plugin.

## [0.2.4](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.3...webcmd-v0.2.4) (2026-07-10)

### Highlights
- Introduced a plugin marketplace for discovering and installing new adapters. Use the new `webcmd plugin search` command to find available plugins and `webcmd plugin catalog` to manage marketplace sources.

### Fixes
- Fixed failures to launch a browser session when the profile was locked or left in a stale state from a previous run.

### Adapters
- Hardened the `practo login` command to wait for manual sign-in to complete, and added a `--timeout` option.

## [0.2.3](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.2...webcmd-v0.2.3) (2026-07-09)

### Highlights
- Added four new e-commerce and booking adapters: Blinkit, Zepto, BigBasket, and Practo, enabling automated workflows for groceries, deliveries, and appointments.
- Hardened the District adapter's checkout command to prevent incorrect seat selection, ensuring payment flows are initiated with the exact items requested.

### Improvements
- Introduced a new plugin catalog to support community-developed commands, starting with the `skyscanner` plugin for flight searches.
- The adapter-author skill now provides a more interactive scaffolding experience by asking for user use cases before recommending and generating subsequent commands.
- Improved the release automation workflow to auto-generate more detailed release notes and update the `CHANGELOG.md` file.

### Fixes
None.

### Adapters
- **BigBasket**: Added the `bigbasket` adapter for online grocery shopping, with commands for `search`, `product`, `category`, `add-to-cart`, `cart`, and a review-only `checkout`.
- **Blinkit**: Added a new `blinkit` adapter for grocery delivery, with commands for the full buying path: `login`, `search`, `product`, `add-to-cart`, `cart`, `checkout`, and `place-order`.
- **District**: Hardened the `district checkout` command by adding two new guards. It now reconciles the selected seats with the requested seats to prevent auto-selection of extra tickets, and adds a final assertion on the review page to ensure order accuracy before payment.
- **Practo**: Added a comprehensive `practo` adapter for healthcare appointments. It supports doctor discovery (`search`, `profile`), slot booking (`slots`, `book-preview`, `book-confirm`), and appointment management (`appointments`, `appointment`, `cancel`).
- **Zepto**: Introduced the `zepto` adapter for quick commerce, including commands for `login`, `location`, `search`, `product`, `add-to-cart`, `cart`, `checkout`, and `place-order`.

### Contributors
- @ankitranjan7
- @beubax
- @ngaurav
- @rishabhraj36

### Reverts
None.

## [0.2.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.1...webcmd-v0.2.2) (2026-07-09)

### Highlights

- Bundled Webcmd skills are now much easier to add and refresh through `webcmd skills add` and `webcmd skills update`.
- Persistent-session commands gained a cleaner authoring model with `freshPage`, which keeps login/profile state while avoiding stale page state.
- District booking support moved from local-only adapters into the repo.

### Improvements

- Added `freshPage: true` for persistent site-session commands so adapter authors can start from a clean tab without throwing away cookies or profile state.
- Added bundled Webcmd skill installation and update flows for supported agents.
- Repaired the plugin-management e2e test by replacing a deleted test plugin repository with a live plugin repository.
- Refreshed README guidance around the current project positioning.

### Fixes

- Preserved `freshPage` in generated CLI manifests.
- Fixed District output validation so adapter columns such as `number`, `row`, `seat`, and `_score` are not silently dropped.
- Quoted sitemap author skill frontmatter for strict YAML parsers.
- Fixed Reddit popular HTML response handling.

### Adapters

- Promoted the District (`district.in`) movie and event booking adapters into `clis/district`.
- Added and hardened District flows for search, listings, showtimes, seats, checkout, locations, location switching, and auth status checks.
- Hardened District checkout with clean-start sessions, a login gate before seat selection, stale-session refresh, and payment-handoff behavior.
- Added the shared site-auth `openLogin(page)` hook for modal-based login flows such as District.

## [0.2.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.2.0...webcmd-v0.2.1) (2026-07-07)

### Highlights

- Browser profile routing became more forgiving for saved defaults while keeping explicit profile selections strict.
- Twitter adapter output and deletion workflows became more useful and reliable.
- Windows command shim handling was fixed for external CLI passthrough.

### Improvements

- Routed default browser profiles as preferred profiles instead of strict requirements.
- Stabilized headed browser e2e coverage and normalized Cloak profile path expectations.
- Refreshed README positioning, branding, social links, and agent-focused docs.

### Fixes

- Handled Windows `.cmd` shims for external command execution.
- Hardened tweet deletion against delayed page loading, stale menus, and runtime response wrappers.
- Removed the daemon port environment override in favor of the fixed daemon port behavior.

### Adapters

- Added quote and bookmark counts to Twitter timeline output.
- Hardened the Twitter tweet deletion flow.

## [0.2.0](https://github.com/agentrhq/webcmd/compare/webcmd-v0.1.2...webcmd-v0.2.0) (2026-07-03)

### Highlights

- Added the release-note helper library and Gemini-backed release-note generation flow.
- Ported upstream transport deadline handling into the Cloak runtime.
- Moved the repository toward English-first docs, skills, and release materials.

### Improvements

- Added reusable release-note helper utilities.
- Added Gemini release-note generation with workflow fallback behavior.
- Scaffolded Mintlify docs and release documentation.
- Rewrote the README for the Webcmd project direction.
- Added repository security documentation.

### Fixes

- Scoped release-note failures so release-please notes remain intact when enhanced generation cannot run.
- Addressed release-note review findings.
- Ported upstream transport deadlines to the Cloak runtime.
- Preserved skill guidance during translation.
- Synced the npm lockfile peer dependency.
- Removed stale deleted-adapter references from docs and tests.

### Adapters

- Cleaned up the adapter catalog by removing Chinese-first built-in adapters.
- Removed references and tests for adapters that had already been deleted.

## [0.1.2](https://github.com/agentrhq/webcmd/compare/webcmd-v0.1.1...webcmd-v0.1.2) (2026-07-03)

### Highlights

- Focused patch release for making the npm package install and execute correctly.

### Improvements

- Relaxed the doctor runtime version warning so compatible runtimes are not reported too aggressively.

### Fixes

- Included the executable in the npm package.
- Parsed `npm pack` JSON correctly even when lifecycle output is present.
- Relaxed the doctor runtime version warning.

## [0.1.1](https://github.com/agentrhq/webcmd/compare/webcmd-v0.1.0...webcmd-v0.1.1) (2026-07-03)

### Highlights

- Published the next installable npm version after the initial package release.

### Fixes

- Released the next publishable npm version.

## 0.1.0 (2026-07-03)

### Highlights

- Initial Webcmd release.
- Introduced a TypeScript/JavaScript toolkit for turning websites, browser sessions, desktop apps, APIs, and local tools into deterministic CLI commands.

### Improvements

- Established the core CLI runtime.
- Added the command registry and manifest foundation.
- Introduced the adapter/plugin architecture and authoring workflow.
- Added the Cloak-backed browser automation layer for inspecting pages, executing browser actions, capturing context, and exposing stable command surfaces.

### Adapters

- Introduced the adapter foundation for building repeatable command surfaces over target sites, apps, APIs, and tools.
