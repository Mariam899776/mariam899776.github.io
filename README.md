# mariam899776.github.io

My portfolio site, served by GitHub Pages at https://mariam899776.github.io.

## What is on it

## The problem

A CV is one page and a recruiter cannot click it. This site is the clickable version: every project with a screenshot, a working demo where one exists, and the source next to it.

- Projects I built, each with a screenshot, a link to the live demo where there is one, and a link to the source on GitHub.
- Filters to show only the projects that are live, the web projects, or the tools.
- The toolbox: the languages, frameworks and tools I work with.
- Proof of study: experience and courses.
- Contact links, including LinkedIn.

## How it is built

One hand-written `index.html`. The CSS and the JavaScript are inline in the same file, and the images are embedded as base64, so the page has no other files to load. There is no framework, no build step and no package manager.

Editing means editing `index.html` directly: the project cards are plain HTML, and the filter buttons work by matching a `data-filter` attribute.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

GitHub Pages serves the root of the `main` branch. Pushing to `main` publishes the change, usually within a minute.

## What it does not do

- No blog and no content management. Every change is an edit to the HTML file.
- No analytics, no contact form. Contact goes through email and LinkedIn.
- The page is one large file, so a diff of a small change looks big.

## Tests

There are no automated tests. Every link on the page was opened and checked after the last change, and the filters were clicked through in the browser.

## License

MIT

## How this was built

I chose the idea, wrote the requirements and decided what shipped.
An AI assistant wrote a large part of the code with me, including most of the first drafts.
I reviewed every file, ran the app and the tests, and fixed what broke.
When something did not match what I wanted, I changed it or had it redone.
The limits above are things I ran into while testing, not guesses.
