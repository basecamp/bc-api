To-do list groups
=================

Endpoints:

- [List to-do list groups](#list-to-do-list-groups)
- [Get a to-do list group](#get-to-do-list-group)
- [Create a to-do list group](#create-a-to-do-list-group)
- [Update a to-do list group](#update-a-to-do-list-group)
- [Reposition a to-do list group](#reposition-a-to-do-list-group)
- [Turn a group into a to-do list](#turn-a-group-into-a-to-do-list)
- [Ungroup a to-do list group](#ungroup-a-to-do-list-group)

List to-do list groups
----------------------

* `GET /todolists/2/groups.json` will return a [paginated list][pagination] of active groups in the to-do list with ID of `2`.

_Optional query parameters_:

* `status` - when set to `archived` or `trashed`, returns only archived or trashed to-do list groups within this to-do list.

###### Example JSON Response
<!-- START GET /todolists/2/groups.json -->
```json
[
  {
    "id": 1069479527,
    "status": "active",
    "visible_to_clients": false,
    "created_at": "2026-04-28T17:00:00.000Z",
    "updated_at": "2026-05-28T17:23:00.572Z",
    "title": "Group A",
    "inherits_status": true,
    "type": "Todolist",
    "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479527.json",
    "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479527",
    "bookmark_url": "https://3.basecampapi.com/195539477/my/bookmarks/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiLmdpZDovL2JjMy9SZWNvcmRpbmcvMTA2OTQ3OTUyNz9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg1yZWFkYWJsZQY7AFQ=--b8bd8ef37233f5a3eaff67f044870262d852a6cc.json",
    "subscription_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/subscription.json",
    "comments_count": 0,
    "comments_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/comments.json",
    "boosts_count": 0,
    "boosts_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/boosts.json",
    "position": 1,
    "parent": {
      "id": 1069479526,
      "title": "Ping pong tournament",
      "type": "Todolist",
      "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479526.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479526"
    },
    "bucket": {
      "id": 2085958502,
      "name": "Honcho Design Newsroom",
      "type": "Project"
    },
    "creator": {
      "id": 1049715918,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkxOD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--d6212bd7e60bf63ea61797589b2638cbbf2d4ed7",
      "name": "Brian Jenks",
      "personable_type": "User",
      "title": "International Branding Liason",
      "tagline": null,
      "location": null,
      "created_at": "2026-05-28T17:22:24.207Z",
      "updated_at": "2026-05-28T17:22:24.207Z",
      "email_address": "brian@honchodesign.com",
      "bio": null,
      "admin": false,
      "owner": false,
      "client": false,
      "employee": false,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBM5kkT4=--50075f17f313c1198fb6f27e5d466327804dfd22/avatar",
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    },
    "description": "",
    "description_attachments": [],
    "completed": false,
    "completed_ratio": "0/2",
    "name": "Group A",
    "color": null,
    "group_position_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/groups/1069479527/position.json",
    "todos_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479527/todos.json",
    "app_todos_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479527/todos",
    "comments_app_url": "https://3.basecamp.com/195539477/buckets/2085958502/recordings/1069479527/comments",
    "can_move": true,
    "can_archive_or_trash": true,
    "can_share_publicly": true
  },
  {
    "id": 1069479530,
    "status": "active",
    "visible_to_clients": false,
    "created_at": "2026-04-28T18:17:00.000Z",
    "updated_at": "2026-05-28T17:23:00.764Z",
    "title": "Group B",
    "inherits_status": true,
    "type": "Todolist",
    "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479530.json",
    "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479530",
    "bookmark_url": "https://3.basecampapi.com/195539477/my/bookmarks/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiLmdpZDovL2JjMy9SZWNvcmRpbmcvMTA2OTQ3OTUzMD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg1yZWFkYWJsZQY7AFQ=--d4743c6154667a51f65215215a6efbcddd2d010c.json",
    "subscription_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479530/subscription.json",
    "comments_count": 0,
    "comments_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479530/comments.json",
    "boosts_count": 0,
    "boosts_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479530/boosts.json",
    "position": 2,
    "parent": {
      "id": 1069479526,
      "title": "Ping pong tournament",
      "type": "Todolist",
      "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479526.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479526"
    },
    "bucket": {
      "id": 2085958502,
      "name": "Honcho Design Newsroom",
      "type": "Project"
    },
    "creator": {
      "id": 1049715918,
      "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkxOD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--d6212bd7e60bf63ea61797589b2638cbbf2d4ed7",
      "name": "Brian Jenks",
      "personable_type": "User",
      "title": "International Branding Liason",
      "tagline": null,
      "location": null,
      "created_at": "2026-05-28T17:22:24.207Z",
      "updated_at": "2026-05-28T17:22:24.207Z",
      "email_address": "brian@honchodesign.com",
      "bio": null,
      "admin": false,
      "owner": false,
      "client": false,
      "employee": false,
      "time_zone": "America/Chicago",
      "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBM5kkT4=--50075f17f313c1198fb6f27e5d466327804dfd22/avatar",
      "can_ping": true,
      "can_manage_projects": true,
      "can_manage_people": true,
      "can_access_timesheet": true,
      "can_access_hill_charts": true
    },
    "description": "",
    "description_attachments": [],
    "completed": false,
    "completed_ratio": "0/2",
    "name": "Group B",
    "color": null,
    "group_position_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/groups/1069479530/position.json",
    "todos_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479530/todos.json",
    "app_todos_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479530/todos",
    "comments_app_url": "https://3.basecamp.com/195539477/buckets/2085958502/recordings/1069479530/comments",
    "can_move": true,
    "can_archive_or_trash": true,
    "can_share_publicly": true
  }
]
```
<!-- END GET /todolists/2/groups.json -->
###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" https://3.basecampapi.com/$ACCOUNT_ID/todolists/2/groups.json
```

Get a to-do list group
----------------------

To-do list groups can be read in exactly the same way as to-do lists. The only difference is a top-level to-do list will
include a groups_url in its response, while a group will have a group_position_url

* `GET /todolists/3.json` will return the to-do list group with an ID of `3`.

Like a to-do list, a group has `can_move`, `can_archive_or_trash` and `can_share_publicly`, the actions of its menu in Basecamp that the current user can use. A group has no `archived_todos_count` or `archived_groups_count`, as Basecamp's group menu has no link to an archive.

###### Example JSON Response
<!-- START GET /todolists/3.json -->
```json
{
  "id": 1069479527,
  "status": "active",
  "visible_to_clients": false,
  "created_at": "2026-04-28T17:00:00.000Z",
  "updated_at": "2026-05-28T17:23:00.572Z",
  "title": "Group A",
  "inherits_status": true,
  "type": "Todolist",
  "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479527.json",
  "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479527",
  "bookmark_url": "https://3.basecampapi.com/195539477/my/bookmarks/BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiLmdpZDovL2JjMy9SZWNvcmRpbmcvMTA2OTQ3OTUyNz9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg1yZWFkYWJsZQY7AFQ=--b8bd8ef37233f5a3eaff67f044870262d852a6cc.json",
  "subscription_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/subscription.json",
  "comments_count": 0,
  "comments_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/comments.json",
  "boosts_count": 0,
  "boosts_url": "https://3.basecampapi.com/195539477/buckets/2085958502/recordings/1069479527/boosts.json",
  "position": 1,
  "parent": {
    "id": 1069479526,
    "title": "Ping pong tournament",
    "type": "Todolist",
    "url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479526.json",
    "app_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479526"
  },
  "bucket": {
    "id": 2085958502,
    "name": "Honcho Design Newsroom",
    "type": "Project"
  },
  "creator": {
    "id": 1049715918,
    "attachable_sgid": "BAh7BkkiC19yYWlscwY6BkVUewdJIglkYXRhBjsAVEkiK2dpZDovL2JjMy9QZXJzb24vMTA0OTcxNTkxOD9leHBpcmVzX2luBjsAVEkiCHB1cgY7AFRJIg9hdHRhY2hhYmxlBjsAVA==--d6212bd7e60bf63ea61797589b2638cbbf2d4ed7",
    "name": "Brian Jenks",
    "personable_type": "User",
    "title": "International Branding Liason",
    "tagline": null,
    "location": null,
    "created_at": "2026-05-28T17:22:24.207Z",
    "updated_at": "2026-05-28T17:22:24.207Z",
    "email_address": "brian@honchodesign.com",
    "bio": null,
    "admin": false,
    "owner": false,
    "client": false,
    "employee": false,
    "time_zone": "America/Chicago",
    "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBM5kkT4=--50075f17f313c1198fb6f27e5d466327804dfd22/avatar",
    "can_ping": true,
    "can_manage_projects": true,
    "can_manage_people": true,
    "can_access_timesheet": true,
    "can_access_hill_charts": true
  },
  "description": "",
  "description_attachments": [],
  "completed": false,
  "completed_ratio": "0/2",
  "name": "Group A",
  "color": null,
  "group_position_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/groups/1069479527/position.json",
  "todos_url": "https://3.basecampapi.com/195539477/buckets/2085958502/todolists/1069479527/todos.json",
  "app_todos_url": "https://3.basecamp.com/195539477/buckets/2085958502/todolists/1069479527/todos",
  "comments_app_url": "https://3.basecamp.com/195539477/buckets/2085958502/recordings/1069479527/comments",
  "can_move": true,
  "can_archive_or_trash": true,
  "can_share_publicly": true
}
```
<!-- END GET /todolists/3.json -->

Create a to-do list group
-------------------------

* `POST /todolists/2/groups.json` creates a to-do group within the todolist with ID `2`.

**Required parameters**: `name` of the to-do list group.

_Optional parameters_:

* `color` - the color. Available values: `[ white red orange yellow green blue aqua purple gray pink brown ]`

This endpoint will return `201 Created` with the current JSON representation of the to-do list if the creation was a success. See the [Get a to-do list](#get-a-to-do-list) endpoint for more info on the payload. It returns `422 Unprocessable Entity` if the to-do list is in the trash.

###### Example JSON Request

```json
{
  "name": "The Spencer Davis Group"
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"The Spencer Davis Group"}' \
  https://3.basecampapi.com/$ACCOUNT_ID/todolists/2/groups.json
```

Update a to-do list group
-------------------------

* `PUT /buckets/1/todolists/2/groups/3.json` changes the color, and optionally the name, of the group with ID `3` in the to-do list with ID `2`. This endpoint has no flat route.

_Optional parameters_:

* `color` of the group. Available values: `[ white red orange yellow green blue aqua purple gray pink brown ]`. Omitting it, or sending `""`, clears the color, so send the current one to keep it.
* `name` of the group. Sending a name clears the group's description. To rename a group and keep its description, [update it as a to-do list](todolists.md#update-a-to-do-list) instead, which leaves its color alone.

This endpoint will return `200 OK` with the current JSON representation of the group if the update was a success. See the [Get a to-do list group](#get-a-to-do-list-group) endpoint for more info on the payload. It returns `422 Unprocessable Entity` if the color isn't one of the available values.

###### Example JSON Request

```json
{
  "color": "green"
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"color":"green"}' -X PUT \
  https://3.basecampapi.com/$ACCOUNT_ID/buckets/1/todolists/2/groups/3.json
```

Reposition a to-do list group
-----------------------------

* `PUT /todolists/groups/3/position.json` allows changing the position of the to-do list group with an ID of `3`.

**Required parameters**: `position` greater than or equal to one.

_Optional parameters_:

* `parent_id` - the ID of another to-do list in the same project to move the group into. Returns `422 Unprocessable Entity` if it isn't a to-do list. An archived to-do list returns `204 No Content`, but the group doesn't move.

This endpoint will return `204 No Content` if the update was a success.

###### Example JSON Request

```json
{
  "position": 3
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"position":3}' -X PUT \
  https://3.basecampapi.com/$ACCOUNT_ID/todolists/groups/3/position.json
```

Turn a group into a to-do list
------------------------------

* `PUT /todosets/todolists/3/position.json` with the project's to-do set as `parent_id` takes the group with an ID of `3` out of its to-do list and makes it a to-do list of its own, with its to-dos. It keeps its ID.

This is [Reposition a to-do list](todolists.md#reposition-a-to-do-list), which accepts a group too, so `position` and `show_completed` work as they do there.

**Required parameters**:

* `parent_id` - the ID of the project's to-do set. It's the `id` of the `parent` of the to-do list the group is in.
* `position` - where the new list goes among the to-do set's lists, greater than or equal to one.

This endpoint will return `204 No Content` if the update was a success. An archived or trashed group also returns `204 No Content`, but stays in its to-do list. It returns `403 Forbidden` if the current user can't move the group, which is when its `can_move` is `false`.

###### Example JSON Request

```json
{
  "parent_id": 2,
  "position": 1
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"parent_id":2,"position":1}' -X PUT \
  https://3.basecampapi.com/$ACCOUNT_ID/todosets/todolists/3/position.json
```

Ungroup a to-do list group
--------------------------

* `DELETE /todolists/2/groups/3.json?ungroup=true` will move every to-do in the group with ID `3`, completed ones included, into the to-do list with ID `2` that holds it, and trash the group. If the group has comments it's kept, empty, so they aren't lost. Returns `204 No Content`.

_Optional parameters_:

* `parent_id` - the ID of another to-do list or group in the same project to move the to-dos into instead. Naming the group itself, a list inside it, or another list or group that isn't active returns `422 Unprocessable Entity`, and nothing moves.

Without `ungroup`, the same request archives the group with its to-dos, or trashes it with `status=trashed`. To archive or trash a group, prefer the [recording status endpoints](recordings.md#archive-a-recording), which work for any recording.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -X DELETE "https://3.basecampapi.com/$ACCOUNT_ID/todolists/2/groups/3.json?ungroup=true"
```

Legacy project-scoped routes
-----------------------------

The following project-scoped routes are still supported and will remain available, but flat routes above are the canonical form for new integrations.

* `GET /buckets/1/todolists/2/groups.json` → [List to-do list groups](#list-to-do-list-groups)
* `GET /buckets/1/todolists/3.json` → [Get a to-do list group](#get-to-do-list-group)
* `POST /buckets/1/todolists/2/groups.json` → [Create a to-do list group](#create-a-to-do-list-group)
* `PUT /buckets/1/todolists/groups/3/position.json` → [Reposition a to-do list group](#reposition-a-to-do-list-group)
* `DELETE /buckets/1/todolists/2/groups/3.json?ungroup=true` → [Ungroup a to-do list group](#ungroup-a-to-do-list-group)

[pagination]: ../README.md#pagination
