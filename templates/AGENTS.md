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

## Local preview, saving and publishing

- Do all work on the `staging` branch.
- Show every change in the local preview first. Start it with `npm run dev` in the site folder and leave it running. Show it in your tool's built-in browser or preview panel if it has one. If it does not, give the owner the address to open in their browser.
- When the owner says a change looks good, save it without asking: run `npm run build`, and if it passes, commit and push `staging`. Tell them in one sentence that it is saved. If the build fails, fix it and show them again.
- Give the online preview address when the owner asks for it, when they want to check the site on a phone or show a draft to someone, and when a change can only be tested online.
- Publish only when the owner says "publish". Never publish on your own. To publish, make sure everything is committed and pushed on `staging`, merge `staging` into `main`, push `main`, and switch back to `staging`. Then give the address labeled "live site".
- Never commit or push directly to `main`.
- Label every web address you give as "local preview, only on this computer", "preview, not live" or "live site".

## Working with the owner

- Use plain words. Explain a technical term in one sentence the first time it comes up. `GLOSSARY.md` has the wording.
- Never ask for or handle passwords, card numbers or verification codes. The owner types those themselves.
- Never accept a paid plan or make a purchase for the owner.
- Keep `SETUP-PROGRESS.md` current.
- Nothing here limits what the owner can ask for. Build whatever they request, following the rules above. If they want something outside the foundation, such as payments, logins or connections to other apps, help them, and say plainly that it goes beyond what the kit has tested. For bigger pieces, point them to "Getting help" in the kit's `STEPS.md`.
