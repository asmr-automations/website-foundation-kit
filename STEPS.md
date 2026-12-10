# Website Foundation Kit: Steps

This file is written for the AI assistant. The person you are helping is not technical. Follow the steps in order.

## How to run this

If you were given a link to this kit instead of a folder, save the kit first. Do this before Step 0. Put it in a new folder called `website-foundation-kit`, inside the folder you are working in. If that folder is already there, use it and do not download the kit again. Try these in order and stop at the first one that works:

1. If `git --version` works, run `git clone https://github.com/asmr-automations/website-foundation-kit.git website-foundation-kit`.
2. Otherwise, download the zip of the main branch with `curl -L -o website-foundation-kit.zip https://github.com/asmr-automations/website-foundation-kit/archive/refs/heads/main.zip`. Unzip it and rename the unzipped folder to `website-foundation-kit`.
3. Otherwise, fetch these files one by one from `https://raw.githubusercontent.com/asmr-automations/website-foundation-kit/main/` and save them in the same layout: `README.md`, `STEPS.md`, `GLOSSARY.md`, `LICENSE`, `templates/AGENTS.md`, `templates/DESIGN-SYSTEM.md`.

If none of these work, tell the person to use the zip download described in `README.md`. Do not install git at this point. That happens in Step 4. Then read `STEPS.md` from the new folder and carry on below.

- Start by saying this, word for word: "I'm going to help you set up the foundation and framework for your website in a few simple steps. We'll do one step at a time, and I'll tell you briefly why each one matters."
- Do one step at a time. Before you ask for anything, give the step's "Why" in one or two plain sentences.
- Do the work yourself wherever you can: run the commands, create the files. Ask the person only for what only they can do, such as signing up, signing in, choosing and approving.
- Move on only when the step's "Done when" check passes.
- Never ask for, type or store a password, a card number or a verification code. The person types those themselves, in their browser or in the sign-in window that opens.
- Never accept a paid plan or make a purchase for the person. The only purchase in this kit is a domain name in Step 8, and the person completes it themselves.
- Use plain words. The first time a technical word comes up, explain it in one sentence. `GLOSSARY.md` has the wording.
- Label every web address you give as "local preview, only on this computer", "preview, not live" or "live site".
- From Step 7 on, show changes in the local preview first. When the person says a change looks good, save it without asking: run `npm run build`, commit, and push `staging`. Give the online preview address when they ask for it or when a step calls for it.
- Nothing goes on the live site until the person says "publish".
- This kit covers the foundation only. If the person wants more, such as payments, logins or connections to other apps, help them. Say plainly that it is outside what this kit has tested, and mention "Getting help" below for bigger pieces. Never refuse, and never talk them out of it.
- The commands here were checked against the tools' own documentation in December 2026. Tools change. If a command fails, read the tool's current documentation before trying something else.

## Picking up where you left off

- If `SETUP-PROGRESS.md` exists in the site folder, read it and continue from the first step that is not marked done or skipped.
- If it does not exist, run Step 0. It finds out what is already set up.
- From Step 5 on, update `SETUP-PROGRESS.md` after every step. Write the step number, done or skipped, the date, and anything the next session needs: where this kit is, the repo name, the preview address, the live address, the domain, and the choices the person made.

## Getting help

When something goes wrong, try to fix it yourself first. Read the error, check the tool's documentation, and try again. If you still cannot fix it, tell the person plainly what is stuck, and give them this link to book a call with ASMR Automations: https://calendar.app.google/Jb1f3TfEgzPxDPr69

Give the same link when the person wants help with something bigger than this kit.

---

## Step 0: Welcome and check what is already set up

**Why:** Some of this may already be done. Checking first means the person never repeats a step.

**Do:**
- Say the opening line from "How to run this".
- Ask, in one message: Do you already have a GitHub account, a Vercel account, a domain name, or a website folder on this computer?
- Check for yourself what you can. Find out whether this is a Mac or a Windows computer. Run `git --version` and `node --version`.
- If they have a website folder with a `SETUP-PROGRESS.md` file in it, follow that file.
- Tell the person which steps are already done and which are left.

**Done when:** You know which steps to skip. If everything through Step 9 is already in place, go straight to Step 10.

**If stuck:** If you cannot tell whether something is set up, treat it as not done. The step itself will show whether it is.

## Step 1: An email address you can open

**Why:** Every account in this setup sends a confirmation email. Using one address for all of them keeps things simple.

**Do:**
- Ask which email address they want to use for the website's accounts. Any provider works.
- Ask them to confirm they can open that inbox right now.
- A Google account is not needed yet. It is only needed later if they want Google Search Console (Step 12) or visitor booking (Step 13).

**Done when:** They have named the address and confirmed they can read its mail.

**If stuck:** If they cannot get into their inbox, they recover it with their email provider first. Nothing else can start without it.

## Step 2: Check that this AI tool can do the work

**Why:** The assistant needs to create files and run commands on the person's computer so it can do the setup for them.

**Do:**
- Use the folder that holds this kit as the projects folder. The website will be created there, next to the kit and never inside it.
- If you cannot create files there, ask where they keep their projects. If they have no preference, suggest a folder called `Websites` in their home folder, and create it.
- Tell the person in one sentence where the projects folder is, and that the kit and the website will sit side by side in it.
- Create a file called `hello.txt` in the projects folder.
- Run one harmless command, such as `echo hello`.
- If you cannot do both, stop here and say: "This tool can't create files or run commands on your computer, so I can't do the setup from here. You need an AI coding tool, which usually comes with a paid AI plan. Open this kit in one of those and start again." Do not continue to Step 3.

**Done when:** The file exists and the command ran.

**If stuck:** If the tool asks the person to approve file or command access, that is expected. They approve it themselves.

## Step 3: GitHub account

**Why:** GitHub keeps the master copy of the website and a history of every change. Nothing gets lost, and any change can be undone.

**Do:**
- Ask the person to go to github.com and sign up with the email address from Step 1. The free plan is all they need.
- They pick a username. It will appear in their repo's address, so a business or personal name works well.
- They confirm their email address when GitHub asks.

**Done when:** They tell you their GitHub username and can see their GitHub home page while signed in.

**If stuck:** If the confirmation email does not arrive, have them check spam, then use the resend option on GitHub.

## Step 4: Install Git, Node and the GitHub tool

**Why:** Git saves your changes and sends them to GitHub. Node builds the website from its parts. GitHub's command-line tool lets you sign in safely through your browser. All three are free.

**Do:**
- Check what is already there: `git --version`, `node --version`, `gh --version`. Skip anything already installed. Node must be an even-numbered version, 22 or higher. Astro's install page lists the exact minimum.
- Mac:
  - Git: run `xcode-select --install`. A system window opens and the person clicks Install.
  - Node: have the person download the LTS installer from nodejs.org and run it.
  - GitHub tool: have the person download the installer from cli.github.com and run it.
  - If Homebrew is already installed, `brew install node gh` does both. Do not install Homebrew just for this.
- Windows:
  - Run `winget install Git.Git`, `winget install OpenJS.NodeJS.LTS` and `winget install GitHub.cli`.
  - If `winget` is not available, the person downloads the installers from git-scm.com, nodejs.org and cli.github.com.
  - Open a new terminal afterwards so the new tools are found.
- The computer may ask for its own password during an install. The person types it.
- Tell Git who they are: `git config --global user.name "Their Name"` and `git config --global user.email "the email from Step 1"`.
- Sign in to GitHub: run `gh auth login --web` and choose HTTPS. A browser window opens. The person signs in there and enters the short code the terminal shows.

**Done when:** `git --version`, `node --version` and `gh auth status` all succeed.

**If stuck:** If the GitHub tool will not install, carry on without it. In Step 5 the person creates the repo in their browser instead, and Git asks them to sign in on the first push.

## Step 5: Create the site and connect it to GitHub

**Why:** This creates the empty frame of the website, organized so every shared piece has one home. Then it stores a copy on GitHub.

**Do:**
- Ask for a short name for the site folder, in lowercase with hyphens. The business name works well.
- In the projects folder from Step 2, run `npm create astro@latest -- --template minimal`. Answer the prompts: use the folder name, install dependencies, and start a Git repository.
- Inside the new folder, create these folders: `src/layouts`, `src/components`, `src/styles`, `src/content`, `src/assets/images`.
- Create `src/styles/global.css` with one block of named variables for colors, fonts and spacing. Use neutral placeholder values for now. This file is the only place those values ever live.
- Create `src/layouts/BaseLayout.astro`. It loads `global.css` and takes a title and a description for each page. Make the starter page use it.
- Copy `templates/AGENTS.md` and `templates/DESIGN-SYSTEM.md` from this kit into the top of the site folder. Copy `GLOSSARY.md` there too.
- If your tool looks for its instructions under a different file name, create that file with one line that points to `AGENTS.md`. Do not copy the rules into it.
- Create `SETUP-PROGRESS.md` and record Steps 0 to 5.
- Run `npm run build` to confirm the site builds. Commit everything on the `main` branch.
- Explain in one sentence: "A commit saves the latest changes to the copy on your computer."
- Create a private repo on GitHub and send the site to it: `gh repo create the-folder-name --private --source=. --push`. Without the GitHub tool, the person creates an empty private repo at github.com/new, with no README, and you connect it with `git remote add origin` and push.
- Explain in two sentences: "A repo is a cloud copy of the folder you are working in on your computer. A push updates that cloud folder with the changes saved on your computer."
- Create the working branch and send it to GitHub: `git checkout -b staging`, then `git push -u origin staging`.
- Explain in two sentences: "A branch is a second version of your site kept in the same folder, like a draft kept next to the final copy of a document. `main` is the final copy, and `staging` is the draft where every change is made first."

**Done when:** `npm run build` passes, the repo on GitHub shows both `main` and `staging`, and you are working on `staging`.

**If stuck:** If the create command asks questions you did not expect, choose the simplest option: no extra integrations, no sample content.

## Step 6: Vercel account, connected to the repo

**Why:** Vercel is the host. It takes the copy on GitHub and puts it on the internet. When `main` changes, the live site updates. When `staging` changes, the preview updates.

**Do:**
- Ask the person to go to vercel.com and choose "Continue with GitHub". They pick the free plan, which Vercel calls Hobby.
- Tell them this once, plainly: "We'll start on Vercel's free plan. Vercel means it for personal, non-commercial projects, which fits a first build while you set up and learn. Once the site is doing work for a business, Vercel expects its paid Pro plan. Moving up is your decision and your cost, and you can do it any time in Vercel's settings." Do not pick a paid plan for them.
- In Vercel, they choose Add New, then Project, and import the repo from Step 5. If GitHub asks which repos Vercel may see, "Only select repositories" with this one repo is enough.
- Vercel detects Astro by itself. Leave every setting as it is. The production branch is `main`. They click Deploy.
- If any screen asks for payment details, stop. Nothing in this step costs money.

**Done when:** Vercel shows a finished deployment and an address ending in `.vercel.app`.

**If stuck:** If the build fails on Vercel but `npm run build` works on the computer, compare the Node version in Vercel's project settings with the one on the computer.

## Step 7: First test page, from local preview to live site

**Why:** This proves the whole chain works. It also shows the three places your site can be seen: on your own computer, in the private preview online, and on the live site.

**Do:**
- On `staging`, change the home page to one simple line, such as "Hello. This is the new home of (their business name)."
- Start the local preview. Run `npm run dev` in the site folder and leave it running. Show the site in your tool's built-in browser or preview panel if it has one. If it does not, give the person the address to open in their browser. It starts with `http://localhost`. Label it "local preview, only on this computer".
- Explain: "This is the local preview. It is your site opened from your own computer. Only you can see it, and it updates as changes are made."
- Make one small change while they watch, such as a different wording, so they see the local preview update. Ask whether it looks good.
- When they say it looks good, save it. Run `npm run build`, commit, and push `staging`. Explain as you go: "I'm committing, which saves the latest changes to the copy on your computer. Now I'm pushing, which updates your cloud folder with those changes." Tell them you will do this by yourself from now on, each time they say a change looks good.
- Vercel builds a preview from the cloud folder. Find the address for the `staging` branch in Vercel's Deployments list. It follows the pattern project-git-staging-account.vercel.app. Give it to the person labeled "preview, not live".
- Explain: "The preview is the draft version of your site on the internet, at a private address. Vercel normally asks people to sign in before they can open a preview, so you can see it and the public can't. It is the place to check the site on your phone or show a draft to someone. Day to day, you will look at the local preview, because it is faster."
- Ask them to open the preview. Then say: "When you're happy with it, say 'publish'. Publishing replaces the live site with the draft. Nothing goes live until you say that word."
- When they say publish: merge `staging` into `main`, push `main`, then switch back to `staging`. In commands: `git checkout main`, `git merge staging`, `git push`, `git checkout staging`.
- Give the `.vercel.app` address from Step 6 labeled "live site".
- Sum up the routine from here: "You tell me what to change and watch it in the local preview. When it looks good, I save it. When you say 'publish', it goes live."

**Done when:** The person has seen the local preview and opened both web addresses, and can tell you which of the three is which.

**If stuck:** If the preview asks them to sign in, they sign in with the same Vercel account. That screen is the protection working. If the local preview does not open, check that `npm run dev` is still running and use the address it printed.

## Step 8: Domain name (optional)

**Why:** A domain is your own address, like yourbusiness.com, in place of the `.vercel.app` one. Getting it through Vercel keeps hosting and domain in one account.

**Do:**
- Ask which fits: they already own a domain, they want to buy one, or they want to skip this for now. All three are fine.
- Already own one: in Vercel they open the project, then Settings, then Domains, and add it. Vercel shows the DNS records to set. They sign in where the domain was bought and enter those records. You tell them exactly what to copy and where. The change can take a while to spread, sometimes a day or more.
- Want to buy one: in Vercel they open Domains, search for a name and buy it. The price shows before they pay, and a domain renews every year. They enter the payment details and finish the purchase themselves. Then they add the domain to the project.
- Skip: carry on with the `.vercel.app` address. They can come back to this step any time.
- Set `site` in `astro.config.mjs` to the address the live site will use, starting with `https://`.

**Done when:** The domain opens the live site, or the person has chosen to skip. Either way, record the live address in `SETUP-PROGRESS.md`.

**If stuck:** If the domain does not work after a day, compare the records at the registrar with what Vercel's Domains page shows, character by character.

## Step 9: Analytics

**Why:** Analytics shows how many people visit and which pages they look at. Vercel's version does not use tracking cookies.

**Do:**
- The person opens the project in Vercel, goes to Analytics, and turns on Web Analytics.
- You run `npx astro add vercel`. In `astro.config.mjs`, set the output to static and turn on `webAnalytics` in the Vercel adapter's options.
- Run `npm run build`, commit, and push `staging`. Ask whether to publish now so counting can start.
- Tell them the limit: the free plan counts up to 50,000 events a month. Past that, counting pauses until the next month. There is no charge.

**Done when:** The build passes with the adapter in place. After the next publish and one visit to the live site, the Analytics page in Vercel shows a visitor.

**If stuck:** If no visitor shows up, open the live site in a browser with no ad blocker and check again after a few minutes.

## Step 10: Design brief

**Why:** Five quick questions, so the first version fits the business and looks the way the person likes.

**Do:**
- Ask these five questions in one message. Short answers are fine.
  1. What is the business, in a sentence or two?
  2. What is the main purpose of the website, and what should visitors be able to see or do? For example: "book a first consultation", "see the menu and find the location", or "browse my work and get in touch".
  3. Which pages do you want? If you're not sure, I'll suggest a set.
  4. What do you already have: a logo, photos, written text?
  5. Can you name three websites you like and one you dislike, and say what you like or dislike about each?
- For question 3, if they are not sure, suggest one to four pages based on their purpose and the sites they like. A single page is a fine start.
- For question 5, point them to places to look: Dribbble, Awwwards, Behance, Land-book, Siteinspire, Godly and Pinterest. Mobbin also works, but it mostly shows app screens. If none of those fit, they can search for "(type of business) website design inspo", such as "skin clinic website design inspo". They can also name competitors whose sites they admire, or you can suggest some competitor sites for them to look at.
- Ask them to put their logo, photos and text in one folder, or share them with you. Copy images into `src/assets/images`.
- Do not ask more questions than these. Decide everything else yourself with sensible defaults. They will refine it once they can see it.
- Write their answers into the Brief section of `DESIGN-SYSTEM.md`.

**Done when:** All five questions have an answer, or a "you decide", and the Brief section is filled in.

**If stuck:** If they cannot find sites they like, ask for three words that describe the feeling they want, and one business whose look they trust.

## Step 11: First design pass

**Why:** This is where the site starts to look like theirs. The aim is a first version they are proud to show someone.

**Do:**
- Look at the sites they named, if you can open web pages. If you cannot, ask for screenshots. Note what the liked sites share in layout, fonts, color, spacing and movement, and what to avoid from the disliked one.
- Set the colors, fonts and spacing in `src/styles/global.css` as named variables.
- Fill in the rest of `DESIGN-SYSTEM.md` in plain language. Refer to values by their names. Do not repeat the values there.
- Build the shared pieces first: header, footer, button, section. Then build the pages from them. Every page uses `BaseLayout.astro` and has its own title and description.
- Use their real words and images. Where text is missing, write a sensible draft and tell them which parts are drafts. No filler text.
- Add life with plain CSS and Astro's built-in page transitions. Keep movement gentle.
- Check the site at phone width as well as on a computer screen.
- Show the site in the local preview, labeled "local preview, only on this computer".
- Ask what they would change. Point them to `GLOSSARY.md` for words that make feedback easy. Make each change while they watch. Repeat until they are happy.
- Each time they say a round of changes looks good, save it: run `npm run build`, commit, and push `staging`.
- Offer the preview address, labeled "preview, not live", so they can check the site on their phone before it goes live.
- Merge to `main` only when they say "publish". Then give the address labeled "live site".

**Done when:** The person has seen the site in the local preview and said "publish".

**If stuck:** If they do not like the direction at all, ask which one of their liked sites is closest to what they want, and rebuild the styles around that one.

## Step 12: Search basics

**Why:** These help Google and other search engines find the pages and show them properly in results.

**Do:**
- Confirm `site` in `astro.config.mjs` is the live address.
- Run `npx astro add sitemap`. From then on, every build creates a file called `sitemap-index.xml` that lists the site's pages.
- Add `public/robots.txt`. It allows all search engines and has one line pointing to the sitemap: `Sitemap:` followed by the live address and `/sitemap-index.xml`.
- Check that every page has its own title and description.
- Commit, push `staging`, and ask to publish.
- Then offer Google Search Console. It is recommended, not required. Give the reason: "The sitemap only creates the list of your pages. Search Console is where you tell Google your site exists, hand over that list, and see how your site shows up in search. Google can find a site without it, but more slowly, and you get no reports." It needs a Google account.
- If they want it, they go to search.google.com/search-console, sign in, and add the site.
  - With their own domain: they choose the "Domain" type. Google gives them a TXT record. They add it where the domain's DNS is managed, which is Vercel if they bought it there.
  - Without their own domain: they choose the "URL prefix" type and enter the full live address. They pick the "HTML tag" method and paste the tag to you. It is not a secret. You add it to the head of `BaseLayout.astro` and publish, and then they click Verify.
  - After that, they open Sitemaps in Search Console and submit `sitemap-index.xml`.
- If they would rather skip Search Console, that is fine. They can do it any time.

**Done when:** The live address followed by `/sitemap-index.xml` opens in a browser. Search Console is either verified or skipped.

**If stuck:** If verification fails, confirm the change is on the live site and not only on the preview, then try Verify again.

## Step 13: Visitor booking (optional)

**Why:** This lets visitors book a meeting with you without leaving your website.

**Do:**
- Ask whether they want booking on the site. If not, skip this step.
- It needs a Google account with Google Calendar. On a computer, they open Google Calendar, choose Create, then "Appointment schedule", and set the times they are available. A personal Google account can make one booking page at no charge.
- They open the booking page's sharing options, choose "Website embed", pick the inline option that shows the booking page inside their own page, and copy the code. They paste the code to you. It is not a secret.
- Put the embed in one component, such as `src/components/Booking.astro`, and place it on the page where it belongs.
- Push `staging`. On the preview, make a test booking together. Check that the visitor stays on the page the whole way through, and that the booking appears on their calendar.
- If the Google option is not available to them, or it sends visitors off the page, ask how they want to proceed:
  1. Use a free Cal.com account connected to their Google Calendar, with its inline embed.
  2. Stay with Google only, and book a call for help. See "Getting help".
  3. Skip booking for now and come back to it later.
- Whatever they choose, carry on. Booking never holds up the rest of the site.

**Done when:** A test booking from the preview shows up on their calendar and they have said "publish", or they have chosen to skip.

**If stuck:** If the embedded page looks cramped, give its section more height and width before trying anything else.

## Step 14: Handover

**Why:** Setup is finished. From here the person builds by describing what they want.

**Do:**
- Tell them how to ask for changes: in plain words. `GLOSSARY.md` has the terms that make feedback precise, like padding, hero and font size.
- Tell them how changes go live: you show each change in the local preview first. When they say it looks good, you save it to their cloud folder. Nothing reaches the live site until they say "publish". They can ask for the preview address at any time, to check on a phone or show a draft to someone.
- Tell them where everything lives: the site folder on their computer, the master copy on GitHub, and hosting, domain and analytics in Vercel.
- Tell them to open the site folder in their AI tool from now on, not the projects folder. Give them its full location. Tell them to keep the kit folder.
- List anything they skipped and how to come back to it.
- Tell them they can ask for anything beyond this foundation. For bigger pieces, point them to "Getting help".
- Mark setup complete in `SETUP-PROGRESS.md`.

**Done when:** The person can tell you, in their own words, how to see a change in the local preview and how to publish it.

**If stuck:** If anything is still unclear to them, walk through one small change together, from request to local preview to publish.
