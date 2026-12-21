To-dos
======

Endpoints:

- [Get to-dos](#get-to-dos)
- [Get a to-do](#get-a-to-do)
- [Create a to-do](#create-a-to-do)
- [Update a to-do](#update-a-to-do)
- [Complete a to-do](#complete-a-to-do)
- [Uncomplete a to-do](#uncomplete-a-to-do)
- [Reposition a to-do](#reposition-a-to-do)
- [Trash a to-do][1]

Get to-dos
----------

* `GET /todolists/3/todos.json` will return a [paginated list][2] of active to-dos in the to-do list with ID of `3`.

_Optional query parameters_:

This endpoint without any parameters returns only active, pending (i.e. not completed) to-dos.

* `status` - when set to `archived` or `trashed`, will return archived or trashed to-dos that are in this list, including both pending and completed.
* `completed` - when set to `true`, will only return to-dos that are completed. Can be combined with the `status` parameter.

Each to-do tells you what the current user can do with it, as its menu in Basecamp does. `can_move` is true when they can move or copy it, `can_archive_or_trash` when they can archive it or put it in the trash, and `can_share_publicly` when they can get a public link to it. These fields answer for the user only, not for the recording's `status`. Basecamp also looks at `status`: it offers Move only when the recording isn't in the trash, and a public link only when it's active. It offers Archive and Trash only when `inherits_status` is true: Archive when the recording isn't archived, and Trash when it isn't in the trash.

###### Example JSON Response
<!-- START GET /todolists/3/todos.json -->
```json
[
  {
    "id": 1069480013,
    "status": "active",
    "visible_to_clients": false,
    "created_at": "2026-05-12T04:29:00.000Z",
    "updated_at": "2026-05-12T04:29:00.000Z",
    "title": "Go cutting edge: iOS8 and Android 4.5 only",
    "inherits_status": true,
    "type": "Todo",
    "url": "https://3.basecampapi.com/195539477/buckets/2085958505/todos/1069480013.json",
    "app_url": "https://3.basecamp.com/195539477/buckets/2085958505/todos/1069480013",
    "bookmark_url": "https://3.basecampapi.com/195539477/my/bookmarks/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiLmdpZDovL2JjMy9SZWNvcmRpbmcvMTA2OTQ4MDAxMz9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg1yZWFkYWJsZQY7AFQ=--2472c3a0728b0212f08580c0fc26d3a94b8ed8ed.json",
    "subscription_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480013/subscription.json",
    "comments_count": 0,
    "comments_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480013/comments.json",
    "boosts_count": 0,
    "boosts_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480013/boosts.json",
    "subtasks_count": 0,
    "subtasks_completed_count": 0,
    "subtasks_url": "https://3.basecampapi.com/195539477/recordings/1069480013/subtasks.json",
    "position": 1,
    "parent": {
      "id": 1069480012,
      "title": "Strategy ideas",
      "type": "Todolist",
      "url": "https://3.basecampapi.com/195539477/buckets/2085958505/todolists/1069480012.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958505/todolists/1069480012"
    },
    "bucket": {
      "id": 2085958505,
      "name": "The Leto Laptop",
      "type": "Project"
    },
    "creator": {
      "id": 1049715938,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkzOD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--4ccc567a0a3b10e354bca909b704637b601f0b16",
      "name": "Annie Bryan",
      "personable_type": "User",
      "title": "Central Markets Manager",
      "tagline": "To open a store is easy, to keep it open is an art",
      "location": null,
      "created_at": "2026-05-28T17:22:29.167Z",
      "updated_at": "2026-05-28T17:22:29.167Z",
      "email_address": "annie@honchodesign.com",
      "bio": "To open a store is easy, to keep it open is an art",
      "admin": false,
      "owner": false,
      "client": false,
      "employee": true,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOJkkT4=--732a71fbd28ec10d9bf4466abd3588a8bea40bdb/avatar",
      "company": {
        "id": 1033447817,
        "name": "Honcho Design"
      },
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    },
    "description": "",
    "description_attachments": [],
    "completed": false,
    "content": "Go cutting edge: iOS8 and Android 4.5 only",
    "starts_on": null,
    "due_on": null,
    "assignees": [],
    "completion_subscribers": [],
    "completion_url": "https://3.basecampapi.com/195539477/todos/1069480013/completion.json",
    "steps": [],
    "can_move": true,
    "can_archive_or_trash": true,
    "can_share_publicly": true
  }
]
```
<!-- END GET /todolists/3/todos.json -->
###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" https://3.basecampapi.com/$ACCOUNT_ID/todolists/3/todos.json
```


Get a to-do
-----------

* `GET /todos/2.json` will return the to-do with an ID of `2`.

The `steps` array holds the to-do's first 100 [subtasks][subtasks], read-only here. `subtasks_count`
is the real total, so a to-do with more than 100 is detectable; `subtasks_url` returns a
[paginated list][2] of all of them.
Use the [subtasks][subtasks] endpoints to create, update, complete and reorder them.

The to-do tells you what the current user can do with it, as its menu in Basecamp does. `can_move` is true when they can move or copy it, `can_archive_or_trash` when they can archive it or put it in the trash, and `can_share_publicly` when they can get a public link to it. These fields answer for the user only, not for the recording's `status`. Basecamp also looks at `status`: it offers Move only when the recording isn't in the trash, and a public link only when it's active. It offers Archive and Trash only when `inherits_status` is true: Archive when the recording isn't archived, and Trash when it isn't in the trash.

###### Example JSON Response
<!-- START GET /todos/2.json -->
```json
{
  "id": 1069480015,
  "status": "active",
  "visible_to_clients": false,
  "created_at": "2026-05-12T05:24:00.000Z",
  "updated_at": "2026-07-21T01:06:20.117Z",
  "title": "Clear and simple UI",
  "inherits_status": true,
  "type": "Todo",
  "url": "https://3.basecampapi.com/195539477/buckets/2085958505/todos/1069480015.json",
  "app_url": "https://3.basecamp.com/195539477/buckets/2085958505/todos/1069480015",
  "bookmark_url": "https://3.basecampapi.com/195539477/my/bookmarks/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiLmdpZDovL2JjMy9SZWNvcmRpbmcvMTA2OTQ4MDAxNT9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg1yZWFkYWJsZQY7AFQ=--d60dfcd84fa8e5ca8336b0a8167cb7919846e485.json",
  "subscription_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480015/subscription.json",
  "comments_count": 0,
  "comments_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480015/comments.json",
  "boosts_count": 0,
  "boosts_url": "https://3.basecampapi.com/195539477/buckets/2085958505/recordings/1069480015/boosts.json",
  "subtasks_count": 0,
  "subtasks_completed_count": 0,
  "subtasks_url": "https://3.basecampapi.com/195539477/recordings/1069480015/subtasks.json",
  "parent": {
    "id": 1069480012,
    "title": "Strategy ideas",
    "type": "Todolist",
    "url": "https://3.basecampapi.com/195539477/buckets/2085958505/todolists/1069480012.json",
    "app_url": "https://3.basecamp.com/195539477/buckets/2085958505/todolists/1069480012"
  },
  "bucket": {
    "id": 2085958505,
    "name": "The Leto Laptop",
    "type": "Project"
  },
  "creator": {
    "id": 1049715938,
    "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkzOD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--4ccc567a0a3b10e354bca909b704637b601f0b16",
    "name": "Annie Bryan",
    "personable_type": "User",
    "title": "Central Markets Manager",
    "tagline": "To open a store is easy, to keep it open is an art",
    "location": null,
    "created_at": "2026-05-28T17:22:29.167Z",
    "updated_at": "2026-05-28T17:22:29.167Z",
    "email_address": "annie@honchodesign.com",
    "bio": "To open a store is easy, to keep it open is an art",
    "admin": false,
    "owner": false,
    "client": false,
    "employee": true,
    "time_zone": "America/Chicago",
    "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOJkkT4=--732a71fbd28ec10d9bf4466abd3588a8bea40bdb/avatar",
    "company": {
      "id": 1033447817,
      "name": "Honcho Design"
    },
    "can_ping": true,
    "can_manage_projects": true,
    "can_manage_people": true,
    "can_access_timesheet": true,
    "can_access_hill_charts": true
  },
  "description": "",
  "description_attachments": [],
  "completed": true,
  "completion": {
    "created_at": "2026-07-21T01:06:20.028Z",
    "creator": {
      "id": 1049715930,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkzMD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--322099b137f9e0b6bc944b5b9fe7a2692da94814",
      "name": "Sharon Bradford",
      "personable_type": "User",
      "title": "Principal Branding Administrator",
      "tagline": null,
      "location": null,
      "created_at": "2026-05-28T17:22:28.137Z",
      "updated_at": "2026-05-28T17:22:28.137Z",
      "email_address": "sharon@honchodesign.com",
      "bio": null,
      "admin": false,
      "owner": false,
      "client": false,
      "employee": false,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBNpkkT4=--789594e5e542ab99e467a51c9dec0a9035abc0e0/avatar",
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    }
  },
  "content": "Clear and simple UI",
  "starts_on": null,
  "due_on": null,
  "assignees": [
    {
      "id": 1049715930,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkzMD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--322099b137f9e0b6bc944b5b9fe7a2692da94814",
      "name": "Sharon Bradford",
      "personable_type": "User",
      "title": "Principal Branding Administrator",
      "tagline": null,
      "location": null,
      "created_at": "2026-05-28T17:22:28.137Z",
      "updated_at": "2026-05-28T17:22:28.137Z",
      "email_address": "sharon@honchodesign.com",
      "bio": null,
      "admin": false,
      "owner": false,
      "client": false,
      "employee": false,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBNpkkT4=--789594e5e542ab99e467a51c9dec0a9035abc0e0/avatar",
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    }
  ],
  "completion_subscribers": [
    {
      "id": 1049715930,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkzMD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--322099b137f9e0b6bc944b5b9fe7a2692da94814",
      "name": "Sharon Bradford",
      "personable_type": "User",
      "title": "Principal Branding Administrator",
      "tagline": null,
      "location": null,
      "created_at": "2026-05-28T17:22:28.137Z",
      "updated_at": "2026-05-28T17:22:28.137Z",
      "email_address": "sharon@honchodesign.com",
      "bio": null,
      "admin": false,
      "owner": false,
      "client": false,
      "employee": false,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBNpkkT4=--789594e5e542ab99e467a51c9dec0a9035abc0e0/avatar",
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    }
  ],
  "completion_url": "https://3.basecampapi.com/195539477/todos/1069480015/completion.json",
  "steps": [],
  "can_move": true,
  "can_archive_or_trash": true,
  "can_share_publicly": true
}
```
<!-- END GET /todos/2.json -->
###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" https://3.basecampapi.com/$ACCOUNT_ID/todos/2.json
```


Create a to-do
--------------

* `POST /todolists/3/todos.json` creates a to-do under the to-do list with an ID of `3`.
* `POST /buckets/1/todosets/2/todos.json` creates a to-do directly under the to-do set with an ID of `2` in the project with ID `1`, outside of any to-do list. This form is only available project-scoped. See the [Get to-do set][todoset] endpoint to find a project's to-do set.

**Required parameters**: `content` for what the to-do is for.

_Optional parameters_:

* `description` - containing information about the to-do. See our [Rich text guide][3] for what HTML tags allowed.
* `assignee_ids` - an array of people that will be assigned to this to-do. Please see the [Get people][4] endpoints to retrieve them.
* `completion_subscriber_ids` - an array of people that will be notified on to-do completion. Please see the [Get people][4] endpoints to retrieve them.
* `notify` - when set to `true`, will notify the assignees about being assigned.
* `due_on` - a date when the to-do should be completed.
* `starts_on` - allows the to-do to run from this date to the `due_on` date.
* `repetition_schedule_attributes` - makes the to-do repeat. An object with a `schedule` holding a `frequency`, one of `every_day`, `every_weekday`, `every_week`, `every_other_week`, `every_month`, `every_day_of_month`, `every_year`, `custom_week` (with a `week_interval` from 2 to 12) or `custom_month` (with a `month_interval` from 2 to 12, and either a `week_instance`, one of 1 to 4 or -1 for the last, to repeat on that week's weekday of the start date, or `days`, an array holding the one day of the month it repeats on, from 1 to 31), and an optional `repeats_until` date. The to-do repeats from its `starts_on`, or its `due_on` when it has no start date, so it needs one of them. Without one, or with a schedule that can't repeat, the to-do is saved without repeating. A repeating to-do's JSON carries its `repetition_schedule`.

This endpoint will return `201 Created` with the current JSON representation of the to-do if the creation was a success. See the [Get a to-do](#get-a-to-do) endpoint for more info on the payload. It returns `422 Unprocessable Entity` if the to-do list is in the trash.

Send an `Idempotency-Key` header to make this create safe to retry: a resend with the same key returns the to-do the first request created instead of creating it again. See [Retrying creates safely](../README.md#retrying-creates-safely).

###### Example JSON Request

```json
{
  "content": "Program it",
  "description": "<div><em>Try that new language!</em></div>",
  "due_on": "2016-05-01"
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"content":"Program it","description":"<div><em>Try that new language!</em></div>","due_on":"2016-05-01"}' \
  https://3.basecampapi.com/$ACCOUNT_ID/todolists/3/todos.json
```


Update a to-do
--------------

* `PUT /todos/2.json` allows changing the to-do with an ID of `2`.

This endpoint will return `200 OK` with the current JSON representation of the to-do if the update was a success. See the [Get a to-do](#get-a-to-do) endpoint for more info on the payload.

**Optional parameters**: Send only what you're changing. Omitted fields are left unchanged; send `""` (or `[]` for a list) to clear one.
* `content` for what the to-do is for. It can't be blank, so `""` is refused with `422 Unprocessable Entity`.
* `description` - containing information about the to-do. See our [Rich text guide][3] for what HTML tags allowed.
* `assignee_ids` - an array of people that will be assigned to this to-do, replacing the current ones; `[]` removes them all. Please see the [Get people][4] endpoints to retrieve them.
* `completion_subscriber_ids` - an array of people that will be notified on to-do completion, replacing the current ones; `[]` removes them all. Please see the [Get people][4] endpoints to retrieve them.
* `notify` - when set to `true`, will notify the people this update newly assigns. Those already assigned aren't notified again.
* `due_on` - a date when the to-do should be completed. `""` clears it, and clears `starts_on` too, since a to-do can't start without being due.
* `starts_on` - allows the to-do to run from this date to the `due_on` date. `""` clears only the start. A start sent without `due_on` keeps the current due date, or becomes the due date when there isn't one. A start after the due date is refused with `422 Unprocessable Entity`, but a `due_on` sent without `starts_on` that lands before the current start clears the start.
* `repetition_schedule_attributes` - changes how the to-do repeats, as in [Create a to-do](#create-a-to-do). Omit it to keep the current schedule; a schedule you send replaces it whole. Pass `null`, or a `schedule` with an empty `frequency`, to stop the to-do repeating. A schedule that can't repeat stops it too, so check the returned `repetition_schedule` after changing one. A kept schedule follows the dates the update leaves: it repeats from the new `starts_on`, or `due_on` when there's no start date, and stops when the update clears both.

For example, to update the to-do's `content` from [Create a to-do](#create-a-todo):

###### Example JSON Request

```json
{
  "content": "Only changing content! The rest is left as it is."
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"content":"Only changing content! The rest is left as it is."}' -X PUT \
  https://3.basecampapi.com/$ACCOUNT_ID/todos/2.json
```


Complete a to-do
----------------

* `POST /todos/2/completion.json` will mark the to-do with an ID of `2` as completed.

This endpoint will return `204 No Content` if successful. No parameters are required.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" -X POST \
  https://3.basecampapi.com/$ACCOUNT_ID/todos/2/completion.json
```


Uncomplete a to-do
------------------

* `DELETE /todos/2/completion.json` will mark the to-do with an ID of `2` as uncompleted.

This endpoint will return `204 No Content` if successful. No parameters are required.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" -X DELETE \
  https://3.basecampapi.com/$ACCOUNT_ID/todos/2/completion.json
```


Reposition a to-do
------------------

* `PUT /todos/2/position.json` allows changing the position of the to-do with an ID of `2`.

**Required parameters**: `position` greater than or equal to one.

_Optional parameters_:

* `parent_id` - the ID of a to-do list, or of the project's to-do set, to move this to-do into. When provided, the to-do will be repositioned within the specified to-do list or to-do set instead of its current parent. It must be in the same project.

This endpoint will return `204 No Content` if the update was a success, or `422 Unprocessable Entity` if `parent_id` isn't a to-do list or to-do set in the same project. To move a to-do into a list in another project, see [Move a recording to another project](recordings.md#move-a-recording-to-another-project).

A to-do in a list that's in the trash comes out of the trash when it moves into another list, as if it had been restored.

###### Example JSON Request

```json
{
  "position": 3
}
```

To move a to-do to a different to-do list and set its position:

```json
{
  "position": 1,
  "parent_id": 5
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"position":3}' -X PUT \
  https://3.basecampapi.com/$ACCOUNT_ID/todos/2/position.json
```

Legacy project-scoped routes
-----------------------------

The following project-scoped routes are still supported and will remain available, but flat routes above are the canonical form for new integrations.

* `GET /buckets/1/todolists/3/todos.json` → [Get to-dos](#get-to-dos)
* `GET /buckets/1/todos/2.json` → [Get a to-do](#get-a-to-do)
* `POST /buckets/1/todolists/3/todos.json` → [Create a to-do](#create-a-to-do)
* `PUT /buckets/1/todos/2.json` → [Update a to-do](#update-a-to-do)
* `POST /buckets/1/todos/2/completion.json` → [Complete a to-do](#complete-a-to-do)
* `DELETE /buckets/1/todos/2/completion.json` → [Uncomplete a to-do](#uncomplete-a-to-do)
* `PUT /buckets/1/todos/2/position.json` → [Reposition a to-do](#reposition-a-to-do)

[1]: recordings.md#trash-a-recording
[2]: ../README.md#pagination
[3]: rich_text.md
[4]: people.md#get-all-people
[todoset]: todosets.md#get-to-do-set
[subtasks]: subtasks.md#subtasks
