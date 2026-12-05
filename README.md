# Chaitanya D. — a personal journal

A quiet, static site meant for GitHub Pages. It is plain HTML and CSS: no framework, no build step, and no JavaScript. Push a change to `main` and the live site updates.

The tagline on the home page is a **placeholder**. Change it before you share the link.

## Add a note

1. Open the section file you want: `technology.html`, `science.html`, `books.html`, `movies.html`, `songs.html`, `exercise.html`, or `philosophy.html`.
2. Find the comment that starts with `NEW ENTRY`. Copy the `<article class="entry">…</article>` block inside it.
3. Paste that article **above** the existing notes (newest first), still inside `<div class="entries">`.
4. Replace the date, the title, and the paragraphs. `datetime` stays in `YYYY-MM-DD` form; the visible date can read however you like (`5 December 2026`).
5. Delete the sample article (the one with class `entry-sample`) once a real note is there.
6. Commit and push to `main`.

A note can hold more than one paragraph. These are optional, and the stylesheet already covers them:

```html
<ul>
  <li>One point</li>
</ul>
<blockquote>A line worth keeping.</blockquote>
<img src="images/your-photo.jpg" alt="Describe the image">
```

Put image files in the repo and point at them with a relative path such as `images/your-photo.jpg`. Do not start a path with `/`, or the site will break when the address changes.

## Edit the home page

In `index.html`:

- **Tagline.** The paragraph with class `tagline`. The comment marked `TAGLINE` sits directly above it. The sentence there now is only a stand-in.
- **Intro.** The paragraph with class `intro`. The comment marked `INTRO` sits directly above it.
- **Cards.** Each card’s title and one-line description.

## Social links

The footer on every page has placeholder links for LinkedIn, Instagram, and email. The addresses contain `REPLACE-WITH`. Search the whole project for that text and update **every** HTML file (the home page and the seven sections share the same footer, copied by hand).

## Link previews

Each page has a title, a description, and Open Graph / Twitter tags, so a pasted URL can show a card on LinkedIn, in chat apps, and elsewhere. The preview image is `assets/og.png`.

Those tags use absolute addresses at `https://thechaitanyad.github.io/myrepo/`. If you later rename this repository to `thechaitanyad.github.io`, the site is served at `https://thechaitanyad.github.io/` with no `/myrepo` prefix. Relative links inside the pages keep working. Update the absolute ones: search for `thechaitanyad.github.io/myrepo` and switch it to `https://thechaitanyad.github.io` (canonical, `og:url`, `og:image`, and `twitter:image`).

## Enable GitHub Pages

1. On GitHub, open this repository and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then save.
4. After a minute or two the site is published at [https://thechaitanyad.github.io/myrepo/](https://thechaitanyad.github.io/myrepo/).

`.nojekyll` is included so GitHub Pages serves the files as they are and does not run them through Jekyll.

## Preview on your computer

From this folder:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/). Opening `index.html` directly in a browser also works, because every asset path is relative.
