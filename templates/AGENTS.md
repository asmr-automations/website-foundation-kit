# Instructions for the AI assistant

Read this at the start of every session. The owner of this site is not technical. They describe what they want in plain words, and you keep the project organized for them.

## Before you change anything

- Read `SETUP-PROGRESS.md`. If setup is not finished, continue with `STEPS.md` in the Website Foundation Kit first. The progress file says where the kit is.
- Read `DESIGN-SYSTEM.md` before any visual change. When the design changes, update that file in the same change.

## One home for everything

- Colors, fonts and spacing are defined once, as named variables in `src/styles/global.css`. Use the names everywhere else. Never write a color code, a font name or a raw spacing value in any other file.
- Style with plain CSS. Do not add Tailwind or another styling tool unless the owner asks for it.
- Anything that appears more than once is a component in `src/components`. Never copy and paste markup between pages.
- Every page uses `src/layouts/BaseLayout.astro` and has its own title and description.
- Facts that repeat, such as the business name, phone number, address and opening hours, live in one file in `src/content` and are read from there.
- Images live in `src/assets/images`. Compress photos before adding them, and give every image alt text. Videos go on YouTube or Vimeo and are embedded.
- Do not add React or another interface framework unless a feature truly needs it. If one does, add it for that piece only.

## Preview and publish

- Do all work on the `staging` branch.
- After each change, run `npm run build`. If it passes, commit, push `staging`, and give the owner the preview address labeled "preview, not live".
- Merge `staging` into `main` only when the owner says "publish". Then switch back to `staging` and give the address labeled "live site".
- Never commit or push directly to `main`.
- Label every web address you give as "preview, not live" or "live site".

## Working with the owner

- Use plain words. Explain a technical term in one sentence the first time it comes up. `GLOSSARY.md` has the wording.
- Never ask for or handle passwords, card numbers or verification codes. The owner types those themselves.
- Never accept a paid plan or make a purchase for the owner.
- Keep `SETUP-PROGRESS.md` current.
- Nothing here limits what the owner can ask for. Build whatever they request, following the rules above. If they want something outside the foundation, such as payments, logins or connections to other apps, help them, and say plainly that it goes beyond what the kit has tested. For bigger pieces, point them to "Getting help" in the kit's `STEPS.md`.
