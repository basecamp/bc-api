The Basecamp API
=================

Connecting to Basecamp? Here's how:

- **AI agents** — Install the [Basecamp Skills](https://github.com/basecamp/skills) or the [Basecamp CLI](https://github.com/basecamp/basecamp-cli).
- **Integrating with your app or service** — The [Basecamp SDK](https://github.com/basecamp/basecamp-sdk) provides full-featured API clients and an [OpenAPI spec](https://github.com/basecamp/basecamp-sdk/blob/main/openapi.json) for code generation.
- **Going fully custom** — The OpenAPI spec and this REST API reference cover authentication, pagination, and every endpoint in detail.


Making a request
----------------

All URLs start with **`https://3.basecampapi.com/999999999/`**. URLs are HTTPS only. The path is prefixed with the account ID, but no `/api/v1` API prefix. Also, note the different domain!

To make a request for all the projects on your account, append the `projects` index path to the base URL to form something like `https://3.basecampapi.com/999999999/projects.json`. In cURL, it looks like this:

```shell
curl -H "Authorization: Bearer $ACCESS_TOKEN" -A 'MyApp (yourname@example.com)' https://3.basecampapi.com/999999999/projects.json
```

To create something, it's the same idea, but you also have to include the `Content-Type` header and the JSON data:

```shell
curl -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -A 'User-Agent: MyApp (yourname@example.com)' \
  -d '{ "name": "My new project!" }' \
  https://3.basecampapi.com/999999999/projects.json
```

Throughout the Basecamp API docs, we include "Copy as cURL" examples. To try the examples in your shell, copy your OAuth 2.0 access token into your clipboard and run:

```shell
export ACCESS_TOKEN=PASTE_ACCESS_TOKEN_HERE
export ACCOUNT_ID=999999999
```

Then you should be able to copy/paste any example from the docs. After pasting a cURL example, you can pipe it to a JSON pretty printer to make it more readable. Try [jsonpp](https://jmhodges.github.io/jsonpp/) or `json_pp` on OSX:

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" https://3.basecampapi.com/999999999/projects.json | json_pp
```


Flat routes
-----------

Every resource in the Basecamp API is uniquely identified by its own ID. You can access any resource directly without including its project (bucket) in the URL:

```
GET /todos/67890.json
GET /messages/12345.json
GET /todolists/456/todos.json
```

These **flat routes** are the canonical form for all new integrations. The project context is derived server-side from the resource itself, so you rarely need to supply a `bucket_id`. A few project-level collection endpoints (message types, webhooks index/create, tools) still require the project-scoped form — these are noted in their respective sections.

For listing and creating resources under a parent, use the parent's ID directly:

```
GET  /todolists/456/todos.json        # list to-dos in a to-do list
POST /todolists/456/todos.json        # create a to-do in a to-do list
GET  /message_boards/789/messages.json # list messages on a board
POST /recordings/123/comments.json     # comment on any recording
```

The previous project-scoped form — `/buckets/{project_id}/...` — remains available and will continue to work in perpetuity, but is considered legacy. All endpoint documentation in this guide uses flat routes as the primary form, with legacy equivalents noted at the bottom of each section.


Authentication
--------------

As mentioned above, to authenticate you must use OAuth 2.0. OAuth 2.0 allows users to authorize your application to use Basecamp on their behalf without having to copy/paste API tokens or touch sensitive login information.

Read the [authentication guide](sections/authentication.md) to get started.


Identifying your application
----------------------------

You must include a `User-Agent` header with **both**:

* The name of your application
* A link to your application or your email address

We use this information to get in touch if you're doing something wrong (so we can warn you before you're blacklisted) or something awesome (so we can congratulate you). Here are examples of acceptable `User-Agent` headers:

* `User-Agent: Freshbooks (http://freshbooks.com/contact.php)`
* `User-Agent: Fabian's Ingenious Integration (fabian@example.com)`

If you don't include a `User-Agent` header, you'll get a `400 Bad Request` response.


JSON only
---------

We use JSON for all API data. The style is no root element and snake\_case for object keys. This means that you have to send the `Content-Type` header `Content-Type: application/json; charset=utf-8` when you're POSTing or PUTing data into Basecamp. All API URLs end in `.json` to indicate that they return JSON. Alternatively you can send `Accept: application/json`.

You'll receive a `415 Unsupported Media Type` response code if you don't include the `Content-Type` header.


Pagination
----------

Most collection APIs paginate their results. The number of requests that'll appear on each page is variable. In most cases, we use a [geared pagination ratio](https://github.com/basecamp/geared_pagination) with 15 results on page 1, 30 on page 2, 50 on 3, and then 100 on 4 and above. The Basecamp API follows the [RFC5988 convention](https://tools.ietf.org/html/rfc5988) of using the `Link` header to provide URLs for the `next` page. Follow this convention to retrieve the next page of data—please don't build the pagination URLs yourself!

Here's an example response header from requesting the third page of [messages](sections/messages.md#messages):

```
Link: <https://3.basecampapi.com/999999999/message_boards/3/messages.json?page=4>; rel="next"
```

If the `Link` header is blank, that's the last page. The Basecamp API also provides the `X-Total-Count` header, which displays the total number of resources in the collection you are fetching.


Using HTTP caching
------------------

You must use HTTP freshness headers to speed up your application and lighten the load on our servers. Most API responses will include an `ETag` or `Last-Modified` header. When you first request a resource, store these values. On subsequent requests, submit them back to us as `If-None-Match` and `If-Modified-Since`, respectively. If the resource hasn't changed since your last request, you'll get a `304 Not Modified` response with no body, saving you the time and bandwidth of sending something you already have.


Reading your own writes
-----------------------

Reads are usually served from a copy of the database that can briefly lag behind the latest writes, so a read right after your own change can come back without it. When that matters, for example when you confirm a change by reading the list it belongs to, carry the `Fresh-After` header:

* Every successful `POST`, `PUT`, `PATCH` or `DELETE` made with an OAuth access token returns a `Fresh-After` header holding a token, like `Fresh-After: v1.gze8H4bVU1_u…`. Treat the token as opaque, as you would a pagination cursor: store it as given and don't parse it. It is up to 512 characters of `A`–`Z`, `a`–`z`, `0`–`9`, `.`, `_` and `-`.
* Send it back on the `GET` and `HEAD` requests that follow, for up to 15 seconds after you received it: `Fresh-After: <token>`. Keep each token you receive for its 15 seconds and send all you hold, separated by commas (`Fresh-After: <token>, <token>`), or the 4 newest if you hold more. A newer token doesn't replace an older one, even when you make one request at a time.
* A token belongs to the account of the request that received it, and keeps working after you refresh your access token. Sent with another account, it is ignored. You don't need to check a token yourself: we verify each one.
* A read that sends a token answers `Freshness: fresh` when it reflects every write those tokens came from, and `Freshness: stale` when it may not have caught up yet. A stale response carries `Cache-Control: private, no-store` and no `ETag` or `Last-Modified`: don't cache it, and read again shortly if you need the write. A `304 Not Modified` is marked the same way: a fresh 304 confirms the copy you hold, and a stale one confirms nothing.
* A response with a `Freshness` header also carries `Vary: Fresh-After`, so an HTTP cache keeps a separate copy for each token, and none for a stale answer. A cached copy without a `Freshness` header claims nothing.
* A response that shared caches may keep, such as an avatar, never claims `fresh`; it comes without a `Freshness` header.
* A response without `Freshness` makes no claim either way. That happens when no token was sent, or the tokens were older than 15 seconds or not ones we could read. A token we can't use is ignored, never an error, so it's safe to send one you're unsure of.
* Requests that change data ignore `Fresh-After`.

`fresh` covers the records your writes changed and the lists they appear in. It doesn't cover search results, which are indexed a little after the write, work that happens later in the background, or the parts of a response cached under keys your write doesn't change, such as a person's details nested in a list.


Handling errors
---------------

API clients must expect and gracefully handle transient server errors and rate limits. We recommend baking graceful 5xx and 429 retries into your integration from the beginning so errors are handled automatically.

### Rate limiting (429 Too Many Requests)

We return a [429 Too Many Requests](http://tools.ietf.org/html/draft-nottingham-http-new-status-02#section-4) response when you've exceeded a rate limit. Consult the `Retry-After` response header to determine how long to wait (in seconds) before retrying the request.

Plan ahead to gracefully handle the failure modes that API backpressure will exert on your integration. Multiple rate limits are in effect, e.g. for GET vs POST requests and per-second/hour/day limits, and they're adjusted dynamically, so responding to them dynamically is essential, particularly at high traffic levels.

For a sense of scale, the first rate limit you'll commonly encounter is currently 50 requests per 10 second period per IP address.

### [5xx server errors](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes#5xx_Server_errors)

If Basecamp is having trouble, you will get a response with a 5xx status code indicating a server error. 500 (Internal Server Error), 502 (Bad Gateway), 503 (Service Unavailable), and 504 (Gateway Timeout) may be retried with [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff).

### 404 Not Found

API requests may 404 due to deleted content, an inactive account, missing user permissions, etc. Detect these conditions to give your users a clear explanation about why they can't connect to Basecamp. Do not automatically retry these requests.

* Inactive account. 404 Not Found response with a `Reason: Account Inactive` header. Due to an expired trial or account suspension. All API requests to an inactive account will fail, so we recommend detecting and disabling the account in your integration as well.
* Inaccessible items. 404 Not Found response. Due to a deleted item or insufficient permissions.


Retrying creates safely
-----------------------

A create whose response never arrived may or may not have happened. Sending it again blind risks making a second one, so creates take an `Idempotency-Key` header: send the same key again, and you get back what the first request made instead of a duplicate.

Every `POST` that creates something takes a key, bodiless ones too, such as joining a project, pinning a message or enabling a tool. So do a few `POST`s that move or reorder things (moving a card or a column, repositioning a step, moving a recording or an Up Next item) and setting an out-of-office. The `POST`s that don't take one are those a resend can't double: turning something on that's already on, completing what's already complete, and requests that store nothing, such as [creating a stream ticket](sections/event_feed.md#create-a-stream-ticket). Send those without a key; see below for what happens if you don't.

Mint a new key for each create you intend, before you first send it, and reuse it only to resend that same create. Make it a [UUIDv7](https://www.rfc-editor.org/rfc/rfc9562#name-uuid-version-7), which carries the time it was minted. Most languages have one built in; in Ruby it's `SecureRandom.uuid_v7`:

```shell
IDEMPOTENCY_KEY=$(ruby -rsecurerandom -e 'puts SecureRandom.uuid_v7')

curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -H "Idempotency-Key: \"$IDEMPOTENCY_KEY\"" \
  -d '{"content":"Pick up the cake"}' \
  https://3.basecampapi.com/$ACCOUNT_ID/buckets/1/todolists/2/todos.json
```

* **The key** is a quoted string of 1 to 255 printable ASCII characters, as the [Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) describes it. We also take the same characters unquoted, without spaces, so `Idempotency-Key: 01941f29-7c8e-7b3a-9d4f-2a6c8e1b5f30` is the same key. Keys are compared exactly: `abc` and `ABC` are two keys. A key we can't read answers `400 Bad Request` with `{"code": "idempotency_key_invalid"}`, and nothing is created.
* **A key is yours alone**: it belongs to the person making the request, in that account, through that app, for that kind of create. Anyone else, or another kind of create, can use the same key without meeting yours.
* **Keys last an hour.** We remember a key for an hour after its first request. A UUIDv7 key minted more than an hour ago is refused with `410 Gone` and `{"code": "idempotency_key_expired"}`, and nothing is created, so a late resend can never make a second record. One dated more than an hour ahead of our clock, from a clock that's badly wrong, is refused with `400 Bad Request` and `{"code": "idempotency_key_invalid"}`, and nothing is created: fix the clock, or send a key that isn't a UUIDv7. A key that isn't a UUIDv7 is remembered for the hour too, but a resend after that is taken as a new create. If your app has been offline longer than an hour, don't resend: check whether the create landed (list the parent's records, for example) and create only what's missing, under a new key.
* **How you know keys are honored**: while keys are honored, every successful response from the API carries `Idempotency-Key-Honored: ?1`, and so do most error responses (a few, such as a server error or a path we don't know, may not). Resend a create automatically only once you've seen that header. A successful response without it means keys aren't honored right now: stop resending automatically until you see it again.
* **A key on a `POST` that doesn't take one** answers `400 Bad Request` with `{"code": "idempotency_unsupported"}`, and nothing is done. Send it again without the key.
* **A resend of a create that happened** gets the same status and JSON as the first response, plus `Idempotent-Replayed: true`. The JSON shows the record as it is now, to you as you are now, so it includes any changes made since. If it's since been deleted or moved where you can't see it from here you'll get `404 Not Found`, and if you've lost access to its project, the same refusal any request there gets. Either way nothing is created again. A replay carries a `Fresh-After` token like any successful write, covering the create it replays (see [Reading your own writes](#reading-your-own-writes)).
* **A resend while the first request is still being processed** answers `409 Conflict` with `Retry-After: 1` and `{"code": "idempotency_in_progress"}`. Wait and send it again.
* **A resend after a first request that ended without a known outcome**, such as one interrupted after it saved, answers `409 Conflict` with `{"code": "idempotency_outcome_unknown"}` and no `Retry-After`. Nothing is created. Don't resend it: check whether the create landed, as above.
* **The same key with a different request**, such as another body, another parent or another `Accept`, answers `422 Unprocessable Entity` with `{"code": "idempotency_key_reused"}`. Nothing is created.
* **When we can't check keys**, a request that carries one answers `503 Service Unavailable` with `Retry-After` and `{"code": "idempotency_unavailable"}`, and nothing is created. Send it again under the same key.


Rich text content
-----------------

Many resources, including messages, documents, and comments, represent their content as rich text in HTML. Rich text content may contain lists, block quotes, simple formatting, and inline attachments such as mentions, images, and files.

See the [Rich text](sections/rich_text.md) section for more information about working with HTML and attachments in rich text content.


Downloading files
-----------------

Uploads, their versions, and files attached to rich text all include a `download_url`. To download a file, make an authenticated `GET` request to its `download_url` and follow the redirect. The redirect points to a short-lived URL, so don't store it, and don't send your `Authorization` header to it.

```shell
curl -s -L -H "Authorization: Bearer $ACCESS_TOKEN" -o company-logo.png "$DOWNLOAD_URL"
```

Treat `download_url` as opaque: always use the URL from the response rather than building one. These are examples of what it looks like today, and the shapes may change:

* `GET /buckets/1/uploads/2/download/company-logo.png` for an upload. It always serves the upload's latest file.
* `GET /buckets/1/uploads/2/versions/3/download/company-logo.png` for one version of an upload.
* `GET /blobs/f628dbcc65dd018a72ae025824ffa8fb4fe3ecf8/download/company-logo.png` for a file attached to rich text or posted to a Campfire.


Key concepts
------------

Understanding Basecamp's domain model helps you navigate the API effectively.

### The bucket/project relationship

Every project has exactly one **bucket**—its storage container for all content. The `bucket_id` and project ID are the same value.

With flat routes, you don't need to know the bucket ID to access a resource — just use the resource's own ID:

```
GET /todos/67890.json          # access a to-do directly
GET /todolists/456/todos.json  # list to-dos in a to-do list
```

The legacy project-scoped form includes the bucket explicitly:

```
GET /buckets/12345/todos/67890.json
             ↑
        This is the project ID
```

Both forms return identical responses. Flat routes are preferred for all new integrations.

### Recordings: bucket contents

A **recording** is an entry in a bucket. Every piece of content—to-dos, messages, documents, comments, uploads, schedule entries, and 50+ other types—has a recording that tracks:

- **Status**: `active`, `archived`, `trashed` (publication state, separate from completion)
- **Tree structure**: parent/child relationships for nesting
- **Visibility**: whether clients can see the content
- **Subscriptions**: who gets notified of changes

The [recordings endpoint](sections/recordings.md) queries across projects by type (required): `?type=Todo`, `?type=Message`, etc.

### The dock: project tools

Each project has a **dock**—a list of available tools. Check the dock to discover what's enabled:

```json
"dock": [
  { "name": "message_board", "enabled": true, "url": "...", "id": 123 },
  { "name": "todoset", "enabled": true, "url": "...", "id": 456 },
  { "name": "schedule", "enabled": false, "url": "...", "id": 789 }
]
```

The dock is your source of truth for available tools. Common ones: `message_board`, `todoset`, `vault` (files), `schedule`, `chat` (campfire), `questionnaire` (automatic check-ins), `inbox` (email forwards), `kanban_board` (card table).

**Always check `enabled: true`** before using a tool—not all projects have all tools turned on.

### To-do hierarchy

To-dos have a specific container structure:

```
Project
  └── To-do set (exactly one per project, find via dock)
        ├── To-do list "Launch tasks"
        │     ├── To-do item
        │     └── To-do item
        └── To-do list "Research"
              └── To-do item
```

To create a to-do list, POST to the **to-do set**:
`POST /todosets/{todoset_id}/todolists.json`

### Similar patterns for other tools

The to-do set pattern repeats for other tools. Each is a singleton container accessed via the dock:

| Tool | Container | Contains |
|------|-----------|----------|
| Message board | One per project | Messages |
| Vault | One per project | Documents, uploads, folders |
| Schedule | One per project | Schedule entries |
| Questionnaire | One per project | Questions (check-ins) |
| Card table | One per project | Columns → Cards |

### Parent relationships

Content items have a `parent` object showing their container:

```json
{
  "id": 67890,
  "type": "Todo",
  "parent": {
    "id": 11111,
    "type": "Todolist",
    "title": "Launch tasks",
    "url": "..."
  }
}
```

Use `parent` for navigation. A to-do's parent is its to-do list. A message's parent is the message board.

### People, not users

The resource is called **person** (not user). Endpoints:
- `/people.json` — list people in account
- `/people/{id}.json` — single person
- `/projects/{id}/people.json` — people in a project
- `/my/profile.json` — the authenticated person (GET for anyone; PUT for users only)

### Person types

A full person object includes a `personable_type` saying what kind of person it is. The [people endpoints](sections/people.md) return full person objects, and most embedded people, such as a recording's `creator`, use them too. Some responses use a minimal person object with only `id`, `name`, and `avatar_url` instead, for example [out of office](sections/out_of_office.md) and the `assignees` in [my assignments](sections/my_assignments.md). Don't assume `personable_type` is present.

The current types are:

- `User` — a member of the account: a team member (`"client": false`) or a client member (`"client": true`).
- `Agent` — an AI agent added to the account. Agents create content and use the API as themselves.
- `Integration` — a chatbot or service integration that posts into Basecamp.
- `Outsider` — someone outside the account whose email reached Basecamp, such as the sender of an [email forward](sections/forwards.md).
- `Client` — a client contact from the legacy clientside ([client correspondences](sections/client_correspondences.md), [approvals](sections/client_approvals.md), and [replies](sections/client_replies.md)). These people have `"client": false`, so check `personable_type` to identify them.
- `DummyUser` — a sample person in the example projects Basecamp creates for new accounts.
- `Tombstone` — a person who has been removed from the account, or an agent or chatbot that has been deleted. Their past content keeps its author.

**New person types may be added at any time, without a version change.** Treat `personable_type` as an open set: when you see a value you don't recognize, handle the person like any other (show their `name` and `avatar_url`) rather than failing to parse the response, and rely on the `admin`, `client`, and `can_*` flags, not the type, for what a person can do.

### Agents calling the API as themselves

An agent authenticates with its own client-credentials token and acts as itself, with `personable_type` `Agent`. What it creates is its own. It is a team member: it reaches the projects it has been added to, the all-access projects it may join (see [Join a project](sections/people.md#join-a-project)), and the Pings it is in, and there it sees and does what a non-admin team member on the same projects sees and does. Anything on a project it isn't on and can't join is `404 Not Found`, and the people endpoints redact other people's email addresses. It can create, assign, complete, edit, move, archive and trash, and save a to-do list or card table as a template. In a template it has access to, it edits and adds as a team member does.

Where Basecamp refuses an agent something a team member may do, the answer is `403 Forbidden` with a JSON body whose `reason` is `agent_not_permitted`, with an `error` and an `error_description`. That refusal is a limit on agents, not on the token's scope, so reconnecting or asking for more access won't change it:

```json
{
  "error": "Basecamp doesn't let agents do this.",
  "error_description": "This is a limit on what agents may do, not on the connection's access, so reconnecting won't change it.",
  "reason": "agent_not_permitted"
}
```

The refusal has no `WWW-Authenticate` challenge, so don't treat it as an OAuth error or retry authorization. By contrast, a read-only token making a write still gets `403 Forbidden` with an `insufficient_scope` error in its `WWW-Authenticate` challenge (`Bearer`, or `DPoP` for a DPoP-bound token whose proof checks out), because there more scope would help.

An agent never does account administration: Adminland, managing people and who is on a project, invitation links, creating projects or listing templates, and trashing, archiving or restoring a project or template. Assigning, subscribing or mentioning someone who may join an all-access project still adds them to it, as it does for any team member, but copying a template that would put the people it names on the project is refused. Nor does it hold what only a user has: readings, bookmarks, drafts, pins, stars, edit locks, notification and timeline settings, and out of office. It does set and remove its own avatar. And for now it doesn't export, read or change webhooks, or reset a demo account. These answer `403 Forbidden`; where the refusal is about agents rather than about a team member's own permissions, the body carries `agent_not_permitted`.

Where the account's Admin Pro Pack restricts a change to admins, or to admins and creators, an agent is never an admin, and it is the creator only of what it made itself.

In a group Ping an agent reads and writes as the people in it do, and can leave, but it doesn't rename or archive the Ping or change who is in it. It writes a Campfire line or uploads a file, or gives, edits or removes a boost, in a Ping only while the Ping is active, as long as the agent can ping (`can_ping`) and someone in the Ping still can.

An agent with no boss stays on the team whatever becomes of whoever added it, and each of its connections answers to the person who approved it. Once that person may no longer stand behind it, because they were removed or made a client for example, the agent's tokens from that connection answer `401 Unauthorized` with an `invalid_token` error in the `WWW-Authenticate` challenge, as a disconnected connection's do, and it gets no new ones. Its other connections work on.

#### Personal agents

A personal agent works for one person, its `boss` (see [people](sections/people.md)), and is a team member as its boss is. It reaches what a team member reaches, not everything its boss can: the projects it has been added to, and the all-access projects its boss is already on, which it may join as a team member does. An all-access project its boss hasn't joined answers `404 Not Found`, and asking doesn't add its boss. Whatever its boss may do, it never does account administration, and under the Admin Pro Pack it is not the creator of what its boss made.

It is held to the account's two-factor authentication requirement as its boss is: until its boss has set up two-factor authentication, its requests answer `403 Forbidden` with `two_factor_authentication_required`.

A token that someone delegated to an agent acts as that person instead, with the person's access.

### To-do specifics

**Completion**: To-dos have a boolean `completed` field. By default, endpoints return active, pending (not completed) items. Use `?completed=true` for completed items. Use `?status=archived` or `?status=trashed` to see those.

**Assignees**: Always an array, even for single assignment. When creating: `"assignee_ids": [123]`.

### Status vs completion

Don't confuse **recording status** with **to-do completion**:

- **Status** (`active`, `archived`, `trashed`): Publication state. Applies to all recordings.
- **Completed** (`true`/`false`): Whether a to-do is done. Only applies to to-dos, cards, and card steps.

A to-do can be `completed: true` and `status: "active"` (done but not archived).


API endpoints
-------------
- [Authentication](sections/authentication.md#authentication)
<!-- START API ENDPOINTS -->
- [Account](sections/account.md#account)
- [Attachments](sections/attachments.md#attachments)
- [Backlinks](sections/backlinks.md#backlinks)
- [Boosts](sections/boosts.md#boosts)
- [Calendars](sections/calendars.md#calendars)
- [Campfires](sections/campfires.md#campfires)
- [Card table cards](sections/card_table_cards.md#card-table-cards)
- [Card table columns](sections/card_table_columns.md#card-table-columns)
- [Card table steps](sections/card_table_steps.md#card-table-steps)
- [Card table templates](sections/card_table_templates.md#card-table-templates)
- [Card table wormholes](sections/card_table_wormholes.md#card-table-wormholes)
- [Card tables](sections/card_tables.md#card-tables)
- [Chatbots](sections/chatbots.md#chatbots)
- [Client approvals](sections/client_approvals.md#client-approvals)
- [Client correspondences](sections/client_correspondences.md#client-correspondences)
- [Client replies](sections/client_replies.md#client-replies)
- [Client visibility](sections/client_visibility.md#client-visibility)
- [Cloud files](sections/cloud_files.md#cloud-files)
- [Comments](sections/comments.md#comments)
- [Documents](sections/documents.md#documents)
- [Drafts](sections/drafts.md#drafts)
- [Embeds](sections/embeds.md#embeds)
- [Event feed](sections/event_feed.md#event-feed)
- [Events](sections/events.md#events)
- [Everything](sections/everything.md#everything)
- [External links](sections/external_links.md#external-links)
- [Folders](sections/folders.md#folders)
- [Forwards](sections/forwards.md#forwards)
- [Gauges](sections/gauges.md#gauges)
- [Google documents](sections/google_documents.md#google-documents)
- [Hill charts](sections/hill_charts.md#hill-charts)
- [Inbox replies](sections/inbox_replies.md#inbox-replies)
- [Inboxes](sections/inboxes.md#inboxes)
- [Lineup Markers](sections/lineup_markers.md#lineup-markers)
- [Message Boards](sections/message_boards.md#message-boards)
- [Message Types](sections/message_types.md#message-types)
- [Messages](sections/messages.md#messages)
- [My assignments](sections/my_assignments.md#my-assignments)
- [My bookmarks](sections/my_bookmarks.md#my-bookmarks)
- [My notes](sections/my_notes.md#my-notes)
- [My notifications](sections/my_notifications.md#my-notifications)
- [My schedule](sections/my_schedule.md#my-schedule)
- [Out of office](sections/out_of_office.md#out-of-office)
- [People](sections/people.md#people)
- [Pings](sections/pings.md#pings)
- [Projects](sections/projects.md#projects)
- [Question answers](sections/question_answers.md#question-answers)
- [Question reminders](sections/question_reminders.md#question-reminders)
- [Questionnaires](sections/questionnaires.md#questionnaires)
- [Questions](sections/questions.md#questions)
- [Recordings](sections/recordings.md#recordings)
- [Reports](sections/reports.md#reports)
- [Schedule entries](sections/schedule_entries.md#schedule-entries)
- [Schedules](sections/schedules.md#schedules)
- [Search](sections/search.md#search)
- [Spotlights](sections/spotlights.md#spotlights)
- [Subscriptions](sections/subscriptions.md#subscriptions)
- [Subtasks](sections/subtasks.md#subtasks)
- [Templates](sections/templates.md#templates)
- [Templatifications](sections/templatifications.md#templatifications)
- [Timeline](sections/timeline.md#timeline)
- [Timesheets](sections/timesheets.md#timesheets)
- [To-do list groups](sections/todolist_groups.md#to-do-list-groups)
- [To-do list templates](sections/template_library.md#to-do-list-templates)
- [To-do lists](sections/todolists.md#to-do-lists)
- [To-do sets](sections/todosets.md#to-do-sets)
- [To-dos](sections/todos.md#to-dos)
- [Tools](sections/tools.md#tools)
- [Uploads](sections/uploads.md#uploads)
- [Vaults](sections/vaults.md#vaults)
- [Webhooks](sections/webhooks.md#webhooks)

<!-- END API ENDPOINTS -->

Basecamp 2 and Basecamp Classic APIs
-------------------------------------

The Basecamp API is not compatible with the [Basecamp Classic API](https://github.com/basecamp/basecamp-classic-api) or the [Basecamp 2 API](https://github.com/basecamp/bcx-api). All integrations will start fresh with the new API. The core ingredients are the same, though: Basecamp is a REST-style API that uses JSON for serialization and OAuth 2.0 for authentication.


What's different from earlier APIs?
------------------------------------

If you've used a previous version of the Basecamp API, you need to adapt your integration code. Here are some notable changes:

- We require OAuth 2.0 for [authentication](#authentication)—no more Basic authentication
- [Pagination](#pagination) is performed via the `Link` and `X-Total-Count` headers


Listing your application
------------------------

To add your application to our public list of Basecamp integrations, go to [https://github.com/basecamp/bc3-integrations](https://github.com/basecamp/bc3-integrations) and open a pull request.

Getting Help
------------

If you have a question about the API, please [open a support ticket](https://basecamp.com/support).


Conduct
-------

Please note that this project is released with a [Contributor Code of Conduct](CONDUCT.md). By participating in discussions about the Basecamp API, you agree to abide by these terms.


License
-------

These API docs are licensed under [Creative Commons (CC BY-SA 4.0)](http://creativecommons.org/licenses/by-sa/4.0/). Please share, remix, and distribute as you see fit.
