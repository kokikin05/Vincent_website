# Vincent Liu 刘赫咺 — website

A static site: `index.html`, `style.css`, `app.js`, with all text and media lists in `content/site.json`.

## Updating the site

Go to **/admin** on the live site and log in with GitHub. Add or edit a piece, upload its audio, video or score pages, and press **Publish**. The site updates by itself about a minute later.

- New uploads are stored in `assets/uploads/`.
- Leave a track's *Length* empty and the site reads it from the file.
- A piece set to *Media soon* is shown greyed out; drag it to the bottom of the Work list until its media is ready.
- Videos: paste a YouTube or Vimeo link into *Video link*. Video files must be under 25 MB (export at 720p); bigger uploads fail.
- Keep this repository public: Netlify's free plan only publishes Vincent's edits from a public repository.
