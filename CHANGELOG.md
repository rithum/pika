# Changelog

All notable changes to the Pika Framework will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.35.1] - 2026-11-05

### Fixed

- **Re-analyzing a session no longer fails its AI-feedback writes.** AI feedback IDs are deterministic, so a re-run (the admin "Evaluate this session" action, a re-flagged session or a retried flush) hit the `attribute_not_exists(feedback_id)` condition. Every put threw `ConditionalCheckFailedException` and the flush failed. The scheduled sweep now treats that error as already written and logs one summary line per batch. An explicit single-session invoke (`{ sessionId, userId }`) overwrites the earlier AI feedback instead. Other write errors still count as failures. The admin API and end-user feedback paths are unchanged. [#178]
- **The insights sweep reads the newest sessions first.** The `insight-status-index` query now sets `ScanIndexForward: false`. Its sort key starts with a time-ordered session ID, so ascending order paged through the whole pre-floor backlog before reaching recent sessions. That was slow on stages with a large backlog, and could starve them when one run timed out. [#178]
- **`pika-shared` 1.8.0 includes the `promptInputFieldPlaceholder` and `assistantPrivacyNotice` feature keys.** They were added in 0.30.0, but the last published package was 1.7.0, so apps that use `pika-shared` from npm couldn't reference them. [#178]

### Migration

1. Run `pika sync`. No `pika-app` upgrade is needed.
2. If you depend on `pika-shared` from npm, upgrade it to 1.8.0.

## [0.35.0] - 2026-11-02

### Changed

- **The TypeScript converse default model is Claude Sonnet 5.5** (`us.anthropic.claude-sonnet-5-5`, was Sonnet 4.6). This affects every agent and collaborator without a `foundationModel`.
  - The request shape is unchanged: Bedrock inline agents build the request, and Sonnet 5.5 uses adaptive thinking by default at the model's default effort (`high`). The Strands path pins `medium`.
  - List price falls from $3/$15 to $2/$10 per million input/output tokens.
  - To keep the old model, set `foundationModel: 'us.anthropic.claude-sonnet-4-6'` on the agent.
- **pika no longer creates the Claude Sonnet 4 and Sonnet 4.5 application inference profiles.** Sonnet 4 reached Bedrock end-of-life on 2026-10-14, and Sonnet 4.5 is Bedrock Legacy (EOL 2027-04-08).
  - Their SSM parameters (`/stack/<project>/<stage>/inference-profile/Claude4Sonnet` and `.../Claude4_5Sonnet`) are removed on deploy, as is the Strands profile mapping.
  - The Bedrock profiles themselves are left in the account, because the custom resource never deletes profiles. Remove them with `aws bedrock delete-inference-profile --inference-profile-identifier <arn>` if you want them gone.
  - The model IDs stay in the registry (listed as legacy) and keep validating and pricing. Agents that pin them call the base model ID directly.
- **pika-chat jest runs as native ESM** (`--experimental-vm-modules`). Tests use `jest.unstable_mockModule` and `await import(...)`; see Contributing.
- **5.x invoke bodies built by `buildModelInvokeBodyAnthropic` omit `temperature`, `top_p` and `top_k`**, because Sonnet 5.5 rejects non-default sampling values.
- **Message replication to OpenSearch hydrates offloaded traces up to 8 reads ahead** instead of one record at a time. Writes keep their order, and a failed read degrades only its record.
- **The Strands converse handler streams a generic error message** ("An internal error occurred. Please try again.") instead of the raw exception text, followed by `(ref <request id>)` so a report can be matched to its log line. Details stay in the log.

### Fixed

- **Supervisor agents on Claude 5.x no longer show the raw model response as JSON.** The agent post-processor read only the first content block, which is a reasoning block on 5.x.
- **Aligned markdown tables keep their alignment in chat and trace views.** The sanitizer keeps `style` on `th` and `td` only when it is exactly `text-align: left|center|right`. Every other `style` is still removed.
- **`allowedCustomAttrs` now limits attributes on lifted built-in tags** (such as `img`), not just on custom elements. A lifted tag with an entry keeps only the listed attributes, plus the lifted `srcset` or `poster`; DOMPurify defaults such as `class`, `aria-*` and `data-*` are removed unless listed. A lifted tag with no entry keeps DOMPurify's defaults, as before.
- **Expanded Answer Reasoning reloads after a session refresh** instead of showing "No reasoning was recorded for this answer."
- **Scrolling up during a streamed answer stops auto-follow for any input:** touch, scrollbar drag, keyboard, or a wheel move shorter than 40px. Wheeling or swiping inside a scrollable code block or table no longer stops auto-follow.
- **The window-level file-drop guard no longer blocks drops into native file inputs**, and shows a no-drop cursor when file upload is disabled.
- **Metadata tag handlers run exactly once per tag after streaming completes**, even when a tag's bytes differ between the stream and the final message.
- **Context items with numeric, `0` or missing IDs get one consistent ID** across the prompt, repeat detection and the `sent_contexts` ledger, in both the TypeScript and Strands paths. Numeric IDs are no longer re-sent in full every turn.
- **Strands session account backfill:**
  - an empty `accountId` is never written, and a stored blank account ID no longer blocks a later real pin;
  - a session where a concurrent writer stored account fields without an account ID fails the turn instead of mixing accounts;
  - losing the session-create race retries once before failing.
- **Strands usage now counts swarm cache tokens.** Cache read and write tokens are the larger of the agent result's total and the sum of the swarm's per-node totals.
- **Local Strands development loads the Sonnet 4.6, 5 and 5.5 inference profiles.**

## [0.34.0] - 2026-10-22

### Added

- **`additionalExternalAccessControl` override field.** An additive grant for external users: an external user whose entity is on the list gets access, and a non-match doesn't deny, so evaluation continues with the rules below. It is step 2.5 of the access ladder, after `exclusiveUserIdAccessControl`. If both lists are set, the exclusive user ID list wins and a warning is logged.
- **`siteFeatures.siteAdmin.accessControl` site config.** All fields are optional, and an empty config keeps today's behavior.
  - `accountIdPattern` (with `accountIdPatternDescription`): a regular expression that an entity ID on `additionalExternalAccessControl` must match in full. It is validated when you synth, and enforced in both the admin UI and the chat-admin API. Unset accepts any non-empty ID.
  - `roleLabels`: display labels by role, merged over the built-in `pika:content-admin` and `pika:site-admin` labels.
  - `predefinedRoles`: roles offered as checkboxes in the access-control editors, after the built-in pika roles.
  - `internalUsersLabel`: label for the all-internal-users option. The default is "All internal users".
- **`pikaConfig.sessionIdentityFieldNames`.** Custom-data keys that the Strands converse Lambda copies onto an existing session when none of them is present yet, for example a delegated user's id. Unset copies nothing.
- **Six `lib/custom` hooks** with identity defaults, in `apps/pika-chat/src/lib/custom/`:
  - `scopeSessionsToAccount` and `scopePinnedResultsToAccount` (`session-account-context.ts`) filter the session list and pinned-session search results.
  - `rolesForChatUserRecord`, `mergeStoredRolesIntoSession`, `mergeChatUserCustomData` and `resolveChatUserAccountWriteBack` (`chat-user-auth.ts`) shape the stored ChatUser record and the session after a periodic refresh.
  - See [Extension Points](/guides/customization/extension-points/).
- **Local development overrides in pika-chat.** All of them are refused inside ECS or Lambda.
  - `LOCAL_CHAT_API_BASE_URL` sends chat-admin calls to a loopback URL, unsigned, through `resolveApiRoute`.
  - `LOCAL_CONVERSE_FUNCTION_URL` points converse calls at a loopback URL or a Lambda function URL. Any other host throws.
  - `PIKA_LOCAL_MOCK_AUTH=true` skips sign-in and uses a mock user configured with `PIKA_LOCAL_MOCK_*`.
- **`pnpm env:local` and `pnpm dev:nosudo`** in `apps/pika-chat`. `env:local` writes `.env.local` from the deployed stack, and `dev:nosudo` starts a local Strands server and then vite. See `apps/pika-chat/readme-dev.md`.

### Changed

- **The access-control panel is redesigned.** It has a who-can-access builder, a plain-language summary, a home-page tile control and slimmer exclusive lists. It edits the same override fields plus `additionalExternalAccessControl`. Role labels, the account ID check and the all-internal-users label come from `siteFeatures.siteAdmin.accessControl`. "Site default" on the home-page tile writes `null`, which means inherit.
- **The sessions list and site-admin search no longer call `transformSessionAccountContext`.** It is deprecated and stays exported with its identity default. Move per-session logic into `scopeSessionsToAccount`. Site-admin search no longer stamps the admin's account on other users' sessions.
- **chat-app-by-rules and session sharing evaluate the session's roles, sent by pika-chat, in place of the stored ChatUser's.** A role changed directly on the ChatUser record takes effect when the user's session cookie refreshes. A provider that returns `[]` roles now denies role-gated apps.
- **`homePageFilterRules` on an override is now updatable through the admin API and is validated.** User types must be `internal-user` or `external-user`.
- **The Strands converse Lambda now receives `accountIdFieldNames`** as `PIKA_ACCOUNT_ID_FIELD_NAMES`. Consumers with custom names get them honored in Strands too.

### Deprecated

- **`transformSessionAccountContext`** in `session-account-context.ts`. Pika no longer calls it. Use `scopeSessionsToAccount`.

### Security

- With `chatAdminApiAuth: 'NONE'` (the default), every chat-admin API caller is trusted, including the `roles` and `userId` it sends. Set `chatAdminApiAuth: 'IAM'` in production.

### Migration

1. Run `pika sync`. No `pika-app` upgrade is needed, because the new hooks are in `apps/pika-chat/src/lib/custom/**`, which is already protected.
2. If you overrode `transformSessionAccountContext`, call its logic from `scopeSessionsToAccount`.
3. If you rely on roles stored on the ChatUser record in role-gated apps, expect a delay: a change to the record takes effect when the user's session cookie refreshes.
4. If you set `accountIdFieldNames`, check that the Strands converse Lambda should now use those names.
5. Set `chatAdminApiAuth: 'IAM'` for production stacks.

## [0.33.1] - 2026-10-19

### Fixed

- **Logins no longer fail when the cookie-encryption key version wraps from 100 to 1.** Key versions cycle from 1 to 100. On the rotation from 100 to 1, the active-version list was rebuilt by sorting version numbers and keeping the highest three. That gave `[100,99,98]`, which dropped the new current key. pika-chat then failed with `Current key (version 1) not found in cache`, and every login failed. Active versions are now kept in rotation order (the new version, then the previous current version, then the rest), so the wrap is harmless. [#174]
- **A stage already hit by this recovers without editing SSM by hand.** pika-chat always loads the current key, even when `active-versions` leaves it out, so logins work again after a redeploy. The next rotation writes a correct `active-versions`. [#174]
- **A failed key refresh no longer locks users out.** pika-chat switched to the new current version before loading its key, so a failed load (for example, a KMS error) left it with no current key until a later refresh succeeded. It now switches only after the key loads, and keeps using the previous key until then. [#174]

### Migration

1. Run `pika sync`. No `pika-app` upgrade is needed.
2. Check `/stack/<project>/<stage>/cookie-encryption/current-version` in SSM. Deploy before it reaches 100, or the old code will lock everyone out on the next rotation.

## [0.33.0] - 2026-10-19

### Added

- **Session-quality hooks** (`services/pika/src/lib/custom/session-quality-hooks.ts`, sync-protected): tune the session-insights runner without patching it.
  - The defaults live in the framework-owned `session-quality-base.ts`. A name your file doesn't define keeps its default.
  - The members are `isSweepEnabled` (`true`), `getSweepStartFloor` (`undefined`), `getChatAppAllowlist` (`undefined`, every chat app), `requiresEmployeeFollowup` (critical issues, follow-up required or escalation needed), `buildFlaggedSessionNotification` (`undefined`, no notification), `shouldMarkForInsightsOnThumbsDown` (`false`) and `toolFailureBodySentinel` (`undefined`).
  - A hook that throws is logged with `[SESSION-QUALITY] <hook> threw` and falls back safely. `isSweepEnabled`, `getChatAppAllowlist` and `getSweepStartFloor` fail closed and skip the sweep.
  - The defaults keep today's behavior.
  - See [Session Quality Hooks](/guides/advanced/session-quality-hooks/).
- **Flagged-session notifications are sent only after the session update is saved.** A page retry replaces a session's earlier pending update and notification instead of adding a second one. Notifications are at-most-once: one lost to a timeout or a throwing `send()` is not retried, and the `INSIGHTS_FLAGGED` log line is the durable record.
- **Overlapping batch flushes no longer drop or double-write records.** Each flush claims its sessions and feedback when it starts and puts them back if the write fails.
- **A single-session invoke takes the sweep lock.** While a scheduled sweep holds it, the invoke returns `{ busy: true }` without analyzing. The runner's env is checked first.
- **Sessions outside the chat-app allowlist have `insight_status` cleared without analysis.** Widening the allowlist later covers only sessions with new activity.
- **Thumbs-down can queue a session for analysis.** A thumbs-down from an end user or an admin calls `shouldMarkForInsightsOnThumbsDown`. The default does no extra reads.
- **Tool-failure signals** in the insights payload and the `TOOL_FAILED tool=` warning log in Strands.
  - Both key on a consumer-set sentinel: `TOOL_FAILURE_BODY_SENTINEL` in `custom_hooks.py` and `toolFailureBodySentinel` in the TypeScript hooks. A tool body that starts with the sentinel, ignoring leading whitespace, counts as a failure. The default is none.
  - A tool response whose state isn't `SUCCESS` always logs.
- **Oversized sessions are truncated** to the analysis budget before analysis.
- **Single-session runner invoke.** The runner accepts `{ userId, sessionId }` and analyzes that session. Pika exports no caller or ARN for it.
- **Construct props, all off by default**, set in `custom-stack-defs.ts` `getPikaConstructProps`:
  - `apiAccessLogs`: JSON access logs for ChatAdminApi and ChatbotApi. It needs the account-level API Gateway CloudWatch role, which pika doesn't create.
  - `chatAdminApiAuth: 'IAM'`: IAM authorization on the chat-admin API. Every chat-admin caller must sign with SigV4, and pika's integration helpers don't.
  - `sessionInsights.startFloor`: an ISO date for the insights start floor. A value that isn't an ISO date fails synth.
  - `sessionInsights.reservedConcurrency`: reserved concurrency for the insights runner, for example 1 to rule out overlapping sweeps. The default is unset (none).
- **pika-chat SSM helpers**: `putValueToParameterStore`, `deleteValueFromParameterStore` and `getParametersByPath(path, recursive)`.
- **`pika-app` 1.9.0** protects `services/pika/src/lib/custom/**` and `services/pika/test/custom/**` by default. Upgrade the CLI before you sync: sync uses the installed CLI's protected list, so an older `pika-app` overwrites your hooks file.

### Changed

- **The Strands trace gate fails closed.** A request that doesn't forward `features.traces` gets content-free trace frames. pika-chat forwards the decision on every request, so pika-chat users see no change. Other callers must send `features: { traces: { enabled: true } }` to keep trace content.
- **Session insights analysis works again.** Every analysis was rejected by Bedrock because `temperature` and `top_p` were sent together. The analyzer now uses `us.anthropic.claude-sonnet-4-6` without `top_p`. The model id is a literal and doesn't come from the `INFERENCE_PROFILE_*` environment.
- **The insights runner starts from a start floor.** On its first scheduled sweep after the upgrade, the runner records the current time as its floor, and only sessions active after that time are analyzed. The backlog queued while analysis was failing is not drained. To backfill, set `sessionInsights.startFloor` before the first 0.33.0 sweep, or delete the `session-insights-runner#start-floor` item from the runner mutex table. If a `getSweepStartFloor` hook throws, the sweep is skipped and no floor is stamped.
- **If writing a session's feedback fails after analysis, the session is marked INSIGHTS_FAILED instead of being re-analyzed each sweep.**

### Migration

1. Upgrade `pika-app` to 1.9.0, then run `pika sync`.
2. If you run the session-insights runner and want the backlog analyzed, set `sessionInsights.startFloor` to an ISO date before the first 0.33.0 sweep. Otherwise the first sweep sets the floor to the current time.
3. If you call the Strands converse Lambda directly or through something other than pika-chat, send `features: { traces: { enabled: true } }` to keep trace content.

## [0.32.0] - 2026-10-15

### Added

- **Strands handler hooks** (`services/pika/src/lambda/converse-strands/custom_hooks.py`, sync-protected): override Strands converse settings and response policy without patching `handler.py`.
  - The defaults live in the framework-owned `custom_hooks_base.py`. A name your file doesn't define keeps its default, including names a later release adds.
  - The hooks are `begin_request`, `should_buffer_final_response`, `finalize_response`, `filter_correction`, `collaborator_failure_message` and `on_hidden_tool_result`.
  - `HOOKS_FAIL_CLOSED` ends the turn with a generic message when a hook raises, instead of falling back to the default.
  - See [Strands Handler Hooks](/guides/advanced/strands-hooks/). [#172]
- **Tool loop guard (Strands)**:
  - Identical tool calls stop after 3 runs, or 15 for tools in `TOOL_LOOP_POLLING_TOOLS`.
  - A failing call is retried at most once.
  - A tool won't start unless it can finish inside the Lambda's remaining time.
  - Lambda tool invocations use a 70-second read timeout with no SDK retries.

  [#172]
- **Hidden tool-mode collaborators (Strands)**:
  - A collaborator with `mode: 'tool'` is exposed to the supervisor as a tool, configured by `toolName`, `inputSchema`/`outputSchema` (validated with `jsonschema`), `timeoutSeconds` and `singleSuccessTools`.
  - A failed collaborator stops the supervisor, and the turn answers with `COLLABORATOR_FAILURE_MESSAGE`.
  - The collaborator config types gain these fields and `historyRelay: 'DISABLED'`.

  [#172]
- **Session account pin (Strands)**:
  - A session is pinned to the account it started with.
  - A turn that arrives with a different account is refused without calling the model.
  - `ACCOUNT_PIN_ENABLED = False` turns the pin off.

  [#172]
- **Plain-agent reasoning traces (Strands)**: plain agents run through `stream_async` and emit a rationale trace per tool call. [#172]
- **Context repeat delivery (Strands)**:
  - An unchanged `llmContextItems` entry is sent once in full, then as a short repeat marker.
  - What the model received (context, user content, verify correction) is stored on the message and replayed in history.

  [#172]
- **Claude Sonnet 5 and 5.5**:
  - registry entries, pricing rows and inference-profile instances;
  - `INFERENCE_PROFILE_*` environment variables for the Strands Lambda and the session-insights runner;
  - the Strands role may invoke `application-inference-profile` ARNs.

  [#172]
- **`sanitizeUserInstruction`** (TypeScript converse): a blank user instruction is no longer prepended. [#172]

### Changed

- **The Strands default model is Sonnet 5.5** (`us.anthropic.claude-sonnet-5-5`). Sonnet 5.x gets adaptive thinking and a system-prompt cache point. The TypeScript default stays Sonnet 4.6. [#172]
- **Strands agents with tools, a knowledge base or memory, and swarms, no longer stream tokens live.** The answer is written once when the agent finishes, so the streamed and stored text match. Tool activity still streams as reasoning traces. [#172]
- **Response verification:**
  - A correction reprompt runs only when the grade passes `autoRepromptThreshold`. Apps with verification on and no threshold no longer get corrections.
  - The correction appears in the reasoning panel instead of being appended to the answer.
  - The reprompt is skipped when collaborators are configured.

  [#172]
- **TypeScript usage costs use each model's own pricing row.** Before, `us.` ids and profile ARNs never matched a row, so every turn was priced at the default ($3/$15 per million tokens). Recorded costs change for every model other than Sonnet 4.x. Haiku 4.5 is priced at $1/$5. [#172]
- **Inference profiles are created in every deployment**, Strands or not. The deploy region must offer the `us.anthropic.claude-sonnet-5` and `us.anthropic.claude-sonnet-5-5` system profiles, or the stack update fails. [#172]
- **`pika-app` 1.8.0** protects `custom_hooks.py` by default. Upgrade the CLI before editing that file, or add it to `userProtectedAreas`. [#172]

## [0.31.0] - 2026-10-12

### Added

- **Offloaded message traces (Strands converse)** — assistant-message traces are written gzipped to the pika S3 bucket under `traces/{userId}/{sessionId}/{messageId}.json.gz`, and the DynamoDB item keeps only a `tracesS3` pointer. The system prompt is stored once per session and referenced. If the S3 write fails, traces are stored inline, capped to fit the 400 KB item. If that write also fails, the message is stored without traces, so the reply is never lost. Existing inline traces still read. [#171]
- **Lazy-loaded Answer Reasoning** — the messages API returns `hasOffloadedTraces` instead of the pointer, and the chat UI fetches traces when Answer Reasoning is expanded, through the new `GET /api/trace/[chatAppId]/[sessionId]/[messageId]` route and the chatbot API `GET /api/chat/{sessionId}/messages/{messageId}/traces` route (with a shared-session variant). Each message has its own load state: a failed fetch shows an inline error with Retry, and an answer with no recorded reasoning shows an empty state. [#171]
- **`trace-content-access.ts` extension point** (`lib/custom`, sync-protected) — `mayReceiveTraceContent(user, tracesFeatureEnabled)` decides whether a user may receive trace content. It returns `true` by default, so behavior doesn't change. When it returns `false`:
  - the trace route returns 403;
  - message reads and site-admin reads drop trace content;
  - the live stream carries only label-only step frames, for both the TypeScript and the Strands converse Lambda;
  - the Strands converse Lambda is told through `features.traces.enabled`.

  `detailedTraces` stays a UI-only setting. [#171]
- **Label-only step frames** — tool function schemas can set `userLabel` and `userLabelDone`. A turn that withholds trace content streams `{ step: { event, id, label?, labelDone? } }` frames plus an activity frame, and the chat UI renders them as a step list. [#171]
- **A 400-day lifecycle rule on `traces/`** in the pika bucket, plus new S3 permissions:
  - the Strands converse role can write `traces/*`;
  - the chatbot API and session-insights runner can read it;
  - the chatbot API Lambda gets `PIKA_S3_BUCKET`. [#171]

### Changed

- **pika-chat can no longer read or write `traces/` objects directly** — the download, s3-file-content and file-upload routes reject keys under `traces/` with 403, and the pika-chat role has an explicit IAM Deny on `traces/*`. Traces are read only through the chatbot API. [#171]
- **Admin message views hydrate offloaded traces** (`includeTraces`) in parallel, up to about 5 MB per response. Messages past that limit stay lazily loadable. [#171]
- **Trace content is indexed into OpenSearch** — message-changed hydrates offloaded traces before indexing a new message, and deletes the S3 object when the message expires or is deleted. The session-insights analyzer also reads offloaded traces. Expect OpenSearch storage to grow. [#171]
- **Sessions and messages record `userType` only when it is known** — the Strands and TypeScript paths no longer default an unknown user to `external-user` or `internal-user`. Session-insights views and OpenSearch `user_type` filters leave out records with no type. Records written before 0.31.0 keep the type they were given. [#171]
- **The OpenSearch message backfill tool hydrates offloaded traces** — set `PIKA_S3_BUCKET` when running `tools/backfill-messages-to-opensearch` so messages with a `tracesS3` pointer are indexed with their `llm_instructions`. Without it, those messages are indexed without them. [#171]
- **Adding the `traces/` lifecycle rule replaces the bucket's lifecycle configuration**, so rules added to the pika bucket outside CDK are removed on deploy. Keep the 400-day expiry longer than your message retention. [#171]

## [0.30.0] - 2026-10-08

### Added

- **`promptInputFieldPlaceholder` feature** — sets the text inside the chat input, separate from `promptInputFieldLabel` (the heading above it). Configurable per site and per chat app, with a site-admin editor. Defaults to "Ask me a question". [#170]
- **`assistantPrivacyNotice` feature** — a short notice shown in the empty state beneath the suggestion chips. It is separate from `chatDisclaimerNotice`, which stays under the input. Nothing renders unless a notice is set. [#170]
- **`suggestions.expandedByDefault`** — the suggestions section can start expanded and stays user-collapsible. Set it in config or with the site-admin toggle. [#170]
- **Copy button on assistant replies** — copies only the visible prose, never trace or metadata content. [#170]
- **`shouldRenderMessage` extension point** (`lib/custom/message-visibility.ts`, sync-protected) — hides messages from the rendered transcript without removing them from the session. The default renders everything. [#170]
- **`chat-html-allowed-tags.ts` extension point** (`lib/custom`, sync-protected) — allows custom elements with per-tag attributes through the chat HTML sanitizer, or lifts a default tag ban such as `img`. Per-tag attribute lists apply to custom elements only; a lifted built-in tag keeps DOMPurify's default attributes. [#170]
- **`customAdminPages` extension point** (`lib/custom/admin/site-admin-extensions.ts`) — appends app pages to the Site Admin nav, each rendered at `/admin/<slug>`. [#169]
- **The chat header shows the session title** — existing titles and titles generated mid-conversation (streamed in the `pika-metadata` frame) update the header and sidebar live. The Strands converse Lambda now sends `sessionTitle` in that frame, as the TypeScript converse Lambda already did. [#170]
- **Session Insights can open on a session from the URL** — use `?sessionId=`, `?query=` or `?q=`. [#170]
- **Strands `LOCAL_TOOLS` routing** — inline JSON or a JSON file path that routes tool Lambda invocations to a local endpoint, by tool id or function name, with an optional function-name override. `local_invoke` honors `SESSION_ID` so a conversation can span runs. [#170]
- **`--chat-content-max-width` CSS variable** (default `768px`) — sets the width of the chat column. [#170]

### Changed

- **Chat HTML is sanitized, and markdown images no longer render by default** — model-authored HTML in text segments and traces passes through DOMPurify before it is rendered. Scripts, `on*` handlers and `javascript:` URIs are stripped, as is anything that fetches a URL when it renders: images and media (`img`, `picture`, `source`, `video`, `audio`, `track`), `<style>` elements, and inline SVG and MathML. Form controls (`form`, `input`, `button`, `select`, `textarea`), embeds (`iframe`, `object`, `embed`) and the `style`, `srcset`, `poster`, `background`, `action`, `method`, `formaction` and `srcdoc` attributes are also stripped. To render images again, list `img` in `lib/custom/chat-html-allowed-tags.ts`; the blocked attributes cannot be re-enabled. [#170]
- **The chat composer is docked below the transcript** — it sits in normal flow instead of overlaying the messages, including in the empty state. There is no opt-out. Auto-scroll now follows the scroll position: the view stays pinned to the bottom while you're there, stops when you scroll up, and settles on the newest message when a conversation opens or you switch sessions. [#170]
- **Agent rationale traces are shown only to users with detailed-trace permission** — the agent's plain reasoning text used to show to every user with `traces` enabled. [#170]
- **`ChatAppOverridableFeatures` has two new required members**, `promptInputFieldPlaceholder` and `assistantPrivacyNotice`. Code that builds a complete object of that type must add them. [#170]
- **Site admin can disable a feature the site disallows** — "Disable via override" writes a disabling override, and an invalid override is shown as a badge instead of blocking the save. [#170]
- **`AdminActionDialog` is a shared framework component**, used by the content-admin and user-data-override dialogs. Chat and site-admin send commands accept `suppressErrorToast`, so a failure is reported by one toaster. [#170]

### Deprecated

- **`ChatInput`'s `inputRegionHeight` bindable** — the docked composer no longer needs it. It is still accepted and will be removed in a future release. [#170]

## [0.29.5] - 2026-10-07

### Fixed

- **A file dropped outside the drop zone no longer navigates away from the chat in apps with file upload disabled** — in 0.29.4 the drop guard applied only when uploads were enabled. It now applies regardless. [#166]
- **Session insights stop retrying analyses that exceed the model's context limit** — when the input plus `max_tokens` is over the limit, the session is now marked `INSIGHTS_FAILED` and leaves the sweep, as "input/prompt is too long" already did, instead of being retried every tick. [#166]
- **A failed account-context backfill now fails the turn in the Strands converse Lambda** — previously the turn continued with no account pinned. [#166]
- **The account-context backfill no longer overwrites a concurrent turn's pin** — each key is written only if absent, and a lost race re-reads the session once with a consistent read. A missing or non-map `session_attributes` is replaced with an empty map first. A pin stored under any account-id field name also blocks the backfill, and a session deleted mid-backfill is no longer recreated as a partial row. [#166]
- **Two first messages that create the same session at once now store the same account** — the request that loses the create race re-reads the winner's session with a consistent read, and fails the turn if that session is gone, instead of falling back to its own unsaved copy. [#166]

## [0.29.4] - 2026-10-06

### Fixed

- **Long chat sessions no longer lose their newest turns** — the Strands converse Lambda and `getChatMessagesInSession` read message history from a single DynamoDB query, so anything past its 1 MB limit was silently dropped. Both now follow `LastEvaluatedKey` and read every page. [#165]
- **Strands converse sessions persist `session_attributes` on create** — an existing session that is missing account context is backfilled without overwriting keys it already has. [#165]
- **Context items can no longer forge prompt structure** — crafted values are now XML-escaped before they reach the prompt. Items are read from `context`, with `data` as a fallback. [#165]
- **The sent-contexts map is seeded in its own update** — DynamoDB requires this, and combining it with other writes made the update fail. [#165]
- **Knowledge-base citations link to the document's public URL** — when a document has `metadata.url`, it is cited instead of its `s3://` key. [#165]
- **The session insights sweep no longer skips sessions** — it queried on `last_message_id`, which is not a timestamp. It now keys on the `insight_status` partition and filters on `last_update`. `session-changed-insights` also awaits its update now. [#165]
- **Sessions whose analysis can never succeed stop being retried** — input that is too long for the model is marked `INSIGHTS_FAILED` and leaves the sweep, instead of being retried every tick. [#165]
- **Chatbot API path parameters are percent-decoded** — encoded values now reach handlers as the characters they represent. [#165]
- **Tags split across stream chunks now render** — the final message is reparsed from its full text, and no segment keeps a streaming cursor after completion. [#165]
- **Copy buttons work when the Clipboard API is blocked** — they fall back to `execCommand`, and trace copy reports the real outcome. [#165]
- **The drag-and-drop overlay clears reliably** — it goes away when a drag leaves the window or ends elsewhere, and a file dropped outside the drop zone no longer navigates away from the chat. [#165]
- **Chat UI layout fixes** — the history drawer closes when a session is picked, user prompts keep their line breaks, the instruction preview scrolls, and the title bar stacks title and topic with truncation. Tailwind now scans `pika-ux` sources, and `--color-sidebar` resolves. [#165]

### Added

- **`pika sync` fails when a `pika-patches/` file targets a protected path** — sync never overwrites protected files, so such a patch can only go stale. The capture gate and `--check-collisions` now report it as a failure. Ships in `pika-app` 1.7.2. [#165]
- **A `Tests` GitHub Actions workflow runs on pull requests** — it covers the jest and vitest suites, type checks and the converse-strands pytest suite. [#165]

### Changed

- **The default model is Claude Sonnet 4.6** (`us.anthropic.claude-sonnet-4-6`), with an inference profile and pricing. [#165]
- **The converse-strands dependency `quickjs` is replaced by `quickjs-ng`.** [#165]
- **Chat-app override `userRoles` accepts any role matching `^[A-Za-z0-9][A-Za-z0-9:_-]{0,63}$`** — not only built-in roles. [#165]
- **The `features` map keys and `InvokeAgentAsComponentOptions.source` are optional in the shared types.** [#165]

## [0.29.3] - 2026-08-18

### Fixed

- **Protected files are no longer deleted when Pika doesn't have their directory** — if a directory existed in your project but not in the framework, `pika sync` queued the *directory* for deletion and removed it recursively, taking any protected file inside it with it. Protection was consulted when *building* the deletion list but never when *applying* one, so per-file `userProtectedAreas` entries inside such a directory looked protective in both your config and the dry-run, and were silently ignored — the dry-run even listed the files correctly as protected, then listed the parent directory on the next line. Deletions now honour protected areas at both points: the directory is no longer queued when protected content lives beneath it, and a directory deletion that reaches the apply step prunes protected paths instead of removing the tree wholesale. A directory with nothing protected under it is still deleted outright, so nothing that used to be cleaned up is left behind. If you worked around this by protecting such directories with a `/**` glob, that remains correct and needs no change. [#163]

### Added

- **`pika sync` now reports protected paths that also exist upstream** — when the framework ships its own file at a path in your `userProtectedAreas`, your copy is not tracking upstream, and nothing said so; the only way to find out was to audit every protected entry against each incoming version by hand. Sync now reports those paths, with the steps to take the framework's version if you want it. Reporting only — protected files are still never overwritten and the exit code is unchanged. Shown on `--dry-run` as well. Paths from the framework's own default protected list (`package.json`, `.gitignore`, `README.md` and friends) are summarised as a count rather than listed, since every consumer diverges from those by design. [#163]

## [0.29.2] - 2026-07-30

### Fixed

- **The Strands converse Lambda's callback annotations are real types again** — `trace_callback` was annotated `callable | None` in `agent_loader.py`. `callable` is the builtin *function*, not a type, and `callable | None` raises `TypeError` the moment it is evaluated. It stayed inert only because the Lambda pins Python 3.14, where annotations are evaluated lazily; on Python 3.13 or earlier the annotation is evaluated at import and breaks the entire module. Even on 3.14, anything that resolves annotations at runtime — `typing.get_type_hints()`, `annotationlib.get_annotations()`, and libraries built on them such as pydantic or dataclasses — raised `TypeError` against this module. `handler.py`'s `_make_callback` carried the same defect as a `-> callable` return annotation. Both sites now use `Callable[..., None]` from `collections.abc`; these were the only two bare-`callable` annotations in the framework. Annotations only — no signature, behavior, or dependency change. If you carried this fix downstream as a `pika-patches/` entry, you can drop the patch after syncing. [#161]

## [0.29.1] - 2026-07-30

### Fixed

- **Component-mode requests now read the wire field the client actually sends** — the Strands converse Lambda's `determine_mode()` read only `mode`, but the client sends `invocationMode` (the field declared on `ConverseRequest`). The mismatch fell through to the `chatAppId`-present branch and silently resolved to `chat-app`: the tag definition's component system prompt never loaded, and widget responses came back as unstructured prose cast to the expected response type with no error raised. `invocationMode` now wins, with `mode` retained as a compatibility alias for existing callers. Added a contract test that derives the expected wire-field key from the client source on disk, so the two sides cannot silently drift apart again.

## [0.29.0] - 2026-06-04

### Added

- **`pika-patches/` overlay — carry edits to seam-less framework files across sync.** When you need to customize a framework-owned file that has no extension point, capture the edit as a patch instead of orphaning the whole file from upstream updates. [#157]
- **`pika capture-patch [file]`** — captures a working-tree edit as `pika-patches/NNN-*.patch` (auto-detects the changed file if omitted). It does **not** revert your edit — commit the custom file + the patch together so the repo works between syncs. [#157]
- **`pika sync` reapplies `pika-patches/*.patch`** (via `git apply --3way`) after overwriting framework files, re-deriving your customizations. A failed reapply stops the sync (non-zero exit, conflict markers) so a customization is never lost silently — that's the signal to refresh the patch or promote the change to a real seam. [#157]
- **`pika sync --check-collisions`** — a read-only gate (for CI) that flags any framework file whose committed content isn't reproducible from `pristine + patches`, i.e. an edit that would be silently overwritten on the next sync. Protected files and sync PRs are exempt. [#157]

Backward compatible: consumers with no `pika-patches/` directory are unaffected. See `packages/pika-cli/CUSTOM_PROTECTION.md`.

## [0.28.1] - 2026-06-04

### Fixed

- **Agents resolve relative date ranges against the real current date** — the Strands converse handler now surfaces the current date on the user turn, so "year to date", "this month", "last 30 days", etc. resolve against today instead of a guessed year. `currentDate` was previously delivered only via `promptSessionAttributes`, which reach tool Lambdas but never the LLM, so date-relative queries could land in the wrong year. The date is appended to the user turn (not the system prompt) to preserve the Bedrock prompt cache and keep the `system_prompt == base_prompt` handler/collaborator contract; it reaches both the supervisor and its collaborators (via Swarm context). [#156]

## [0.28.0] - 2026-06-02

### Added

- **`SessionSource.position` ordering seam** — a session source can render its sidebar group above or below the built-in "My Chats" group via a new additive `position?: 'before' | 'after'` field (default `'before'`, which preserves prior behavior). [#155]

### Fixed

- **Clicking a session in a custom session source now opens it** — `setCurrentSessionById` resolves sessions from registered session sources, not just the user's own chats; an unknown session id no longer silently starts a new chat. [#155]
- **The sidebar chat list scrolls and its scrollbar is usable** — removed the sidebar "rail" toggle, which overlapped the scrollbar and intercepted click/drag (and made a long list appear unscrollable). The sidebar's header collapse icon now appears in every mode as the toggle, and `chat-titlebar` re-opens it when collapsed. [#155]
- **`svelte-check` build no longer fails** on `#currentSessionIsReadOnly` ("'#user' is used before its initialization") — converted to the lazy `$derived.by` form. [#155]
- **The mobile sidebar can be closed again** — the `appSidebarOpen` setter now passes the requested value to `setOpenMobile` instead of always `true`. [#155]

### Notes

Fast-follow to v0.27.0: the first downstream consumer of the generic session-source feature, surfaced these five framework defects. `SessionSource` is defined in the sync-protected `apps/pika-chat/src/lib/custom/additional-session-sources.ts`, so the new `position` field does **not** propagate via `pika sync` — a consumer adds it to its own copy when adopting it (the framework reads `source.position`, defaulting to `'before'`). The reusable `pika-ux` `Sidebar.Rail` component is unchanged; only the chat sidebar stops rendering it.

---

## [0.27.0] - 2026-05-27

### Changed

- **BREAKING — legacy-chats hooks redesigned as generic session-source seams** in `apps/pika-chat/src/lib/custom/`. The five consumer-named hooks shipped in v0.26.0 (`loadLegacyChatsIfNeeded`, `getLegacyChatsSectionHeader`, `getLegacyChatsSectionTrigger`, `isCurrentSessionReadOnly`, `validateLegacyUserIdIfNeeded`) are replaced by three generic seams: `getAdditionalSessionSources(user, chatAppId) → SessionSource[]` (each source has its own loader, optional `sidebarSlot.{header,trigger}`, and optional per-source `isReadOnly`); `isSessionReadOnly(session, user)` (now takes `user`; OR-ed with per-source predicates); `resolveRequestUserId(requestedUserId, sessionUserId, ctx)` (auth-provider-agnostic name; same scope — message routes only). The exported `LEGACY_ACTION_USER_ID_COOKIE` constant is removed; consumers define their own cookie names. Client-side hook signatures now use `ChatUser<U>` instead of `AuthenticatedUser<T, U>` so server-only fields like `authData` are not leaked across the public hook surface. Sources load via `Promise.allSettled`, so one failing source never breaks siblings; per-source error rows render inline without collapsing the group. Updated `lib/custom/README.md`, [Extension Points guide](/guides/customization/extension-points/), and contract test (`apps/pika-chat/test/custom/contract.test.ts`).

### Added

- **`pika migrate v0.26.0-v0.27.0` CLI subcommand** — removes the four orphan hook files from a consumer tree (`legacy-session-loader.ts`, `legacy-chats-section-header.ts`, `legacy-chats-section-trigger.ts`, `legacy-user-validator.ts`). `pika sync` does not propagate deletes of protected files, so consumers must run this command after upgrading. Flags: `--dry-run` (preview without filesystem changes), `--force` (skip both consumer-tree detection AND the dirty-tree git check), `--force-content-mismatch` (override the per-file SHA-256 safety check that skips customized files). Symlinks are always refused; rmSync failures are surfaced as a per-file failure summary with a non-zero exit. Idempotent; safe to re-run.
- **Svelte 5 component test infrastructure** in `apps/pika-chat` — added Vitest + `@testing-library/svelte` + jsdom for component-level DOM tests, running alongside the existing Jest setup via the new `pnpm test:components` script. Initial coverage: 7 component tests for `chat-nav.svelte` exercising every session-source render state (no sources, loading with/without trigger, loaded with/without sessions, errored, mixed-status siblings).

### Migration notes

**Breaking change** — but no merged consumer is on v0.26.0 yet (downstream consumption was paused on 2026-05-27 after the design smell was identified). Migration cost is therefore zero relative to deferring; this is the only window to redesign these seams without breaking a real consumer.

**Step-by-step**:

1. `pnpm pika sync` to v0.27.0 (the four legacy hook files are protected — sync will leave them in place).
2. `pnpm pika migrate v0.26.0-v0.27.0` (deletes the four orphan files; idempotent).
3. Move any v0.26.0 overrides into the new shapes:
   - `loadLegacyChatsIfNeeded` body → `SessionSource.load()` returned by `getAdditionalSessionSources` in `additional-session-sources.ts` (return a single descriptor; omit it entirely instead of returning `loaded: false`).
   - `getLegacyChatsSectionHeader` / `-Trigger` Components → `SessionSource.sidebarSlot.header` / `.trigger` on the descriptor.
   - `isCurrentSessionReadOnly(session)` body → either `isSessionReadOnly(session, user)` (add the new `user` param) for cross-cutting rules, or `SessionSource.isReadOnly(session)` for per-source rules.
   - `validateLegacyUserIdIfNeeded(effectiveUserId, sessionUserId, ctx)` → `resolveRequestUserId(requestedUserId, sessionUserId, ctx)` in `request-user-id-resolver.ts`. **Argument order changed**: v0.26.0 called the hook with `(user.userId, params.userId, ctx)`; v0.27.0 calls it with `(params.userId, user.userId, ctx)`. arg1 is now the request-supplied (attacker-influenceable) id rather than the session id — re-read your override end-to-end before keeping it; do not just rename the parameter.
   - `LEGACY_ACTION_USER_ID_COOKIE` references → consumer-owned constant.
4. Run `pnpm test` in `apps/pika-chat` (contract test) and `pnpm test:components` (component tests) to verify the override compiles and the sidebar still renders.

See the [v0.26.0 → v0.27.0 migration guide](/platform/releases/migration-guides/upgrading-to-0-27-0/) for the long form.

---

## [0.26.0] - 2026-05-26

### Added

- **Framework seams — 11 AzureAD-friendly extension-point hooks** in `apps/pika-chat/src/lib/custom/`. Covers admin gating (`isUserAllowedAdminAccess` in `site-admin.ts`), legacy session loading (`loadLegacyChatsIfNeeded`, `getLegacyChatsSectionHeader`, `getLegacyChatsSectionTrigger`), session permissions (`isCurrentSessionReadOnly`), legacy-user-id validation (`validateLegacyUserIdIfNeeded`), entity extraction (`getSessionEntityValue`), session account-context transformation (`transformSessionAccountContext`), ChatUser role-merge bypass (`shouldBypassChatUserRoleMerge`), and auth-provider hooks (`onAuthProviderCallback`, `onBeforeAuth` in `server-hooks.ts`). All hooks default to no-op so existing deployments are unaffected. New `lib/custom/README.md` Extension Points section and pika-docs [Extension Points guide](/guides/customization/extension-points/). [#147]
- **Demo-mode framework seams — 7 hooks + public CSS contract** in `apps/pika-chat/src/lib/custom/`: `getDemoBannerComponent` (banner slot), `getDemoModeMenuItem` (menu-item slot wired into 4 user dropdowns), `getUserRefreshIntervalMs` (polling cadence), `isInternalUser` (effective-user predicate), `resolveUserForHomeChatApps` (home-page chat-app filter), `shouldShowLogout` (Logout-item visibility in chat/admin/nav dropdowns), `shouldShowDetailedTrace` (detailed-trace UI gate). Public CSS contract via `--demo-banner-h` custom property reserves viewport space when a banner is mounted (5 selectors in `app.css` subtract banner height from `100svh`/`100vh` containers). Defaults preserve current behavior. New pika-docs [Demo-Mode Hooks guide](/guides/customization/demo-mode-hooks/). [#146]
- **Strands-native long-term user memory** in the Python `converseStrands` Lambda. Agent-driven retrieval (`agent_core_memory.retrieve`) and explicit save (`record`) replace the legacy TypeScript Lambda's per-turn `CreateEventCommand` writes. Two-layer design preserves Bedrock prompt cache: `MEMORY_SYSTEM_PROMPT_ADDITION` describes capability in the shared system prompt; `NEW_SESSION_MEMORY_NUDGE` appends a lightweight retrieval trigger to the first user message of a new session only. Opt in via `agent_def.memory_feature.enabled = true` with a non-empty `memory_id` from AgentCore. New pika-docs [Strands Long-Term User Memory guide](/guides/advanced/strands-memory/). [#152]
- **Services library account-context utilities** in `services/pika/src/lib/`:
  - `batchGetUserCustomDataByUserIds()` — batched DDB BatchGet (size 100) with `p-retry` for admin enrichment paths
  - `getAccountIdFieldNames()` / `getNormalizedAccountId()` / `hasSessionAccountContext()` / `getAccountBackfillAttributes()` — configurable account-ID resolution honoring `PIKA_ACCOUNT_ID_FIELD_NAMES` env var and `PikaConfig.accountIdFieldNames`
  - `mergeSessionAttributes()` — DDB session-attribute merge helper used by admin search enrichment
  - `CHAT_DEBUG_LOGS` env var gates noisy chat-API debug logs
  - New `PikaConfig.accountIdFieldNames` option (defaults to `['accountId', 'account_id']`) wired into the `PIKA_ACCOUNT_ID_FIELD_NAMES` Lambda environment on all 3 converse-handler Lambda definitions in `PikaConstruct` [#149]

### Changed

- **Default `pika sync` `protectedAreas` expanded to v1.0.6** — 9 new default-protected paths cover account/entity integration extension points (`custom-shared-types.ts`, `custom-site-features.ts`, legacy session endpoint, custom-account-search-api, AzureAD callback route, `apps/pika-chat/tools/custom-*/**`), CDK stack-def files (`apps/pika-chat/infra/lib/stacks/custom-stack-defs.ts`, `services/pika/lib/stacks/custom-stack-defs.ts`), and shared tooling (`packages/tools/**`). Fallback list in `getDefaultProtectedAreas()` (`packages/pika-cli/src/commands/sync.ts`) mirrored. New `docs/concepts/pika-sync.md` documents the rationale per entry. [#147, #150]
- **Docker build-cache optimization in `pika-chat-construct.ts`** — `cacheFrom: [{ type: 'gha' }]` is now conditionally passed to `DockerImageAsset` when `DOCKER_CACHE_FROM_GHA=true` (CI deploys via the deploy workflow), enabling near-instant CDK asset publishing on GHA cache hit. Local builds and non-GHA pipelines are unaffected — `buildx --cache-from type=gha` silently no-ops without `ACTIONS_CACHE_URL`. [#148]
- **Generic robustness improvements** ported from a downstream consumer:
  - **Cookie error path split** in `apps/pika-chat/src/lib/server/cookies.ts` — a corrupt `AUTH_USER` cookie now returns `no_auth_cookie` rather than wiping all other cookies via `version_mismatch`.
  - **SSM `ParameterNotFound` graceful return** in `apps/pika-chat/src/lib/server/ssm.ts` — catches both typed `ParameterNotFound` and `error.name === 'ParameterNotFound'` and returns `undefined` for caller handling instead of re-throwing.
  - **`chatAppState` null guards** in `apps/pika-chat/src/routes/(auth)/chat/[chatAppId]/+layout.svelte` — defensive guards on route transitions.
  - **File-upload hardening** in `apps/pika-chat/src/routes/(auth)/api/site-admin/file/+server.ts` — MIME allowlist, filename sanitization (strip path separators, non-printable chars), and S3 key character-set validation on both POST and DELETE.
  - **`isUserAllowedToUseSessionInsights` made async** in `apps/pika-chat/src/lib/server/utils.ts` to mirror `isUserAllowedAdminAccess`. All call sites updated. [#147]

### Fixed

- **Strands `debug_trace.py` gzip+base64 encoding** — `gzip_base64_encode` previously produced `base64(hex(gzip(s)))`; the JS client decoder at `apps/pika-chat/src/lib/client/util.ts` expects `base64(gzip(s))`. Encoded debug-trace payloads now round-trip cleanly and the LLM Instruction accordion in the trace UI decodes successfully. Added `test_debug_trace.py` regression suite. [#145]

### Security

- **Alpine base image bumped to 3.22.3** in `apps/pika-chat/Dockerfile` final stage (Snyk advisories on lower-version Alpine). [#151]
- **`services/samples/weather-direct` SDK pins** — `@aws-sdk/client-lambda` pinned to `3.974.0` and `@aws-sdk/credential-provider-node` pinned to `3.972.1` to pull in patched `fast-xml-parser` (CVEs SNYK-JS-FASTXMLPARSER-15155603, -15307668, -15324289, -15677840, -15699647). Pinned versions only on the weather-direct sample to avoid forcing the workspace catalog. [#151]

### Migration notes

**Stricter admin gating**: If your deployment authenticates a mixed user population (e.g. some users via AzureAD, others via another provider) and you require admin access to be limited to a specific provider, implement `isUserAllowedAdminAccess(user)` in `apps/pika-chat/src/lib/custom/site-admin.ts` BEFORE running `pika sync` to v0.26.0. The default hook is a no-op that delegates to the existing `isUserSiteAdmin` check — adopting the seam before sync avoids any brief window where admin gating differs from your override.

**Strands long-term memory is opt-in**: Existing Strands deployments without `agent_def.memory_feature` are unchanged. To enable, set `memory_feature.enabled = true` and provide a `memory_id` from AgentCore. Without `memory_id`, the handler logs a warning and runs without memory tools.

---

## [0.25.2] - 2026-05-04

### Changed

- **Strands converse Lambda `max_tokens` raised to 64000** - The hardcoded `max_tokens=4096` in both the main agent and collaborator `BedrockModel` configurations in `services/pika/src/lambda/converse-strands/handler.py` was leftover from older Claude defaults. Claude 4.5 Sonnet's actual maximum output is 64K, and the framework now uses the model's real capacity. Long-form responses (detailed explanations, code generation, multi-step plans) that previously truncated at ~3KB now stream through cleanly. [#144]

### Fixed

- **Graceful handling of `MaxTokensReachedException`** - The Strands converse Lambda now catches `MaxTokensReachedException` from the Strands SDK explicitly and emits a user-facing message ("your request required more processing than I can handle in a single response. Try breaking it into smaller steps or simplifying your request.") instead of falling through to the generic "I encountered an error" handler. Users get an actionable suggestion rather than a generic failure. [#144]

---

## [0.25.1] - 2026-05-04

### Added

- **`useStrandsConverse` prop on PikaChatConstruct** - New optional boolean on `PikaChatConstructProps` / `PikaChatStackProps` that drives which converse Lambda SSM key the chat app reads (`converse_url` vs `converse_strands_url`). Reference `bin/pika-chat.ts` wires the flag from `pikaConfig.siteFeatures?.strandsConverse?.enabled`, so a single config switch drives both the optional `ConverseStrandsConstruct` deployment and the chat app's URL lookup. Previously the SSM key was hardcoded to `converse_url`, contradicting the conditional construct introduced in 0.25.0. [#143]
- **`SessionInsightsFeature.scheduleEnabled`** - New optional boolean on the session insights feature config. When `false`, the per-minute EventBridge schedule that fires the runner Lambda is skipped, but the runner Lambda and OpenSearch domain are still deployed. Useful for cost control: avoid Bedrock costs from idle per-minute invocations while keeping the insights infrastructure available for manual/backfill runs. Defaults to the value of `enabled`. [#143]
- **`test:integration` script in `apps/pika-chat/package.json`** - Opt-in command to run integration tests under `apps/pika-chat/test/integration/` (which are excluded from the default `test` run). [#143]

### Changed

- **`SessionInsightsSchedule` EventBridge rule is now flag-gated** - The per-minute schedule that triggers the session insights runner Lambda is created only when `sessionInsightsFeature.enabled` is `true` AND `sessionInsightsFeature.scheduleEnabled` is not `false`, consistent with the existing OpenSearch-domain gate on `enabled`. Previously the rule was created and enabled regardless of any flag, invoking the runner Lambda every minute (and incurring Bedrock costs) even when the feature was disabled. The runner Lambda itself is still deployed so it can be invoked manually for backfill. [#143]

### Fixed

- **`userType` and `roles` not written back to DynamoDB on login** - `apps/pika-chat/src/hooks.server.ts` now propagates `userType` and `roles` from the auth provider to `ChatUser` in DDB during the initial-login refresh path, alongside `firstName`/`lastName`. The DDB write capability was added in 0.24.0 (PR #140 → `chat-ddb.ts updateUser`), but the call site was overlooked, so changes from the auth provider were never persisted. [#143]
- **`apps/pika-chat/jest.config.js` excludes `<rootDir>/test/integration/`** - Default `pnpm test` no longer attempts to run integration tests that require `STAGE`, AWS credentials, and network. Use `pnpm test:integration` to run them explicitly. [#143]
- **`services/pika/jest.config.cjs` excludes `chat-admin.test.ts` and `chat-session-os.test.ts`** - Same reason: default `pnpm test` no longer fails on integration tests requiring AWS access. [#143]

---

## [0.25.0] - 2026-04-23

### Added

- **Optional Python (Strands) converse Lambda** - New framework construct `ConverseStrandsConstruct` provides a drop-in Python alternative to the TypeScript converse Lambda, built on the [Strands Agents SDK](https://github.com/strands-agents/sdk-python). Full feature parity: auth/sessions, dynamic agent/tool loading, tag definitions, semantic directives (via Strands Skills — no Nova Lite LLM call), entity access control, knowledge bases, collaborator/supervisor via Strands Swarm, file uploads, user memory (Bedrock AgentCore), real-time queue-based streaming, title generation, response verification, pricing/usage tracking. Opt in by setting `pikaConfig.siteFeatures.strandsConverse.enabled = true` and swapping `converse_url` → `converse_strands_url` in the chat app SSM lookup. Deployed on Python 3.14 / Graviton (arm64) with Lambda Web Adapter for response streaming. [#141]
- **New default Bedrock models** - Added Claude 4.5 Opus, Claude 4.6 Sonnet, and Claude 4.6 Opus to the model registry with pricing entries. [#141]
- **Lambda streaming heartbeats** - Converse Lambda emits `<heartbeat/>` every 15 seconds during idle streaming periods to prevent ALB connection drops on long-running agent responses. Client-side processor strips heartbeat markers and shows rotating stall-indicator status messages. [#141]
- **Strands tooling scripts** - `strands:setup`, `strands:test`, `strands:invoke`, `strands:validate` scripts in `services/pika/package.json` for local Python Lambda development. [#141]

### Changed

- **Default model upgrade** - `DEFAULT_ANTHROPIC_MODEL` → Claude 4.5 Sonnet (was Claude 3.5 Sonnet v2); `DEFAULT_VERIFICATION_MODEL` → Claude 4.5 Haiku (was Claude 3 Haiku). Removed decommissioned models from the registry: Claude 3 Sonnet, Claude 3 Opus, Claude 3.5 Haiku, Claude 3.5 Sonnet v2. Customers with pinned model IDs in agent definitions are unaffected. [#141]
- **ALB idle timeout** - Raised to 300s to match Lambda timeout. Prevents premature connection drops on long agent responses. [#141]
- **Session title generation** - Now uses Haiku (cheaper, sufficient for title generation) instead of Sonnet, wrapped in try/catch so title failures never block message persistence, with defensive response parsing. [#141]
- **CDK headless deploys** - `cdk:deploy` script now includes `--require-approval never` so IAM changes don't block on TTY prompts in CI. [#141]
- **Dependencies** - Bumped `aws-cdk-lib` → `^2.249.0` and `aws-cdk` → `^2.1118.0` (required for `Runtime.PYTHON_3_14`). [#141]

### Fixed

- **Collaborator response rendering** - Post-processor Lambda rewritten to handle both Converse API envelope formats and unwrap `AgentCommunication__sendMessage` tool-use envelopes. Fixes raw JSON envelopes, literal `\n` strings, broken chart data, and "Oops! Something glitched" errors in multi-agent responses. [#141]
- **Streaming JSON envelope handling** - Buffer JSON envelope chunks in `onChunk` and extract clean content in `onEnd` (instead of calling `extractTextFromRawResponse()` per-chunk). Includes `onError` flush and defense-in-depth safety nets. [#141]
- **JSON sanitization** - Trim and escape control characters before `JSON.parse` in the post-processor — workaround for Bedrock streaming occasionally emitting unescaped control characters in collaborator JSON. [#141]
- **Verification model ID** - Add `us.` inference-profile prefix to verification model invocations to prevent `ValidationException` → uncaught `JSON.parse('')` → "Oops!" user-facing error. Added empty/error response guards in `invokeAgentToVerifyAnswer`. [#141]
- **Inference profile custom resource churn** - Removed `timestamp` property that was forcing CloudFormation to recreate inference profiles on every deployment. [#141]

---

## [0.24.0] - 2026-03-30

### Added

- **Semantic directive injection for collaborator agents** - Collaborator agents now receive runtime-resolved semantic directives alongside the top-level agent. Directives are resolved in parallel using `Promise.allSettled` (one failure doesn't block others) and injected into each collaborator's instruction within an `<additional-instructions>` XML block. A 20K-char size budget with relevance-ranked truncation prevents context window flooding. Per-collaborator directive traces are emitted for admin debugging. [#140]

### Changed

- **Relevance-ordered directive selection** - The LLM prompt for selecting applicable directives now requests IDs ordered from most relevant to least relevant, enabling budget-aware truncation to drop the least important directives first. [#140]

### Fixed

- **Timer leak in transformCustomUserData hook** - The `setTimeout` used for the 5-second hook timeout is now captured and cleared in a `finally` block, preventing a resource leak when the hook resolves before the timer fires. Also removed a dead `if (transformCustomUserData)` guard (the function is a static import, always truthy) and switched from `||` to `??` (nullish coalescing) so falsy-but-valid values like `0`, `""`, or `false` are preserved. [#140]
- **userType and roles not persisted in DynamoDB** - `updateUser()` now includes `userType` and `roles` in the DynamoDB update expression, so auth-provider values are written back on login instead of silently dropped. Fixes a bug where users with missing `userType` would be defaulted to `external-user` and lose access to internal-only resources. [#140]

---

## [0.23.2] - 2026-03-12

### Fixed

- **Raw Bedrock API response JSON displayed in multi-agent chat output** - Added `extractTextFromRawResponse()` to detect and extract text content from raw Converse API response objects that Bedrock now passes through in multi-agent collaboration chunks. When a collaborator agent uses `AgentCommunication__sendMessage`, Bedrock may send the entire raw response envelope instead of just the text — this fix parses it and extracts the clean content, falling back to the original chunk if parsing fails.

---

## [0.23.1] - 2026-03-12

### Fixed

- **Agent model ID resolution for Bedrock InvokeInlineAgent** - Added `resolveModelId()` that maps bare model IDs (e.g. `anthropic.claude-sonnet-4-5-20250929-v1:0`) to their inference profile equivalents (`us.anthropic.claude-…`) or env-overridden ARNs before passing to Bedrock. Fixes `ValidationException` when agent definitions use bare model IDs instead of inference profile IDs. Applied at all three invocation points: main agent, collaborators, and verification model. [#136]

---

## [0.23.0] - 2026-03-12

### Added

- **Server Hooks Extension Point** - New `transformCustomUserData` hook lets consumers enrich, validate, or transform `customUserData` before it reaches the converse Lambda. Configure in `$lib/custom/server-hooks.ts` — the file is sync-protected so your customizations survive pika updates. Includes 5-second timeout, undefined guard, and graceful error fallback. See [Server Hooks guide](/guides/customization/server-hooks/) for examples and best practices. [#133]

---

## [0.22.1] - 2026-03-10

### Fixed

- **External users unable to see chat apps on home page** - Fixed property name mismatch in `+layout.server.ts` where `userTypesAllowed` was mapped instead of `userTypes` when building the `ChatAppLite` array. This caused the client-side external-user filter to always default to `['internal-user']`, hiding all chat apps from external users. Internal users were unaffected.

---

## [0.22.0] - 2026-03-09

### Added

- **CLI: Non-interactive sync mode** - New `--yes` flag for `pika sync` auto-confirms all prompts, enabling use in CI/CD pipelines and automated agent workflows. When `--yes` is passed, the sync confirmation prompt is skipped and breaking changes are auto-acknowledged. Existing interactive behavior is unchanged without the flag.
  - Run `npm install -g pika-app@latest` to get the updated CLI

---

## [0.21.0] - 2026-03-04

### Added

- **Non-interactive release mode** - Release tooling now supports `--non-interactive` for CI/CD pipelines and AI agent workflows. A unified `pnpm release --non-interactive` command auto-detects version bump type from branch prefix, gathers git context, and outputs a self-contained prompt to stdout — enabling fully automated release documentation workflows.

- **AGENTS.md for AI agent context** - New `AGENTS.md` file at the repository root provides structured context for AI agents working in the codebase, including architecture overview, conventions, and key patterns.

### Changed

- **CLI: AGENTS.md is now a protected area** - `AGENTS.md` is included in the protected areas list for `pika sync` and `pika create-app`, so downstream projects can customize their own agent context file without it being overwritten on sync.

---

## [0.20.2] - 2026-03-03

### Fixed

- **Model ID validation accepts base model IDs** - `MODEL_ID_TO_MODEL` now registers non-prefixed base model IDs (e.g. `anthropic.claude-sonnet-4-5-20250929-v1:0`) as aliases for cross-region models that use a `us.` prefix. Previously, the chat-admin API rejected base model IDs sent by ai-agents when updating the foundation model on agents, returning a 400 error.

---

## [0.20.1] - 2026-03-03

### Fixed

- **Session ID visible to all users** - The Session ID in the chat titlebar info panel is now visible to all users, not just internal users. External users can now copy the session ID for support and troubleshooting purposes.

---

## [0.20.0] - 2026-02-26

### Added

- **Custom field for agent definitions** - Store arbitrary key/value data on agent definitions via the new `custom` property. Pika stores and passes through data without interpretation, enabling downstream systems to attach configuration, metadata, or feature flags to agents. Max 100KB serialized (DynamoDB 400KB item limit is shared across all agent attributes).

- **Foundation model selection for agents** - `foundationModel` and `verificationFoundationModel` are now updateable via the chat-admin API, allowing you to change an agent's Bedrock model without a full replace. Model IDs are validated against the known Bedrock model registry (`MODEL_ID_TO_MODEL`) at creation and update time.

### Changed

- **Updateable agent definition fields** - `foundationModel`, `verificationFoundationModel`, and `custom` are now included in the allowlist for agent updates via the chat-admin API.

- **Model ID validation** - Agent creation and updates now validate `foundationModel` and `verificationFoundationModel` against the known Bedrock model/inference profile registry, returning a clear error if an invalid ID is provided.

- **Documentation** - Agent Definition reference and Agent Tool type reference updated with `custom` field documentation, model field validation rules, and expanded updateable fields.

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.20.0) for @since 0.20.0 to find all type definitions that were added, updated, or removed in this release.

---

## [0.19.5] - 2026-02-23

### Added

- **Session context for collaborators** - Supervisor agents can pass session context (e.g. `userId`, `currentDate`, `timezone`, user attributes) to collaborators via `collaboratorContextFields`. Set an array of keys on the supervisor's agent definition; those keys are injected into each collaborator's instruction as a `<session-context>` XML block so collaborators can use user and session data. See [Multi-Agent Collaboration](/guides/agent-development/multi-agent-collaboration) — "Passing session context to collaborators".

### Changed

- **Updateable agent definition fields** - `collaboratorContextFields` and `collaborators` are now included in the allowlist for agent updates via the chat-admin API, so existing agents can be updated with these fields without a full replace.

- **Documentation** - Multi-Agent Collaboration guide now includes a "Passing session context to collaborators" section with configuration steps and examples; Agent Definition reference updated for `collaboratorContextFields` and the expanded updateable fields.

---

## [0.19.4] - 2026-02-17

### Fixed

- **Admin Settings Button Accessible on All Pages** - Moved the settings button from the General Settings page to the admin titlebar so it's available across all admin pages
    - New dropdown menu provides quick access to chatbot settings, user info with copy-to-clipboard, and logout
    - Previously, the settings gear icon was only visible on the General Settings page

---

## [0.19.3] - 2026-02-13

### Fixed

- **Collaborator action groups: requireConfirmation** - Normalized `requireConfirmation` to `'DISABLED'` when it would otherwise be null on collaborator action group functions before invoking the agent, preventing AWS Bedrock invocation failures caused by sending null

---

## [0.19.2] - 2026-02-09

### Fixed

- **Chat Titlebar Blocked by Content** - Settings and navigation buttons in the chat titlebar were inaccessible due to content overlapping
    - Added proper z-index stacking to the chat titlebar so it stays above scrolling content
    - Fixed main layout container to use flex-based sizing (`flex-1 min-h-0`) instead of fixed height, preventing content overflow

---

## [0.19.1] - 2026-02-05

### Fixed

- **CLI Sync: Framework-Internal File Leak** - `pika sync` no longer delivers framework-internal files to user projects
    - `.github/` directory, `RELEASING.md`, and `RELEASE-SYSTEM-SUMMARY.md` were incorrectly synced via the new first-time delivery logic
    - Added `.github/**` to the directory skip list and a dedicated file-level check for framework-internal files
    - Separated directory skip logic (glob patterns) from file skip logic (explicit basename list) to prevent false positives

- **CLI Create-App: Missing Artifact Cleanup** - `pika create-app` now removes `RELEASING.md` and `RELEASE-SYSTEM-SUMMARY.md` from new projects
    - These framework release process documents were not included in the cleanup list

### Changed

- **CLI Package Published** - Published pika-app CLI version 1.4.4 to npm
    - Run `npm install -g pika-app@latest` to get the updated CLI

---

## [0.19.0] - 2026-02-05

### Added

- **Custom Logout Dialog** - Registry pattern to replace the default logout dialog with a custom Svelte component
    - Create a custom Svelte component with full control over appearance, actions, and pre-logout operations
    - Register via `$lib/custom/logout-dialog.ts` - export your component or `null` to use the default
    - Component receives `open`, `onOpenChange`, `logoutFeature`, and `stage` props
    - Access `AppState` via `getContext('appState')` for user data, custom data, and feature configuration
    - Typed props contract via exported `CustomLogoutDialogProps` interface
    - New documentation: [Custom Logout Dialog](/guides/customization/custom-logout-dialog/)

- **Client Lifecycle Hooks** - Extension points for running custom client-side code during page load and polling
    - `onInit` hook runs once during layout initialization for one-time setup (e.g., fetching external session data)
    - `onPoll` hook runs on each polling interval to keep client-side state current
    - Both hooks receive `appState`, `stage`, and SvelteKit's `fetchFn` for environment-aware API calls
    - Store fetched data in `user.customData` via `appState.updateUser()` for use across extension points
    - Configure in `$lib/custom/client-lifecycle.ts` - export functions or `null` to disable
    - New documentation: [Client Lifecycle Hooks](/guides/customization/client-lifecycle-hooks/)

- **Logout Redirect Parameter** - `/logout-now` endpoint supports `redirect_to` query parameter for post-logout navigation
    - `redirect_to` parameter takes highest priority, then auth provider return, then default `/login`
    - Security validation rejects absolute URLs, protocol-relative URLs, javascript/data URLs, and path traversal
    - Enables custom logout dialogs to control where users land after logout (e.g., home page instead of login)

### Changed

- **CLI Sync: Protected Area First-Time Delivery** - Protected areas are now delivered on first sync when they don't exist locally
    - Previously, `pika sync` would skip all protected areas entirely, even on first setup
    - Now syncs protected files that don't exist yet, preserving existing files as before
    - Recurses into protected directories to find and deliver any missing files
    - Ensures new extension points (e.g., `client-lifecycle.ts`, `logout-dialog.ts`) are delivered to existing projects

- **CLI Package Published** - Published pika-app CLI version 1.4.0 to npm
    - Run `npm install -g pika-app@latest` to get the updated CLI

---

## [0.18.5] - 2026-01-26

### Added

- **Stage Placeholder in Web Component URLs** - Use `{{stage}}` placeholder in web component URLs for stage-specific deployments
    - Placeholder is automatically substituted with actual stage value at deploy time
    - Enables "build once, deploy to any stage" workflow for external web component hosting

### Changed

- **Tag Definition Custom Resource API** - Updated CloudFormation custom resource properties
    - Now uses `Stage` and `TagDefData` properties instead of `Action` and `TagDefinition`

---

## [0.18.4] - 2026-01-26

### Fixed

- Various widget system fixes

---

## [0.18.3] - 2026-01-25

### Fixed

- **Hero Restoration on Companion Mode Exit** - Hero now properly restores when closing canvas in companion mode
    - Tracks whether hero existed before companion mode started (not just visibility)
    - Handles widgets that call `hideHero()` before opening companion mode canvas
    - Hero automatically shows again when companion mode exits

- **Companion Mode Minimize Button Position** - Adjusted minimize button (>>) position to avoid overlapping with chat input

---

## [0.18.2] - 2026-01-25

### Changed

- **Hero Widget Persistence** - Hero widgets now persist in DOM when hidden via `hideHero()`
    - Web component stays alive (hidden via CSS) rather than being destroyed
    - Use `heroDidShow` event to refresh data when hero becomes visible again
    - Preserves widget state (scroll position, form inputs) across visibility changes

- **Companion Mode Titlebar** - Sidebar toggle and new chat icons now hidden when canvas widget is open in companion mode

### Fixed

- **Hero Widget Stability** - Fixed hero web component being destroyed when hidden
    - Hero no longer remounts when toggling visibility
    - Eliminates duplicate hero instances on show/hide cycles

- **Static Widget Re-injection** - Fixed static widgets being re-injected when toggling companion mode
    - Static widget tracking now persists in ChatAppState across component remounts
    - Prevents duplicate orchestrator/initializer instances

- **Widget Injection Race Conditions** - Added synchronous guards to prevent duplicate widget creation
    - Hero, canvas, and static widget injection now protected against concurrent injection attempts
    - Fixes edge case where effect could run twice before first injection completed

- **Layout Stability** - Fixed chat component remounting when toggling companion mode
    - Children now rendered in stable DOM location using CSS flex-direction for layout changes
    - Prevents widget state loss during companion mode transitions

---

## [0.18.1] - 2026-01-25

### Fixed

- **Hero Minimized Position** - Collapsed hero now moves to top-left position alongside spotlight

---

## [0.18.0] - 2026-01-24

### Added

- **Intent Router** - Fast LLM-based command classification for instant responses (~200-400ms)
    - Intercepts user messages before Bedrock agent, routes to handlers for known intents
    - Uses Claude 3 Haiku for fast classification with configurable confidence threshold
    - Two execution modes: `direct` (execute command immediately) and `dispatch` (send to orchestrator widget)
    - Template interpolation with `{{context.x.y}}` syntax for dynamic responses
    - Commands defined on tag definitions via `intentRouterCommands` array
    - Orchestrator pattern for complex command logic with `registerIntentRouterHandler()`
    - Admin UI for managing commands at `/admin/tag-definitions`
    - Mock classifications support for local development

- **Collapsible Hero Widget** - Hero can now collapse to a compact header bar
    - `collapseHero()`, `expandHero()`, `toggleHeroCollapsed()` API methods
    - `heroCollapsed` property to check collapsed state
    - User-friendly collapse/expand button in hero chrome

- **Hero Sizing Configuration** - Control hero widget dimensions via tag definition
    - `minWidth`, `maxWidth` constraints (defaults: `200px`, `90%`)
    - `minHeight`, `maxHeight` constraints (defaults: `100`, `600` pixels)
    - Optional `width`, `height` for fixed dimensions
    - Hero container always horizontally centered

- **Suggest Question API** - Pre-fill chat input for AI helper buttons
    - `suggestQuestion(text, options?)` method on ChatAppState
    - Options: `focus`, `highlight`, `expandChatPane` (all default to true)
    - Automatically expands chat pane in companion mode
    - `questionSuggested` event for input highlight animation

- **Widget Ready Event** - Signal when widget has finished initializing
    - `signalWidgetReady(instanceId)` method for widgets to signal readiness
    - `widgetReady` event for coordinating sequential widget interactions
    - Prevents race conditions when sending commands to loading widgets

- **Hero Lifecycle Events** - Detailed events for hero state changes
    - `heroWillShow`, `heroDidShow` - Before/after hero becomes visible
    - `heroWillHide`, `heroDidHide` - Before/after hero is hidden
    - `heroCollapse`, `heroExpand` - When hero collapses/expands

- **Spotlight Events** - `spotlightShow`, `spotlightHide` events

- **Widget Tag ID in Context** - `ctx.tagId` automatically provided to widgets
    - No need to hardcode tag IDs in widget code
    - Useful for Intent Router handler registration

- **`bg-gray-25` Theme Color** - Nearly off-white background for subtle differentiation
    - Light mode: `oklch(0.9901 0.0013 90)`
    - Dark mode: `oklch(0.16 0.025 258)`
    - Used in companion mode chat pane styling

### Changed

- **Hero Context Configuration** - Extended `HeroContextConfig` with `sizing` property
- **Spotlight Initialization** - Now checks resolved widgets (respecting user preferences) for `startCollapsed`
- **TooltipPlus Component** - Added `side`, `sideOffset`, `contentClass` props for positioning control
- **Weather Sample** - Updated with hero widget demonstrating command quick actions

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.18.0) for @since 0.18.0 to find all type definitions that were added, updated, or removed in this release.

---

## [0.17.0] - 2026-01-21

### Added

- **Hero Rendering Context** - New singleton widget area for dominant display elements
    - Renders prominently below spotlight, above chat input
    - API-controlled visibility via `showHero()`, `hideHero()`, `closeHero()`
    - Unlike spotlight, hero can be completely destroyed and recreated
    - Configurable sizing with `minHeight`, `maxHeight`, `preferredHeight`

- **Companion Mode** - Application-first UX where canvas widgets become primary
    - Enable via `companionMode: true` in canvas widget options
    - Chat pane becomes compact with reduced padding and font sizes
    - Spotlight and hero widgets hidden during companion mode
    - Chat history minimized to focus on canvas widget

- **Chat Pane Minimize** - Users can minimize chat to a compact strip
    - Enable via `chatPaneMinimized: true` in canvas widget options
    - Minimized strip shows AI icon for easy expansion
    - `setChatPaneMinimized(boolean)` API for programmatic control
    - `isChatPaneMinimized` getter to check current state

- **Event System** - Subscribe to framework state changes
    - `widgetOpen` / `widgetClose` - Any widget lifecycle
    - `canvasOpen` / `canvasClose` - Canvas widget lifecycle
    - `companionModeEnter` / `companionModeExit` - Companion mode changes
    - `chatPaneMinimized` / `chatPaneExpanded` - Chat pane visibility
    - `heroShow` / `heroHide` - Hero widget visibility
    - Automatic cleanup when `instanceId` passed to `addEventListener()`

- **Full Control Canvas Widgets** - Widgets can render their own chrome
    - Enable via `fullControl: true` in canvas widget options
    - Framework hides title bar, widget provides its own UI
    - `requestCanvasClose()` to trigger framework close with confirmation

- **Close Configuration** - Configure canvas close behavior
    - `confirmOnClose` to show confirmation dialog
    - `confirmTitle`, `confirmMessage` for custom dialog content
    - `confirmButtonLabel`, `cancelButtonLabel` for custom button text
    - Works with both framework chrome and `fullControl` widgets

### Changed

- **renderTag Context** - Now accepts `'hero'` as valid rendering context
- **Canvas Widget Options** - Extended with `companionMode`, `fullControl`, `closeConfig`

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.17.0) for @since 0.17.0 to find all type definitions that were added, updated, or removed in this release.

### Migration

See [Upgrading to 0.17.0](/platform/releases/migration-guides/upgrading-to-0-17-0/) for detailed migration instructions.

## [0.16.8] - 2026-01-20

### Changed

- **CLI Package Published** - Published pika-app CLI version 1.3.1 to npm with sync fixes from 0.16.6 and 0.16.7
    - Run `npm install -g pika-app@latest` to get the updated CLI

## [0.16.7] - 2026-01-20

### Fixed

- **Sync Protected Areas Config Loading** - Fixed `__dirname` error preventing protected areas config from loading
    - The CLI uses ES modules where `__dirname` is not available, causing the protected areas config file to fail to load
    - Added ES module compatible `__dirname` using `fileURLToPath(import.meta.url)`
    - Added `apps/pika-chat/src/lib/custom/**` and `apps/pika-chat/static/custom/**` to fallback protected areas list
    - Ensures custom directories are always protected even if config file cannot be loaded

## [0.16.6] - 2026-01-19

### Fixed

- **Sync Protected Areas Bug** - Fixed glob patterns not protecting parent directories
    - Pattern `path/to/custom/**` now correctly protects the `custom` directory itself, not just its contents
    - Previously, directories matching the parent of a `/**` glob would be deleted during sync

## [0.16.5] - 2026-01-19

### Added

- **`destructive-bg` Theme Variable** - Added missing semantic background color for destructive/error states
    - Completes the semantic color pattern: `success-bg`, `warning-bg`, `info-bg`, `ai-bg`, `destructive-bg`
    - Light mode default: `oklch(0.95 0.08 25)` (light red)
    - Dark mode default: `oklch(0.25 0.10 25)` (dark red)
    - Use for error alerts, validation messages, and destructive action backgrounds

### Changed

- **Documentation** - Updated theming guide to use `destructive-bg` instead of legacy `danger-bg` name

## [0.16.4] - 2026-01-19

### Added

- **Home Page Redesign** - Complete redesign of the AI Assistants landing page with modern, marketing-focused layout
    - Clean header with customizable logo, title, and settings menu
    - Hero section with configurable subtitle text
    - Card-based assistant grid with hover effects and "Launch Assistant" CTA
    - Search bar that auto-appears when 6+ assistants are available
    - Configurable logo with light/dark mode support (`logo`, `logoHeight`, `logoGap`)
    - New `subtitle` property replaces deprecated `welcomeMessage`
    - `navigationButtonText` to customize sidebar return button (default: "AI Assistants")
    - `searchEnabled` option: `true`, `false`, or `'auto'` (shows at 6+ assistants)

- **Custom Assistant Icons** - Per-assistant icon customization on home page cards
    - `icon` property on `ChatAppLite` interface for assistant-specific icons
    - `defaultAssistantIcon` in `HomePageSiteFeature` for global default icon
    - `assistantIconSize` to control icon size inside card containers (default: 24px)
    - New default AI sparkles SVG icon at `/default-ai-sparkles.svg`

- **Custom Header Icon** - Customize or replace the AI sparkle icon in chat app headers
    - `chatAppHeaderIcon` in theme config - single URL or `{ light, dark }` object
    - CSS variables for fine control: `chat-app-icon`, `chat-app-header-icon-height`, `chat-app-header-icon-gap`
    - Automatic dark mode switching via MutationObserver

- **Protected Assets Directory** - New `apps/pika-chat/static/custom/assets/` directory
    - Protected from `pika sync` updates for safe storage of custom logos and icons
    - Files served at `/custom/assets/` URL path

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.16.4) for @since 0.16.4 to find all type definitions that were added, updated, or removed in this release.

### Changed

- **"Chat Apps" renamed to "AI Assistants"** - Updated terminology throughout the application
    - Home page title defaults to "AI Assistants"
    - Navigation button defaults to "AI Assistants" instead of "Home Page"
    - Card CTA changed from "Start Chat" to "Launch Assistant"
- **Settings Dropdown Menus** - Improved visual design using proper shadcn `DropdownMenu.Label` components
    - Removed awkward background box around user info
    - Cleaner integration with dropdown menu styling
- **Documentation** - Comprehensive updates to UI customization guide
    - Added visual layout diagram showing all configuration options
    - Complete examples with grouped settings by purpose
    - New sections for logo, icon, and access control customization

### Deprecated

- `welcomeMessage` in `HomePageSiteFeature` - Use `subtitle` instead

## [0.16.3] - 2026-01-19

### Changed

- **Theme File Organization** - Simplified theme file structure for clearer workflow
    - Renamed `theme-config.ts` to `sample-purple-theme.ts` to clarify it's a sample to copy
    - Removed redundant `examples/` folder (sample theme serves as the example)
    - Updated documentation with new "copy and customize" workflow

### Fixed

- **Theme Vite Plugin** - Fixed config loading to use proper TypeScript module resolution
    - Now uses jiti to load pika-config.ts and theme config instead of regex parsing
    - Properly reads `themeConfigPath` from pika-config.ts dynamically
- **Theme CLI Commands** - Fixed hardcoded theme path references
    - `pika theme check/update/list` now read the actual `themeConfigPath` from config
    - `pika sync` theme schema check now uses configured path
- **Release Tool** - Fixed version detection using stale local main branch
    - Now reads from `origin/main` instead of local `main` for accurate latest version

## [0.16.2] - 2026-01-19

### Fixed

- **Release Tooling** - Improved release prompt templates to ensure complete documentation updates
    - Release prompts now require updating `index.mdoc` for ALL releases (not just breaking changes)
    - Added missing 0.16.0 and 0.16.1 content to releases overview page

## [0.16.1] - 2026-01-19

### Fixed

- **Documentation Build Error** - Fixed theming guide causing Astro build failures
    - Corrected markdoc syntax from `{% tab %}` to `{% tabitem %}` in theming documentation
    - Added UI Theming guide to sidebar navigation under Guides → Customization

## [0.16.0] - 2026-01-19

### Added

- **UI Theming System** - Complete theming system for customizing colors, typography, and visual styling
    - New `customTheme` configuration in `siteFeatures.uiCustomization` to enable custom themes
    - Sample theme at `apps/pika-chat/src/lib/custom/sample-purple-theme.ts` - copy and customize for your brand
    - Semantic CSS variables for brand colors (`primary`, `secondary`, `destructive`), surfaces (`background`, `card`, `muted`), borders, status colors (`success`, `warning`, `info`, `ai`), sidebar, and charts
    - OKLCH color format for perceptually uniform, accessible color palettes
    - Full dark mode support with separate light/dark variable definitions
    - Custom color palettes for brand-specific shade variations
    - Hot Module Replacement (HMR) - theme changes take effect immediately without restart
    - Custom directory at `apps/pika-chat/src/lib/custom/` for theme files, protected from `pika sync`
    - Comprehensive theming documentation with visual references and examples

- **Theme CLI Commands** - New `pika theme` command for theme management
    - `pika theme check` - Verify theme schema version and see available updates
    - `pika theme update` - Add new theme variables when framework updates introduce them
    - `pika theme list` - Display all available CSS variables with descriptions and defaults
    - `pika theme docs` - Quick reference for theming system and OKLCH color format

- **Theme Schema Versioning** - Future-proof theme configuration with version tracking
    - Schema version in theme config enables notification of new theme variables
    - CLI commands help upgrade themes when new variables are added
    - Backward compatible - themes continue working without changes

- **Web Component Theme Access** - Programmatic access to theme values for custom components
    - `getThemeVariable(name)` - Read individual CSS variable values from the document
    - `getPikaThemeTokens()` - Get all semantic theme tokens as an object for use in web components
    - Enables consistent theming across embedded Pika components in host applications

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.16.0) for @since 0.16.0 to find all type definitions that were added, updated, or removed in this release.

### Changed

- **UI Consistency Improvements** - Standardized styling across admin components
    - Config section components updated for consistent visual treatment
    - Feature renderer components refined for better visual hierarchy
    - Session insights and analytics components polished for improved readability

### New TypeScript Interfaces

- `ThemeConfig` - Main theme configuration interface (`@since 0.16.0`)
- `CustomThemeConfig` - Configuration for enabling custom themes (`@since 0.16.0`)
- `SemanticColorVariable` - Type-safe semantic color variable names (`@since 0.16.0`)
- `ThemeSchemaChange` - Schema change tracking interface (`@since 0.16.0`)
- `ThemeVariableDoc` - Theme variable documentation interface (`@since 0.16.0`)
- `UiCustomizationFeature.customTheme` - New property for theme configuration (`@since 0.16.0`)
- `getThemeVariable()` - Function to read CSS variables (`@since 0.16.0`)
- `getPikaThemeTokens()` - Function to get all theme tokens (`@since 0.16.0`)

## [0.15.7] - 2026-01-14

### Fixed

- **KMS Key Tagging** - Fixed KMS key creation to always include required tags for IAM policy conditions
    - KMS keys now always include Project, Stage, and Purpose tags required for tag-based IAM policy conditions
    - Previously, keys created without component tags would fail IAM permission checks in ECS/container deployments
    - Added kms:GenerateDataKey permission to webapp IAM policy for cookie encryption operations
    - Changed KMS resource specification from wildcard to specific ARN pattern for better security

## [0.15.6] - 2026-01-14

### Fixed

- **KMS Permissions** - Fixed missing KMS permissions during initial key setup
    - Added required KMS permissions (TagResource, CreateAlias, GenerateDataKey, Decrypt, DescribeKey) for CDK deployment
    - Resolves permission errors during KMS key creation before tag-based conditions can apply
    - Ensures smooth infrastructure deployment without manual IAM intervention

## [0.15.5] - 2025-11-12

### Fixed

- **Chat session issue** - Fixed needing to refresh chat app state to see new messages
    - No longer need to refresh chat app state to see new messages

## [0.15.4] - 2025-11-04

### Fixed

- **Opensearch Type Issue** - Fixed minor opensearch type issue
    - Fixed issue where metrics were not corectly being transformed on way in/out of opensearch

## [0.15.3] - 2025-11-04

### Added

- **Cost Distribution Charts** - Added cost distribution charts to session analytics
    - Added cost distribution charts to session analytics

### Fixed

- **Auto Insights Runaway Issue** - Fixed auto insights runaway issue
    - Fixed data corruption issue allowing auto insights to run indefinitely (made self healing)

## [0.15.2] - 2025-11-03

### Fixed

- **Analtyics Backfill Tool** - Fixed analtyics tool flushing issuenot flushing messages to OpenSearch
    - Fixed issue where analytics tool was

## [0.15.1] - 2025-11-03

### Fixed

- **Backfill Tool** - Minor fix for robustness and performance of backfill tool
    - Fixed error handling and logging in backfill tool

## [0.15.0] - 2025-11-03

### Breaking Changes

- **Message Analytics & Search** - Enhanced session analytics with message-level insights and full-text message search
    - Requires running `update-session-mapping-for-messages.ts` tool BEFORE deployment
    - Adds `messages_summary` and `messages_analysis` fields to session index
    - If not run before deployment, OpenSearch will auto-index fields incorrectly
    - See [Migration Guide](https://pika.tools/platform/releases/migration-guides/upgrading-to-0-15-0)

### Added

- **Enhanced Session Analytics** - Dramatically improved user message analytics
    - Message-level metrics: total user messages, total assistant messages, average messages per session
    - Per-response cost and token metrics: average cost per response, tokens per response, execution duration
    - Timing analytics: response time, user think time, session duration, long gap detection
    - New time series chart showing user vs assistant message counts over time
    - Pre-computed statistics for 10-100x faster analytics queries
- **Message Content Search** - Session Insights search now includes message content
    - Search across message text, extracted LLM instructions, and model names
    - Returns sessions containing messages with matching terms
    - Seamless integration with existing session field search
- **Message Index** - New dedicated OpenSearch index for message documents
    - Full-text search on message content and LLM instructions
    - Searchable model field for filtering by AI model
    - Automatic replication from DynamoDB via Lambda stream handler
- **Migration Tools**
    - `update-session-mapping-for-messages.ts` - Update session index mapping (run BEFORE deployment)
    - `backfill-message-metadata/` - Backfill invocationMode and userType fields to existing messages
    - `backfill-messages-to-opensearch/` - Populate message index and session analytics fields

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.15.0) for @since 0.15.0 to find all type definitions that were added, updated, or removed in this release.

## [0.14.2] - 2025-11-02

### Improved

- **Admin Site Session Insights** - Improved admin site session insights feature

## [0.14.1] - 2025-11-01

### Fixed

- **Bedrock Inference Profile Stack Tags** - Fixed stack tags to ensure they are converted to required string type before being applied to Bedrock inference profiles

## [0.14.0] - 2025-11-01

### Added

- **Component Tags for Granular Cost Tracking** - Enhanced stack tagging system with component-level identification
    - New `componentTagNames` array in `stackTags` configuration enables tagging each infrastructure resource with its specific component name
    - Component tags applied to all AWS resources: Lambda functions, DynamoDB tables, S3 buckets, ECS clusters, Fargate services, KMS keys, OpenSearch domains, and Bedrock inference profiles
    - Enables granular cost analysis in AWS Cost Explorer - see costs for specific Lambda functions, DynamoDB tables, or inference profiles within each service
    - Example: Filter by AWS Lambda service, then group by `component` tag to see costs for `ConverseLambda`, `ChatbotApiLambda`, `KeyRotationLambda` separately
    - Particularly valuable for Bedrock costs - track which AI models (Claude 4 Sonnet, Claude 4.5 Haiku, etc.) consume the most
    - Helper method `applyComponentTags()` in custom-stack-defs.ts for easy tagging of custom infrastructure
    - Tag environment variable support for CloudFormation custom resources enables tagging of custom-created resources
    - New TypeScript property: `PikaConfig.stackTags.componentTagNames` with `@since 0.14.0` annotation
    - New documentation: Component Tags for Cost Tracking section in AWS CDK deployment guide
    - 500-byte limit enforced on combined tags overall size when CDK synth (docs include more details)

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.14.0) for @since 0.14.0 to find all type definitions that were added, updated, or removed in this release.

### Fixed

- **Inference Profile Tag Deduplication** - Fixed duplicate component tags causing Bedrock profile creation failures
    - Custom resource Lambda now properly deduplicates tags before creating inference profiles
    - Properties tags take precedence over environment variable tags when key conflicts occur
    - Prevents Bedrock API rejections due to duplicate tag keys

- **Custom Resource Re-invocation** - Fixed custom resources not updating on subsequent deployments
    - Added timestamp property to custom resources to force CloudFormation re-invocation on each deployment
    - Ensures tag updates and other changes are applied even when resource properties haven't changed

## [0.13.0] - 2025-10-31

### Added

- **Inference Profile Cost Tracking** - Automatic creation of named inference profiles for granular AI model cost analysis
    - Pika now automatically creates named inference profiles by copying AWS Bedrock's built-in profiles
    - Enables tracking costs for specific models (Claude 4 Sonnet, Claude 4.5 Haiku, Claude 4.5 Sonnet) in AWS Cost Explorer
    - Inference profiles follow naming pattern: `{stackName}-{profileName}` (e.g., `pika-test-claude-sonnet-4-5`)
    - All inference profiles are tagged with your configured `stackTags` for flexible cost allocation
    - Automatic component tagging for each profile (e.g., `component: Claude4_5SonnetInferenceProfile`)
    - Created during backend stack deployment with no additional configuration required
    - New documentation: [Track AI Model Costs](/guides/admin/track-costs/) guide and [Inference Profile Names](/reference/configuration/inference-profiles/) reference

- **AWS Resource Tagging System** - Comprehensive tagging support for cost tracking, organization, and compliance
    - New `stackTags` configuration in `pika-config.ts` with three tag categories: `common`, `pikaServiceTags`, `pikaChatTags`
    - Dynamic placeholder support for tag values (e.g., `{stage}`, `{timestamp}`, `{accountId}`, `{region}`, `{pika.projNameKebabCase}`)
    - Tags applied to all AWS resources in CDK stacks including Lambda, DynamoDB, S3, CloudFront, and inference profiles
    - Automatic filtering of AWS system tags (`aws:*`, `cloudformation:*`) for inference profiles
    - Tag merging rules: stack-specific tags overwrite common tags on key conflicts
    - New TypeScript interface: `PikaConfig.stackTags` with `@since 0.13.0` annotation
    - New documentation: [Configure AWS Resource Tags](/guides/deployment/aws-resource-tags/) guide and [Stack Tags Configuration](/reference/configuration/stack-tags/) reference

- **Markdown Renderer Factory** - Centralized markdown-to-HTML conversion with caching
    - New factory function for creating and caching markdown-it renderer instances
    - Configurable options: HTML support, linkify, typographer, line breaks, syntax highlighting
    - Cache key support for different highlight function configurations
    - Available in web components via `appState.convertMarkdownToHtml(markdown, config?)`
    - New TypeScript interfaces: `MarkdownRendererConfig` and `IAppState.convertMarkdownToHtml()` with `@since 0.13.0` annotations
    - New documentation: [Markdown Conversion API](/reference/api/markdown-conversion/) reference

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.13.0) for @since 0.13.0 to find all type definitions that were added, updated, or removed in this release.

### Changed

- **Custom Resource Lambda Functions** - Refactored to use shared utilities
    - Agent custom resource now uses lambda-custom-resource-util helpers
    - Chat app custom resource now uses lambda-custom-resource-util helpers
    - Memory custom resource now uses lambda-custom-resource-util helpers
    - Semantic directive custom resource now uses lambda-custom-resource-util helpers
    - Tag definition custom resource now uses lambda-custom-resource-util helpers
    - Improved error handling and logging consistency across all custom resources

- **AWS CDK Deployment Documentation** - Updated with tagging information
    - Added references to new inference profile cost tracking feature
    - Included information about automatic resource tagging

### Fixed

- Domain index Lambda now properly handles case sensitivity in domain comparisons

## [0.12.0] - 2025-10-31

### Added

- **Entity List Value Retrieval** - New required method for entity implementations in custom-data.ts
    - Added `getValuesForEntityList()` method to fetch entity display names by ID
    - Complements existing `getValuesForEntityAutoComplete()` for complete entity data flow
    - Required for displaying entity names in session analytics and admin UI
    - Returns `SimpleOption[]` with value/label pairs for entity display
    - New TypeScript interfaces: `GetValuesForEntityListRequest` and `GetValuesForEntityListResponse` with `@since 0.12.0` annotations
    - **Important**: When syncing from previous versions, this method must be manually added to `apps/pika-chat/src/routes/(auth)/api/site-admin/custom-data.ts`
    - Can return empty array or undefined if entity feature is not being used

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.12.0) for @since 0.12.0 to find all type definitions that were added, updated, or removed in this release.

### Changed

- **Session Analytics UI Improvements** - Enhanced admin site analytics interface
    - Improved visual design and layout of session analytics dashboard
    - Better organization of filters and controls
    - Enhanced date range selection with popup calendar
    - Improved chart rendering and data visualization
    - More intuitive entity filtering interface
    - Refined toggle groups for invocation mode and user type filters

### Fixed

- Session analytics entity display now properly shows entity names instead of IDs

## [0.11.3] - 2025-10-30

### Fixed

- **pika-cli Sync Command** - Improved temp file handling and visual diff functionality
    - Changed temp directory location from project directory to OS temp directory
    - Added automatic cleanup of old `pika-sync-*` temp directories
    - Fixed `--visualdiff` mode to keep temp files available for editor review
    - Fixed visual diff command execution using spawn instead of exec for better argument handling
    - Added informative logging about temp file location when using `--visualdiff`
- **Site Admin General Settings** - Fixed page header right snippet not being assigned
- **OpenSearch Error Logging** - Improved error message logging for source filtering failures

## [0.11.2] - 2025-10-30

### Fixed

- **CI/CD Pipeline** - Fixed pnpm lockfile synchronization issue
    - Resolved `ERR_PNPM_OUTDATED_LOCKFILE` error in GitHub Actions workflows
    - Regenerated lockfile to sync dependency ordering with package.json files
    - Ensures successful frozen-lockfile installation in CI environments

## [0.11.1] - 2025-10-30

### Fixed

- **Site Admin Type Safety** - Improved TypeScript type handling in site admin pages
    - Removed unnecessary `as any` type casts for page header snippets
    - Fixed type safety in chat apps, general settings, instruction augmentation, memory, session analytics, and session insights pages
    - Cleaned up TODO comments about type fixes

## [0.11.0] - 2025-10-30

### Breaking Changes

- **OpenSearch Keyword Field Migration Required** - Session analytics now uses dedicated keyword fields for aggregations
    - Requires running `update-session-mapping.ts` to add new fields to OpenSearch index
    - Requires running `copy-to-keyword-fields.ts` to populate keyword fields for existing sessions
    - New fields: `invocation_mode_keyword`, `user_type_keyword`, `source_keyword`
    - Original text fields remain unchanged (additive-only migration)
    - See [Migration Guide](https://pika.tools/platform/releases/migration-guides/upgrading-to-0-11-0)

- **User Type Migration Required** - Chat sessions now include user type classification
    - Requires running `backfill-session-metadata/` tool to add `user_type` field to existing sessions
    - Enables filtering sessions by internal vs external users in analytics
    - See [Migration Guide](https://pika.tools/platform/releases/migration-guides/upgrading-to-0-11-0)

- **WidgetAction Callback Signature Changed** - Widget action callbacks now receive context object
    - Old: `callback: () => void | Promise<void>`
    - New: `callback: (context: WidgetCallbackContext) => void | Promise<void>`
    - Provides access to widget element, instanceId, and full PikaWCContext
    - Update all custom widget action callbacks to accept the context parameter
    - See [`WidgetCallbackContext` documentation](https://pika.tools/reference/ui-components/custom-components#WidgetCallbackContext)

### Added

- **Enhanced Session Analytics Dashboard** - Comprehensive analytics with advanced filtering and aggregations
    - Filter sessions by invocation mode (agent, tool, autonomous, component)
    - Filter sessions by user type (internal-user, external-user)
    - Filter sessions by source (user, component-as-user, component)
    - Cost aggregations by invocation mode with visual charts
    - Session count trends and distribution visualizations
    - Export session data with all filters applied

- **Widget Metadata System** - Dynamic UI chrome for widgets across all rendering contexts
    - Set title, icon, loading status, and custom actions for widgets
    - Metadata can be set initially via `renderTag()` or dynamically via `getWidgetMetadataAPI()`
    - Support for spotlight, canvas, and dialog widgets
    - Actions can be primary buttons or overflow menu items
    - Widget actions receive full context including element reference
    - `SpotlightWidgetDefinition` now includes optional `metadata` field

- **Dynamic Widget Registration for Canvas/Dialog** - No tag definitions required
    - Canvas and dialog rendering contexts now auto-generate tag definitions when needed
    - Eliminates need for manual tag definition creation during development
    - Auto-enables requested rendering context if tag exists but context is disabled
    - Seamlessly integrates with manually registered spotlight widgets

- **Widget Context API** - New method for accessing widget context
    - `getWidgetContext(instanceId)` returns full `PikaWCContext` for any widget instance
    - Enables widgets to access context from action callbacks
    - Provides element reference, instance ID, app state, and data

- **Type Organization Improvements** - Better TypeScript type definitions
    - Moved `WidgetAction`, `WidgetMetadata`, `WidgetMetadataState`, and `SpotlightWidgetDefinition` to `webcomp-types.ts`
    - Added `@since 0.11.0` annotations for all new and updated types
    - Improved JSDoc documentation for widget-related interfaces

- **Automatic User Profile Sync** - Framework automatically syncs updated user information from auth provider
    - Detects when auth provider returns updated `firstName` or `lastName` for existing users
    - Automatically updates `chat-user` table when profile information changes
    - No manual sync required - happens seamlessly during authentication
    - Ensures user display names stay current across the platform

- **Migration Tooling** - Scripts for data migration
    - `update-session-mapping.ts` - Add keyword fields to OpenSearch session index
    - `copy-to-keyword-fields.ts` - Copy data to keyword fields for existing sessions
    - `backfill-session-metadata/` - Add user type to existing chat sessions

**Find All Type Changes for This Release:**

[Search the repository](https://github.com/rithum/pika/search?q=%40since+0.11.0) for @since 0.11.0 to find all type definitions that were added, updated, or removed in this release.

### Changed

- **Widget Metadata Flow** - Unified metadata management
    - Metadata from `renderTag()` is now copied to centralized `widgetMetadata` map after injection
    - `widgetMetadata.get(instanceId)` is now the single source of truth after initialization
    - Dynamic metadata updates via `getWidgetMetadataAPI()` immediately reflect in UI
    - Applies consistently across spotlight, canvas, and dialog contexts

- **Session Analytics Backend** - OpenSearch query improvements
    - All analytics queries now use keyword fields for aggregations
    - Added `_source` filtering to exclude keyword fields from results
    - Improved query performance with proper field type usage

### Fixed

- Canvas and dialog widgets now properly respect initial metadata provided to `renderTag()`
- Widget action button callbacks now receive proper context with element and instance references
- Metadata updates via `getWidgetMetadataAPI()` now immediately reflect in canvas and dialog renderers

## [0.10.0] - 2025-10-28

### Added

- **Dynamic Spotlight Widget Registration** - Web components can programmatically register themselves in spotlight at runtime
    - New `manuallyRegisterSpotlightWidget()` method for runtime widget registration
    - No database tag definitions required - perfect for development, testing, and dynamic scenarios
    - Configure via `SpotlightWidgetDefinition` interface: tag, scope, title, element name, and sizing
    - Control behavior with `autoCreateInstance`, `singleton`, `showInUnpinnedMenu`, and `displayOrder` options
    - Use cases: third-party integrations, conditional widgets, Virtual Tags Pattern
    - Integrates seamlessly with database-sourced tags and respects user preferences

- **Context-Aware Widgets** - Widgets can provide dynamic context to AI conversations
    - Implement `getContextForLlm()` method to declare available context sources
    - Intelligent LLM-based filtering automatically includes only relevant context
    - Smart deduplication via content hashing - unchanged context isn't resent
    - Time-based staleness detection with `maxAgeMs` for real-time data
    - User transparency with context chips showing active contexts in chat input
    - Users can manually add/remove contexts via "Add Context" menu
    - Call `chatAppState.updateWidgetContext(instanceId)` when context changes
    - Complete TypeScript interfaces: `ContextSourceDef`, `LLMContextItem`, `SentContextRecord`

- **Context Documentation** - Comprehensive guides for context-aware widgets
    - [Context-Aware Widgets Capability](/capabilities/customization/context-aware-widgets/) - Overview and benefits
    - [Provide Context from Widgets Guide](/guides/customization/widget-context/) - Implementation guide
    - [Widget Context API Reference](/reference/types/widget-context/) - API documentation
    - [AI-Driven UI Architecture](/why/approach/ai-driven-ui/) - Architectural philosophy

- **Widget Metadata in renderTag()** - Pass metadata directly when rendering
    - Optional `metadata` parameter sets title, icon, actions, and loading status at render time
    - Alternative to calling `setOrUpdateWidgetMetadata()` separately
    - Example: `renderTag('acme.widget', 'spotlight', data, { title: 'My Widget', lucideIconName: 'settings' })`

- **Auto-Enabled Canvas and Dialog Contexts** - Flexible rendering without explicit configuration
    - Canvas and dialog contexts auto-enable when requested via `renderTag()`
    - No longer requires explicit `renderingContexts` in tag definitions
    - Particularly useful for manually registered spotlight widgets

- **Enhanced Multi-Instance Widget Documentation** - Clearer guidance on `singleton: false`
    - Virtual Tags Pattern for saved configurations
    - Multiple monitors, comparison views, and workspace customization examples

## [0.9.0] - 2025-10-27

### Added

- **Complete Documentation Site Overhaul** - Brand new documentation experience built with Astro
    - Comprehensive documentation following Diátaxis framework (Tutorials, How-To Guides, Explanations, Reference)
    - New documentation structure:
        - **Why Pika** - Understanding the framework's approach and benefits
        - **Getting Started** - Installation, quickstart, hello world, and sample walkthrough
        - **Concepts** - Core philosophy, architecture, and how Pika works internally
        - **Capabilities** - Feature documentation organized by category (Core, Intelligence, Integration, Customization, Data & Memory, Enterprise)
        - **Guides** - Step-by-step how-to guides for agent development, authentication, customization, deployment, data management, admin tools, and intelligence features
        - **Reference** - API documentation, configuration reference, CLI commands, TypeScript types, and UI components
        - **Platform** - Community, contributing, releases, changelog, migration guides, and troubleshooting
    - Enhanced content with diagrams, code examples, and detailed explanations
    - Improved navigation with sidebar organization and search functionality
    - Custom Markdoc components for enhanced documentation presentation
    - Documentation generation prompt template for AI-assisted docs creation
- **Release Tooling Improvements** - Enhanced release management capabilities
    - Updated release prompt with comprehensive finalization workflow
    - Improved release.ts tooling for version management

## [0.8.0] - 2025-10-24

### Added

- **Widget Instance Registry** - Comprehensive tracking system for all rendered web components
    - Centralized registry accessible via `chatAppState.widgetInstances` Map
    - Tracks all widget types: spotlight, canvas, dialog, inline, and static contexts
    - Each instance includes: DOM element reference, instanceId, tagId, customElementName, renderingContext, tagDefinition, and creation timestamp
    - New public API methods: `registerWidgetInstance()`, `unregisterWidgetInstance()`, `getWidgetInstance()`
    - Automatic lifecycle tracking with proper cleanup when widgets are removed
    - Enables cross-widget communication, debugging, and programmatic widget manipulation
    - Memory leak prevention with automatic unregistration via Svelte `onDestroy` for inline widgets
    - Enhanced `injectChatAppWebComponent()` to return both `instanceId` and `element` reference
    - Comprehensive documentation in [Building Web Components](https://pika.tools/guides/customization/build-web-components#Accessing-All-Widget-Instances) guide

## [0.7.0] - 2025-10-24

### Added

- **Web Component Initialization Enhancement** - Direct property and attribute setting when rendering components
    - New `DataForWidget` interface with three reserved fields: `attributes`, `properties`, and `onReady`
    - `attributes` - Set as HTML attributes (stringified) and also as properties if they exist on the element
    - `properties` - Set as JavaScript properties only (not as HTML attributes), ideal for complex objects, arrays, functions
    - `onReady` - Callback invoked when component is created and ready, before it's added to the DOM
    - Provides element reference, instance ID, and full Pika context in the callback
    - Perfect for passing configuration, initial data, or complex objects to web components
    - Comprehensive documentation with examples in [Building Web Components](https://pika.tools/guides/customization/build-web-components#Initializing-Components-with-Data) guide

## [0.6.2] - 2025-10-22

### Fixed

- Chat input textarea now properly shrinks back to original size after submitting a question
    - Fixed textarea height reset behavior in chat input component
    - Ensures consistent UI appearance after message submission

## [0.6.1] - 2025-10-21

### Fixed

- S3 file content route now properly handles file retrieval with improved error handling
    - Added 50MB file size limit to prevent memory issues
    - Fixed route path structure for proper parameter handling
    - Implemented streaming with size checks for safer file loading

## [0.6.0] - 2025-10-21

### Added

- **S3 File Access for Web Components** - New `getS3TextFileContent()` method on `IChatAppState`
    - Secure retrieval of text files from Pika S3 bucket
    - No AWS credential management required for components
    - Supports JSON, CSV, TXT, XML, and other text-based files
    - Authentication and bucket restrictions enforced server-side
    - Perfect for loading configuration files, data files, or content

## [0.5.2]

### Fixed

- Instruction augmentation prompt now correctly reads "return an empty array" instead of "return and empty array"
- Added logging to instruction augmentation for improved debugging

## [0.5.1]

### Fixed

- Interim chat sessions now properly include `source` field for consistent session tracking and filtering

## [0.5.0]

### Breaking Changes

- **Tag System Refactor** - Moved from `chatAppId` to `usageMode` model
    - Requires manual DynamoDB migration (GSI replacement)
    - See [Migration Guide](https://pika.tools/platform/releases/migration-guides/upgrading-to-0-5-0)
- **Chat Session GSI Update** - Fixed session sorting and added source filtering
    - Updated `user-chat-app-index` to use composite sort key (`chat_app_sk` with format `chatAppId#source#lastUpdate`)
    - Added `source` field to distinguish user vs component-initiated sessions
    - Requires manual DynamoDB GSI replacement and data migration
    - See [Migration Guide](https://pika.tools/platform/releases/migration-guides/upgrading-to-0-5-0)
- **Site Tag Configuration** - `tagsProhibited` renamed to `tagsDisabled`
    - Update site configuration to use new field name
    - Semantic change: disables global tags rather than prohibiting all tags
- **Tag Search API** - `TagDefinitionSearchRequest` interface updated
    - Removed `chatAppId` parameter (no longer used with new tag system)
    - Added `includeGlobal` boolean to optionally include global tags alongside specific tags

### Added

- **Custom Title Bar Actions** - Web components can register custom buttons and menus in chat app title bar
    - `setOrUpdateCustomTitleBarAction()` and `removeCustomTitleBarAction()` methods on `IChatAppState`
    - Enables widgets to add persistent global actions
    - Support for action groups with titles to organize related actions in menus
- **Static Widget Context** - New rendering context for widgets that run initialization code without visual UI
    - Optional `shutDownAfterMs` to auto-remove container after initialization
    - Perfect for registering title bar actions or other setup tasks
- **Release System** - Automated version tracking and breaking change warnings
    - `releases.json` metadata file for version history
    - `pika sync` now displays changelog and warns about breaking changes
    - Migration guide links when breaking changes detected
- **Agent Tool Management** - Mixed pattern support for tool definitions
    - Made `agent.toolIds` optional - no longer required when defining new tools
    - Can now provide both `tools` (new definitions) and `agent.toolIds` (references) simultaneously
    - Three supported patterns: tools only, toolIds only, or mixed approach
    - Flexible tool management: reference existing tools while defining new ones
- **Widget Sizing Configuration** - Comprehensive sizing system for web components
    - Dialog preset sizes: `'fullscreen'` (95vw x 90vh), `'large'` (85vw x 80vh), `'medium'` (70vw x 70vh), `'small'` (50vw x 50vh)
    - Custom dialog dimensions with viewport-relative units or percentages
    - Inline auto-height support with `sizing.inline.height: "auto"` for content-driven sizing
    - Configurable fixed heights for inline widgets (defaults to 400px)
- Global tags automatically available to all chat apps
- Chat-app specific tags with explicit enablement
- New `scope-status-index` GSI for efficient tag queries
- `source` field on `InvokeAgentAsComponentOptions` to control session visibility

### Changed

- Tag availability now controlled by `usageMode` field ('global' or 'chat-app')
- Chat apps declare tag preferences via `tagsEnabled` and `tagsDisabled` configuration
- README now includes release and update information
- Feature documentation enhanced with detailed examples and usage patterns for:
    - Agent tool definition patterns (3 approaches: new tools, existing references, or mixed)
    - Tag visibility model (global vs chat-app tags)
    - Widget contexts and sizing options
    - Instruction assistance placeholder system

### Fixed

- Instruction assistance now properly handles global tags vs chat-app tags
    - Global tags included by default unless explicitly disabled
    - Chat-app tags only included when explicitly enabled
- Web component inline rendering supports configurable height (default 400px, supports "auto")

### Removed

- Mock tag definitions moved to graveyard (development artifacts)
- Debug console.log statements from instruction assistance utilities

## How to Use This Changelog

When running `pika sync`, the CLI will:

- Compare your current version to the latest
- Display relevant changelog entries
- Warn about breaking changes
- Link to migration guides when needed

## Version History

Releases will be documented here as they are created. The framework is currently in active development (0.x versions).
