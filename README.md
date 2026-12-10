# Voidr Testing plugin for DSH, GitHub Copilot CLI, and Claude Code

One plugin, three hosts. The policy and workflow contracts are shared. DSH
loads its authoring skills and enforcement through the runtime adapter;
Copilot and Claude share the MCP bridge, manifests, and gate hooks. See
[Host support](#host-support).

This plugin guides a developer from “I want to develop tests in Voidr” through:

1. creating or selecting a Test Plan;
2. selecting and confirming the planning inputs before generating a draft;
3. selecting or bootstrapping one test repository;
4. implementing and validating Playwright cases;
5. requiring a clean checkout at a commit already pushed to the remote;
6. deploying that exact commit as an immutable release after confirmation;
7. verifying `latest` and platform sync independently;
8. creating an execution after a second confirmation;
9. analyzing a failed execution from ClickHouse-backed Playwright evidence.

It also exposes the authenticated Voidr Echo report workflow. Ask for a daily,
weekly, monthly, or custom-period Echo monitoring report; the plugin resolves
the application and complete civil-day range, presents the exact delivery for
confirmation, then generates and emails the report to the signed-in member.
The server deliberately accepts no arbitrary recipient address.

Version `0.2.27` also exposes the Echo defect investigation and review tools
through the shared MCP bridge used by Copilot and Claude. The flow reads
official sessions, transcripts and frozen judge evidence, compares existing
defects, and submits one grounded behavior through the server's validation
and grouping rules. See [Echo defect routing](docs/mcp-tool-routing.md#echo-defect-investigations).
These tools retain Voidr-only authorization on the server. Publishing the
plugin does not grant customer users access or change their account scopes.
Bulk backfill and retest dispatch are not added to this surface.

Existing installations must update from their configured marketplace or
checkout, then reload the host/MCP connection. A local checkout change does
not update another user's installed plugin. MCP initialization reports the
installed package version; `0.2.28` includes the simulation workflow and these tools;
the available tools should include `echo_begin_defect_investigation` and
`echo_commit_defect_investigation`. DSH uses its existing Assistant Runtime
MCP scope and keeps its member visibility and server authorization rules.

The current build uses Voidr production for browser authentication, application
discovery, Test Plans, repository provisioning, deploy, and execution. Service
Accounts use the standard production store at
`~/.voidr/service-accounts.json`, shared with the Playwright framework. It does
not call `npx voidr login` and never returns a client secret to Copilot.
`/voidr-setup` opens the official Voidr connect page, which persists the local
callback state before starting Auth0 and asks the user to choose an organization
when necessary. The temporary user token is kept only in the local Node process
and discarded after the account is created and validated.

To run an already-automated plan without the development workflow, invoke
`/copilot:voidr-execute` on Copilot, or `/voidr:voidr-execute`
on Claude Code.

To generate an Echo report explicitly, invoke `/copilot:voidr-echo-report` on
Copilot, or `/voidr:voidr-echo-report` on Claude Code.

## Echo simulation workflow

Version `0.2.28` adds `voidr-echo-simulate` to create journeys, run persona simulations and inspect
judge evidence without a test repository.

The shared MCP bridge supports journey authoring, publication, data assignment,
execution preparation and judge-result retrieval. See the [external-harness
walkthrough](docs/echo-simulation-workflow.md) for the complete sequence and adapter limits.

## Host support

| | DSH | GitHub Copilot CLI | Claude Code |
|---|---|---|---|
| Plugin name | `voidr-agent-plugin-dsh` | `copilot` | `voidr` |
| Entry point | `adapters/dsh/index.mjs` | `plugin.json` | `.claude-plugin/plugin.json` |
| Skills | `adapters/dsh/skills/` | `skills/` | `skills/` |
| MCP | Assistant Runtime scope | `.mcp.json` | `mcp/claude.json` |
| Skill call | native `skill` tool | `/copilot:voidr-setup` | `/voidr:voidr-setup` |

Copilot and Claude share `skills/`, `scripts/`, `policy/`, and `templates/`.
`scripts/lib/host.mjs` detects the host from the hook payload
(Claude stamps `hook_event_name`; Copilot does not) and serializes each hook's
output in that host's dialect. Set `VOIDR_PLUGIN_HOST=claude|copilot` to force
it.

Three host differences are worth knowing when changing hook code:

- Claude's `UserPromptSubmit` **cannot rewrite the prompt**. The routing note
  from `prompt-router.mjs` is delivered as `additionalContext` instead of being
  appended to the transformed prompt.
- Claude's `Stop` decision is read at the **top level** of the hook output, not
  inside `hookSpecificOutput`, and it hands the hook `last_assistant_message`
  directly — so the execution-link gate never parses a transcript there.
- Claude scopes plugin MCP tools as
  `mcp__plugin_voidr_voidr__<tool>`. `canonicalToolName` strips that prefix, so
  the policy allowlist and every gate keep matching. Breaking that resolution
  silently opens every gate — `tests/claude-host.test.mjs` covers it.

DSH registers three runtime skills from this repository: `voidr-spec` owns
journey-spec authoring, `voidr-journeys` owns journey and AAA-scenario creation,
and `voidr-automate` owns repository test implementation. The adapter rejects
the Service tools that previously delegated these actions to Hive or to a
Service-side LLM. Reads and deterministic Test Plan writes remain available.

`npm run validate` checks both manifest-based hosts and the shared policy;
the DSH adapter and skill contracts are covered by the test suite.

## Codex (manual integration)

Codex can load the shared Voidr skills from the repository marketplace. The
local MCP bridge must be registered separately, and Codex does not run the
Copilot/Claude lifecycle hooks. Do not assume their workflow gates are active
in Codex. This path requires Node.js 22 or newer and the Codex CLI.

Run once in a terminal:

```sh
git clone https://github.com/voidrco/voidr-plugin.git "$HOME/voidr-plugin"
codex plugin marketplace add "$HOME/voidr-plugin"
codex plugin add voidr@voidrco
codex mcp add voidr --env NODE_USE_ENV_PROXY=1 \
  --env VOIDR_MCP_ORIGIN=https://platform.voidr.co \
  -- node "$HOME/voidr-plugin/scripts/voidr-mcp-bridge.mjs"
codex mcp get voidr
```

Start `codex` from the repository where you want to work. In the Codex chat,
invoke `$voidr:voidr-connect`; it checks the selected local Service Account and
opens the official Voidr browser login if none is available. Do not run
`npx voidr login` or paste credentials into the chat.

## Cursor and Devin (direct MCP connection)

Cursor and Devin are not packaged plugin hosts in this repository. The
**Apps & Extensões** panel in Voidr Platform offers a separate direct MCP
connection with a role-scoped Service Account:

- Cursor: generate the configuration in the panel and save it as
  `.cursor/mcp.json` in the project. Cursor also supports
  `~/.cursor/mcp.json` for a user-wide connection.
- Devin: in **Customize → MCPs → Add custom MCP**, select HTTP and enter the
  URL and `Authorization` header generated in the panel.

These connections provide the remote Voidr MCP tools. They do not install the
plugin skills, local bridge, or lifecycle hooks. Cloning this repository is
not part of either direct MCP setup.

## Local development

```sh
npm run check
```

On GitHub Copilot CLI:

```sh
copilot plugin marketplace add "$PWD"    # a bare "." is rejected: pass a path
copilot plugin install copilot@voidrco
copilot plugin list
copilot mcp get voidr --json
```

On Claude Code, test without installing anything — the plugin loads for that
session only:

```sh
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
cd /path/to/a/scratch/project
claude --plugin-dir /path/to/voidr-plugin
```

Skills appear as `/voidr:voidr-<name>` and MCP tools as
`mcp__plugin_voidr_voidr__<tool>`.

To install it for real:

```sh
claude plugin marketplace add "$PWD"     # a bare "." is rejected: pass a path
claude plugin install voidr@voidrco      # --scope project limits it to one repo
claude plugin enable voidr@voidrco       # it installs disabled
claude plugin list                       # must read: enabled
```

The plugin is named **`voidr`** here and **`copilot`** on Copilot CLI, so
`voidr@voidrco` is the Claude form and `copilot@voidrco` the Copilot one —
using the other host's name fails with "not found in marketplace".

Prefer `--scope project`, or `--plugin-dir`, over a user-scoped install while
developing. A clean session is untouched — every workflow gate checks
`workflowActive` first — but the prompt hook arms that flag from wording alone,
and `isDevTestFlowPrompt` matches ordinary requests like "escreve os testes
dessa funcionalidade" with no mention of Voidr. Once armed,
`enforcePreSelectionWriteGate` denies every file write until a Voidr test
repository is selected, which is correct inside the workflow and surprising in
an unrelated repo. `/plugin` disables it again without uninstalling.

After every `copilot plugin install`, reload every open VS Code window
(`Developer: Reload Window`). The MCP bridge and the prompt hook keep
running with the previously loaded code until the window reloads, and a
stale prompt hook silently drops typed gate messages such as
`Aprovo este Test Plan`. The write-denial message reports when the prompt
hook last saw a user message; `never` or a stale age means the window
needs a reload, and the approval can still be collected through an
`ask_user` free-text field.

This build uses these production endpoints through the plugin MCP process:

- platform:
  `https://platform.voidr.co`;
- browser authentication callback:
  `https://platform.voidr.co/auth/cli-connect`;
- API:
  `https://api.voidr.co/v1`;
- MCP:
  `https://api.voidr.co/v1/mcp`.

Start Copilot from the workspace containing the relevant product and test
repositories. Open the product repository itself as the workspace folder
whenever possible: on a parent folder holding many checkouts, feature
inference has to inspect repositories one call at a time, and the tool
reports `repositoriesNotInspected` when the feature repository was not among
the ones it covered.

## Required VS Code setting: disable virtual tools

In VS Code, Copilot Chat groups tools into "virtual tools" once the total
tool count crosses `github.copilot.chat.virtualTools.threshold` (default and
maximum `128`, counting every built-in tool, extension tool, and MCP server
in the window). Past that threshold the model no longer sees the individual
tools: it sees groups it must activate by name, and the ones it fails to
activate are invisible. Observed effect on this plugin: only 26 of its 52
tools reached the model, `file_embeddings_search_documents` and
`voidr_smoke_build` among the missing, so documentation assimilation was
skipped and the local smoke run fell back to a terminal command.

The plugin cannot set this — it is a client-side user setting. Add it to
`settings.json`:

```json
"github.copilot.chat.virtualTools.threshold": 0
```

Zero disables grouping entirely, so every allowlisted tool stays visible.
The alternative is keeping the window's total tool count under the
threshold by disabling unrelated MCP servers and extension tools.

## Full control flow

Say:

> Quero desenvolver testes na Voidr.

The first question must always be whether the Test Plan is new or existing.
No `project.json` is used to infer that choice.

For a new Test Plan, application, product type, environment, feature, and base
URL are routing metadata—not sufficient test-design evidence. After collecting
them, the plugin asks what inputs should support the plan: product code,
documentation or requirements, business context supplied in chat, or a
combination. It summarizes the evidence and requires the exact confirmation
`Confirmar insumos do planejamento` before it may generate a draft. Persisting
the draft still requires the separate approval `Aprovo este Test Plan`. Both
phrases must be typed by the user in the normal chat input; `ask_user`
selections do not satisfy these runtime gates.

After platform validation finishes, a passing run can proceed directly; a
failing run is diagnosed and can proceed too. The plugin may save the work in a
local feature-branch commit, then promotes the exact candidate that produced
the completed validation verdict without rebuilding. It reports LIVE success
only when the platform read-back proves `latest` points to the same
`codebaseVersion`. Once LIVE is confirmed, a separate GitHub synchronization
tool is attempted. Its `PreToolUse` hook asks the user for permission: denial
keeps the commit local, while approval sends the exact validation-time source
patch to the Voidr Bot for branch, pull-request, and merge delivery. Git may
finish, wait for merge, conflict, or lack permission; none of those outcomes
rolls back or invalidates LIVE.
Legacy `voidr deploy-latest` and `npm run voidr:deploy` shell paths are denied.

## Authentication prerequisite

An existing Service Account can perform discovery under the legacy empty-scope
read-only behavior. It must explicitly have `write` scope for plan creation,
deployment-related synchronization, and execution creation. If it is absent
or read-only, the plugin stops before a mutation.

Never paste a Service Account secret into the chat. Provision or rotate it in
the Voidr platform, or run `/copilot voidr-setup` and complete the official
browser login.

`voidr_auth_status` reports the active `credentialStore` path and
`credentialProfile`. For an isolated first-access test, set
`VOIDR_CREDENTIAL_PROFILE=<name>` (which resolves to
`~/.voidr/service-accounts.<name>.json`) or point
`VOIDR_SERVICE_ACCOUNTS_PATH` at a dedicated file. Production installs must
keep the default store; `npm run validate` rejects a profile configured in
`.mcp.json`.

## Corporate networks (TLS inspection and proxies)

Corporate machines often route traffic through a proxy that re-signs TLS
certificates. Browsers trust the corporate CA through the operating system,
but Node.js ships its own CA bundle, so plugin requests to the Voidr API can
fail with errors such as `SELF_SIGNED_CERT_IN_CHAIN` while the browser login
itself works.

The MCP bridge mitigates this automatically: on startup it merges the
operating system's certificate store into the Node.js TLS defaults
(`tls.getCACertificates('system')`, available on Node 22.15+/24+). The bridge
logs the outcome to stderr as `voidr-mcp-bridge: system CA trust <status>`,
visible in the editor's MCP output channel.

If the runtime is too old for that API, export the corporate root CA to a
`.pem` file, set the `NODE_EXTRA_CA_CERTS` environment variable to its path,
and restart the editor. Node.js `fetch` also ignores the system proxy by
default; the bridge sets `NODE_USE_ENV_PROXY=1` so Node 24+ honors
`HTTPS_PROXY`/`NO_PROXY` when those are configured.

## Security

The local MCP bridge exposes an allowlist of Echo authoring, simulation,
reporting, application, Test Plan, execution, Playwright analytics, defect,
and governance-tag tools. A
`preToolUse` hook independently blocks direct, nested, and shell-based
attempts to dispatch Hive processes.

Failure analysis always links the exact platform execution used as evidence.
Confirmed defects persist that link in their description and execution
relation.

See [architecture](docs/architecture.md), [E2E strategy](docs/e2e-strategy.md),
and [authentication flow](docs/auth-roadmap.md).
