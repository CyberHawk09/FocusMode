# FocusMode

**Your to-do list, minus the nonsense.** FocusMode is a fast, good-looking, distraction-free task manager that runs entirely in your browser. No account, no server and no build step. Install it as an app, take it offline, and get stuff done.

![The list, calendar and done views](screenshots/hero.png)

- [For users](#for-users)
- [For developers](#for-developers)
- [Savefile format](SAVEFILE_FORMAT.md) (also usable as an AI prompt)

## For users

### Why you'll love it

- **No sign-up. Ever.** Open it and start typing.
- **Checking things off feels *great*.** Tasks fill up with gold, pop and throw sparks. Yes, you will invent tasks just to tick them.
- **Big jobs become small ones.** Break anything into subtasks and watch the progress bar climb.
- **Oops-proof.** Deleted the wrong thing? Hit **undo**.
- **It's yours.** Your tasks stay on your device, not on someone else's server.
- **Works on a plane.** Or in a tunnel, or in a cabin with terrible Wi-Fi.

### Getting started

Go to **<https://cyberhawk09.github.io/FocusMode/>**. That's it. You're in.

Want it on your home screen, or offline? See [Add it to your home screen](#add-it-to-your-home-screen). It takes about ten seconds.

Prefer to run your own copy? Download the files and open `index.html` in a modern browser. To install your copy or use it offline, the files must be served over `https://` or from `localhost` (see [Running locally](#running-locally)). Each copy keeps its own tasks, so use [a backup](#your-data-and-backups) to move them between your copy and the website.

The first time you open the app, it adds a few sample tasks to play with. Delete them whenever you like.

### Add it to your home screen

First, open <https://cyberhawk09.github.io/FocusMode/> on your device. Then:

| Device | Steps |
| --- | --- |
| **iPhone or iPad** (Safari) | Tap the **Share** button (the square with an arrow; you may need to tap **⋯** first), scroll down, tap **Add to Home Screen**, then **Add**. |
| **Android** (Chrome) | Tap the **⋮** menu, tap **Add to Home screen** or **Install app**, then confirm. |
| **Computer** (Chrome or Edge) | Click the install icon at the right end of the address bar, then **Install**. |

Now open it from its icon, just like any other app. Menu names can vary a little between browser versions.

**Already added tasks in Safari?** On iPhone and iPad, the home screen app keeps its own separate list. [Export a backup](#your-data-and-backups) in Safari, then import it in the app.

### Break it down

![Subtasks with their own dates and descriptions, and the task editor](screenshots/subtasks.png)

"Plan the ski trip" is scary. "Book the cabin" is not. Tap a task's progress bar or its checklist icon to open its subtasks. Each one can have its own description, due date and time: add it, then tap the pencil. New ones go to the bottom, and you can drag them into any order.

Now the clever bit: tick **match subtask dates** in the task editor, and the big task always shows the date of whatever is due next. Finish a step and it moves on to the next one by itself. When every dated step is done, it shows the last one's date. (Add a dated subtask first, so there's something to match.)

### Find it fast, fix it faster

![Searching by subtask, and undo buttons on notifications](screenshots/search-undo.png)

Search looks through titles, descriptions *and* subtasks, so typing "cabin" finds the whole ski trip. Results stay in the order you've picked.

Got a bit trigger-happy? Every deleted or completed task, and every deleted subtask, comes with an **undo** button for five seconds. Clear out several in a row and the notifications stack up neatly, newest at the bottom.

### Everything it can do

| Feature | How it works |
| --- | --- |
| **Tasks** | Tap **+** in the list view. A task has a title and, optionally, a due date, due time, description and tags. The time field appears once a date is set, and both have a button to clear them. The **+** ducks out of the way when you reach the bottom of the list, and pops back when you scroll up. |
| **Subtasks** | Tap the checklist icon or the progress bar on a task. Subtasks can have their own description, date and time, and stay in the order you drag them into. Finished ones stay with their task. Cards show a progress bar once a task has subtasks. |
| **Automatic dates** | Tick **match subtask dates** in the task editor to have a task follow its subtasks. |
| **Tags** | Create tags from the task form, in one of eight colours. Use **manage** in the task form to rename, recolour or delete them. Tap tags in the filter bar to show only matching tasks. |
| **Search** | Type in the box next to the sort buttons, in the list or done view. |
| **Sorting** | Sort active tasks by date, or choose **manual** and drag them into order. Drag towards the top or bottom of the screen to scroll; the closer to the edge, the faster it goes. |
| **Undo** | Tap **undo** on the notification after deleting or completing a task, or deleting a subtask. |
| **Calendar** | Browse by month and tap a day to see its tasks and subtasks. |
| **Done** | Completed tasks move here. Uncheck one to make it active again. |
| **Clear** | Permanently deletes all tasks and tags after a confirmation. |

### Your data and backups

<img src="screenshots/backup.png" alt="The backup window with export, import and merge" width="300" align="right">

No cloud, no snooping. Everything is stored in your browser's local storage, on that device only. It does not sync, and clearing your browser's site data deletes it, so **take regular backups**.

The **backup** button offers three options:

| Option | What it does |
| --- | --- |
| **Export** | Downloads all tasks and tags as `focusmode-backup-YYYY-MM-DD.json`. |
| **Import** | **Replaces** all current data with the contents of a file. |
| **Merge** | Adds a file's tasks and tags to your current data. Nothing is removed. If a task is in both, your current version is kept. Tags with the same name are combined. |

To move to another device, export on the old one and import on the new one.

### Creating tasks with AI

Too lazy to type it all out? Same. Give an AI assistant [SAVEFILE_FORMAT.md](SAVEFILE_FORMAT.md) and describe the tasks you want ("plan my house move, with subtasks and dates"). Save its answer as a `.json` file, then load it with **backup → merge**. Export a backup first.

## For developers

FocusMode is plain HTML, CSS and JavaScript. There are no dependencies, frameworks or build tools. The only external resource is the Google Fonts stylesheet.

### Project files

| File | Purpose |
| --- | --- |
| `index.html` | The app: markup, styles and script in one file. |
| `manifest.json` | Web app manifest: name, colours, icons and start page. |
| `sw.js` | Service worker that caches the app for offline use. |
| `SAVEFILE_FORMAT.md` | Specification of the backup file format. |
| `test.html` | Small self-check for the date, undo and search logic. |
| `screenshots/` | Images used in this README. |
| `icon-*.png`, `favicon-*`, `FocusMode Icon.png` | Icons. |

### Running locally

To just use the app, go to <https://cyberhawk09.github.io/FocusMode/>. Run it locally if you want to change the code or host your own copy.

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

See [SAVEFILE_FORMAT.md](SAVEFILE_FORMAT.md) for the shape of each object. Sort mode, active filters, search text and the current view are held in memory only and reset on reload.

The typical flow is: a user action calls a function, which changes the arrays, saves them, and redraws the interface. There is no virtual DOM or reactive layer, so **code that changes state must save and re-render explicitly**.

Useful functions:

| Function | Role |
| --- | --- |
| `loadAll()` | Reads saved data at startup |
| `saveTasks()` | Saves tasks. First updates the date of every task that follows its subtasks (`autoDate`), using `subDue()`. |
| `toast(msg, undo)` | Shows a notification. Pass a function as `undo` to add an undo button; saving and redrawing are done for you. |
| `removeWithUndo()` | Deletes a task or subtask and offers to restore it in place |
| `makeDraggable()` | Adds drag-to-reorder and edge scrolling to a card |
| `openEditor()` | Fills in the editor shared by tasks and subtasks |
| `matchFilter()`, `matchSearch()` | Decide whether a task is shown |
| `rerender()` | Redraws the current view |
| `renderList()`, `renderCal()`, `renderDone()` | Draw each view |
| `renderAllFBs()` | Redraws the tag filter bars |
| `saveTask()`, `toggleTask()`, `deleteTask()` | Add or edit, complete, and delete tasks |
| `doExport()`, `doImport()`, `doMerge()` | Backup actions |
| `mergeData()` | Validates a backup and combines it with current data, without changing state |
| `esc()` | Escapes text for HTML. Use it for any user text placed in `innerHTML`. |

### Offline caching

`sw.js` loads the page from the network when possible and uses its cached copy when offline. Icons, the manifest and the font stylesheet are served from the cache first.

**Change the `CACHE` version string whenever you change a cached file** (for example, `focusmode-v3.1` to `focusmode-v3.2`, keeping the `focusmode-` prefix). This refreshes the offline copy and the cached assets for returning users.

The cache holds only the app's files. Tasks and tags are in `localStorage`, so changing the version never affects user data. To keep existing data readable, do not rename the `fm_tasks` or `fm_tags` keys, and make any new task fields optional.

### Testing changes

There is no full automated test suite. For a quick check of the date, undo and search logic, open <http://localhost:8000/test.html>; it should say "all checks passed". It does not change your saved tasks.

Before publishing a change, check adding, editing and completing tasks, subtasks, undo, search, tag filtering, dragging, all three views, and an export followed by an import and a merge.
