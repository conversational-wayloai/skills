# Waylo Voice tools for a phone number

The tools of the Waylo Voice MCP server this skill uses. Each tool's own description carries its access rule and full schema.

## Account

- **getCurrentUser**: the person, the Organization you act in, their role there, and every Organization they belong to.
- **getTenantMe**: the Organization you act in, with its `businessInformation` and `termsAcceptance`. Read only: an owner sets both in the web app.
- **requestTenantSwitch**: ask to act in another Organization (`tenantId`). Returns an `approvalUrl` for the person to approve, or, on a client that shows links itself, shows it and returns the outcome.
- **getApprovalRequest**: the outcome of a switch request.
- **listWorkspaces**: the workspaces the person can reach.
- **getWorkspace**: one workspace, with its `callPolicy` and `retention.effectiveDays`.

## Agents

- **listAgents** / **getAgent**: the agents, or one agent with its tools and disclosures.
- **createAgent**: `workspaceId`, `name`, `greeting`, `systemPrompt`, `sttProvider`/`sttModel`, `llmProvider`/`llmModel`, `ttsProvider`/`ttsModel`/`ttsVoiceId`; optional `disclosures`, `language`, `timezone`. `language` is a code such as `en`, with an uppercase region where one is offered (`zh-TW`); the speech-to-text model, the voice model and the voice must each list that exact code (`zh` does not cover `zh-TW`), or it is refused with `400`.
- **updateAgent**: change part of an agent. `toolIds` replaces the whole tool set; `disclosures` changes only the call types sent; `runtimeConfig`, when sent, replaces all of it.
- **getProviderCatalog**: the models and voices an agent can use.

## Hanging up and transfers

- **createTool** with `type: "end_call"`: `workspaceId`, `name`, `description`, `callMode` (`any`, `talk`, `inbound` or `outbound`), `config: { closingMessages: [...] }` (`config: {}` uses "Thank you for calling. Goodbye."). Use the description in SKILL.md.
- **createTool** with `type: "transfer_call"`: `workspaceId`, `name`, `description` (required: when to transfer), `config: { phoneNumber, handoffMessage?, mode?, briefSource?, briefMessage? }` (`phoneNumber` a US E.164 number; `handoffMessage` up to 500 characters; `mode` `cold` (default) or `warm`; `briefSource` `summary` or `message`, required for `warm` only; `briefMessage` up to 500 characters, required with `message` only). Only for calls the agent answers.
- **createTool** with `type: "agent_handoff"`: `workspaceId`, `name`, `description` (required: when to hand off), `config: { targetAgentId, handoffMessage?, playGreeting? }` (`targetAgentId` another agent in the same workspace, which carries on the same conversation; `handoffMessage` up to 500 characters, omit to let the agent word it, `""` says nothing; `playGreeting` (default `false`): `true` has the receiving agent say its greeting as it takes over). Optional `callMode`, default `any`. During a call, a handoff is refused when the target is missing or inactive or is the same agent, either agent uses a custom LLM, a person has taken over the call, another handoff is in progress, the call already had 5 handoffs, an order is open, the call is ending or being transferred, or a request the agent made is still waiting for its answer.
- API request and MCP server tools are added by a workspace admin in the web app. Attach a saved one with `assignAgentTool`.
- **assignAgentTool** / **unassignAgentTool**: attach a tool to an agent, or remove it.

## Phone numbers

- **getPhoneNumberPurchaseSettings**: whether numbers can be bought.
- **searchAvailablePhoneNumbers**: US local numbers in an `areaCode`, with `monthlyPrice`.
- **purchasePhoneNumber**: buy a number into the workspace, optionally assigned to `agentId`. Charged monthly.
- **listPhoneNumbers** / **getPhoneNumber**: numbers with their assigned agent.
- **updatePhoneNumber**: rename a number, assign or unassign its agent (`agentId`, `null` to unassign), or retire and restore an imported number (`active`).
- **releasePhoneNumber**: give a number back. It cannot be undone.
- **listTelephonyConnectionNumbers**: the numbers a connected Twilio account owns, each with a `status` that says whether it is free to import.
- **importPhoneNumber**: import a number from the person's own Twilio connection into the workspace (`provider`, `connectionId`, `workspaceId`, `e164`; optional `name`, `agentId`). It replaces the number's call routing in Twilio.
- **listTelephonyConnections** / **resyncTelephonyConnection**: the phone connections, Waylo Voice's and the person's own Twilio account, and their repair. Each carries `transfers`: `cold` and `warm`, each `ready` or `not_ready`, and `reason`, why setting transfers up last failed. A resync turns transfers on for an existing connection.

## Calls

- **createCall**: place a call. See SKILL.md for the body.
- **listSessions** / **getSession**: calls with their status, `endReason` and `handoffs` (every transfer to another agent, oldest first); `getSession` adds the transcript and usage.
- **listTranscripts**: one call's transcript.
- **waitForTranscripts**: follow a call's transcript as it is stored (`cursor`, `wait` up to 25 seconds). Returns `items`, `status`, `complete` and `nextCursor`; `complete: true` ends a follow.
- **getSessionEvents**: one call's events, transfer tries included. Workspace admins only.
- **addSessionContext**: hand the agent of a live call information that came up after it was placed (`source`, required: `person` or `server`).
- **sayInSession**: have the agent of a live call say a line.
- **endSession**: end a call, or cancel one still ringing (`reason` required).
