# Fourteen (calorie counter)

Read `README.md` for what this project is and how it works, and `docs/PROJECT.md` for links, deploy and secrets.

## Commands
- Run: `npm start` (http://localhost:5173)
- Check before committing: `npm test`

## Rules
- The whole app is `index.html`; keep it framework-free with no build step.
- User data lives only in browser `localStorage`; don't add accounts or a database without asking.
- Gemini is called only from `api/generate-plan.js`; never expose `GEMINI_API_KEY` to the browser.
- Run `npm test` before committing. Record user-visible changes in `docs/CHANGELOG.md`.
- No need to bump a version in `sw.js` after editing `index.html`.

## Scope
This repository is only for Fourteen (calorie counter). Work on other projects belongs in their own repos and chats.
