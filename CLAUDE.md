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

## One project per chat (check this first)
- At the start of every chat, check that the request is about **this** project. If it is about a different project, or more than one repository is attached to the chat, stop before doing any work and tell Puneet: "This belongs in a new chat started on <repo>." The list of projects and repos is in `puneet132/projects-hub`.
- If the conversation drifts to another project partway through, stop and say the same thing. Do not carry on with the other project here.
- Name chats `<Project> – <task>`.
