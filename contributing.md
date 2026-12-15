# Contributing

Add one tool or store per pull request, or open an issue with a link if that is easier.

## How to add one

You need a GitHub account, and nothing else. GitHub makes your own copy of the list (a fork) for you.

1. Open [`readme.md`](readme.md) on GitHub and click the pencil, "Edit this file".
2. Add your line to the right section, in alphabetical order, written as shown under [How to write an entry](#how-to-write-an-entry).
3. Click "Commit changes…", then "Propose changes", then "Create pull request". In the pull request, say why it belongs here, and whether you make it.
4. A check runs on the pull request by itself. If it fails, its message says what to fix: edit the file again in the same pull request, and the check runs again.

Rather not edit the file? [Open an issue](https://github.com/gvdb-dev/awesome-book-tools/issues/new) with the link and a line about what it does, and it will be added for you.

## What belongs here

- It helps people keep, read, listen to, organise or buy books as files they own, or keep their own record of what they read.
- It is maintained: an update in the last year, or plainly finished and still working.
- It has documentation good enough for a newcomer.
- You have used it, or can say why it is worth someone's time.

Not accepted: tools that remove DRM, sources of pirated books, abandoned projects, and stores where every book is locked to one app.

If you make the thing you are suggesting, say so in the pull request. That is fine.

## How to write an entry

```markdown
- [Name](https://example.com) - What it does, in one plain sentence ([source](https://github.com/owner/name)).
```

- Link to the project's own site. Add the source link if it is open source and the main link goes elsewhere.
- Start the description with a capital letter and end it with a full stop. Keep it under 200 characters.
- Say what it does, not how good it is. Mention the platform if it only runs on one.
- Keep each section in alphabetical order, and list each thing once.

## Checking it on your own computer

Only if you cloned the repository: with Node 22 or later, `npm run check` finds mistakes in the format, order and contents. It is the same check that runs on every pull request, so you can skip this and let the pull request run it.
