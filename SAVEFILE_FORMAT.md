# FocusMode savefile format

This document specifies the JSON savefile used by the FocusMode task manager. It is written so it can be given to an AI assistant as instructions for generating valid files.

**To use it as a prompt:** give the AI this whole document, today's date, and a description of the tasks you want. Save the result as a `.json` file and load it in FocusMode with **backup → merge** (adds to your tasks) or **backup → import** (replaces everything). Export a backup first.

## Instructions for the AI

1. Output one valid JSON object that follows this specification. No comments, trailing commas or text around it.
2. Include every field shown below for each object. Use `null` or `[]` for empty values as specified.
3. Give every task, subtask and tag a unique `id`.
4. Define every tag in `userTags` before referring to it by `id` in a task.
5. Convert relative dates such as "next Friday" to actual dates. If you don't know today's date, ask for it.
6. Do not invent due dates or times. Use `null` when none was given or requested.
7. Do not add fields that are not listed here. Priority, recurrence, reminders and similar features are not supported; use a tag or the description instead.

## Top-level object

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `version` | number | Recommended | Format version. Always `1`. |
| `exported` | string | Recommended | Creation time in ISO 8601 UTC, e.g. `"2027-01-04T09:00:00.000Z"`. Informational only. |
| `tasks` | array | **Yes** | List of [task objects](#task-object). May be `[]`. |
| `userTags` | array | **Yes** | List of [tag objects](#tag-object). Use `[]` if there are no tags. |

## Task object

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | **Yes** | Unique ID. See [ID rules](#id-rules). |
| `title` | string | **Yes** | Short name of the task. Not empty, at most 120 characters. |
| `desc` | string or `null` | No | Description: details, notes or links. At most 1000 characters. Plain text only; HTML and Markdown are not rendered. |
| `date` | string or `null` | No | Due date as `YYYY-MM-DD`, zero-padded, e.g. `"2027-01-08"`. |
| `time` | string or `null` | No | Due time as 24-hour `HH:MM`, zero-padded, e.g. `"09:30"` or `"17:00"`. Must be `null` if `date` is `null`. |
| `autoDate` | boolean | No | `true` makes the task's due date follow its subtasks. See [Automatic dates](#automatic-dates). Defaults to `false`. |
| `done` | boolean | **Yes** | `true` if completed, otherwise `false`. |
| `completedAt` | number or `null` | No | Completion time in **milliseconds** since the Unix epoch, e.g. `1798880400000`. Use `null` when `done` is `false`. |
| `subtasks` | array | **Yes** | List of [subtask objects](#subtask-object). Use `[]` if there are none. |
| `tags` | array of strings | **Yes** | The `id` values of tags in `userTags`, **not** their labels. Use `[]` if there are none. |

Dates and times are in the user's local time. Do not add a time zone.

The order of `tasks` is the order shown in the app's **manual** sort mode.

### Automatic dates

When `autoDate` is `true` and at least one subtask has a date, FocusMode sets the task's `date` and `time` itself, replacing whatever the file says:

- to those of the earliest subtask that has a date and is not done, or
- to those of the latest subtask that has a date, if all the dated ones are done.

A subtask with a date but no time counts as later than those with a time on the same day. Set the task's `date` and `time` to the matching values so the file is consistent. If no subtask has a date, the task's own `date` and `time` are kept.

Use `autoDate` when the user wants a task to show its next step's deadline. Use `false` when the task has a deadline of its own.

## Subtask object

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | **Yes** | Unique ID. |
| `title` | string | **Yes** | Name of the step. Not empty, at most 80 characters. |
| `desc` | string or `null` | No | Description, with the same rules as a task's `desc`. |
| `date` | string or `null` | No | Due date as `YYYY-MM-DD`, zero-padded. |
| `time` | string or `null` | No | Due time as 24-hour `HH:MM`, zero-padded. Must be `null` if `date` is `null`. |
| `done` | boolean | **Yes** | Whether the step is completed. |

Subtasks appear in array order, not date order. Put them in the order they should be listed. They cannot have tags or subtasks of their own. Subtasks with a date appear in the app's calendar alongside tasks. Completing all subtasks does not complete the task; that is set only by the task's own `done`.

## Tag object

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | **Yes** | Unique ID, referenced from a task's `tags`. |
| `label` | string | **Yes** | Name shown in the app. Not empty, at most 24 characters. Must be unique, ignoring capitalisation. |
| `colorKey` | string | **Yes** | One of the values below. Anything else is shown as blue. |

Allowed `colorKey` values: `blue`, `green`, `red`, `purple`, `teal`, `amber`, `pink`, `slate`.

## ID rules

- Use only letters, digits, hyphens and underscores. Never use quotes, spaces or other punctuation, because these can break the app's buttons.
- IDs must be unique within the file.
- Make IDs distinctive, for example by adding a random ending: `task-report-k3x9`. Avoid generic IDs such as `1` or `task-1`. When merging, a task whose ID already exists in the app is **skipped**.
- To avoid creating a duplicate when re-merging a task, keep its ID the same. Merging cannot update an existing task.

## Complete example

```json
{
  "version": 1,
  "exported": "2027-01-04T09:00:00.000Z",
  "tasks": [
    {
      "id": "task-report-k3x9",
      "title": "Submit quarterly report",
      "desc": "Use the new template. Send the final PDF to the finance team.",
      "date": "2027-01-06",
      "time": "12:00",
      "autoDate": true,
      "done": false,
      "completedAt": null,
      "subtasks": [
        { "id": "sub-figures-p2m7", "title": "Collect sales figures", "desc": null, "date": "2027-01-04", "time": null, "done": true },
        { "id": "sub-draft-w8q4", "title": "Write first draft", "desc": "Two pages at most.", "date": "2027-01-06", "time": "12:00", "done": false },
        { "id": "sub-send-j5y2", "title": "Send final version", "desc": null, "date": "2027-01-08", "time": "17:00", "done": false }
      ],
      "tags": ["tag-work-a7f2", "tag-urgent-c5d1"]
    },
    {
      "id": "task-dentist-r6t3",
      "title": "Book dentist appointment",
      "desc": null,
      "date": "2027-01-11",
      "time": null,
      "autoDate": false,
      "done": false,
      "completedAt": null,
      "subtasks": [],
      "tags": ["tag-health-e9b8"]
    },
    {
      "id": "task-bookshelf-n4v6",
      "title": "Tidy the bookshelf",
      "desc": "No deadline.",
      "date": null,
      "time": null,
      "autoDate": false,
      "done": false,
      "completedAt": null,
      "subtasks": [],
      "tags": []
    },
    {
      "id": "task-invoice-h1z5",
      "title": "Pay electricity bill",
      "desc": null,
      "date": "2027-01-02",
      "time": null,
      "autoDate": false,
      "done": true,
      "completedAt": 1798880400000,
      "subtasks": [],
      "tags": []
    }
  ],
  "userTags": [
    { "id": "tag-work-a7f2", "label": "Work", "colorKey": "blue" },
    { "id": "tag-urgent-c5d1", "label": "Urgent", "colorKey": "red" },
    { "id": "tag-health-e9b8", "label": "Health", "colorKey": "green" }
  ]
}
```

## Common mistakes

| Wrong | Right |
| --- | --- |
| `"tags": ["Work"]` | `"tags": ["tag-work-a7f2"]` |
| `"date": "1/8/2027"` or `"2027-1-8"` | `"date": "2027-01-08"` |
| `"time": "5:00 PM"` or `"9:30"` | `"time": "17:00"` or `"09:30"` |
| `"date": ""` | `"date": null` |
| `"done": "false"` | `"done": false` |
| `"completedAt": "2027-01-02"` or a value in seconds | `"completedAt": 1798880400000` |
| `"description": "..."` | `"desc": "..."` |
| `"color": "#ff0000"` | `"colorKey": "red"` |
| `"subtasks": ["Write draft"]` | `"subtasks": [{ "id": "sub-draft-w8q4", "title": "Write draft", "desc": null, "date": null, "time": null, "done": false }]` |

## Final checklist

FocusMode performs only basic checks when loading a file, so a mistake may be accepted and cause problems later. Before returning the file, confirm that:

- [ ] The output is valid JSON, with both `tasks` and `userTags` arrays.
- [ ] Every ID is unique and uses only allowed characters.
- [ ] Every ID in a task's `tags` exists in `userTags`.
- [ ] Every date is a real calendar date in `YYYY-MM-DD` format, and every time is 24-hour `HH:MM`.
- [ ] No task or subtask has a `time` without a `date`.
- [ ] Every task with `autoDate: true` has the `date` and `time` described in [Automatic dates](#automatic-dates).
- [ ] Every `colorKey` is one of the eight allowed values.
- [ ] Titles, descriptions and labels are within their length limits.
