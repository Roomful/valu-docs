# Workspace Apps

A **Workspace app** is an app built by the AI builder in Valu Social's **Workspaces**. Each one is a web app with its own address, its own database, and an entry in the Developer Portal, so it also opens inside Valu Social.

This page is for planning: what an app can do, where things go, and the limits it runs into. The function reference is [Valu API Functions](/valu-api-functions). The package itself is described in [Valu API (JavaScript package)](/valu-api).

## At a glance

| | |
|---|---|
| Where it runs | Its own address, `https://<slug>-<workspace>.valuguru.app/`, and framed inside Valu Social |
| Front end | A static site: whatever the build puts in `dist/` (or a single `index.html`) |
| Valu data | [`@arkeytyp/valu-api`](/valu-api): users, networks, rooms, communities, chat, files (CMS), commerce |
| Its own data | A Postgres database of its own, changed with migration files |
| Server code | Optional: server functions, after the project's upgrade |
| Secrets | The project's **Secrets** tab, never in the code |
| AI and email providers | Through the AI proxy, with the project's own provider keys |
| Permissions | `valu-permissions.json` at the repository root |

## Where an app lives

- **Code.** Each project has its own Git repository. The AI builder works on it and commits there.
- **Address.** The address comes from the project's slug and workspace id, and it stays the same for every version: `https://<slug>-<workspace id, with _ as ->.valuguru.app/`. A shorter address, such as `https://<slug>.valuguru.app/`, can be added as a mirror.
- **Inside Valu Social.** Every project is also a Developer Portal app whose window shows the same address.

## Calling Valu

Workspace apps use `@arkeytyp/valu-api`, version 2 or later. The same code works in both places the app runs:

```js
import { createValuApp } from '@arkeytyp/valu-api'

const valu = await createValuApp()          // framed in Valu Social, or at its own address

const { user } = await valu.data.Users.current()
const page = await valu.data.CMS.fileSearch({ query: 'Chanukah', networkId: valu.network.id })
```

- **Inside Valu Social** the user is Valu Social's user, and no sign-in is needed.
- **At its own address** the app shows a **Sign in with Valu** button, which opens a popup. The page never holds the user's session or token.

Every function, with its parameters, answer and scope, is listed in [Valu API Functions](/valu-api-functions). In short, an app can:

- read the signed-in user, the network, rooms, communities, groups and events
- publish posts and comments in the communities the user has joined ([Community](/community-service))
- read and send chat messages
- search, read, upload and share files (CMS, Resources)
- sell through the shared cart, and check what a user owns (Commerce)
- open Valu Social's own windows and other apps
- prove who the user is to a server ([identity token](/identity-token-validation))

An app cannot sign the user out of Valu Social, read the Verus wallet, or use the Developer Portal's own functions.

## Permission scopes

Every function has one scope, `<service>:<read|write>`. Each scope has a tier:

| Tier | What it means | Examples |
|---|---|---|
| `basic` | Any signed-in user. Nobody is asked. | `users:read`, `networks:read`, `profile:read`, `resources:read`, `applicationstorage:read`, `valuguru:read` |
| `consent` | The user is asked once per app. The answer is kept until they revoke it. | `rooms:read`, `textchat:write`, `community:read`, `community:write`, `cms:read`, `cms:search`, `commerce:read`, `resources:write` |
| `forbidden` | Never allowed. Nobody is asked. | `cbac:write`, `veruswallet:read`, `developer:read` |

### Declaring them: `valu-permissions.json`

Keep this file at the repository root. List every scope the code uses, each with one sentence a reviewer can check:

```json
{
  "permissions": [
    { "scope": "cms:search", "why": "Searches the department library for the files you ask about." },
    { "scope": "cms:read", "why": "Shows a file's card when a chatbot names it." }
  ]
}
```

- **Today the file is checked, not enforced.** A call to a scope the file does not declare still runs, and Valu counts it. When Valu switches to enforcing, that call is refused with `permission_not_declared`, inside Valu Social and at the app's own address. Declare every scope now, so the switch changes nothing for your app.
- **A reason is required.** An entry without `why` declares nothing.
- **Every publish compares the file with the code.** Each difference is shown to the reviewer and to the AI builder. A publish is never refused over it.
- **A new scope needs approval.** Members of the app's workspace get the newest publish's file at once. Everyone else gets the file of the approved, released version.
- **Declaring is not granting.** A `consent` scope still asks the user, and a `forbidden` one is never allowed.
- **Name calls with literals,** such as `valu.CMS.fileSearch(…)`. A call whose name is built at run time cannot be read, and the reviewer will ask about it.

## The app's own database

Each app has its own Postgres schema. Tables are created and changed with migration files in `db/migrations/`, which run on every publish, forward only.

The page reads and writes it with the Supabase client. The platform sets all four values in the build:

```js
import { createClient } from '@supabase/supabase-js'

const db = createClient(import.meta.env.VITE_SUPABASE_URL, import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY, {
  db: { schema: import.meta.env.VITE_SUPABASE_SCHEMA },
  global: { headers: { 'x-valu-project': import.meta.env.VITE_PROJECT_TOKEN } },
})

const { data } = await db.from('saved_searches').select('*')
```

::: warning What the page can read, every visitor can read
The site is public, and so is the token it uses. Anyone can download the site and run the same query. Keep data the page reads directly to what all users may see. Data that belongs to one person goes through a [server function](#server-functions), which knows who is calling.
:::

## Server functions

A project can have server-side code after its **server-side functions** upgrade. A workspace member with the `manage` role starts it in the project's settings.

- **Runtime.** Supabase Edge Functions (Deno, TypeScript).
- **Layout.** One folder per function, `supabase/functions/<name>/index.ts`. One function can serve a whole REST API and route its own paths.
- **Deploy.** Every publish deploys the functions with the site.
- **Schedules.** A `schedule.json` beside a function runs it on a cron schedule: UTC, at most once a minute, at most 10 schedules per project.
- **Secrets are not available here yet.** A function cannot read the Secrets tab (`Deno.env.get` returns nothing for them). To call an AI provider, a function uses the [AI proxy](#the-ai-proxy), as the page does.

### Calling one from the page

The page calls its functions through Valu's app gateway, which checks who is calling and passes that on:

```js
const { token } = await valu.data.Application.getIdentityToken()   // who the user is

const res = await fetch(`https://valuguru.texpo.io/api/apps/v1/<workspace>/<slug>/my-saved-searches`, {
  headers: {
    'x-valu-network': valu.network.id,
    authorization: `Bearer ${token}`,      // leave it out for data that is not per user
  },
})
```

- The gateway takes calls only from pages on Valu's own hosts, `*.valuguru.app` among them. Other apps call it with a token of their own.
- The function receives a token signed by Valu, which says the calling app, the network and the user. **The function must verify it.** It can be reached without one, so a route that skips the check is open to anyone.

| Limit | Value |
|---|---|
| Files in one function | 24 |
| Size of one function | 512 KB |
| One scheduled call | 150 s before it counts as failed |

Function logs are not shown in Workspaces yet. Ask the Valu team for a function's logs.

## Where secrets go

Put API keys and other secrets in the project's **Secrets** tab, never in the code. Each secret has a name in capital letters (`OPENAI_API_KEY`) and a target:

| Target | Who can read it |
|---|---|
| `server` | Only Valu's servers. Today that means the [AI proxy](#the-ai-proxy). |
| `build` | The build, while it runs. It does not reach the browser. |
| `public` | Everyone. The name must start with `VITE_`, and the value is compiled into the site. |

- Values are encrypted before they leave the browser. Once saved, nobody can read a value back, including workspace members.
- At most 100 secrets per project, each at most 8 KB.
- **A publish fails** when a value that is not `public` appears in the built site.

## The AI proxy

An app calls AI and email providers through Valu's proxy, so its keys stay on the server. The proxy adds the project's own key to each request and passes the rest through unchanged.

| Provider | Secret it uses |
|---|---|
| `openai` | `OPENAI_API_KEY` |
| `anthropic` | `ANTHROPIC_API_KEY` |
| `elevenlabs` | `ELEVENLABS_API_KEY` |
| `resend` | `RESEND_API_KEY` |

```js
const res = await fetch(`${import.meta.env.VITE_VALU_API}/proxy/openai/v1/chat/completions`, {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    'x-valu-project': import.meta.env.VITE_PROJECT_TOKEN,
  },
  body: JSON.stringify({ model: '<model id>', messages }),
})
```

- The platform sets `VITE_VALU_API` and `VITE_PROJECT_TOKEN`.
- **The key is the project's own.** Without it, the proxy answers `428` `secret_not_set`. Valu does not lend a key, and the provider bills the key's owner.
- Any model and endpoint the provider offers can be used. Valu sets no token or spend limit, so set them in the provider's own account.

## Rate limits

| Where | Limit | When it is reached |
|---|---|---|
| Valu API, at the app's own address | 16 calls running at once | `429` `busy` |
| Valu API, anywhere | 30 s per call | `408` `timeout` |
| AI proxy, per project | Bursts of up to 30 requests, then 1 a second | `429` `rate_limited` |
| AI proxy | 10 MB per request, 120 s per answer | |
| App gateway | 300 calls a minute from one app, 600 a minute to one app, 120 a minute from one IP address | `429` |
| App gateway | 10 MB per request and per answer, 30 s per call | |

A write that runs out of time (`408`) or is cut off (`503`) may still have been applied. Its answer carries `retryable: false`, and the app decides whether to repeat it.

## What a change costs

A change is a request to the AI builder, which edits the code and publishes it. Here is what that takes.

| | |
|---|---|
| **Money** | Nothing is charged for hosting, the database or a publish. The AI builder's work is paid by Valu's AI account, unless the person asking has set a personal one in their settings. |
| **Time** | A publish runs the migrations, deploys the server functions and uploads the site. The new version is live as soon as it finishes. |
| **Review** | A change to the code goes live without review. A change to the **permissions** makes a new Developer Portal version, which a reviewer approves. Until then, people outside the workspace are held to the permissions of the released version. |
| **Risk** | Every publish replaces the live site at the same address, for everyone. Going back is a new change: the builder can restore earlier code from the repository's history. A database migration cannot be undone, only followed by a new one, so plan schema changes with care. |

Running costs, apart from changes:
- **Server-side functions:** listed at $20 a month, and free while Valu is in beta.
- **AI proxy:** paid by the owner of the provider key.

## See also

- [Valu API (JavaScript package)](/valu-api)
- [Valu API Functions](/valu-api-functions)
- [Identity Token Validation](/identity-token-validation)
- [Valu API Snippets](/valu-snippets)
