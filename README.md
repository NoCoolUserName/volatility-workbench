# Volatility Workbench

*24,343 lines of code*

*Latest measured macOS ARM64 prerelease 0.1.5: Volatility Workbench.app, 1.35 GB; Volatility-Workbench-macos-arm64.zip, 1.12 GB. Built from 4efdd5b279b2623d5a281fc3b33bdd8892edc083, measured 2026-11-16; excludes symlink aliases and private evidence, case state and caches.*

An experimental local application for exploring existing memory acquisitions with
[volatility-mcp](https://github.com/NoCoolUserName/volatility-mcp). It provides saved
cases, sequential report operations, parallel independent plugin batches,
resumable case conversations, versioned reports,
saved evidence and citations, coverage views, and a searchable plugin catalog.
Use the native macOS application or the same interface in a browser. The optional
[Colossal Cave Adventure Easter egg](docs/ADVENTURE.md) has a separate license and game-data
provenance review for both the 1977 and 1995 editions.

Workbench provides the interface. The separate core handles forensic execution,
integrity checks, saved-result reuse, artifact inspection, queries, citations, and
coverage.

Workbench [0.1.5](docs/RELEASE_0.1.5.md) adds Linux Keyring integration and includes
parallel plugin execution improvements and the core-updater authentication fix.
It retains MCP 0.1.4 and CryptoMem 0.5.0, with fourteen Model Context Protocol (MCP)
tools confirmed by release validation. Keyring supports Linux Intel64 and selected
user/logon/asymmetric payloads with matching kernel symbols; it is eligible for
authorized automatic investigations and report suggestions without a separate
extraction prompt. Real Linux-image key recovery remains unvalidated; checks use
synthetic fixtures. It does not guarantee volume decryption or recovery of every
key type.

CryptoMem retains opt-in English BIP-39, Bitcoin WIF/xprv/tprv and explicitly ambiguous transaction-ID candidates. Secrets remain masked in ordinary outputs; complete extraction is explicit and local-only. Existing address defaults and three OS adapters remain. Exact captured-kernel symbols are required; real-memory Linux/macOS validation remains outstanding.

The earlier [0.1.4 release](docs/RELEASE_0.1.4.md) added selective red/green
AI determination support in Executive summaries and a curated theme catalog.

Original project code is available under MIT and the Volatility Software License 1.0. Integrated Volatility distributions follow VSL's source and notice requirements; see [LICENSING.md](LICENSING.md) for the component map and release steps.

## How the pieces fit together

```mermaid
flowchart TD
    WB["Workbench app<br/>The interface you use"]
    CLIENT["Another MCP client<br/>such as Codex"]
    CORE["volatility-mcp · the core server<br/>Lists plugins, validates requests, queues jobs and saves results"]
    VOL["Volatility 3 · the analyzer<br/>Opens the memory image and runs the selected plugin"]
    NATIVE["Official Volatility plugins<br/>PsList, DllList and others"]
    XP["XP networking plugin<br/>Supplied by volatility-mcp"]
    EXTRA["Plugins from separate projects<br/>CryptoMem, Linux Keyring, pypykatz, EVTXLog"]

    WB -->|"uses the core included in the app"| CORE
    CLIENT -->|"connects to an MCP server"| CORE
    CORE -->|"calls the configured copy of Volatility 3"| VOL
    VOL -->|"runs"| NATIVE
    VOL -->|"runs when enabled"| XP
    VOL -->|"runs when installed"| EXTRA
```

Choose **CryptoMem for Windows** in Workbench and the request reaches the core.
The core asks Volatility 3 to run `windows.cryptomem.CryptoMem` against the memory
image, saves the result, and makes it available to Workbench for display. An MCP
client can request the same analysis through the core's `run_plugin` tool.
**MCP** is the communication protocol clients use to call the server's tools.
CryptoMem is one plugin project with three commands for Windows, Linux and macOS.
The catalog counts those commands individually.

Workbench uses the configured copy of Volatility 3 for each run. Its location
determines which installed plugins are available.

| Analyzer choice | Where its plugins come from |
| --- | --- |
| **Bundled analyzer** | The macOS app includes Volatility 3 and its official plugins, plus XP networking, CryptoMem, Linux Keyring, pypykatz and EVTXLog. The build places them in the app's runtime, ready for discovery. |
| **Workbench-managed analyzer** | **Settings → Install optional community profile** creates a separate writable runtime, installs the pinned optional plugins, checks discovery and activates it after validation. |
| **External analyzer** | Workbench uses an existing Volatility 3 installation you configure. Its installed plugins appear in the catalog. Use the core's explicit `plugins-install` command to add the supported community profile to that environment. |

A **Python environment** contains an interpreter and its installed packages.
A **virtual environment** (`venv`) gives a Python installation its own packages,
so separate analyzer environments can have different plugin lists. A **pin**
records the exact package version or source revision selected for a build.
Workbench records pins for the core and plugin sources to make builds reproducible.

The standalone MCP package includes the optional community inventory and installer.
CryptoMem becomes available when installed in its configured analyzer. The native
Workbench app already carries CryptoMem in its bundled analyzer. See
[bundle contents](packaging/README.md#bundled-plugin-scope) and
[plugin installation](docs/SETTINGS_AND_SYMBOLS.md).

## Implemented workflow

- Register existing images by physical path, folder browser or macOS file picker.
  Images stay in place. Unrelated images get separate cases; explicitly related
  captures can share a case even when they live in different folders. Each case's
  MCP server can access only its selected files.
- Check readiness, generate a report, ask follow-up questions, and create a new
  report revision. Report operations run sequentially with progress, Stop, cancellation and
  interrupted-work recovery. A successful readiness check allows analysis to be attempted;
  it does not establish a clean result or guarantee matching symbols.
- Reopen saved cases and conversations. Explore report sections, source artifacts,
  checked citations, coverage, and activity/failures. The displayed report revision
  stays visibly selected. Refreshing saved views does not start new analysis.
- Set **Plugin concurrency** in Settings (1–64) for explicit independent core
  plugin batches. The selected case shows queued/running jobs and cancellation;
  report requests retain their existing order. Completed saved evidence remains
  available for follow-ups and reports.
- Inspect **Plugins used in this report** for the selected revision's saved
  execution inventory: exact plugin names, arguments, outcomes and run/call IDs.
  Reused outputs and requests without a recorded execution are distinguished.
  New portable reports include the same mechanical inventory; historical bundles
  are read without rewriting them. Missing legacy metadata stays explicit.
- Keep sealed report versions immutable. New revisions record available model,
  reasoning-effort and generation-turn token provenance; historical unknowns stay
  explicit. Optional decorative coins are stable per image. Hide retains files;
  explicit Delete removes only the selected eligible report bundle, preserving
  source evidence, shared results and history.
- Inspect the configured analyzer's plugin names, descriptions, versions, source
  attribution, compatibility notes and import failures. Search and filter by OS
  and source without starting an investigation.
- Use Settings for explicit AI connections, registered evidence locations, idle-only
  community-plugin maintenance, bounded symbol downloads and exact-identity local
  symbol imports. Existing case roots cannot be moved through a settings save.
- Open the case's **Console / VolShell** for manual Python commands, reviewable
  **AI command suggestions**, or **AI investigation** through the existing case
  agent. Suggestions remain inert until explicitly run. AI investigation uses
  saved evidence and the existing extraction approvals without creating a report
  revision; manual input pauses while it runs. The VolShell bezel button connects
  or disconnects the local interpreter, with its light reflecting confirmed
  connection state. See [VolShell modes and limits](docs/LOCAL_UI.md).

See [the local workflow](docs/LOCAL_UI.md), [Settings and symbols](docs/SETTINGS_AND_SYMBOLS.md),
and [ownership and recovery](docs/SEPARATION.md).

## Native macOS application

The tested distribution targets Apple silicon and macOS 13 or later. It opens a
decorated system WebKit window with native menus, Settings, saved geometry and a
Dock icon. Closing hides the window while work continues; reopening restores it.
Quit asks before cancelling active work. Separate relocatable Python application
and analyzer runtimes mean the installed app needs no source checkout, Homebrew,
development environment or shell startup file.

Download the [Workbench 0.1.5 macOS ARM64 prerelease](https://github.com/NoCoolUserName/volatility-workbench/releases/tag/v0.1.5)
and its `Volatility-Workbench-macos-arm64.zip` asset. Verify the archive against
the release's `SHA256SUMS`, then extract it to access `Volatility Workbench.app`.
This published app is ad-hoc signed, without Developer ID signing or Apple
notarization; downloaded-app Gatekeeper acceptance remains unvalidated. See
[native setup and limits](docs/MACOS_APP.md) and the installation/rollback guidance
below before replacing an existing app.

Build from a clean, configured checkout with Python 3.12+ and Apple's command-line
tools. Building the updated source requires a local full MCP wheel matching
the new source pin; the checked-in distribution profile still records the historical
0.1.5 wheel. See [wheel requirements](packaging/README.md):

```sh
python3 scripts/build_macos.py --core-wheel /path/to/volatility_mcp-0.1.4-py3-none-any.whl --cache /tmp/workbench-build-cache --output dist/macos
python3 scripts/validate_macos.py 'dist/macos/Volatility Workbench.app'
python3 scripts/install_macos.py 'dist/macos/Volatility Workbench.app' --desktop-launcher
open "$HOME/Applications/Volatility Workbench.app"
```

Quit only while idle before replacement. The installer refuses a running target
and retains the old app and Desktop launcher in timestamped rollback storage.
Configuration, evidence and case state remain outside the replaced bundle. The
optional Desktop launcher is a native `.app` and opens no Terminal window.
An established external analyzer and existing case roots can be reused intact.

See [build/install/rollback](packaging/README.md), [native behavior and limits](docs/MACOS_APP.md),
and [release auditing and signing](docs/MACOS_RELEASE.md). Local builds are ad-hoc
signed unless an explicit release identity is supplied. Credentialed Developer ID,
notarization and downloaded-app Gatekeeper acceptance remain unvalidated.

## Browser / CLI setup

Use Python 3.12+ and Git. Set up official Volatility separately following
[core setup](https://github.com/NoCoolUserName/volatility-mcp#quick-start-1-use-the-mcp-server),
or keep an existing configured analyzer. Clone only Workbench:

```sh
git clone https://github.com/NoCoolUserName/volatility-workbench.git
cd volatility-workbench
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.lock.txt
.venv/bin/python scripts/install_core_pin.py
.venv/bin/python -m pip install .
.venv/bin/python -m volatility_mcp setup --help
.venv/bin/volatility-workbench --config /absolute/path/to/config.json --state-dir /absolute/path/to/private/workbench
```

The console entry point and `python -m volatility_workbench` work outside the
checkout after installation. Assets and templates ship in the wheel. macOS browser
launch uses the system default browser; `--no-open` prints the private launch URL
without opening it. Desktop dependencies are optional for browser/CLI use.

Reuse the established private config and state directory to reopen existing cases.
Without `--state-dir`, state defaults to `<configured output_root>/workbench`.
Keep configuration, evidence, histories, outputs and environments out of Git.
Before moving existing roots, back up and update their mutable path metadata;
launching does not create aliases or rewrite sealed historical records.

## AI connections and data

Codex is the default and reuses its existing supported sign-in. A separate,
experimental compatible chat/tool API adapter accepts an explicitly configured
endpoint/model after a synthetic tool-capability check. Provider changes for an
idle case are explicit and preserve earlier sessions. New API secrets can use
macOS Keychain or session-only storage. Workbench does not mirror another chat's
model selection or provide a Codex model/effort picker.

Images remain local. Questions, image metadata and selected evidence excerpts may
reach the chosen AI service. This is a local, single-user application; same-user
plugin subprocesses are not a malware sandbox. Recovered content is untrusted and
must never be executed. Reports require human review. See [AI connections](docs/AI_PROVIDERS.md)
and [security](SECURITY.md).

## Pinned core and plugins

The current source pins MCP 0.1.4 at `d3f3ee6452f9c0d435e9f035767b5e212ecfb616`, API revision 1.
`core-dependency.json`, `pyproject.toml` and `requirements.lock.txt` agree on this
immutable commit. It fixes a job-status polling race that could briefly report a
completed job as interrupted with no result in that response. Saved successful
results remain intact. `pip install .` declares the dependency; run
`scripts/install_core_pin.py` as shown above to force-reinstall a same-version
core update when needed and verify the installed `direct_url.json` commit.
Checking package version 0.1.4 alone does not establish the source revision.

The retained published Workbench 0.1.5 macOS binary uses the historical MCP pin
`128625bc2ee8850f76ba257e0ffe80dccbbef95d` and does **not** contain this polling fix.
This source-only update does not patch installed apps; the binary, release tag,
checksums and measured sizes above remain unchanged until the next planned release.
On 0.1.5, poll the same job again or inspect saved history/evidence before
resubmitting analysis. Updating core changes execution reuse identity: older saved
results remain readable, but equivalent new requests may execute again.

The public bundle includes Linux Keyring and CryptoMem alongside the native and previously bundled
plugins. The configured analyzer may include additional optional community
plugins. Exact counts are measured during validation; discovery does not
establish image compatibility.

Core's single opt-in community inventory includes PteMalfind/Ptenum, ImgMalfind,
Prefetch, AnyDesk, EVTXLog, Browser History Extractor and KeePass, plus CobaltStrike,
RichHeader, ZoneID3, PteResolve, PasswordManager and SSHKeys. The six recent additions
are forced offline. PasswordManager is eligible for automatic investigation when relevant to the authorized
case scope and needs an observed browser PID. SSHKeys remains manual-only, excluded
from automatic flows, and needs a Linux PID and one suspected `sshenc` address.
No installed command is silently removed.

The runtime batch adds a BitLocker AES-schedule candidate scanner, ten Go commands
and twelve Python commands through that same core inventory. All 23 require manual
selection and run offline. They have bounded process/address/layout requirements:
Python currently requires the explicitly verified pinned CPython 3.8 research
layout; Go version gates are not an accuracy matrix; AES candidates do not establish
BitLocker key roles or cipher modes. See the
[core runtime-addon checks and limitations](https://github.com/NoCoolUserName/volatility-mcp/blob/main/docs/RUNTIME_ADDONS.md).

The bundled [CryptoMem plugin](https://github.com/NoCoolUserName/volatility3-cryptomem)
scans one selected Windows, Linux x86-64 or experimental legacy Intel64 Mac process for Bitcoin, Ethereum-style,
XRP classic and Monero address candidates and bounded payment requests. Find
`windows.cryptomem.CryptoMem`, `linux.cryptomem.CryptoMem` or
`mac.cryptomem.CryptoMem` in Plugins and supply a
process PID (not a Linux thread ID). It runs offline through the shared core, preserves
process/virtual-offset provenance, and remains manual-only. Address validation
does not establish wallet ownership; real-memory recovery is still unvalidated.
Existing external analyzers receive it through the same explicit plugin installer.
See [CryptoMem capabilities and limits](https://github.com/NoCoolUserName/volatility-mcp/blob/main/docs/CRYPTOMEM.md).
CryptoMem 0.5.0 retains `--currency xmr` (also included by `all`) for standard,
subaddress and integrated Monero address candidates with encoding/checksum
validation. Monero wallet/curve validity, Monero keys/seeds and Monero payment-URI
interpretation are outside its scope. Linux symbols must
match the captured kernel exactly. Core's explicit symbol installer can provision
the pinned 10,255-table x86-64 collection into the shared offline store; see
[package setup](docs/MACOS_APP.md). Other Linux architectures remain unsupported
until tested. The Mac adapter requires exact Darwin kernel symbols; the legacy
Mac pack is not universal coverage. Nested submaps fail as incomplete, including
ordinary shared-region submaps. Apple silicon/Intel32 Mac captures and modern
macOS are unsupported; real-memory Mac validation remains outstanding. Running
this ARM64 app is distinct from analyzing an ARM64 capture. Workbench 0.1.5
exposes fourteen MCP tools, as confirmed by release validation.

Redistribution restrictions keep selected upstream sources out of the public app;
install them explicitly through idle Settings maintenance or core's installer:

```sh
.venv/bin/python -m volatility_mcp plugins-install --config /absolute/path/to/config.json
```

Refresh Plugins afterwards; restart idle clients that retain an older catalog.
See [core's profile, source attribution, licenses and limitations](https://github.com/NoCoolUserName/volatility-mcp/blob/main/docs/COMMUNITY_PLUGINS.md).
The UI and help text use decimal KB/MB; a 4,096-byte page is 4.096 KB. This conversion
does not change binary page arithmetic, scan/read/output limits or upstream files.

## Development and validation

For shared-code development, keep the repositories alongside each other and install
both editable into Workbench's environment:

```sh
.venv/bin/python -m pip install -r requirements.lock.txt
.venv/bin/python scripts/install_core_pin.py
.venv/bin/python -m pip install --no-deps -e ../volatility-mcp -e .
```

Run focused checks for changed behavior during development. Before release, run
`scripts/package_smoke.py` once on the final change: it builds and installs isolated
wheels, checks dependencies, assets, HTTP startup and both MCP protocol modes, then
runs the full Workbench suite against installed packages outside the checkout.
Browser scripts under `scripts/check_*_browser.cjs` use synthetic data and Playwright
as a validation-only dependency; `check_themes_browser.cjs` checks all 18 skins under
the production content-security policy. `check_theme_persistence_browser.cjs` checks
restart/port changes, shared preferences, migration and save races;
`check_volshell_browser.cjs` checks the VolShell connection toggle and confirmed-disconnect lifecycle.
Normal application use needs no Playwright.
CI retains Python 3.12 and 3.13 compatibility checks.

[UI validation](docs/UI_VALIDATION.md), [packaging validation](packaging/VALIDATION.md),
and [the roadmap](docs/ROADMAP.md) distinguish actual checks from remaining work.
No private case is a test fixture. Synthetic checks establish application contracts,
not broad forensic accuracy. Remaining gaps include a clean-account/second-Mac
acceptance run, independent multi-OS accuracy evidence, wider symbol/plugin
compatibility, interruption/storage limits, broader accessibility testing and
credentialed release acceptance. Intel/Windows distributions and polished report
exports remain future work. [Plugin concurrency and core job controls](docs/LOCAL_UI.md#plugin-concurrency)
are implemented; the existing case agent can submit independent plugin batches,
inspect terminal results and use saved evidence for follow-ups. **Versioned Quick
triage and compatibility sweep profiles/buttons remain proposals and are not
implemented.**

The weekly/manual core updater proposes eligible stable `v0.1.x` API-1 updates in a
PR; startup never updates or merges automatically. Review and validate each new pin.
Both release selection and proposal recreation use the existing Actions token,
scoped to those steps; candidate validation retains read-only permissions. For a
local API run, set `GH_TOKEN`; `--fixture` remains offline and needs no token.
Missing credentials or API rate limits fail the run without an unauthenticated
fallback or automatic retries. Rate-limit errors report available retry/reset
headers; retry after the limit clears.
To roll back, restore a tested app/environment while idle and keep the same private
data roots. Existing evidence and sealed reports are not regenerated by an upgrade.
