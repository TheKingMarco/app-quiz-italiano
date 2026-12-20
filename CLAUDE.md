# Quiz Master: instructions for agents

Static web app (served by GitHub Pages) for practising administration exam quizzes.
No build step, no package manager, no dependencies to install. Code and UI copy are in Italian.

## Files

| File | What it holds |
|------|---------------|
| `index.html` | Markup for every screen and modal. Tailwind is loaded from the CDN (`cdn.tailwindcss.com`, `darkMode: 'class'`). |
| `style.css` | Custom styles, light/dark theme, animations. Reuse its classes and variables before adding new ones. |
| `app.js` | App logic as an ES module: Firebase login, quiz flow, history, error bank, Firestore sync of user data (`users/{uid}/data/{name}`, `localStorage` as local cache). |
| `firebase-config.js` | Firebase config, enabled auth providers, optional `allowedEmails`. |
| `questions.js` | The question database (`window.QUIZ_DATABASE`, ~2.6 MB). Loaded only after login. Never rewrite or reformat it whole. |
| `factory/` | The software factory (`/factory`): backlog, dashboard, job state (`factory/jobs/`, gitignored). |

## Fresh checkout setup

Nothing to do: there are no dependencies.

## Dev server

```bash
python3 -m http.server <port>
# open http://localhost:<port>
```

Run it from the checkout root (the worktree, for factory jobs). Use the port you were given; default 8000.
Firebase only authorizes `localhost` (not `127.0.0.1`), so open `http://localhost:<port>`.
Almost every screen is behind the Firebase login, and the dev server talks to the real Firebase project:
agents must not sign in or create accounts. Without signing in you can check the login screen,
and you can check the rest by reading the code.

## Validation

There are no tests, linter or build. Before you finish, run a syntax check on every JS file you changed:

```bash
node --check app.js
node --check firebase-config.js
```

Also confirm the page loads with no errors in the browser console.

## Conventions

- Plain JavaScript (ES modules), no frameworks, no bundler. Don't add npm dependencies or build tooling.
- Match the code around your change: 4-space indentation, Italian UI text and comments.
- Keep `README.md` up to date when you change features or setup.
- Anything that touches auth (`firebase-config.js`, login flow, `allowedEmails`) or hosting/deploy is a
  human decision: the factory approver escalates it.
