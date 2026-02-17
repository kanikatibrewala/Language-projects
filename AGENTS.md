# AGENTS.md

## Cloud-specific instructions

### Project overview

Binary Grid is a single-file static HTML/CSS/JS app (`index.html`). There are no dependencies, no package manager, no build tools, no linter, and no automated tests. The app renders a full-screen grid of random 0s and 1s; selecting (click-drag) digits transforms them into colored letters spelling "A LANGUAGE IS A PURELY ABSTRACT ENTITY."

### Running the dev server

Serve the project root with any static HTTP server:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

### Lint / Test / Build

There is no lint, test, or build configuration in this project. The only verification is manual: open the page in a browser and interact with it.
