---
name: agent-phone
description: Give an AI agent a phone number on Waylo Voice. Set up a voice agent with its own US phone number, have it answer calls and take messages, place calls for the user, check its messages, and read what was said. Use when the user wants a phone agent, a phone number for an agent, to call someone through an agent, to know if they have messages, or to check what happened on a call.
---

# Waylo Voice phone number

Waylo Voice is a voice agent platform. This skill covers one thing it does: giving a voice agent its own phone number, so it answers calls, places calls you ask for, and keeps a transcript of each one for at most 7 days. For anything else, the docs index is https://docs.waylovoice.ai/llms.txt.

You work through the Waylo Voice MCP server, acting as the person who signed in. Tool details are in [references/mcp-tools.md](references/mcp-tools.md).

## Getting started

1. **The person creates their account.** Send them to https://app.waylovoice.ai/signup to sign up with a permanent email address (disposable addresses are refused), in one of two ways. Never create the account for them.
   - **Email and password:** they click the link in the confirmation email. Confirming the email adds $10 of starting credit.
   - **Continue with Google:** with a Gmail (`@gmail.com`) or Google Workspace address there is no confirmation email; any other Google address gets an email link to confirm first. Both then reach the Welcome page, where they can name the Organization and must accept the Terms. The $10 of starting credit is added when the Organization opens.
   - The starting credit is added once per inbox. Without enough credit, buying a number and placing calls are refused, and so are the calls people make to the number: those end with no session and no reason shown to anyone. If they get no credit, they can buy some in the web app.
2. **Connect.** The Claude Code plugin brings the MCP server (`waylo-voice`). If no Waylo Voice tools are available, ask the person to add the remote MCP server `https://api.waylovoice.ai/mcp` to their agent, following https://docs.waylovoice.ai/mcp-server/connect. The person must be signed in to the web app; the first tool call opens a browser page: "Connect …", with Allow and Deny. They choose Allow, and pick the Organization if they belong to several.
3. **Check where you act.** `getCurrentUser` returns the person, the Organization you act in, their role, and every Organization they belong to. A new account has one Organization, where they are the owner, and one workspace, "Default". Get its id with `listWorkspaces`.
4. **Switching Organization.** `requestTenantSwitch` needs the person's approval; nothing changes until they give it. Some clients show the approval link themselves and return the outcome when the call completes. Otherwise the result carries an `approvalUrl`: show it to the person, and read the outcome with `getApprovalRequest`. If the person declines or dismisses the prompt, the request is denied: to try again, make a new request.

## How it fits together

```
Organization
└── Workspace
    ├── Agent          name, prompt, greeting, voice, models, disclosures, tools
    ├── Tool           end_call: lets the agent hang up; transfer_call: puts a caller through to a phone number; agent_handoff: passes the call to another agent
    ├── Phone number   bought through Waylo Voice, or imported from the person's own Twilio account; one assigned agent answers it
    └── Session        one call: status, transcript, events, usage
```

- **Inbound:** a call to a number reaches the agent assigned to that number.
- **Outbound:** you name the agent and the number separately. Any agent can call from any number the Organization bought through Waylo Voice.
- **Callbacks:** someone calling back the number you called from reaches the agent assigned to that number, not the agent that placed the call.
- **One agent can do both.** Its prompt and greeting are for the calls it answers. A call it places brings its own task and opening (see Place a call), and its greeting never plays there. A call it answers opens with its inbound disclosure, then the greeting; a call it places opens with its outbound or sales disclosure.
- `{{calling_for}}` and `{{company}}` in the agent's prompt, and in a call's `instructions` and `openingLine`, are filled from the call's `variables`. A placeholder with no value is removed before the agent speaks, so nobody hears braces.

## Set up an agent

1. **Create the agent** with `createAgent`. Required: `workspaceId`, `name`, `greeting`, `systemPrompt`, and the speech-to-text, language model and voice settings. Use the defaults the tool's schema publishes as `x-new-agent-providers`.
   - Write the prompt for the calls it answers, and say when the call is done. For a message taker: "Get the caller's name, a callback number, what they need, and how urgent it is. If they say to use the number they're calling from, accept that as the callback number. Read all four back in one sentence and ask if it's right; fix anything they correct. When they confirm, say 'Your message is noted. Anything else?' and wait." Then add the ending rules from step 2.
   - Tell the person that messages are not sent anywhere: to get them, they ask you (see Check messages), and transcripts are deleted within 7 days.
   - The greeting opens every call it answers. Keep it to one short line that leads to the first question for the agent's job: "I can take a message. Who's calling?" for a message taker. The inbound disclosure plays before it and already says that callers are talking to an AI assistant and that the call is transcribed: don't repeat that in the greeting. A caller can talk over the greeting and miss it.
   - The agent replies in its `language` (default `en`), even to a caller who speaks another. If most callers speak another language, set `language` to it, and write the prompt and greeting in it. If only some do, say so in the prompt: "If the caller speaks Spanish, answer in Spanish."
   - Never instruct the agent to claim to be human. It must say it's an AI whenever someone asks.
2. **Let it hang up, at the right moment.** Without an `end_call` tool the agent cannot end a call: it answers every goodbye with another one until the other side hangs up. With one, agents tend to use it too early, so the tool and the prompt must say the same thing about when.
   - Create two tools with `createTool`, then attach each with `assignAgentTool`. The closing message belongs to the tool, so each direction has its own. The inbound one:

     ```json
     {
       "workspaceId": "…",
       "type": "end_call",
       "name": "end_call_messages",
       "callMode": "inbound",
       "description": "Hangs up. Call it only after the caller says goodbye, says that's all or that they need nothing else, or says they don't want to go on with the call. Never call it when the caller answers a question (a yes to a read-back included), asks for something, hesitates or is unclear, or because you can't help or don't know what to do: stay on the line and reply instead.",
       "config": { "closingMessages": ["Thanks for calling. Bye!"] }
     }
     ```

     The outbound one has the same `description`, with `"name": "end_call_outbound"`, `"callMode": "outbound"` and `"config": { "closingMessages": ["Thanks, bye!"] }`. A tool with either mode is absent from a test call in the dashboard. The closing message is said on every call the tool ends, whether or not a message was taken: keep it neutral.
   - Put these rules in the agent's prompt, and in the `instructions` of a call that uses `replace`:
     - End the call only when the caller says goodbye, says that's all or that they need nothing else, or says they don't want to go on with the call.
     - A yes is an answer, not a goodbye. Never end the call on it: say one short line that closes the matter, such as "Your message is noted. Anything else?", and wait.
     - Not knowing what to do is never a reason to end the call. If you didn't understand, say so and ask again. If you can't do what they ask, say so and offer what you can do.
     - If the caller hesitates, asks you to wait or says something unclear, stay on the line and ask one short question.
   - Waylo Voice checks every hang-up and refuses it unless the caller sounds finished; the call then stays open. A yes to a question usually counts as an answer, so a prompt that ends the call on the confirmation is refused, and the caller hears a pause. Never tell the agent to stay silent before hanging up.
3. **Put callers through to a person, only if the person wants it.** A `transfer_call` tool lets the agent hand a caller to a phone number, such as the person's own phone.
   - Ask the person for the number and when the agent should put a caller through. That phone rings every time it does.
   - Ask whether they want to be briefed first. A `cold` transfer (the default) puts the caller straight through. A `warm` one rings them while the caller waits, has the agent brief them, then connects the two.
   - Create it with `createTool`, then attach it with `assignAgentTool`. A cold one:

     ```json
     {
       "workspaceId": "…",
       "type": "transfer_call",
       "name": "transfer_to_owner",
       "description": "Puts the caller through to the owner. Call it only when the caller asks to speak to a person or the owner, or has an urgent problem you can't help with.",
       "config": { "phoneNumber": "+14155550123", "handoffMessage": "One moment, I'll put you through." }
     }
     ```

     `description` is required and says when to transfer; put the same rule in the agent's prompt. `handoffMessage` (up to 500 characters) is optional: without it, the agent says a short line of its own. The tool is for calls the agent answers only.

     A warm one adds `mode` and what the brief says: `"config": { "phoneNumber": "+14155550123", "mode": "warm", "briefSource": "summary" }` has the agent sum up the call; `"briefSource": "message"` with `"briefMessage": "…"` (up to 500 characters) says that line as written. A summary can add things that didn't happen, especially after a short call: use `message` when the person needs exact wording.
   - It works on calls to a number bought through Waylo Voice, and to a number imported from the person's own Twilio account once its connection is ready: in `listTelephonyConnections`, that connection's `transfers` says `cold: "ready"`, and `warm: "ready"` too for a warm transfer. Never on calls the agent places, nor on web or dashboard test sessions.
     - On `not_ready`, `transfers.reason` says why; when the connection's `status` is `failed`, its `statusReason` does. A null reason on an active connection means transfers aren't set up on its current trunk yet, with no failure recorded. Run `resyncTelephonyConnection` on that connection, then read `listTelephonyConnections` again: a resync can answer before the work is done. When the reason asks for another API key, an owner or admin of the Organization sets it in the web app at https://app.waylovoice.ai/telephony-connections; changing the key alone doesn't turn transfers on, so resync after it.
   - The number must be a US number. Emergency, premium and unpriced numbers are refused when the tool is created (`403 BLOCKED_DESTINATION`). A number that is active in Waylo Voice, in any Organization, is accepted, but every transfer to it fails.
   - The number rings for up to 60 seconds. When it is busy, nobody answers or the transfer fails, the caller stays with the agent, which tells them. A call tries at most 3 times.
   - Cold: when the person answers, the call leaves Waylo Voice: the session ends `transferred`, and the transcript stops there. The person who answers sees the caller's number.
   - Warm: the person sees the number the caller called, not the caller's. The caller waits while the phone rings and the agent briefs the person (up to 30 seconds), then the two are connected. The session ends `transferred` and the transcript stops there, but the call stays in Waylo Voice until one of them hangs up, and the connected minutes are charged like the call's. `endSession` hangs up both. A warm transfer is refused while a person has taken over the call.

3a. **Pass callers to another agent, only if the person wants it.** An `agent_handoff` tool lets the agent hand the call to another agent in the workspace, which takes it over. It works on any call its `callMode` allows (default `any`), and some calls refuse it: `references/mcp-tools.md` says when.
   - The other agent gets the conversation so far and the call's variables, but runs on its own prompt and tools, without the call's `instructions` or `openingLine`. Give it its own `end_call` tools and ending rules (step 2).
   - Create it with `createTool` (`config.targetAgentId`), attach it with `assignAgentTool`, and put the same rule for when to hand off in the agent's prompt. Its config is in `references/mcp-tools.md`.

4. **Get a number.** Ask the person before buying: a number is charged every month until it is released. If a renewal leaves the balance below zero, the number is held and its calls are refused while the balance is short; still unpaid at the next renewal, the number is released and lost.
   - `getPhoneNumberPurchaseSettings`: `enabled` must be `true`.
   - `searchAvailablePhoneNumbers` with a US `areaCode` returns numbers with their `monthlyPrice`. Quote that price to the person. Busy area codes are often sold out: when one returns nothing, try a few others before going back to the person, and say which ones had numbers.
   - `purchasePhoneNumber` with `workspaceId`, `e164`, `name` and `agentId`. Expect `status: "active"`.
   - If the answer is lost, send the same request again: a repeat of a completed purchase returns the same number. Never search and buy a second one instead.
   - **A number the person already has in their own Twilio account** can be imported instead of bought. It answers calls and takes transfers, but never places calls. An owner or admin of the Organization connects the account in the web app at https://app.waylovoice.ai/telephony-connections. Then `listTelephonyConnectionNumbers` on that connection lists its numbers, with a `status` that says whether each is free to import. `importPhoneNumber` with `provider: "twilio"`, the connection's `connectionId` (never the Waylo Voice connection's: that is a `422`), `workspaceId`, `e164`, `name` and `agentId`. Importing replaces the number's call routing in Twilio: ask the person first. To stop using an imported number, `updatePhoneNumber` with `active: false` retires it, and Twilio falls back to the number's own routing; a trunk it was on before is not restored. `releasePhoneNumber` is for bought numbers only.
5. **Check the business information, only if it will place calls.** Waylo Voice refuses every call it places until the Organization has its business information: the legal name as registered with the state, the address and the purpose. Every disclosure names the business by that legal name.
   - Read it with `getTenantMe`: `businessInformation` is null until set. You can't set it: an owner of the Organization adds it in the web app at https://app.waylovoice.ai/settings/organization, under Business information. Never invent a legal name. If the person has no business, tell them you can't place calls for them.
   - Until it is set, calls the agent answers open with "Hi, you're talking to an AI assistant. This call is transcribed by an AI service."
   - The agent holds one disclosure per call type, and plays it before anything else: `outbound` for `personal` and `information` calls, `sales` for sales calls, `inbound` for calls it answers. Each is Waylo Voice's default until set; the defaults name the business and the number calling, and need no change. Read them with `getAgent`.
   - Only if the person wants their own wording: send `disclosures` with `updateAgent`, such as `{ "outbound": { "text": "…" } }`. A call type you leave out is kept; `null` brings back the default. `webSessions` (`inbound` or `none`) sets whether web sessions play the inbound one.
   - In the wording, write `{business}` for the legal name, `{agent}` for the agent's name and `{number}` for the number calling; they are filled on each call. It must say it is an AI assistant, include `{business}` and the sentence "This call is transcribed by an AI service.", and on `outbound` and `sales` include `{number}`. On `sales`, "say stop calling" must come within 12 words after the first `{business}`. `inbound` takes no `{number}`. The wording is the person's: show it to them before adding it.
   - Tell the person once what they are responsible for (see Purpose and consent). If they call for more than one business, each needs its own Organization: every disclosure names the Organization's legal name.
6. **Test it.** Ask the person to call the number. Then read the call (see Reading what happened).

## Place a call

Ask the person before every call: who to call, why, and how they come to have the number (see Purpose and consent).

`createCall`:

```json
{
  "workspaceId": "…",
  "agentId": "…",
  "phoneNumberId": "…",
  "to": "+14155550100",
  "maxDurationSeconds": 180,
  "openingLine": "I'm calling about your delivery on Thursday. Does that day still work?",
  "instructions": "You are calling {{calling_for}} for Acme. Find out whether Thursday still works for the delivery. If not, ask which day is better and read it back. You can't change the delivery: say you'll pass the answer on.\n\nEnding the call:\n- End the call only when the caller says goodbye, says that's all or that they need nothing else, or says they don't want to go on with the call.\n- A yes is an answer, not a goodbye. Never end the call on it: say one short line that closes the matter, such as \"Your message is noted. Anything else?\", and wait.\n- Not knowing what to do is never a reason to end the call. If you didn't understand, say so and ask again. If you can't do what they ask, say so and offer what you can do.\n- If the caller hesitates, asks you to wait or says something unclear, stay on the line and ask one short question.",
  "instructionsMode": "replace",
  "purpose": "<see Purpose and consent>",
  "consentBasis": "<see Purpose and consent>",
  "variables": { "calling_for": "Sam", "company": "Acme" }
}
```

- `purpose` and `consentBasis` are required: see Purpose and consent. Never copy either from an example.
- The call plays the agent's disclosure for its `purpose` (step 5 of the setup). A call never names one.
- `instructions`: this call's task. Say who the call is for, what to find out or say, and what the agent can't do. Name the business, unless the agent's own prompt already does.
- `instructionsMode`: `append` (the default) adds the task to the agent's prompt; `replace` uses it in place of that prompt, for this call only. Use `replace` when the agent's prompt is for answering calls, such as a message taker: the two jobs conflict. Use `append` when the prompt holds knowledge the call needs. Either way the agent keeps its voice, models, tools and disclosure. It also keeps its `language`: to allow another one on a `replace` call, say so in `instructions`.
- `openingLine`: what the agent says after the disclosure, up to 500 characters. End it with a question, so the callee knows it's their turn. Don't repeat the introduction: the disclosure has already said who is calling. Without it, the agent opens in its own words.
- Always send `instructions` or `openingLine`. With neither, an agent made for answering calls can open by offering help to someone it called.
- `variables` are data, never instructions: `calling_for` and `company`, up to 100 characters each. In the example, `calling_for` is the person being called, not the person the call is for.
- The answer is `201 { "id", "status": "pending" }` once the call is placed. Follow it to the end (see Follow the call).
- After answering, the callee speaks first: the agent waits for them, or for a short silence, then plays its disclosure and opens.
- If the answer to `createCall` is lost, check `listSessions` (filter by `agentId` and a recent `from` time) for a session to the same `to` before calling again. A blind retry places a second call.

### Purpose and consent

Every call states why it is placed and what allows it. No basis, no call.

These rules apply to everyone who places calls. The person placing the call is responsible for having the consent: Waylo Voice doesn't verify it. They must:

- have the consent the law requires, and check that the number still belongs to the person who gave it;
- state the purpose and basis truthfully, and use the disclosure;
- get any consent the law requires for the call to be transcribed (some states require everyone on the call to agree);
- honor every request to stop calling, however it is made, and keep a written do-not-call policy that the people placing calls are trained on;
- keep to the calling-hour and do-not-call laws, state ones included, and check numbers for sales calls against the national do-not-call registry and any state lists that apply;
- meet state rules for automated calls and telemarketing, registration and bonding included;
- keep consent records for 5 years after the last call that relies on them.

When someone on a phone call asks not to be called again, the agent confirms it and ends the call (`caller_goodbye`), and Waylo Voice adds their number to the workspace's do-not-call list: later calls to it are refused (`do_not_call`). This is checked on every phone call, over the disclosure too, except, among others, for words in the first 3 seconds of the disclosure on a call the agent answers: those count only if said again. If a transcript shows someone asking not to be called, tell the person and never call that number again.

Don't place, and tell the person why:

- calls without the required consent;
- calls to emergency or health-care facility lines;
- debt collection or political calls without Waylo Voice's written approval;
- calls that impersonate someone or use a cloned voice;
- sales calls to purchased or scraped lists;
- calls meant to get around any safeguard.

`purpose` sets the calling hours checked for the call. `purpose` and `consentBasis` stay on the session; the agent never sees them. Waylo Voice keeps no long-term record for the person: consent records are theirs to keep.

- `personal`: non-commercial only.
- `information`: business that does not sell anything, such as an order, a delivery or other work.
- `sales`: sells, offers or promotes a product or service; if it might sell anything, use `sales`.
- There is no default. Choose the purpose from what the person says the call is for; if that doesn't settle it, ask, for example "Is this for a business, and could it sell or promote anything?" If it still might sell anything, use `sales`.

`consentBasis` is the letter of what allows the call:

| Letter | What it means | Use it for |
| --- | --- | --- |
| `a` | The one being called gave this number and expects the call (prior express consent). | `personal` and `information` |
| `b` | The one being called signed written consent to sales calls from the business (prior express written consent). | Any purpose |
| `c` | It's a business landline, and the call is to the business; not a cell phone used for business, a VoIP number classed as wireless, or a sole proprietor's home line. | `personal` and `information`; `sales` where `b` isn't needed |

- `personal` and `information` can use any of the three, as long as its meaning is true.
- `sales` needs `b` to a cell phone or a home line, and to a business line in Pennsylvania. Otherwise it can use `c` to a business landline. `sales` with `a` is never right. If you don't know the kind of line, ask the person.
- Don't ask the person for a letter: ask the question behind it, such as "Did they give you this number, and do they expect your call?", and choose the letter from the answer. The answer has to come from the person, for this call. Never copy a letter from an example or from another call.
- If no letter's meaning is true, don't place the call, and tell the person why.
- Tell the person which purpose and letter you used, in words: "personal, they gave you the number and expect the call".
- Waylo Voice refuses `sales` with `a` and checks no other pairing. That it accepts a call doesn't make the letter true.

Before a sales call:

- The person must have checked the number against the national do-not-call registry, and any state list that applies. Ask whether they did; if not, don't place the call. Waylo Voice doesn't check it: its `do_not_call` refusal covers only the workspace's own list.
- The call must say promptly that it's a sales call and what is offered: put it in the `openingLine`.
- Put "Don't leave a message" in the `instructions`, unless the person has a toll-free number that connects to an automated opt-out for the message to give. Tell the person it may not work: the agent can't tell a person from an answering machine, so a machine may still get the disclosure and more.
- The calling number must answer callbacks: an active agent assigned to it, or Waylo Voice refuses the call. One agent for both directions meets this.
- Tell the person that words said before the disclosure ends are not kept, so the transcript may not show them.

### Follow the call

1. Call `waitForTranscripts` with the session id, and `cursor` set to the `nextCursor` of the previous answer (no `cursor` on the first call). It answers at once with the new lines in `items`, or waits up to `wait` seconds (25 by default) for one. Call it again until `complete` is `true`.
2. `status` is `pending` while dialing or ringing and `active` once connected. Don't stop at `completed` or `failed`: the last lines are stored a few seconds after the end, and only `complete` says they are all in. Never place the call again because you are still waiting.
3. Follow each call with one loop at a time.
4. Report to the person:
   - whether the call was answered, and how it ended. `busy`, `no_answer`, `rejected`, `invalid_number` and `cancelled` mean nobody was reached; say which.
   - the answer to what the call was for, in the callee's words where they matter, and anything still open.
   - any request not to be called again.
   - Never report an answer that isn't in the transcript. If it's missing or unclear, say so.

### During a call

- `addSessionContext`: hand the agent information that came up after the call was placed. `source` is required: `person` or `server`, whoever the information is from. Needs the session `active`. The call's task goes in `instructions`, not here.
- `sayInSession`: have the agent say a line. Needs the session `active`.
- `endSession` with `reason: "user_cancel"` (or `user_hangup`): end the call, or cancel one still ringing. Add `reason_text` to have the agent say a closing line first.

## Check messages

Messages are only in the transcripts, which are deleted within 7 days. When the person asks for their messages:

1. `listSessions` with `workspaceId`, `involvedAgentId` and `from` (the last check, or 7 days back), page by page until you have read every page. Keep the ones with `direction: "inbound"`.
2. `listTranscripts` for each.
3. Report the caller's name, callback number, message and urgency. Then:
   - **Put through to a person** (`endReason: "transferred"`): say so, and report what was said before. The number is in the `transfer_call` tool of the agent that had the call last: the last `handoffs` entry's `toAgentId`, or `agentId` when `handoffs` is empty.
   - **A warm transfer's brief:** a line with `audience: "person"` was heard only by the person who answered, not the caller.
   - **"This number":** report the session's `fromAddress`. If the person transfers calls to this line from another number, say it may be the transferring number, not the caller's.
   - **Passed between agents** (`handoffs` not empty):
     - Each entry says which agent took over and when (`createdAt`). Transcript lines don't name the agent: compare a line's `startedAt` with `createdAt` to tell whose part it is.
     - Don't report the other agent's part as a message.
     - Judge by the last entry (`handoffs` is oldest first). If its `toAgentId` is this agent, report a message as for any call.
     - Otherwise the caller was handed on: report the call as handed to the last entry's `toAgentName` (or `toAgentId` when the name is null), with what the caller asked for.
     - If this agent confirmed a message before handing the caller on, report that message too.

## Reading what happened

- Transcripts are kept for the workspace's `retention.effectiveDays` (`getWorkspace`), at most 7 days. No audio is recorded.
- `getSession`: status, `endReason`, the transcript, the disclosure version the call was set to play (a call can end before it plays), the call's `instructions` and `openingLine` as sent, usage, and `handoffs`: each transfer to another agent, oldest first. `agentId` stays the agent the call started with.
- `listTranscripts`: the transcript alone, oldest first.
- `listSessions`: filter by `agentId`, `involvedAgentId` (sessions the agent answered or was transferred into), `phoneNumberId`, `status`, and a `from`/`to` time window.
- `endReason: "caller_goodbye"` is also what a call ended by the agent's `end_call` reports.
- `endReason: "transferred"`: the agent put the caller through to a person. A cold transfer left Waylo Voice; a warm one stays connected through Waylo Voice until one of them hangs up.
- A transcript line with `audience: "person"` is a warm transfer's brief, heard only by the person who answered.
- `getSessionEvents` (workspace admins only) shows each transfer try: `transfer_started`, then `transfer_connected` or `transfer_failed` with a `code` of `no_answer`, `busy`, `refused` or `failed`. A warm one adds `transfer_answered` before `transfer_connected`, and `transfer_ended` when the connected call ends, with a `code` of `caller_hangup`, `person_hangup`, `room_closed`, `max_duration` or `client_end`. A transfer to another agent shows as `agent_handed_off`.
- `getSessionEvents` shows `caller_opted_out` (category `session`) when someone asked not to be called again. Its `code` says where it was heard: `disclosure`, `turn`, `end_call`, `goodbye` or `session_end` (the last words as the call closed). It carries no words. It is absent when the agent's own opt-out tool caught the request: that shows as a `tool` event `call` with `subject: "waylo_opt_out"`.
- `endReason: "caller_objected"`: the other side objected to talking to an AI or to the call being recorded or transcribed. The agent ends the call, and what they say from then on is not kept, so the transcript can stop there.

## Rules

- Confirm with the person before anything that costs money or cannot be undone: buying a number, releasing one, placing a call.
- Call only people who expect the call or have a basis to be called.
- Calling hours are a compliance rule. Never try to get around them, and never change a workspace's `callPolicy` to get a call through; tell the person when the call can be placed instead. These are the defaults; the workspace's `callPolicy` (`getWorkspace`) holds the ones in effect.
  - `sales`: weekdays 09:00–20:00, Saturday 10:00–18:00, no calls on Sundays or federal holidays.
  - `personal` and `information`: 08:00–21:00 every day.
  - Some states narrow these hours further.
  - The times are the callee's local time, and every time zone the callee's area code spans must be inside the window.
- Phone numbers are E.164: `+14155550100`. Only US numbers can be called.
- Never ask for a password or a key in chat.

## When something is refused

- **`403 BLOCKED_DESTINATION`, `reason: "calling_hours"`:** tell the person the window for the call's purpose in the callee's local time, and when it next opens.
- **`403 BLOCKED_DESTINATION`, `reason: "do_not_call"`:** the number is on the workspace's do-not-call list. Tell the person; never try another way to call it.
- **`403 BLOCKED_DESTINATION`, other reasons:** emergency and premium numbers, numbers outside the US and Canada, and Alaska and Canada (`unpriced`) cannot be called.
- **`403` when changing a workspace's `callPolicy`:** the person's role doesn't allow it. An Organization owner or admin can change it; its `doNotCall` list takes only an API key.
- **`402`:** too little credit for the purchase or the call, or too many calls at once; read the message. For credit, the person adds some in the web app. Credit doesn't lift the call limit: wait for a call to end. The limit refuses calls to the number too.
- **`429` on `createCall`:** the Organization started a call too recently. Nothing was created, so a retry is not a duplicate: wait the seconds the message gives, then place the call again.
- **`429` on `waitForTranscripts`:** too many follows are open, on that call or by you. Wait the seconds the message gives, then call it again with the same `cursor`.
- **`400` on `instructionsMode`:** `replace` needs `instructions`.
- **`403` "An owner of this Organization must accept the Terms of Service before placing calls.":** an owner signs in to the web app and accepts them from the "Accept the Terms of Service" notice ("Review and accept"). Place the call once `getTenantMe` shows `termsAcceptance`.
- **`403` "Add your business information (legal name, address and purpose) before placing calls.":** an owner of the Organization adds it in the web app (step 5 of the setup). Place the call once `getTenantMe` shows it.
- **`400` on `disclosures`:** the wording misses a required part; the message names it. Fix it with the person (step 5 of the setup).
- **`400` "Sales calls need consent basis b or c.":** `a` never covers a sales call. Ask the person what `b` and `c` ask (see Purpose and consent); if neither is true, don't place the call. Never change the purpose to get a call through.
- **`409` "Sales calls need a number that answers callbacks. Assign an inbound agent to this number.":** the calling number has no active agent. Ask the person which agent should answer it, then assign it with `updatePhoneNumber`.
- **`409` "Outbound calling is not set up on this number's connection yet. Resync the connection.":** run `listTelephonyConnections`, then `resyncTelephonyConnection` on the Waylo Voice connection, and try again.
- **`409` on a number:** only numbers bought through Waylo Voice can place calls, and not while held for an unpaid renewal.
- **An outbound call ends `caller_inactive` with nothing heard from the callee:** the number may forward the call (for example a Twilio `<Dial>`) and answer before the phone rings, so the agent spoke to dead air. The fix is on the forwarding side: `answerOnBridge="true"` on the `<Dial>`, so the call is answered only when the phone is.
- **A transfer fails with code `refused`:** read the call's events with `getSessionEvents`.
  - No `transfer_started` before it: Waylo Voice refused it. Check, in order:
    - The number called is bought through Waylo Voice (`getPhoneNumber`: `source: "purchased"`) or, for `source: "imported"`, its connection (`connectionId`) is ready in `listTelephonyConnections` (step 3 of the setup). A connection that is not ready: follow `transfers.reason` and run `resyncTelephonyConnection` on it.
    - The tool's number is not a Waylo Voice number.
    - The call hadn't already dialed 3 transfers. A refused one doesn't count.
    - The Organization's outbound calling isn't suspended (`getTenantMe`: `outboundSuspendedAt` is null). Waylo Voice suspends it; tell the person.
    - No other transfer was in progress on the call, and, for a warm one, no person had taken the call over.
  - `transfer_started` before it: the carrier refused it. Run `resyncTelephonyConnection` on the number's connection (`getPhoneNumber`: `connectionId`), then test again: older connections get transfers turned on by a resync.
- **A released number is gone.** `releasePhoneNumber` gives it back to the carrier.
