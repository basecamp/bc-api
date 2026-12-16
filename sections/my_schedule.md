My schedule
===========

Endpoints:

- [Get my upcoming schedule](#get-my-upcoming-schedule)

Get my upcoming schedule
------------------------

* `GET /my/schedules/upcoming.json` will return the current user's schedule within a date window: the schedule entries they take part in, and the to-dos, cards and steps assigned to them, in their projects and in the calendars they share. It's [Get upcoming schedule](reports.md#get-upcoming-schedule) narrowed to the current user, in the same shape and order, except that it includes their assignments in every project, even one whose schedule doesn't show due assignments.

**Required query parameters**:

* `window_starts_on` - the start date of the window (ISO 8601, `YYYY-MM-DD`)
* `window_ends_on` - the end date of the window (ISO 8601, `YYYY-MM-DD`)

**Optional query parameters**:

* `time_zone` - an IANA time zone name, such as `America/Chicago`. The window then opens at midnight on `window_starts_on` and closes at the end of `window_ends_on` in that zone, rather than in UTC. It decides only which timed entries and occurrences are in the window, not how their times are given. All-day entries, to-dos, cards and steps are in it by their dates, whatever the zone.

A missing date, or one that can't be read as a date, answers `400 Bad Request`, as for the report. So does a `time_zone` that isn't a time zone. An empty `time_zone` is the same as none.

The response includes:
* `schedule_entries` - one-time schedule entries the current user takes part in that overlap the window
* `recurring_schedule_entry_occurrences` - occurrences that overlap the window of recurring schedule entries the current user takes part in
* `assignables` - to-dos, cards, and steps assigned to the current user whose dates overlap the window: from their start date, when they have one, to their due date

Overlap, not containment, decides: an entry that started before the window and is still running is included, and so is a to-do that runs from before the window to a due date after it.

A timed entry's `starts_at` and `ends_at` are in UTC. A recurring occurrence's are on its series' own zone's clock, with that zone's offset. Read either as an instant.

###### Example JSON Response
<!-- START GET /my/schedules/upcoming.json -->
```json
{
  "schedule_entries": [
    {
      "id": 1069479783,
      "status": "active",
      "visible_to_clients": false,
      "url": "https://3.basecampapi.com/195539477/buckets/2085958503/schedule_entries/1069479783.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958503/schedule_entries/1069479783",
      "type": "ScheduleEntry",
      "summary": "Company Party",
      "all_day": false,
      "highlighted": false,
      "recurring": false,
      "starts_at": "2026-12-10T21:30:00.000Z",
      "ends_at": "2026-12-11T00:00:00.000Z",
      "creator": {
        "id": 1049715913,
        "name": "Victor Cooper",
        "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBMlkkT4=--5fe7b70fbee7a7f0e2e1e19df7579e5d880c753d/avatar"
      },
      "participants": [
        {
          "id": 1049715913,
          "name": "Victor Cooper",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBMlkkT4=--5fe7b70fbee7a7f0e2e1e19df7579e5d880c753d/avatar"
        },
        {
          "id": 1049715938,
          "name": "Annie Bryan",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOJkkT4=--732a71fbd28ec10d9bf4466abd3588a8bea40bdb/avatar"
        },
        {
          "id": 1049715939,
          "name": "Cheryl Walters",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBONkkT4=--b57b5a44335d4c3ba1a2585abd6e5c7e4c85fdd6/avatar"
        },
        {
          "id": 1049715940,
          "name": "Jared Davis",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBORkkT4=--2667d9ced3ec021946197cbb6c3083f0f95f3b6a/avatar"
        },
        {
          "id": 1049715941,
          "name": "Jennifer Hemmersmith Young",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOVkkT4=--33e3fc268c87411378691c71b6f13658e0b40967/avatar"
        },
        {
          "id": 1049715942,
          "name": "Josh Fiske",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOZkkT4=--b8553b154990a1112ab6275b749296c4a3b56334/avatar"
        },
        {
          "id": 1049715943,
          "name": "Nicole Katz",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOdkkT4=--1d2b80e583133f93afe008f88166b674fc0287a4/avatar"
        },
        {
          "id": 1049715944,
          "name": "Steve Marsh",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOhkkT4=--b169e35b345bcc26eca6964b7ef7de2c16b6f238/avatar"
        }
      ],
      "bucket": {
        "id": 2085958503,
        "name": "Honcho HQ"
      },
      "parent": {
        "id": 1069479770,
        "title": "Calendar"
      },
      "comments_count": 3
    }
  ],
  "recurring_schedule_entry_occurrences": [
    {
      "id": 1069479788,
      "status": "active",
      "visible_to_clients": false,
      "url": "https://3.basecampapi.com/195539477/buckets/2085958503/schedule_entries/1069479788/occurrences/20261209.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958503/schedule_entries/1069479788/occurrences/20261209",
      "type": "ScheduleEntry",
      "summary": "Taco Tuesday",
      "all_day": true,
      "highlighted": false,
      "recurring": true,
      "starts_at": "2026-12-09",
      "ends_at": "2026-12-09",
      "creator": {
        "id": 1049715913,
        "name": "Victor Cooper",
        "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBMlkkT4=--5fe7b70fbee7a7f0e2e1e19df7579e5d880c753d/avatar"
      },
      "participants": [
        {
          "id": 1049715913,
          "name": "Victor Cooper",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBMlkkT4=--5fe7b70fbee7a7f0e2e1e19df7579e5d880c753d/avatar"
        },
        {
          "id": 1049715938,
          "name": "Annie Bryan",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOJkkT4=--732a71fbd28ec10d9bf4466abd3588a8bea40bdb/avatar"
        },
        {
          "id": 1049715939,
          "name": "Cheryl Walters",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBONkkT4=--b57b5a44335d4c3ba1a2585abd6e5c7e4c85fdd6/avatar"
        },
        {
          "id": 1049715940,
          "name": "Jared Davis",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBORkkT4=--2667d9ced3ec021946197cbb6c3083f0f95f3b6a/avatar"
        },
        {
          "id": 1049715941,
          "name": "Jennifer Hemmersmith Young",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOVkkT4=--33e3fc268c87411378691c71b6f13658e0b40967/avatar"
        },
        {
          "id": 1049715942,
          "name": "Josh Fiske",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOZkkT4=--b8553b154990a1112ab6275b749296c4a3b56334/avatar"
        },
        {
          "id": 1049715943,
          "name": "Nicole Katz",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOdkkT4=--1d2b80e583133f93afe008f88166b674fc0287a4/avatar"
        },
        {
          "id": 1049715944,
          "name": "Steve Marsh",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBOhkkT4=--b169e35b345bcc26eca6964b7ef7de2c16b6f238/avatar"
        }
      ],
      "bucket": {
        "id": 2085958503,
        "name": "Honcho HQ"
      },
      "parent": {
        "id": 1069479770,
        "title": "Calendar"
      },
      "comments_count": 0
    }
  ],
  "assignables": [
    {
      "id": 1069479862,
      "status": "active",
      "visible_to_clients": false,
      "url": "https://3.basecampapi.com/195539477/buckets/2085958504/todos/1069479862.json",
      "app_url": "https://3.basecamp.com/195539477/buckets/2085958504/todos/1069479862",
      "starts_on": null,
      "due_on": "2026-12-04",
      "type": "todo",
      "content": "Make to-do lists",
      "assignees": [
        {
          "id": 1049715913,
          "name": "Victor Cooper",
          "avatar_url": "https://3.basecampapi.com/195539477/people/BAhpBMlkkT4=--5fe7b70fbee7a7f0e2e1e19df7579e5d880c753d/avatar"
        }
      ],
      "bucket": {
        "id": 2085958504,
        "name": "The Leto Laptop"
      },
      "parent": {
        "id": 1069479830,
        "title": "To-dos"
      },
      "completion_url": "https://3.basecampapi.com/195539477/buckets/2085958504/todos/1069479862/completion.json",
      "completed": false,
      "repeating": false,
      "comments_count": 0
    }
  ]
}
```
<!-- END GET /my/schedules/upcoming.json -->
###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" "https://3.basecampapi.com/$ACCOUNT_ID/my/schedules/upcoming.json?window_starts_on=2026-12-04&window_ends_on=2026-12-11"
```
