# FocusMode

A focused, distraction-free task manager that runs entirely in your browser. No account, no server and no build step. It can be installed as an app and works offline.

- [For users](#for-users)
- [For developers](#for-developers)
- [Savefile format](SAVEFILE_FORMAT.md) (also usable as an AI prompt)

## For users

### Getting started

Open `index.html` in a modern browser. That is enough to use the app.

To install it or use it offline, the files must be served over `https://` or from `localhost` (see [Running locally](#running-locally)). Then use your browser's "Install app" or "Add to Home Screen" option.

The first time you open the app, it adds a few sample tasks. Delete them whenever you like.

### Features

| Feature | How it works |
| --- | --- |
| **Tasks** | Tap **+** in the list view. A task has a title and, optionally, a due date, due time, description and tags. The time field appears once a date is set, and both have a button to clear them. |
| **Subtasks** | Tap the checklist icon on a task. Cards show a progress bar once a task has subtasks. |
| **Tags** | Create tags from the task form, in one of eight colours. Use **manage** in the task form to rename, recolour or delete them. Tap tags in the filter bar to show only matching tasks. |
| **Sorting** | Sort active tasks by date, or choose **manual** and drag them into order. |
| **Calendar** | Browse by month and tap a day to see its tasks. |
| **Done** | Completed tasks move here. Uncheck one to make it active again. |
| **Clear** | Permanently deletes all tasks and tags after a confirmation. |

### Your data and backups

Everything is stored in your browser's local storage, on that device only. It does not sync, and clearing your browser's site data deletes it, so **take regular backups**.

The **backup** button offers three options:

| Option | What it does |
| --- | --- |
| **Export** | Downloads all tasks and tags as `focusmode-backup-YYYY-MM-DD.json`. |
| **Import** | **Replaces** all current data with the contents of a file. |
| **Merge** | Adds a file's tasks and tags to your current data. Nothing is removed. If a task is in both, your current version is kept. Tags with the same name are combined. |

To move to another device, export on the old one and import on the new one.

### Creating tasks with AI

Give an AI assistant [SAVEFILE_FORMAT.md](SAVEFILE_FORMAT.md) and describe the tasks you want. Save its answer as a `.json` file, then load it with **backup → merge**. Export a backup first.

## For developers

FocusMode is plain HTML, CSS and JavaScript. There are no dependencies, frameworks or build tools. The only external resource is the Google Fonts stylesheet.

### Project files

| File | Purpose |
| --- | --- |
| `index.html` | The app: markup, styles and script in one file. |
| `manifest.json` | Web app manifest: name, colours, icons and start page. |
| `sw.js` | Service worker that caches the app for offline use. |
| `SAVEFILE_FORMAT.md` | Specification of the backup file format. |
| `icon-*.png`, `favicon-*`, `FocusMode Icon.png` | Icons. |

### Running locally

Service workers do not run from `file://`, so use any static file server:

```sh
python -m http.server 8000
```

Then open <http://localhost:8000/>. To deploy, upload the files to any static host.

### How it works

State lives in two global arrays, persisted to `localStorage` as JSON:

| Variable | Storage key | Contents | Saved by |
| --- | --- | --- | --- |
| `tasks` | `fm_tasks` | Tasks, including subtasks | `saveTasks()` |
| `userTags` | `fm_tags` | Tags | `saveTags()` |

See [SAVEFILE_FORMAT.md](SAVEFILE_FORMAT.md) for the shape of each object. Sort mode, active filters and the current view are held in memory only and reset on reload.

The typical flow is: a user action calls a function, which changes the arrays, saves them, and redraws the interface. There is no virtual DOM or reactive layer, so **code that changes state must save and re-render explicitly**.

Useful functions:

| Function | Role |
| --- | --- |
| `loadAll()` | Reads saved data at startup |
| `rerender()` | Redraws the current view |
| `renderList()`, `renderCal()`, `renderDone()` | Draw each view |
| `renderAllFBs()` | Redraws the tag filter bars |
| `saveTask()`, `toggleTask()`, `deleteTask()` | Add or edit, complete, and delete tasks |
| `doExport()`, `doImport()`, `doMerge()` | Backup actions |
| `mergeData()` | Validates a backup and combines it with current data, without changing state |
| `esc()` | Escapes text for HTML. Use it for any user text placed in `innerHTML`. |

### Offline caching

`sw.js` loads the page from the network when possible and uses its cached copy when offline. Icons, the manifest and the font stylesheet are served from the cache first.

**Change the `CACHE` version string whenever you change a cached file** (for example, `focusmode-v2` to `focusmode-v3`, keeping the `focusmode-` prefix). This refreshes the offline copy and the cached assets for returning users.

The cache holds only the app's files. Tasks and tags are in `localStorage`, so changing the version never affects user data. To keep existing data readable, do not rename the `fm_tasks` or `fm_tags` keys, and make any new task fields optional.

### Testing changes

There is no automated test suite. Before publishing a change, check adding, editing and completing tasks, tag filtering, all three views, and an export followed by an import and a merge.
