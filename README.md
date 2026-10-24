# Manna Quest content

Lessons for the Manna Quest app. The app downloads `courses/index.json` and each course file from this repository.

## Editing lessons
Open the editor: **https://euwaynee.github.io/manna-quest-content/**

1. Click **⚙ GitHub** and paste a fine-grained token (Contents: Read and write, only this repository). It is stored only in that browser.
2. Pick a course (or **+ New**), add units, lessons and questions. Drafts save automatically in the browser.
3. Click **Publish**. Phones pick up the changes the next time the app starts, or from **Check for new lessons** in the course menu.

## Files
- `courses/index.json`: list of courses (id, title, file, version, description)
- `courses/<id>.json`: one course: units, lessons, questions
- `index.html`: the editor (served by GitHub Pages)

Question types: `choice`, `truefalse`, `fill` (verse with one `___`), `order`, `match`.
Keep course and lesson ids unchanged after publishing: learners' progress is linked to them.
