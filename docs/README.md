# Writing guide

All paths below are relative to the website source folder. Only commit material intended for public viewing.

## Add a photo

1. Export a web-sized JPEG without location metadata. Put it in `assets/` with a unique filename.
2. Create a file such as `_photos/2026-12-27-window.md`. Copy this example and change the details. The place is optional.

```markdown
---
title: "A rainy afternoon"
date: 2026-12-27
place: "Home"
image: assets/window.jpg
alt: "Raindrops on a window with a garden in the distance"
---
A few words about why this moment mattered.
```

The newest date appears on Home. The diary shows every entry, newest first. Tap a photo to enlarge it. Tap again or press Escape to close it. Keep private material out of the public repository, even in drafts.

## Add a note

Copy one of the files in `_posts/`. Use a unique filename such as `2026-12-27-one-question.md`. The date comes from the filename. Set the title in quotes and choose a kind such as Observation, Reflection or Prediction. An optional `summary` field sets the homepage preview. Keep published filenames unchanged to preserve links. Avoid the page names index, now, notes, books, journey and photos.

## Update the other pages

Edit `now.md`, `journey.md` and the introduction in `index.html`. The homepage automatically lists the four latest notes.

## Preview and publication

From this folder with Jekyll installed, run `jekyll serve` and open the local address printed by Jekyll. For a portable preview use `jekyll build --destination ../preview`. Keep the generated folder outside the source.

GitHub Pages publishes the `docs/` directory on `gh-pages`. Keep the same source on `main`.

## Add a book

In `_data/books.yml`, replace the initial `[]` with a record like this. Repeat the four lines for each additional book. Entries appear newest first. The note is optional.

```yaml
- title: "Book title"
  author: "Author name"
  finished: "2026-12-27"
  note: "One idea I want to remember."
```
