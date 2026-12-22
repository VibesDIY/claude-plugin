# vibes-diy command reference

<!-- GENERATED FILE — do not edit by hand. Regenerate with:
       pnpm --dir vibes-diy run docs:cli
     Source: the CLI's own --help output. -->

Every command, subcommand, and flag below is generated from the CLI's own
`--help` output, so it cannot diverge from what the installed CLI does.
When this file and the live `vibes-diy --help` disagree, trust the live CLI.

## `vibes-diy`

```text
vibes-diy CLI <subcommand>
> vibes-diy — vibes give agents superpowers: build, deploy and share apps from the command line.

where <subcommand> can be one of:

- agent - Send one message to a handle's agent (the /agent conversation) and print its reply. Each handle has its own agent conversation, memory and vibes.
- app - Operate a deployed vibe: scheduled-task health, recovery, its ctx.log diagnostics, its visitor-facing chips, its look, its gallery screenshot, whether signed-out visitors can write, whether Vibes DIY may improve it, whether @handle texts open it, and calling its own backend routes and tools
- app-chats - List or read the runtime in-app chats stored by a deployed vibe (the app's own chat/image messages, NOT the codegen build transcript).
- chats - (removed) Use 'codegen-log' or 'app-chats' instead.
- claim-handle - Claim the handle your published apps carry (vibes.diy/<handle>/<app>) and make it your default. Run with no name to see suggestions — nothing is claimed until you name it. Scripts and agents pass --no-default so the account default stays put, then name handle/app-slug on every later call.
- codegen-log - Inspect a vibe's codegen build transcript (the builder↔LLM conversation that generated its source). List chats, or show one chat's prompts / reconstructed model output.
- db - Read and write Fireproof documents
- secrets - Manage per-vibe secrets readable by backend.js via ctx.secrets (owner-only; values are write-only)
- recommend - Manage a vibe's recommended-apps chips (owner-only; the picks shown on its vibe card)
- retention - Audition lifecycle mail: preview one retention step in a real inbox, and reset its claim to preview it again
- moderation - Platform-admin moderation: vibe reports, auto flags, account suspension and the stop-publishing switch
- curate - Platform-admin home gallery picks: list the curated feed, approve or skip vibes
- phone-link - Link a phone to an account so texting Vibes reaches that person's agent (redeem is for the iMessage bridge)
- developer - Delegate code push/edit/publish/codegen on a vibe to another account (owner-only; you keep revoke, unpublish/delete, and ownership)
- doctor - Read-only status: CLI version, device key and certificate, keybag path, API URL, proxy decision, and WebSocket handshake. Use --proxy <url|direct> or VIBES_PROXY to override the proxy.
- edit - Send a follow-up prompt to an existing vibe, write files to disk, and push live. A change that would crash the app as it opens stays a draft: the live link keeps the last release and the command exits 1.
- generate - Generate a vibe from a text prompt and write it to disk. The server builds and releases it; on a terminal the chat stays open for follow-ups. Exits 0 when live, 3 when live but the last build's version is unconfirmed, 1 on failure.
- image - Paint a picture from a prompt (optionally from a photo) and save it locally, the same picture the agent's make_picture paints; billed like an image in an app.
- list - List your vibes (ownerHandle/appSlug). Use --json for NDJSON output.
- login - Sign this device in to vibes.diy. Login is free and easy: approve in the browser and you are set.
- mcp - Start an MCP server for AI agent data access (stdio transport)
- members - Let people into a vibe by handle or email, list who's in, and remove them (owner-only; the same roster as the Share panel)
- pull - Download source files of a deployed vibe to disk.
- push - Upload files from the current directory to a vibe.
- remix - Copy a vibe you can see into your account — files, chat history AND its look (theme, style, layout, icon, title). `--to handle/slug` names the destination; `--published` lands you on the live URL (clone) instead of in the editor; `--settings-only` carries just the settings into an app you already own.
- run - Run a vibe on your own machine or server: its page, data and access rules, served from a folder you own.
- publish - Make a vibe live: promote its latest dev draft (or --fsId) to a new production release, and clear any unpublish tombstone. Use after editing in dev mode, or to bring an unpublished vibe back.
- unpublish - Take a deployed vibe down (reversible). De-indexes the slug and blocks its public URL/remix/version listing; code, data, and grants are kept. Bring it back with `publish`.
- versions - List every version of a vibe (fsId, mode, releaseSeq). Owner sees drafts; pull any with `pull --fsId`.
- assets - The files a vibe carries — uploads rather than source (upload one with `put-asset`)
- put-asset - Stream a file to the asset endpoint and print the resulting CID + URL.
- skills - List available skills or show a skill's content.
- themes - List available themes or show a theme's design markdown.
- variety - List the layout archetypes and flourishes `generate --variety` can pin.
- system - Emit the base system prompt to stdout.
- user-settings - Ensure/refresh user settings for the logged-in device.
- whoami - Show whether this device is logged in, its default handle, and every handle the account holds.

For more help, try running `vibes-diy CLI <subcommand> --help`
## CLI Quickstart

Vibes give agents superpowers: a page, a link to share a result, a small tool or a shared notepad is one push away.

### Deploy workflow

1. Run `npx vibes-diy whoami`. Not signed in? Tell the person you'll host it on Vibes DIY (free), run `npx vibes-diy login` in the background, show them the URL and confirmation code it prints, and wait for them to approve it on any device
2. Run `npx vibes-diy system` to get the coding rules
3. Write `App.jsx` following the rules above
4. Run `npx vibes-diy push --vibe <handle>/<app-slug>` to deploy — prints the handle/app-slug it used and a live HTTPS URL
5. Give the person the link: it opens on any phone, they can send it to the people it's for, and they can ask you for changes
6. Edit and push again to iterate

### Other Commands

- Name the app as `handle/app-slug` on every command (a bare slug falls back to your default handle — fine at a terminal, never in a script or agent)
- `npx vibes-diy push --vibe <handle>/<app-slug> --title "Potluck Sign-up"` — name a new app; the tab, share cards and emails show it (it never renames an app that already has a name)
- `npx vibes-diy push --vibe <handle>/<app-slug> --access open` — deploy so anyone with the link can use it (the default); your `access.js` says who writes
- `npx vibes-diy push --vibe <handle>/<app-slug> --access private` — deploy for you and the members you invite, and nobody else
- `npx vibes-diy push --handle <handle> --app-slug other-name` — deploy to a different app slug instead of the directory name
- `npx vibes-diy unpublish <handle>/<app-slug>` — take a deployed vibe down (reversible; code and data are kept)
- `npx vibes-diy publish <handle>/<app-slug>` — make it live again, or promote a `--mode dev` draft to production
- `npx vibes-diy login` — sign this device in (run once before first push; login is free and easy)
- `npx vibes-diy mcp --help` — start an MCP server for AI agent data access (Claude Desktop / Cowork)
- `npx vibes-diy help` — show all available commands
- Building with a coding agent? https://vibes.diy/dev covers the safety model, what a push gives you, and the skills and tools an agent gets
```

## `vibes-diy agent`

```text
vibes-diy CLI agent
> Send one message to a handle's agent (the /agent conversation) and print its reply. Each handle has its own agent conversation, memory and vibes.

OPTIONS:
  --api-url, -u <str>  - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>       - The handle whose agent to talk to. Defaults to your default handle. [default: ]
  --follow-ms <number> - After the agent goes idle, keep listening this many milliseconds for its follow-up when a build it started finishes. 0 stops at the first idle. [default: 0]
  --chat <str>         - Continue this agent discussion (a chatId from an earlier --json summary) instead of the handle's first one. [default: ]
  --image <str>        - Attach a picture (JPEG, PNG, WebP…) to the message, so the agent sees it; repeatable. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --new-chat - Start a fresh agent discussion. Its chatId is in the --json summary line; pass it to --chat to continue. [optional]
  --by-text  - This message came by text (the iMessage bridge): the agent's replies and pictures go to a phone. [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  <message> - What to say to the agent.
```

## `vibes-diy app`

```text
vibes-diy CLI app <subcommand>
> Operate a deployed vibe: scheduled-task health, recovery, its ctx.log diagnostics, its visitor-facing chips, its look, its gallery screenshot, whether signed-out visitors can write, whether Vibes DIY may improve it, whether @handle texts open it, and calling its own backend routes and tools

where <subcommand> can be one of:

- status - Show a vibe's scheduled-task health: last tick, next tick, failures, and any ctx.later timers waiting. Re-arms a dead timer if it finds one.
- rearm - Re-arm a vibe's scheduled task from its live release, and resume any ctx.later timers `app schedule off` paused (a no-op when both are already running).
- tick - Run a vibe's scheduled task once, now, as if the clock read --at (try Thursday 9pm today). Leaves the real schedule as it is.
- schedule - Control a vibe's scheduled task and ctx.later timers (turning them back on is `app rearm`, which reads the live release)
- logs - Show what a vibe reported with ctx.log — its own diagnostics over a recent window, oldest line first. --tail follows.
- chips - Set the suggestion chips visitors see on a vibe's edit card (up to 3). --clear shows none. This is a publish: it changes what strangers see, not your own card. Publishing the vibe again re-derives the chips from your chat and overwrites what you set here — so set them after you publish.
- screenshot - Re-capture the gallery screenshot of one or more named vibes, through the platform's own capture path.
- look - Read or change an existing vibe's look: its colour theme, its look package (Pouf, Brute, …), and its layout archetype and flourishes
- anon-write - Read or set whether signed-out visitors' writes from their browser reach the server (owner, or a developer they delegated); writes the app's own backend.js makes need only access.js's `allowAnonymous`. `on` admits them wherever access.js allows it; `off` keeps them on the visitor's device. No argument reads. Until you set it, an open app follows a literal `allowAnonymous: true` in the access.js each production push releases, and push prints a line when that changes it.
- auto-enhance - Read or set Allow auto-enhance: whether Vibes DIY may push routine fixes and upgrades to your live app (owner only). `on` welcomes them, and those releases show in your chat as “Automatically enhanced by Vibes DIY”; `off` stops routine upgrades, and we may still make changes to keep the app safe and working. No argument reads. Default is on.
- call - Call one of a vibe's own backend.js routes (/path) or tools (a tool name, with --input) as you, signed in — the same call the app's own buttons make. A tool its maker marked to ask about first runs only after you answer y at the terminal. Prints the answer; exits 1 on a non-2xx answer or a tool that did not answer ok.
- tools - List the tools a vibe's backend.js offers you, signed in: each one's name, what it does and the input it takes. Run one with `app call <vibe> <tool>`.

For more help, try running `vibes-diy CLI app <subcommand> --help`
```

### `vibes-diy app status`

```text
vibes-diy CLI app status
> Show a vibe's scheduled-task health: last tick, next tick, failures, and any ctx.later timers waiting. Re-arms a dead timer if it finds one.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app rearm`

```text
vibes-diy CLI app rearm
> Re-arm a vibe's scheduled task from its live release, and resume any ctx.later timers `app schedule off` paused (a no-op when both are already running).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app tick`

```text
vibes-diy CLI app tick
> Run a vibe's scheduled task once, now, as if the clock read --at (try Thursday 9pm today). Leaves the real schedule as it is.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --at <str>          - The instant the task sees as event.scheduledTime, ISO 8601 (e.g. 2026-11-26T21:05:00-08:00) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app schedule`

```text
vibes-diy CLI app schedule <subcommand>
> Control a vibe's scheduled task and ctx.later timers (turning them back on is `app rearm`, which reads the live release)

where <subcommand> can be one of:

- off - Stop a vibe's scheduled task and pause its ctx.later timers now (a pause — the live release is untouched, so a deploy or `app rearm` starts both again).

For more help, try running `vibes-diy CLI app schedule <subcommand> --help`
```

#### `vibes-diy app schedule off`

```text
vibes-diy CLI app schedule off
> Stop a vibe's scheduled task and pause its ctx.later timers now (a pause — the live release is untouched, so a deploy or `app rearm` starts both again).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app logs`

```text
vibes-diy CLI app logs
> Show what a vibe reported with ctx.log — its own diagnostics over a recent window, oldest line first. --tail follows.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --since <str>       - How far back to read: a duration (30m, 2h, 1d, 1w) or an ISO timestamp. Default 1h. [default: 1h]
  --level <str>       - Only this level: debug, info, warn or error [default: ]
  --limit <number>    - Maximum events per read (max 500) [default: 100]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --tail     - Keep following new events until interrupted (Ctrl-C) [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app chips`

```text
vibes-diy CLI app chips
> Set the suggestion chips visitors see on a vibe's edit card (up to 3). --clear shows none. This is a publish: it changes what strangers see, not your own card. Publishing the vibe again re-derives the chips from your chat and overwrites what you set here — so set them after you publish.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --fs-id <str>       - Stamp this published version instead of the live release [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --clear    - Show visitors no chips at all [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]    - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [...chip] - The chip labels, in order. More than 3 are trimmed to the first 3. A gold chip is JSON: '{"label":"Let a friend in","gold":true,"kind":"access"}'.
```

### `vibes-diy app screenshot`

```text
vibes-diy CLI app screenshot
> Re-capture the gallery screenshot of one or more named vibes, through the platform's own capture path.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]          - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [...more-vibes] - Additional handle/app-slug targets, each re-captured separately
```

### `vibes-diy app look`

```text
vibes-diy CLI app look <subcommand>
> Read or change an existing vibe's look: its colour theme, its look package (Pouf, Brute, …), and its layout archetype and flourishes

where <subcommand> can be one of:

- get - Show the vibe's theme, look package (Pouf when none is picked), style and the layout archetype and flourishes it carries, with where they came from.
- set - Change the vibe's theme, its look package (--look), its Look tab controls (font, hue dials, gap pin, pad, pins, draft/publish) and/or its layout archetype and flourishes. A theme, look or style edit is served immediately (unless --draft); a variety only arms the next build. Spends nothing unless --relayout is passed.

For more help, try running `vibes-diy CLI app look <subcommand> --help`
```

#### `vibes-diy app look get`

```text
vibes-diy CLI app look get
> Show the vibe's theme, look package (Pouf when none is picked), style and the layout archetype and flourishes it carries, with where they came from.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

#### `vibes-diy app look set`

```text
vibes-diy CLI app look set
> Change the vibe's theme, its look package (--look), its Look tab controls (font, hue dials, gap pin, pad, pins, draft/publish) and/or its layout archetype and flourishes. A theme, look or style edit is served immediately (unless --draft); a variety only arms the next build. Spends nothing unless --relayout is passed.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --theme <str>       - Colour theme slug (see `vibes-diy themes`), `pouf` to move the vibe onto the look new apps mint (owner only; a room is drawn unless --style pins one), or `custom` to let the vibe wear the style its own code writes (owner only). Served right away; an unknown slug is refused with the list. [default: ]
  --style <str>       - Colourway, e.g. `rose` (or a Bold room such as `rose-bold`, as the Look tab offers). With --theme pouf it pins the room instead of drawing one; alone it changes the vibe's colour. A colourway the look cannot wear is refused with the eligible list. [default: ]
  --variety <str>     - Layout archetype and flourishes as "archetype:a,b,c" (see `vibes-diy variety`), or "none" to remove both. Takes effect on the next build. [default: ]
  --look <str>        - Look package — the skin the vibe's shared components wear: pouf, brute, newsprint, atelier, terminal, scrapbook, or "none" to wear the package its source imports. The Look tab's look selector: no source change, served right away (never a draft). Owner only. [default: ]
  --font <str>        - Look tab font slug (system, inter, dm-sans, nunito, space-grotesk, rajdhani, bebas-neue, playfair-display, lora, source-serif-4, helvetica, jetbrains-mono, vt323). Keeps colour and ornament. [default: ]
  --hue-lead <str>    - Lead hue dial, in degrees. On a room it is the room's lead (unlocks Home); otherwise control 1 of the cascade. [default: ]
  --hue-up <str>      - Up dial, as the ABSOLUTE hue the Look tab shows. On a room it is stored as a nudge and must sit within ±15° of where the room puts up; otherwise it pins control 2. [default: ]
  --hue-down <str>    - Down dial, as the ABSOLUTE hue the Look tab shows. On a room it is stored as a nudge and must sit within ±15° of where the room puts down; otherwise it pins control 3. [default: ]
  --pin-gap <str>     - Pin a room's gap fill at a hue (degrees), or "off" to let it follow the room again. Rooms only. [default: ]
  --pad <str>         - Ornament pad position "x,y", each -1..1. Token pins are kept. [default: ]
  --pin <str>         - Hold one pad-driven token at a value, "token=value" (e.g. radius=4px), or "token=off" to release it. Repeatable. [default: ]
  --style-json <str>  - A whole style blob, written verbatim: the `styleBlob` that `app look get --json` prints, for an exact restore. Other Look flags apply on top. [default: ]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --relayout     - Dispatch a build now that re-lays the app out onto its stored archetype and flourishes. This is the only thing here that spends credits. Allowed on its own, with no --variety: it re-lays out onto whatever is already stored. [optional]
  --draft        - Save the style edits as the unpublished draft (what the Look tab auto-saves) instead of serving them. [optional]
  --publish      - Publish the draft style. With style edits, saves them as the draft and then publishes. With no draft to publish the server refuses (style-publish:no-draft). [optional]
  --revert-draft - Discard the unpublished draft style; the published style is untouched. [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

### `vibes-diy app anon-write`

```text
vibes-diy CLI app anon-write
> Read or set whether signed-out visitors' writes from their browser reach the server (owner, or a developer they delegated); writes the app's own backend.js makes need only access.js's `allowAnonymous`. `on` admits them wherever access.js allows it; `off` keeps them on the visitor's device. No argument reads. Until you set it, an open app follows a literal `allowAnonymous: true` in the access.js each production push releases, and push prints a line when that changes it.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]   - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [on|off] - on = admit anonymous writes, off = revoke. Omit to read. [optional]
```

### `vibes-diy app auto-enhance`

```text
vibes-diy CLI app auto-enhance
> Read or set Allow auto-enhance: whether Vibes DIY may push routine fixes and upgrades to your live app (owner only). `on` welcomes them, and those releases show in your chat as “Automatically enhanced by Vibes DIY”; `off` stops routine upgrades, and we may still make changes to keep the app safe and working. No argument reads. Default is on.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]   - App slug or handle/app-slug (e.g. jchris/guestbook) [optional]
  [on|off] - on = allow auto-enhance, off = no routine upgrades. Omit to read. [optional]
```

### `vibes-diy app call`

```text
vibes-diy CLI app call
> Call one of a vibe's own backend.js routes (/path) or tools (a tool name, with --input) as you, signed in — the same call the app's own buttons make. A tool its maker marked to ask about first runs only after you answer y at the terminal. Prints the answer; exits 1 on a non-2xx answer or a tool that did not answer ok.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --method, -X <str>  - GET, POST, PUT, PATCH or DELETE. Default POST. [default: POST]
  --body <str>        - A JSON request body, sent as application/json. [default: ]
  --input <str>       - A tool's input, as one JSON object (e.g. '{"day":"Thu"}'). Default {}. [default: ]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]          - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [route-or-tool] - A route, relative to the app's /_api root (e.g. /go-live), or one of its tools by name (e.g. book_slot; see app tools). [optional]
```

### `vibes-diy app tools`

```text
vibes-diy CLI app tools
> List the tools a vibe's backend.js offers you, signed in: each one's name, what it does and the input it takes. Run one with `app call <vibe> <tool>`.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy app-chats`

```text
vibes-diy CLI app-chats
> List or read the runtime in-app chats stored by a deployed vibe (the app's own chat/image messages, NOT the codegen build transcript).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe]   - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [chatId] - Chat ID to read (omit to list all runtime chats) [optional]
```

## `vibes-diy chats`

```text
vibes-diy CLI chats
> (removed) Use 'codegen-log' or 'app-chats' instead.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - ignored [default: ]
  --handle <str>      - ignored [default: ]
  --turn <str>        - ignored [optional]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --response, -r - ignored [optional]
  --raw          - ignored [optional]
  --files        - ignored [optional]
  --jsonl        - ignored [optional]
  --user         - ignored [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  [vibe]   - ignored [optional]
  [chatId] - ignored [optional]
```

## `vibes-diy claim-handle`

```text
vibes-diy CLI claim-handle
> Claim the handle your published apps carry (vibes.diy/<handle>/<app>) and make it your default. Run with no name to see suggestions — nothing is claimed until you name it. Scripts and agents pass --no-default so the account default stays put, then name handle/app-slug on every later call.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j   - selects json output format [optional]
  --text, -t   - select text output format [default: true]
  --no-default - Claim the handle but leave your default handle unchanged. For scripts and agents: mint a qa-<job>-<yyyymm> handle without switching the account, then pass handle/app-slug on every call. [optional]
  --help, -h   - show help [optional]

ARGUMENTS:
  [name] - The handle to claim. Omit to list suggestions instead of claiming. [optional]
```

## `vibes-diy codegen-log`

```text
vibes-diy CLI codegen-log
> Inspect a vibe's codegen build transcript (the builder↔LLM conversation that generated its source). List chats, or show one chat's prompts / reconstructed model output.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --turn <str>        - With --response: select a specific turn by promptId (default: newest). In an agent-dispatched build the newest turn is the agent's; the build is the first-build or edit-build turn, which the output names [optional]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --response, -r - Show the model's reply, block-faithfully reconstructed from stored block events, instead of the user prompt [optional]
  --raw          - With --response: byte-faithful raw model text captured upstream of the parser (preserves consumed labels & blank lines; new generations only) [optional]
  --files        - With --response: the resolved path→content map (via the generate/edit resolver) [optional]
  --jsonl        - With --response: the raw block events, one JSON object per line, after a leading line naming the turn (type vibes-diy.cli.codegen-log.turn: its step, model and the build turn) [optional]
  --user         - With --response: also print the user prompt(s) so the full transcript reads top-down [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  [vibe]   - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [chatId] - Chat ID to show prompt history for (omit to list all codegen chats) [optional]
```

## `vibes-diy db`

```text
vibes-diy CLI db <subcommand>
> Read and write Fireproof documents

where <subcommand> can be one of:

- list - List database names for an app
- get - Get a document by ID
- put - Put (create or update) a document. Pass JSON on argv or '-' to read from stdin. --file attaches local files as _files entries.
- del - Delete a document by ID
- query - Query documents by field value with optional key/prefix/range/limit filters
- subscribe - Tail real-time doc-changed events for a database (Ctrl+C to exit). Reconnects mid-stream; events that fire during the gap are not backfilled.
- seed - Add or remove the sample data a vibe's live version ships in its seed.json (owner only)

For more help, try running `vibes-diy CLI db <subcommand> --help`
```

### `vibes-diy db list`

```text
vibes-diy CLI db list
> List database names for an app

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --admin    - Request platform-admin elevation for a read of ANOTHER owner's vibe (bypasses per-user channel filtering). Not needed for your own vibes; honored only for allowlisted platform admins [optional]
  --help, -h - show help [optional]
```

### `vibes-diy db get`

```text
vibes-diy CLI db get
> Get a document by ID

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]
  --as <str>          - Act as this bound handle for this call only, without changing which vibe --vibe addresses (e.g. --vibe owner/app --as my-bot). Leaves your default handle unchanged; a handle you don't hold is refused [default: ]
  --id <str>          - Document ID — same as positional, kept for symmetry with `db put --id` [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --admin    - Request platform-admin elevation for a read of ANOTHER owner's vibe (bypasses per-user channel filtering). Not needed for your own vibes; honored only for allowlisted platform admins [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  [docId] - Document ID (or pass --id) [optional]
```

### `vibes-diy db put`

```text
vibes-diy CLI db put
> Put (create or update) a document. Pass JSON on argv or '-' to read from stdin. --file attaches local files as _files entries.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]
  --as <str>          - Act as this bound handle for this call only, without changing which vibe --vibe addresses (e.g. --vibe owner/app --as my-bot). Leaves your default handle unchanged; a handle you don't hold is refused [default: ]
  --id <str>          - Document ID (_id); falls back to the body _id, else generated [default: ]
  --file <str>        - Attach a file (or every file a glob matches) as _files.<basename> on the doc; repeatable. Unchanged files are kept, not re-uploaded. Works for any member who can write the vibe [default: ]
  --files <str>       - Same as --file [default: ]
  --act-as <str>      - Same as --as (kept for existing scripts): write as this bound handle while --vibe addresses someone else's vibe [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --admin    - Write with admin override: bypasses the legacy db ACL. The vibe's access function still runs and can still refuse — --admin is only a hint it may honor, and a refused write stays refused (unlike `db del --admin`, which forces the delete). Works for the vibe owner or a platform admin [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  <json> - JSON document to store, or '-' to read from stdin
```

### `vibes-diy db del`

```text
vibes-diy CLI db del
> Delete a document by ID

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]
  --as <str>          - Act as this bound handle for this call only, without changing which vibe --vibe addresses (e.g. --vibe owner/app --as my-bot). Leaves your default handle unchanged; a handle you don't hold is refused [default: ]
  --id <str>          - Document ID — same as positional, kept for symmetry with `db put --id` [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --admin    - Delete with admin override: bypasses the legacy db ACL, and — deletes only — proceeds even when the vibe's access function refuses. Every forced delete is audited. Note the asymmetry: `db put --admin` is NOT forced past the access function. Works for the vibe owner or a platform admin [optional]
  --help, -h - show help [optional]

ARGUMENTS:
  [docId] - Document ID (or pass --id) [optional]
```

### `vibes-diy db query`

```text
vibes-diy CLI db query
> Query documents by field value with optional key/prefix/range/limit filters

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]
  --as <str>          - Act as this bound handle for this call only, without changing which vibe --vibe addresses (e.g. --vibe owner/app --as my-bot). Leaves your default handle unchanged; a handle you don't hold is refused [default: ]
  --key <str>         - Exact key match (JSON value) [default: ]
  --prefix <str>      - Prefix match (JSON value) [default: ]
  --range <str>       - Range filter as JSON two-element array [start, end] [default: ]
  --limit <number>    - Maximum number of results (0 = no limit) [default: 0]

FLAGS:
  --json, -j   - selects json output format [optional]
  --text, -t   - select text output format [default: true]
  --descending - Return results in descending order [optional]
  --admin      - Request platform-admin elevation for a read of ANOTHER owner's vibe (bypasses per-user channel filtering). Not needed for your own vibes; honored only for allowlisted platform admins [optional]
  --help, -h   - show help [optional]

ARGUMENTS:
  <field> - Field name to index on
```

### `vibes-diy db subscribe`

```text
vibes-diy CLI db subscribe
> Tail real-time doc-changed events for a database (Ctrl+C to exit). Reconnects mid-stream; events that fire during the gap are not backfilled.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --db <str>          - Database name [default: default]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy db seed`

```text
vibes-diy CLI db seed <subcommand>
> Add or remove the sample data a vibe's live version ships in its seed.json (owner only)

where <subcommand> can be one of:

- add - Add the live version's seed.json sample records to the vibe's databases. Records already there, including ones you edited, stay as they are.
- remove - Remove the live version's seed.json sample records and keep them out until you add sample data again. Records you added yourself stay.

For more help, try running `vibes-diy CLI db seed <subcommand> --help`
```

#### `vibes-diy db seed add`

```text
vibes-diy CLI db seed add
> Add the live version's seed.json sample records to the vibe's databases. Records already there, including ones you edited, stay as they are.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

#### `vibes-diy db seed remove`

```text
vibes-diy CLI db seed remove
> Remove the live version's seed.json sample records and keep them out until you add sample data again. Records you added yourself stay.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy secrets`

```text
vibes-diy CLI secrets <subcommand>
> Manage per-vibe secrets readable by backend.js via ctx.secrets (owner-only; values are write-only)

where <subcommand> can be one of:

- set - Set or rotate a secret. Value from the arg; when omitted, a hidden prompt on a terminal, else stdin.
- ls - List secret keys (metadata only — values never come back)
- rm - Remove a secret

For more help, try running `vibes-diy CLI secrets <subcommand> --help`
```

### `vibes-diy secrets set`

```text
vibes-diy CLI secrets set
> Set or rotate a secret. Value from the arg; when omitted, a hidden prompt on a terminal, else stdin.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <KEY>   - a string
  [value] - a string [optional]
```

### `vibes-diy secrets ls`

```text
vibes-diy CLI secrets ls
> List secret keys (metadata only — values never come back)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy secrets rm`

```text
vibes-diy CLI secrets rm
> Remove a secret

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <KEY> - a string
```

## `vibes-diy recommend`

```text
vibes-diy CLI recommend <subcommand>
> Manage a vibe's recommended-apps chips (owner-only; the picks shown on its vibe card)

where <subcommand> can be one of:

- add - Recommend another vibe (prepended to the strip). TARGET is handle/app-slug.
- ls - List the vibe's curated recommended entries (id + handle/app-slug)
- rm - Remove a curated entry by its ID (from 'recommend ls')
- mask - Hide one of YOUR OWN vibes from this vibe's auto recommendations. TARGET is handle/app-slug.
- unmask - Undo a mask — let an auto-recommended own vibe reappear. TARGET is handle/app-slug.

For more help, try running `vibes-diy CLI recommend <subcommand> --help`
```

### `vibes-diy recommend add`

```text
vibes-diy CLI recommend add
> Recommend another vibe (prepended to the strip). TARGET is handle/app-slug.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <TARGET> - a string
```

### `vibes-diy recommend ls`

```text
vibes-diy CLI recommend ls
> List the vibe's curated recommended entries (id + handle/app-slug)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy recommend rm`

```text
vibes-diy CLI recommend rm
> Remove a curated entry by its ID (from 'recommend ls')

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <ID> - a string
```

### `vibes-diy recommend mask`

```text
vibes-diy CLI recommend mask
> Hide one of YOUR OWN vibes from this vibe's auto recommendations. TARGET is handle/app-slug.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <TARGET> - a string
```

### `vibes-diy recommend unmask`

```text
vibes-diy CLI recommend unmask
> Undo a mask — let an auto-recommended own vibe reappear. TARGET is handle/app-slug.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <TARGET> - a string
```

## `vibes-diy retention`

```text
vibes-diy CLI retention <subcommand>
> Audition lifecycle mail: preview one retention step in a real inbox, and reset its claim to preview it again

where <subcommand> can be one of:

- preview - Send yourself (or a @vibes.diy teammate) one lifecycle-mail step, through the real send path. Admin-gated.
- reset - Clear a retention step's already-sent claim so it can be previewed again (admin-gated, same recipient rule).

For more help, try running `vibes-diy CLI retention <subcommand> --help`
```

### `vibes-diy retention preview`

```text
vibes-diy CLI retention preview
> Send yourself (or a @vibes.diy teammate) one lifecycle-mail step, through the real send path. Admin-gated.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --step <str>        - Retention step id (e.g. day3-first-app) [default: ]
  --user <str>        - Target Clerk userId — defaults to your own account [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy retention reset`

```text
vibes-diy CLI retention reset
> Clear a retention step's already-sent claim so it can be previewed again (admin-gated, same recipient rule).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --user <str>        - Target Clerk userId [default: ]
  --step <str>        - Retention step id — omit to clear every claim on the account [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy moderation`

```text
vibes-diy CLI moderation <subcommand>
> Platform-admin moderation: vibe reports, auto flags, account suspension and the stop-publishing switch

where <subcommand> can be one of:

- reports - List vibe reports, newest first (open by default)
- resolve - Mark a report resolved: --report <id> --reason <what was done>
- suspend - Suspend an account: --user <id> or --handle <h>, with --reason
- unsuspend - Restore a suspended account, with --reason
- pause-publishing - Pause publishing across the platform, with --reason
- resume-publishing - Turn publishing back on, with --reason
- status - The publishing switch, active suspensions and the open report count
- flags - List the prompt and code checker's flags, newest first (open by default; --status allowed or error for records, --summary for counts)
- blocks - List person-to-person blocks, newest first (who blocked whom, and when)
- triage - Triage an auto flag: --flag <id> --as false_alarm|escalated|resolved --reason <note>

For more help, try running `vibes-diy CLI moderation <subcommand> --help`
```

### `vibes-diy moderation reports`

```text
vibes-diy CLI moderation reports
> List vibe reports, newest first (open by default)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation resolve`

```text
vibes-diy CLI moderation resolve
> Mark a report resolved: --report <id> --reason <what was done>

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation suspend`

```text
vibes-diy CLI moderation suspend
> Suspend an account: --user <id> or --handle <h>, with --reason

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation unsuspend`

```text
vibes-diy CLI moderation unsuspend
> Restore a suspended account, with --reason

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation pause-publishing`

```text
vibes-diy CLI moderation pause-publishing
> Pause publishing across the platform, with --reason

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation resume-publishing`

```text
vibes-diy CLI moderation resume-publishing
> Turn publishing back on, with --reason

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation status`

```text
vibes-diy CLI moderation status
> The publishing switch, active suspensions and the open report count

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation flags`

```text
vibes-diy CLI moderation flags
> List the prompt and code checker's flags, newest first (open by default; --status allowed or error for records, --summary for counts)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation blocks`

```text
vibes-diy CLI moderation blocks
> List person-to-person blocks, newest first (who blocked whom, and when)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

### `vibes-diy moderation triage`

```text
vibes-diy CLI moderation triage
> Triage an auto flag: --flag <id> --as false_alarm|escalated|resolved --reason <note>

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --reason <str>      - Why (required for every change; recorded in the audit log) [default: ]
  --report <str>      - Report id (resolve) [default: ]
  --user <str>        - Account userId (suspend / unsuspend) [default: ]
  --handle <str>      - Account handle, instead of --user [default: ]
  --status <str>      - Reports to list: open (default), resolved or all [default: ]
  --limit <str>       - How many reports to list, newest first (default 50, up to 500) [default: ]
  --flag <str>        - Auto flag id (triage) [default: ]
  --as <str>          - Triage verdict: false_alarm, escalated or resolved [default: ]
  --since <str>       - Auto flags --summary: window start, ISO 8601 (default the last 24 hours) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --summary  - Auto flags: count every decision by status, category and kind instead of listing [optional]
  --help, -h - show help [optional]
```

## `vibes-diy curate`

```text
vibes-diy CLI curate <subcommand>
> Platform-admin home gallery picks: list the curated feed, approve or skip vibes

where <subcommand> can be one of:

- list - The curated feed, newest approval first (the home page shows the first four after dropping hero-strip apps and picks without a screenshot)
- approve - Approve vibes for the home gallery, in the order given: the LAST one named leads (a,b,c,d puts d first)
- skip - Take vibes out of the home gallery (reversible: approve them again)

For more help, try running `vibes-diy CLI curate <subcommand> --help`
```

### `vibes-diy curate list`

```text
vibes-diy CLI curate list
> The curated feed, newest approval first (the home page shows the first four after dropping hero-strip apps and picks without a screenshot)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --limit <str>       - How many picks to list (default 20, up to 100) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy curate approve`

```text
vibes-diy CLI curate approve
> Approve vibes for the home gallery, in the order given: the LAST one named leads (a,b,c,d puts d first)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <vibes> - Comma-separated handle/app-slug list
```

### `vibes-diy curate skip`

```text
vibes-diy CLI curate skip
> Take vibes out of the home gallery (reversible: approve them again)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <vibes> - Comma-separated handle/app-slug list
```

## `vibes-diy phone-link`

```text
vibes-diy CLI phone-link <subcommand>
> Link a phone to an account so texting Vibes reaches that person's agent (redeem is for the iMessage bridge)

where <subcommand> can be one of:

- redeem - Trade a one-time phone-link code and a device CSR for a device certificate signed as the code's owner (iMessage bridge accounts only).
- group - Trade a group key and a device CSR for a certificate signed as that iMessage group's own principal (iMessage bridge accounts only).
- pay-for-group - Pay, from your own credits, for an iMessage group's next requests (the bridge runs this as the member who asked).
- group-roster - Say which linked members are in an iMessage group, run as the group itself (the bridge runs this before each member's turn).
- stop-sponsoring - End your own group-chat sponsorships, with no agent turn (the bridge runs this when a linked phone texts "stop sponsoring").
- alerts - Read what matched this account's "let me know when…" alerts since the last read, and move that place (the iMessage bridge runs it as each linked phone).
- settle-alert - Say how a reminder this phone was handed went: sent, or missed when it was let go unsent (the iMessage bridge runs it after each one).
- wakes - Read what this handle's own vibes reported with ctx.notify since the last read, and move that place (the iMessage bridge runs it as each chat's principal, then wakes the agent).
- vibes - List the vibes from other handles a group chat added (the iMessage bridge runs it as the group's principal for its new-chat line).
- pause-vibe - A member's STOP in a group chat: pause the added vibe it names, list what a STOP paused, or turn them back on (the iMessage bridge runs it as the group's principal).
- bind-app - Platform admin: bind an app to a group chat from the backend, as a member texting its link would; its tools ride every turn.
- invite - Mint a one-time link that signs the person who opens it in and links an iMessage address to their account (iMessage bridge accounts only).
- invite-status - Check a phone-link invite; once the person accepts, returns the device certificate exactly once (iMessage bridge accounts only).
- classify - Pick the classic iMessage tapback (❤️ 👍 👎 😂 ‼️ ❓) that fits a message, or none, for the bridge's instant reaction (iMessage bridge accounts only).

For more help, try running `vibes-diy CLI phone-link <subcommand> --help`
```

### `vibes-diy phone-link redeem`

```text
vibes-diy CLI phone-link redeem
> Trade a one-time phone-link code and a device CSR for a device certificate signed as the code's owner (iMessage bridge accounts only).

OPTIONS:
  --api-url, -u <str>     - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --code <str>            - The one-time code the person texted (case and spaces don't matter). [default: ]
  --csr <str>             - The phone's self-signed device CSR (JWS). [default: ]
  --address <str>         - The iMessage address that texted the code; the owner's card shows it masked (••12). [default: ]
  --claim-group-key <str> - Bridge accounts only: the group key of the address's guest chat principal; linking moves what the guest made into the account. Defaults to $VIBES_CLAIM_GROUP_KEY. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link group`

```text
vibes-diy CLI phone-link group
> Trade a group key and a device CSR for a certificate signed as that iMessage group's own principal (iMessage bridge accounts only).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --group-key <str>   - The bridge's opaque key for the group: 8 to 64 lowercase letters, digits or dashes. [default: ]
  --csr <str>         - The group keybag's self-signed device CSR (JWS). [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link pay-for-group`

```text
vibes-diy CLI phone-link pay-for-group
> Pay, from your own credits, for an iMessage group's next requests (the bridge runs this as the member who asked).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --group <str>       - The group principal, group:<id>. [default: ]
  --guest-asker <str> - With --sponsored: that member's own one-to-one phone-guest principal (group:<id>), so their yes to a text-later offer is theirs. [default: ]
  --members <str>     - The chat's linked members by handle, comma separated, for your own list of group chats. [default: ]

FLAGS:
  --json, -j    - selects json output format [optional]
  --text, -t    - select text output format [default: true]
  --guest       - Bridge accounts only: run the chat on its own guest credits instead of paying for it. [optional]
  --asker       - You sent the message this pays for, so the group may act as you inside other people's vibes for it. Leave off for a wake. [optional]
  --member-turn - Without --asker: your own message rides a turn beside other members' words, so it counts as your turn while the group acts as nobody. [optional]
  --sponsored   - Bridge accounts only: a member who hasn't linked asked in a sponsored chat, so the turn runs on the sponsor's credits. [optional]
  --wake        - With --sponsored: a group's woken turn, not a member's message, so no member turn is noted. [optional]
  --help, -h    - show help [optional]
```

### `vibes-diy phone-link group-roster`

```text
vibes-diy CLI phone-link group-roster
> Say which linked members are in an iMessage group, run as the group itself (the bridge runs this before each member's turn).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --members <str>     - The chat's linked members by handle, comma separated. Replaces the last roster. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link stop-sponsoring`

```text
vibes-diy CLI phone-link stop-sponsoring
> End your own group-chat sponsorships, with no agent turn (the bridge runs this when a linked phone texts "stop sponsoring").

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --with <str>        - Only the chats this member is in, by handle. Left out: every chat you sponsor. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link alerts`

```text
vibes-diy CLI phone-link alerts
> Read what matched this account's "let me know when…" alerts since the last read, and move that place (the iMessage bridge runs it as each linked phone).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The handle the phone is linked to (default: the account's active handle). [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link settle-alert`

```text
vibes-diy CLI phone-link settle-alert
> Say how a reminder this phone was handed went: sent, or missed when it was let go unsent (the iMessage bridge runs it after each one).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The handle the phone is linked to (default: the account's active handle). [default: ]
  --id <str>          - The alert's id, as `phone-link alerts` gave it.
  --outcome <str>     - sent, or missed.

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link wakes`

```text
vibes-diy CLI phone-link wakes
> Read what this handle's own vibes reported with ctx.notify since the last read, and move that place (the iMessage bridge runs it as each chat's principal, then wakes the agent).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The handle whose vibes reported (default: the account's active handle). [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link vibes`

```text
vibes-diy CLI phone-link vibes
> List the vibes from other handles a group chat added (the iMessage bridge runs it as the group's principal for its new-chat line).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The group's handle (default: the account's active handle). [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link pause-vibe`

```text
vibes-diy CLI phone-link pause-vibe
> A member's STOP in a group chat: pause the added vibe it names, list what a STOP paused, or turn them back on (the iMessage bridge runs it as the group's principal).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The group's handle (default: the account's active handle). [default: ]
  --action <str>      - stop (pause), keep (list what a STOP paused), resume, or posted (a woken turn's words reached the group). [default: stop]
  --name <str>        - stop: the vibe the STOP named (default: the vibes of the last vibe-started post). [default: ]
  --vibes <str>       - resume: owner/slug, comma separated (default: every vibe a STOP paused). posted: the vibes the post spoke for. [default: ]

FLAGS:
  --json, -j  - selects json output format [optional]
  --text, -t  - select text output format [default: true]
  --stop-line - posted: the opt-out line rode the text the group got. [optional]
  --help, -h  - show help [optional]
```

### `vibes-diy phone-link bind-app`

```text
vibes-diy CLI phone-link bind-app
> Platform admin: bind an app to a group chat from the backend, as a member texting its link would; its tools ride every turn.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --group <str>       - The group chat's handle (vg-…). [default: ]
  --vibe <str>        - The app to bind, owner/slug. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --clear    - Take the chat's bound app off (its picture app stays). [optional]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link invite`

```text
vibes-diy CLI phone-link invite
> Mint a one-time link that signs the person who opens it in and links an iMessage address to their account (iMessage bridge accounts only).

OPTIONS:
  --api-url, -u <str>     - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --address <str>         - The iMessage address the link is texted to; kept only masked (••12). [default: ]
  --csr <str>             - The self-signed device CSR (JWS) the bridge made for that address. [default: ]
  --claim-group-key <str> - Bridge accounts only: the group key of the address's guest chat principal; linking moves what the guest made into the account. Defaults to $VIBES_CLAIM_GROUP_KEY. [default: ]
  --ttl <str>             - How long the link stays open: 30m, 24h, 7d, or plain seconds; 1 minute to 7 days, 30m when unset. Whoever opens it takes the number, so keep it short unless the text may sit unread. Defaults to $VIBES_INVITE_TTL. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link invite-status`

```text
vibes-diy CLI phone-link invite-status
> Check a phone-link invite; once the person accepts, returns the device certificate exactly once (iMessage bridge accounts only).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --token <str>       - The invite token that phone-link invite returned. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

### `vibes-diy phone-link classify`

```text
vibes-diy CLI phone-link classify
> Pick the classic iMessage tapback (❤️ 👍 👎 😂 ‼️ ❓) that fits a message, or none, for the bridge's instant reaction (iMessage bridge accounts only).

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --text <str>        - The message to react to. Read once, never stored. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --help, -h - show help [optional]
```

## `vibes-diy developer`

```text
vibes-diy CLI developer <subcommand>
> Delegate code push/edit/publish/codegen on a vibe to another account (owner-only; you keep revoke, unpublish/delete, and ownership)

where <subcommand> can be one of:

- add - Grant a developer the right to edit this vibe's code (they can read all its data and secrets)
- rm - Revoke a developer grant
- ls - List developer grants on this vibe

For more help, try running `vibes-diy CLI developer <subcommand> --help`
```

### `vibes-diy developer add`

```text
vibes-diy CLI developer add
> Grant a developer the right to edit this vibe's code (they can read all its data and secrets)

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <HANDLE> - a string
```

### `vibes-diy developer rm`

```text
vibes-diy CLI developer rm
> Revoke a developer grant

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <HANDLE> - a string
```

### `vibes-diy developer ls`

```text
vibes-diy CLI developer ls
> List developer grants on this vibe

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy doctor`

```text
vibes-diy CLI doctor
> Read-only status: CLI version, device key and certificate, keybag path, API URL, proxy decision, and WebSocket handshake. Use --proxy <url|direct> or VIBES_PROXY to override the proxy.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy edit`

```text
vibes-diy CLI edit
> Send a follow-up prompt to an existing vibe, write files to disk, and push live. A change that would crash the app as it opens stays a draft: the live link keeps the last release and the command exits 1.

OPTIONS:
  --api-url, -u <str>   - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>          - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>        - Publish under this bound handle for this call only (leaves your default handle unchanged). Scripts and agents always pass it (or --vibe handle/app-slug), so the new app's address never depends on the default. [default: ]
  --user-slug <str>     - a string [default: ]
  --dir <str>           - Directory to write resolved files and push from (defaults to cwd) [default: ]
  --focus <str>         - Path to focus first in slot rendering (e.g. Card.jsx for multi-file edits) [optional]
  --model <str>         - Ephemeral model override for this run (e.g. qwen/qwen3-coder-480b-a35b-instruct); not persisted [optional]
  --builder-model <str> - Pin ONLY the builds the agent dispatches to this codegen model (e.g. anthropic/claude-sonnet-4.6), leaving the agent itself on the account default. --model pins the agent turn AND every build it starts; give both to pin each separately. An unknown or non-codegen id is refused by the server on the send. Not persisted. [optional]
  --api-key <str>       - Per-call BYOK provider key for this run (overrides any stored key, bills your own key); defaults to env VIBES_LLM_API_KEY. Not persisted. [optional]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --instant-join - [Deprecated: no-op. Auto-accept editor is now always enabled by default.] [optional]
  --verbose, -v  - Stream AI response to stderr as it arrives [optional]
  --dry-run      - Inspect the prompt the server would dispatch; do not write files or push [optional]
  --direct       - Send the edit straight to the builder, skipping the conversation [optional]
  --transcript   - With --dry-run, render the payload as a human-readable transcript instead of JSON [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  [vibe]   - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
  [prompt] - Follow-up prompt describing what to change [optional]
```

## `vibes-diy generate`

```text
vibes-diy CLI generate
> Generate a vibe from a text prompt and write it to disk. The server builds and releases it; on a terminal the chat stays open for follow-ups. Exits 0 when live, 3 when live but the last build's version is unconfirmed, 1 on failure.

OPTIONS:
  --api-url, -u <str>   - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --app-slug, -a <str>  - App slug (server generates one if omitted) [default: ]
  --handle <str>        - Publish under this bound handle for this call only (leaves your default handle unchanged). Scripts and agents always pass it (or --vibe handle/app-slug), so the new app's address never depends on the default. [default: ]
  --user-slug <str>     - a string [default: ]
  --vibe <str>          - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --focus <str>         - Path to focus first in slot rendering (e.g. Card.jsx for multi-file edits) [optional]
  --variety <str>       - Pin this build's layout archetype and three flourishes instead of letting the server draw them, as <archetype>:<flourish>,<flourish>,<flourish>. Run `vibes-diy variety` for the names. A look that ships a design brief draws from a NARROWER pool — its excluded ids are listed in that look's dialect under prompts/pkg/themes/looks/<look>/variety.ts — and a pin naming one of them is refused rather than quietly ignored. For holding one axis still across a comparison; an ordinary build should omit it. [optional]
  --record <str>        - Write this run's raw transcript into this directory as <chatId>.wire.json: every wire event with its arrival time, and the messages you typed. A raw transcript for replaying what happened by hand; the eval runner's judged record is a separate tool. [optional]
  --style <str>         - Pin this build's colour instead of letting the server draw it, as a palette slug (e.g. atelier, carbon, house). Only a LOOK draws a colour — its structure and ornament say nothing about hue — so this applies where a look is minted, and a slug outside that look's colourway set is refused with the eligible list rather than quietly ignored. For holding one axis still across a comparison; an ordinary build should omit it. [optional]
  --model <str>         - Ephemeral model override for this run (e.g. qwen/qwen3-coder-480b-a35b-instruct); not persisted [optional]
  --builder-model <str> - Pin ONLY the builds the agent dispatches to this codegen model (e.g. anthropic/claude-sonnet-4.6), leaving the agent itself on the account default. --model pins the agent turn AND every build it starts; give both to pin each separately. An unknown or non-codegen id is refused by the server at the open. Not persisted. [optional]
  --api-key <str>       - Per-call BYOK provider key for this run (overrides any stored key, bills your own key); defaults to env VIBES_LLM_API_KEY. Not persisted. [optional]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --instant-join - [Deprecated: no-op. Auto-accept editor is now always enabled by default.] [optional]
  --no-access-fn - Publish even though the app has no access.js. Without it such a build stays private with a note — nothing would govern what visitors do with its documents. [optional]
  --private      - Publish this app private: reachable only by you and people you approve, whether or not it existed before. Without it a generated app is published open; one that holds personal information starts private until its owner opens it from Share, and an app with no access.js stays private with a note. [optional]
  --lightning    - Build this new app with our fastest builder first (the Lightning build). This is already the default; the flag says it out loud. Follow-ups use the ordinary builder. [optional]
  --fast-pass    - Same as --lightning. [optional]
  --careful      - Build this new app the careful way: the agent plans the whole app, then builds it on our most capable model. Wins over --lightning. [optional]
  --verbose, -v  - Stream AI response to stderr as it arrives [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  <prompt> - Describe the app you want to create
```

## `vibes-diy image`

```text
vibes-diy CLI image
> Paint a picture from a prompt (optionally from a photo) and save it locally, the same picture the agent's make_picture paints; billed like an image in an app.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --handle <str>      - The handle to paint as. Defaults to your default handle. [default: ]
  --photo <str>       - Start from this photo (JPEG, PNG, WebP…), uploaded to the handle's agent space. [default: ]
  --vibe <str>        - Also save it into one of your vibes (handle/app-slug), as the picture of the record --db/--doc names. [default: ]
  --db <str>          - With --vibe: the database of the record. [default: ]
  --doc <str>         - With --vibe: the id of the record. [default: ]
  --out, -o <str>     - Where to save the picture. Defaults to ./<picture name>; an existing file is kept. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <prompt> - What the picture shows, in plain words.
```

## `vibes-diy list`

```text
vibes-diy CLI list
> List your vibes (ownerHandle/appSlug). Use --json for NDJSON output.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy login`

```text
vibes-diy CLI login
> Sign this device in to vibes.diy. Login is free and easy: approve in the browser and you are set.

OPTIONS:
  --api-url, -u <str>      - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --timeout <str>          - Seconds to wait for browser auth callback (the CSR is valid for 1 hour) [default: 3600]
  --common-name, -cn <str> - Common name for the device certificate (defaults to random ID) [default: ]
  --cert <str>             - Finish a login whose browser couldn't reach localhost: the cert= value, or the whole failed redirect URL, from the browser's address bar [default: ]
  --expect-handle <str>    - Only finish if the approving account holds this handle; otherwise exit non-zero without storing the cert [default: ]
  --expect-user <str>      - Only finish if the approving account has this userId; otherwise exit non-zero without storing the cert [default: ]

FLAGS:
  --json, -j   - selects json output format [optional]
  --text, -t   - select text output format [default: true]
  --force      - Re-register even if a certificate already exists (a pending, unenrolled key is replaced) [optional]
  --no-browser - Don't open a browser; print the URL to open on any device (a phone works) — the login finishes by itself [optional]
  --help, -h   - show help [optional]
```

## `vibes-diy mcp`

````text
vibes-diy CLI mcp
> Start an MCP server for AI agent data access (stdio transport)

OPTIONS:
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: <current directory name>]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --help, -h - show help [optional]
## MCP Server Setup

Tools: vibes_list_apps, vibes_list_databases, vibes_get, vibes_put, vibes_delete, vibes_query, vibes_generate, vibes_add_seed_data, vibes_remove_seed_data

`vibes_generate` builds a brand-new vibe from a text prompt and deploys it live —
it takes minutes and spends your AI credits. The new app is separate from the
`--app-slug` this server was started with; the data tools keep pointing at that
one. Always pass `--handle` with `--app-slug`: without it the server binds to
whatever the account's default handle is when it starts.

`vibes_add_seed_data` adds the live version's sample data (its `seed.json`) to the
app's databases, keeping your edits; `vibes_remove_seed_data` takes it out again.

Requires: npx vibes-diy login (one time)

### Claude Desktop / Cowork

Add to ~/Library/Application Support/Claude/claude_desktop_config.json:

```json
{
  "mcpServers": {
    "my-vibe": {
      "command": "npx",
      "args": ["vibes-diy", "mcp", "--app-slug", "APP", "--handle", "USER"]
    }
  }
}
```

### Claude Code

Add to .mcp.json in your project root:

```json
{
  "mcpServers": {
    "my-vibe": {
      "command": "npx",
      "args": ["vibes-diy", "mcp", "--app-slug", "APP", "--handle", "USER"]
    }
  }
}
```

### Test interactively

    npx @modelcontextprotocol/inspector npx vibes-diy mcp --app-slug APP --handle USER
````

## `vibes-diy members`

```text
vibes-diy CLI members <subcommand>
> Let people into a vibe by handle or email, list who's in, and remove them (owner-only; the same roster as the Share panel)

where <subcommand> can be one of:

- add - Add a member by handle (access at once) or email (we send the invite; access when they open it). Role defaults to viewer
- rm - Remove a member or cancel an email invite (code access stays with 'vibes-diy developer rm')
- ls - List members, pending email invites, and open join requests

For more help, try running `vibes-diy CLI members <subcommand> --help`
```

### `vibes-diy members add`

```text
vibes-diy CLI members add
> Add a member by handle (access at once) or email (we send the invite; access when they open it). Role defaults to viewer

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]
  --role <str>        - viewer (reads the data, the default) or editor (also writes it) [default: viewer]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <HANDLE_OR_EMAIL> - a string
```

### `vibes-diy members rm`

```text
vibes-diy CLI members rm
> Remove a member or cancel an email invite (code access stays with 'vibes-diy developer rm')

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  <HANDLE_OR_EMAIL> - a string
```

### `vibes-diy members ls`

```text
vibes-diy CLI members ls
> List members, pending email invites, and open join requests

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --app-slug <str>    - App slug; defaults to env VIBES_APP_SLUG or basename(cwd) [default: ]
  --handle <str>      - Does two jobs: names the vibe's owner handle when --vibe is absent, and acts as that handle for this call only (your default handle is unchanged). With --vibe it must match the owner in --vibe. [default: ]
  --user-slug <str>   - [deprecated] use --handle or --vibe instead [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy pull`

```text
vibes-diy CLI pull
> Download source files of a deployed vibe to disk.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --user-slug <str>   - a string [default: ]
  --dir <str>         - Directory to write files into (defaults to ./<appSlug>/) [default: ]
  --fsId <str>        - Pull a specific version by fsId (use instead of --version / --published / --draft) [default: ]
  --version <str>     - Pull a specific version by the label the version menu shows, e.g. v3 (or 3) [default: ]

FLAGS:
  --json, -j  - selects json output format [optional]
  --text, -t  - select text output format [default: true]
  --published - Pull the published (production) version instead of your latest dev draft [optional]
  --draft     - Pull the owner's latest dev draft (unreleased). Already the default for your own vibes; on a platform-admin pull of someone else's vibe this is the explicit, separately audited opt-in to their unreleased work (a bare pull serves the published release) [optional]
  --help, -h  - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy push`

```text
vibes-diy CLI push
> Upload files from the current directory to a vibe.

OPTIONS:
  --api-url, -u <str>     - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --mode <str>            - Deploy mode: production or dev [default: production]
  --app-slug, -a <str>    - App slug (defaults to directory name) [default: ]
  --handle <str>          - Publish under this bound handle for this call only (leaves your default handle unchanged). Scripts and agents always pass it (or --vibe handle/app-slug), so the new app's address never depends on the default. [default: ]
  --user-slug <str>       - a string [default: ]
  --vibe <str>            - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --access <str>          - Who can use the app: open (anyone; your access.js governs its documents) or private (only the people you add). Defaults to open. [default: ]
  --from <str>            - Carry the settings (theme, style, layout, icon, title) of this vibe of yours — handle/app-slug — into the pushed app. The source must be a vibe you own; that is checked before anything is minted. [default: ]
  --api-key <str>         - Provider API key for a wizard turn triggered by this push (BYOK): bills your own key instead of your Vibes credits. Not persisted. [optional]
  --title <str>           - The app's name, shown in the browser tab, share cards and emails. Set only when the app has no name yet, so a name changed in settings is kept. Without it a new pushed app reads "a Vibes DIY app". [default: ]
  --message, -m <str>     - Context for the seeded chat: describe what the app is / the request behind it. Becomes the opening message of the vibe's chat instead of a generic 'Initial push' note. [default: ]
  --idle-timeout <number> - Idle timeout in ms (resets on any incoming message). Defaults to api-impl's 30s; bump higher for very large pushes that exceed post-storage DB-write windows. [optional]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --private      - Alias for --access private. [optional]
  --no-access-fn - For probes and testing: publish to a public posture with NO access.js, so nothing governs what visitors do with your app's documents. Without it, a public push with no access.js is refused. Not for an app you intend people to use — write access.js yourself, or push --access private. [optional]
  --help, -h     - show help [optional]
```

## `vibes-diy remix`

```text
vibes-diy CLI remix
> Copy a vibe you can see into your account — files, chat history AND its look (theme, style, layout, icon, title). `--to handle/slug` names the destination; `--published` lands you on the live URL (clone) instead of in the editor; `--settings-only` carries just the settings into an app you already own.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --to <str>          - Destination as handle/app-slug. Both are pins: a handle you don't own, or a slug already taken, is refused. Scripts and agents always pass --to; without it the copy lands under your default handle. [default: ]

FLAGS:
  --json, -j      - selects json output format [optional]
  --text, -t      - select text output format [default: true]
  --published     - Land on the copy's live URL (clone) instead of in the editor. Either way the copy is published, open like a fresh build unless it is privacy-sensitive or carries personal details. [optional]
  --settings-only - Carry only the settings (look, title, icon…) into --to, which must already exist and be yours. [optional]
  --help, -h      - show help [optional]

ARGUMENTS:
  <vibe> - The vibe to copy, as handle/app-slug
```

## `vibes-diy run`

```text
vibes-diy CLI run
> Run a vibe on your own machine or server: its page, data and access rules, served from a folder you own.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --dir <str>         - The vibe's folder (default: ./<slug> when pulling, else the current directory) [default: ]
  --port <number>     - Port to listen on (default 8790; 0 picks a free one) [default: 8790]
  --host <str>        - Interface to listen on (default 127.0.0.1; 0.0.0.0 for every interface) [default: 127.0.0.1]
  --state-dir <str>   - Where the vibe's database, files and keys live (default <dir>/.vibes-run) [default: ]
  --base-url <str>    - Public origin behind a reverse proxy with wildcard DNS, e.g. https://vibes.example.com [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - handle/slug of a published vibe to pull and run (omit to run --dir as it is) [optional]
```

## `vibes-diy publish`

```text
vibes-diy CLI publish
> Make a vibe live: promote its latest dev draft (or --fsId) to a new production release, and clear any unpublish tombstone. Use after editing in dev mode, or to bring an unpublished vibe back.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --fsId <str>        - Publish a specific version (fsId from `vibes-diy versions`) instead of the latest dev draft. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy unpublish`

```text
vibes-diy CLI unpublish
> Take a deployed vibe down (reversible). De-indexes the slug and blocks its public URL/remix/version listing; code, data, and grants are kept. Bring it back with `publish`.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy versions`

```text
vibes-diy CLI versions
> List every version of a vibe (fsId, mode, releaseSeq). Owner sees drafts; pull any with `pull --fsId`.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy assets`

```text
vibes-diy CLI assets <subcommand>
> The files a vibe carries — uploads rather than source (upload one with `put-asset`)

where <subcommand> can be one of:

- ls - List the files a vibe carries: path, mime, size, and the safety verdict on each one.

For more help, try running `vibes-diy CLI assets <subcommand> --help`
```

### `vibes-diy assets ls`

```text
vibes-diy CLI assets ls
> List the files a vibe carries: path, mime, size, and the safety verdict on each one.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --vibe <str>        - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --handle <str>      - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]

FLAGS:
  --json, -j  - selects json output format [optional]
  --text, -t  - select text output format [default: true]
  --published - List what the published (production) version carries instead of your latest dev draft [optional]
  --help, -h  - show help [optional]

ARGUMENTS:
  [vibe] - The vibe as handle/app-slug (e.g. jchris/hat-smeller). Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [optional]
```

## `vibes-diy put-asset`

```text
vibes-diy CLI put-asset
> Stream a file to the asset endpoint and print the resulting CID + URL.

OPTIONS:
  --api-url, -u <str>  - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --app-slug, -a <str> - App slug (defaults to the file's basename without extension) [default: ]
  --handle <str>       - Act as this bound handle for this call only (leaves your default handle unchanged). Scripts and agents pass this or handle/app-slug on every call. [default: ]
  --user-slug <str>    - a string [default: ]
  --vibe <str>         - Vibe identifier as handle/app-slug. Scripts and agents always pass handle/app-slug; a bare app-slug resolves through your default handle and is for interactive use only. [default: ]
  --mime-type <str>    - Content-Type for the upload (inferred from extension if omitted) [default: ]

FLAGS:
  --json, -j     - selects json output format [optional]
  --text, -t     - select text output format [default: true]
  --verify-fetch - After upload, GET the asset back via /assets/cid and compare size [optional]
  --help, -h     - show help [optional]

ARGUMENTS:
  <file> - Path to the file to upload
```

## `vibes-diy skills`

```text
vibes-diy CLI skills
> List available skills or show a skill's content.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --name, -n <str>    - Skill name to show content for (omit to list all) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]

ARGUMENTS:
  [name] - Skill name to show content for (omit to list all); same as --name [optional]
```

## `vibes-diy themes`

```text
vibes-diy CLI themes
> List available themes or show a theme's design markdown.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --slug, -s <str>    - Theme slug to show content for (omit to list all) [default: ]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy variety`

```text
vibes-diy CLI variety
> List the layout archetypes and flourishes `generate --variety` can pin.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy system`

```text
vibes-diy CLI system
> Emit the base system prompt to stdout.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy user-settings`

```text
vibes-diy CLI user-settings
> Ensure/refresh user settings for the logged-in device.

OPTIONS:
  --api-url, -u <str>        - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]
  --set-default-handle <str> - Set the account's default (active) handle to one of its bound handles [optional]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```

## `vibes-diy whoami`

```text
vibes-diy CLI whoami
> Show whether this device is logged in, its default handle, and every handle the account holds.

OPTIONS:
  --api-url, -u <str> - set the api url [default: https://vibes.diy/api?.stable-entry.=cli]

FLAGS:
  --json, -j - selects json output format [optional]
  --text, -t - select text output format [default: true]
  --help, -h - show help [optional]
```
