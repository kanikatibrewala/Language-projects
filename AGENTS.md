## Cloud-specific instructions

This is a zero-dependency, static HTML+CSS+JS art project ("Binary Grid"). The entire codebase is a single `index.html` file.

### Running the application

Serve `index.html` with any static HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser.

### Lint / Test / Build

- **No build step** — the project has no build toolchain, package manager, or dependencies.
- **No automated tests** — the project has no test framework.
- **No linter configured** — there is no lint configuration.
- To verify the application works, open it in a browser and drag-select binary digits; they should be replaced with colored letters spelling "A LANGUAGE IS A PURELY ABSTRACT ENTITY".
