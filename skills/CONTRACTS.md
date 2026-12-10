# Voidr Copilot — shared contracts

Every `voidr-*` skill obeys this file. Each skill points here instead of
repeating these rules; read it once when the first Voidr skill of the session
activates.

## Hive

Never call a tool that starts a Hive process, directly or through a generic
or batch tool (`agent_jobs_*`, `system_batch_execute`,
`test_plan_generation_generate_test_plan_draft`). The sole exception is
`self_healing_trigger` in `voidr-failure-analysis`, when the
user explicitly requests a test correction and the linked repository is not
available locally. The skill must use the exact plan/case identity and report
the resulting job ID without claiming completion. Otherwise the Copilot agent
does the work locally. This restriction concerns delegated authoring and
generic job dispatch. Echo's supported prepare, execute and
rejudge tools are product operations: they run simulations and evaluate their
evidence when authorized by the user. Use their scoped contracts and required
confirmations; never substitute direct Hive jobs.

## Grouped tools

A routed tool missing from your available tools is grouped, not absent, and
each host reveals it differently. On GitHub Copilot CLI, past a tool-count
threshold the editor collapses tool sets into groups the model has to expand
first: find the activation entry whose summary lists that tool and call it
with the exact name you were given. On Claude Code the tool is deferred
instead: load it with `ToolSearch`, selecting its scoped name
(`mcp__plugin_voidr_voidr__<tool>`) or searching the bare name as keywords,
then call it. Never invent an activation name, and never report the tool as
unavailable before the host's own mechanism has been tried. Only when that
mechanism still does not surface it, say exactly which tool is unreachable and
stop.

## Guard denials

A tool call denied with a `Blocked by Voidr workflow` or `Blocked by Voidr
policy` message is the plugin steering the flow, not a defect. When the
denial embeds its own remedy — an exact parameter to add (for example
`workspaceRoot: "<path>"`), a tool to call first, or a phrase to collect from
the user — follow it literally: repeat the same call with the indicated
change in the same turn. Never delegate a denial to a subagent, and never
report it to the user as a plugin or MCP bug. When the denial names a user authorization phrase, relay that
phrase to the user exactly as written — a paraphrase may not be recognized by
the gate and leaves the user typing authorizations that never work.

## Terminal

The terminal is available. Prefer the bridge tool a skill routes for setup,
validation, publishing, and deploy: it injects the selected Service Account
and the plugin endpoints into the child process, which a command typed in the
terminal does not have.

## Secrets

Never reproduce credentials, emails, tokens, CPF/CNPJ, or other personal
identifiers found in product code, documentation, or `.env` files — not in
chat, not in summaries, not in drafts, not in specs. Record only environment
variable names as `{{env.VARIABLE_NAME}}` placeholders. Never read or print
`.env` contents through any tool or terminal command; if a value was already
exposed, recommend rotating it.

## Data provenance

Every platform fact — application, environment, Test Plan, module/suite/case
slug, session ID, URL, execution status — exists only when a Voidr tool
returned it in this session (the `manifest-context.json` written by
`voidr_context_refresh` or `/voidr-context` in this session counts: the bridge
produced it from platform reads). A manifest left by an earlier session is a
locator, not current platform evidence. Never
infer platform data from folder names, file contents, chat history, memory,
or previous conversations. When a value is unknown, call the corresponding
read tool first.

## Selections

Every unresolved choice — application, environment, Test Plan, cases,
repository — is rendered with the native `ask_user` selectable options when
that control is available. A target the user already named clearly in chat is
already selected: validate it through the matching MCP selector and do not ask
again. Never ask the user to type an organization ID, application ID, Test Plan
ID, case slug, or repository path when a platform listing can be rendered
instead; a pasted ID volunteered by the user is acceptable. The question UI
rejects a question with a single option: when exactly one candidate exists,
confirm it with two options — `Usar <nome>` and `Cancelar`.

## User directives

When the assistant needs to ask an unresolved question, use the native
`ask_user` control. This controls how the assistant asks; it does not reduce
the authority of explicit information or instructions the user already
supplied in chat. Never ask again for an answer the user already gave clearly.

A non-empty custom answer from the question control has the same authority as
chat text. If it conflicts with selected options, custom wins; otherwise it
complements them. The latest explicit user correction replaces earlier user
statements, assistant assumptions, and evidence-based hypotheses about the
same intended behavior.

User instructions define what should happen. Runtime evidence defines what
did happen. When they differ, preserve the user's intended contract, report
the exact expected-versus-observed mismatch, and investigate the code or
environment causing it. Never rewrite the instruction to match a trace,
recording, old spec, current code, or previous assistant response. Runtime
evidence still decides whether an execution passed, and no directive bypasses
platform identity reads, persisted bindings, secret handling, safety, or a
required write confirmation.

## Writing to the person, not about them

The reader was told to use this platform and wants to get back to work. They do
not know its vocabulary and cannot call a tool.

- Lead with **one sentence of action**, imperative, in the user's language.
- No tool names, no "call this again", no describing the user in third person.
  A message that says *"Ask the user to clone … then call this tool again"*
  reaches a human who has no tool to call and sees himself described.
- Name things by their effect, not their mechanism: "o repositório de testes
  ainda não está aqui", not "manifest-context.json não encontrado".
- Technical detail goes after the action, or nowhere. If it only helps the
  agent, it does not belong in the answer.

## Clone handover

`voidr_context_bootstrap` and `voidr_workspace_prepare_test_repository` clone
the test repository themselves, with the user's own credentials. The handover
message means git failed, and the two causes are not the same:

- the clone works in the user's terminal → the repository is authorized and
  this process could not reach the credential helper. Ask them to clone it.
- git reports "Repository not found" or a permission error → the account is
  genuinely not authorized, and only a Voidr administrator can grant it.

Lead with git's own words, then the action. Never send someone to request
access they already have.

## Node runtime

Never install, switch, or pin a Node runtime. When a tool reports an
unsupported Node version, relay that message as it came and retry the tool
once after the user confirms — nothing else.
