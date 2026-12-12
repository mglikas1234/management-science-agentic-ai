# Management Science in the Agentic AI Era — Open Course

Course website for the textbook *Management Science in the Agentic AI Era* by Michail Glykas.

The site has 40 chapters in five parts. Each chapter has:

- a **reading page** with the full text, tables, figures, worked examples and cases, and at the end key points, review questions and an interactive quiz;
- a **slide presentation** that goes through the chapter page by page (arrow keys, space bar or swipe; `F` for full screen, `A` to reveal a quiz answer; the print button saves the deck as a PDF).

It also includes the Preface, Appendix A (formulae and statistical tables) and the References.

## Structure

```
index.html            Home page: all chapters, by part
presentations.html    List of all slide decks
chapters/             chapter-01.html … chapter-40.html (reading pages)
slides/               chapter-01.html … chapter-40.html (presentations)
pages/                preface, appendix-a, references, about
images/               figures from the book
assets/               site.css, site.js, slides.css, slides.js
.nojekyll             tells GitHub Pages to serve the files as they are
```

The site is plain HTML, CSS and JavaScript. It needs no build step, framework or server.

## Publishing on GitHub Pages

1. Create a new repository on GitHub, for example `management-science-agentic-ai`.
2. Upload **the contents of this folder** (not the folder itself), so that `index.html` is at the top of the repository. On github.com: **Add file → Upload files**, drag everything in, then **Commit changes**.
   From the command line:
   ```
   git init
   git add .
   git commit -m "Course site"
   git branch -M main
   git remote add origin https://github.com/<your-user>/management-science-agentic-ai.git
   git push -u origin main
   ```
3. In the repository go to **Settings → Pages**. Under **Build and deployment**, set *Source* to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-user>.github.io/management-science-agentic-ai/`.

To preview locally, open `index.html` in a browser.

## Copyright

© 2026 Michail Glykas. All rights reserved. Produced in Athens, Greece.
The material may be used for teaching and private study with attribution. Any other reproduction requires the author's written permission.
