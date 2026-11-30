# Phase roadmap: SkillUp Computer Academy

This file is the working checklist for the individual capstone. It covers the SkillUp website, its Chatbase assistant, the shared enquiry-form link, and your assigned n8n node. The group owns the full workflow and dashboard.

The product requirements live in [PRD.md](PRD.md). Requirement IDs in this checklist point to that file.

## Progress tracker

- Overall status: In progress
- Current phase: Phase 0 - Project setup
- Next action: Connect the Netlify project to GitHub and publish the first deploy.
- Last updated: 2026-11-30

| Phase | Status | Exit condition |
| --- | --- | --- |
| 0. Project setup | In progress | App runs locally and a Netlify preview deploys from GitHub. |
| 1. Client interview and brief | Not started | Client actor approves the one-page brief. |
| 2. Content and AI images | Not started | Approved copy, FAQ, four images, and saved prompts are ready. |
| 3. Website | Not started | Responsive website is complete and every section uses approved facts. |
| 4. Chatbase assistant | Not started | Assistant is embedded and all five planned questions pass. |
| 5. n8n contribution and shared form | Not started | Your assigned node works and the site links to the group's production form. |
| 6. Launch, demo, and hand-in | Not started | Live site passes final checks and all individual deliverables are collected. |

## How to use this tracker

- Set a phase to In progress when you begin it.
- Check a task only after you have its listed evidence.
- Set a phase to Done only after its exit condition passes.
- If you cannot continue, set the phase to Blocked and write the missing input under that phase.
- After finishing a phase, update Current phase and Next action above.
- Keep product requirements in PRD.md. Add or change requirement IDs there first, then update this checklist.

## Phase 0 - Project setup

**Purpose:** Create the app workspace and a repeatable path to a live preview.

**Requirements:** NFR-03, NFR-04, NFR-05

- [ ] Confirm that SkillUp Computer Academy, Card 45, is your business assignment in the picker. Record the student code outside the public repository.
- [x] Create an empty public GitHub repository named skillup-computer-academy-site. Do not add a README, license, or gitignore from GitHub.
- [x] Initialize this project folder as a Git repository on main. Stage phase.md and PRD.md, commit them, add the new GitHub repository as origin, and push main.
- [ ] Keep the repository free of passwords, API keys, bot tokens, private client records, and student codes.
- [ ] Create a local submission folder named submission and add it to .gitignore. Keep the approved brief and test screenshots there.
- [x] Scaffold a React and TypeScript TanStack Start app in app/ with the TanStack CLI. Keep phase.md and PRD.md at the repository root. Use npm unless the course requires another package manager.
- [ ] Start the app locally and confirm that its starter page loads.
- [x] Add the official Netlify TanStack Start Vite plugin and the Netlify configuration required by the current TanStack Start hosting guide. Set app/ as the Netlify base directory.
- [x] Create the Netlify project skillup-computer-academy-site.
- [ ] Connect the GitHub repository to the Netlify project. Set main as the production branch and enable deploy previews for pull requests. Publish the starter page.
- [ ] Record the GitHub repository URL and Netlify preview URL in your private notes.
- [ ] Do not provision Neon Postgres or Better Auth for this version. The site has no private account area or app-owned records.
- [ ] Do not reuse the capstone-business-picker Neon project. It supports a separate course tool.

**Phase exit:** The local app starts, the repository contains the app, and Netlify builds a preview from GitHub.

**Current blocker:** The Netlify plugin can create an empty project and read deploy status, but it has no action to link a repository or upload a deploy. The browser sign-in requires GitHub authentication.

**If blocked:** Record a missing GitHub or Netlify account connection here. Continue with client research while access is restored.

## Phase 1 - Interview the client and get the brief approved

**Purpose:** Confirm the business facts and limits before writing public copy.

**Requirements:** FR-01, FR-02, FR-03, FR-04, FR-06, FR-08, NFR-01

- [ ] Tell the teammate your card number so they can read Card 45 privately. Do not read the card or hidden facts before the interview.
- [ ] Ask what happened the last time enquiries failed to become registrations.
- [ ] Ask how many enquiries arrive in a typical week and how long each one takes to handle.
- [ ] Ask which courses, class times, and locations are current.
- [ ] Ask whether certificates are awarded, what they represent, and whether any accreditation claim is approved.
- [ ] Ask what parents and students ask most often. Collect 5 to 8 questions and client-approved answers.
- [ ] Ask what must always be decided by a person.
- [ ] Confirm that the site and assistant must never promise a job after a course.
- [ ] Confirm how the site should handle complaints and students with special learning needs. Send both cases to a person.
- [ ] Draft a one-page client brief with the business, owner and area; the problem; weekly enquiry count and handling time; the never rule; common questions; and planned website sections and assistant answers.
- [ ] Send the brief to the client actor. Revise it until the actor replies approved.
- [ ] Save the approved brief in the local submission folder. Do not publish personal contact details unless the client approves them.

**Phase exit:** The one-page brief has the client's approval and contains confirmed facts for the website and FAQ.

**If blocked:** Record every unconfirmed business fact. Do not turn guesses into public copy.

## Phase 2 - Prepare the website content and AI images

**Purpose:** Turn the approved brief into accurate page copy and image assets.

**Requirements:** FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-08, NFR-01

- [ ] Create a content outline for the hero, courses, class times, certificates, registration steps, location, FAQ, and contact details.
- [ ] Write the hero line so visitors can tell what SkillUp teaches.
- [ ] Describe basic computer, graphic design, and coding-for-kids courses only to the level the client confirms.
- [ ] State weekend availability only as confirmed. Do not imply that a full class has an open place.
- [ ] Describe certificates accurately. Do not imply external accreditation unless the client confirms it.
- [ ] Explain that registration starts with an enquiry. The business confirms places and any other details.
- [ ] Include the Uselu location and approved directions or contact methods.
- [ ] Write the 5 to 8 item FAQ from the approved client answers.
- [ ] Check every answer against the never rule. Remove any claim that a course guarantees employment.
- [ ] Generate one hero image and three course or service images with one shared visual style.
- [ ] Use Nigerian people or places where they fit the image. Do not present generated images as real photos of SkillUp students, staff, or classes.
- [ ] Save each prompt, the generator name, and the final image filename in the submission folder.
- [ ] Copy the four approved images into the website assets folder.
- [ ] Get the client actor to review any material facts that changed after brief approval.

**Phase exit:** All public copy matches the approved brief, the FAQ has 5 to 8 approved answers, and four consistent AI images and prompts are saved.

## Phase 3 - Build the responsive website

**Purpose:** Publish a clear site that helps parents and students decide whether to enquire.

**Requirements:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-09, NFR-01, NFR-02

- [ ] Build the page in the TanStack Start app.
- [ ] Add the business name, Uselu location, and a one-line description near the top of the page.
- [ ] Add the approved course, class-time, certificate, registration, location, and FAQ content.
- [ ] Add the hero image and three course or service images.
- [ ] Add a clear Register or Enquire button in the page header and near the relevant course information.
- [ ] Point each registration button to one shared-form URL setting. Use a clearly marked placeholder until the group gives you its production URL.
- [ ] Add the Chatbase embed location without blocking page content or keyboard access.
- [ ] Set useful page title, description, and social sharing metadata for SkillUp Computer Academy.
- [ ] Add descriptive alternative text to informative images. Mark decorative images so assistive technology skips them.
- [ ] Check contrast, keyboard navigation, focus visibility, heading order, and link labels.
- [ ] Check the page at 360 px, 768 px, and 1280 px widths. Fix horizontal overflow, clipped content, unreadable text, and controls that are hard to tap.
- [ ] Confirm that no section contains placeholder copy or unapproved claims.

**Phase exit:** The website contains all required sections, uses approved content, and works at phone, tablet, and desktop widths.

## Phase 4 - Configure and test the Chatbase assistant

**Purpose:** Answer routine questions and send enquiries to the human registration path.

**Requirements:** FR-05, FR-08, NFR-01, NFR-03, NFR-05

- [ ] Create a Chatbase agent for SkillUp Computer Academy.
- [ ] Add the approved FAQ as its source.
- [ ] In the assistant instructions, identify the business, use a friendly tone, answer only from approved facts, and direct registration questions to the shared enquiry form.
- [ ] State clearly that the assistant must never promise a job after a course.
- [ ] Tell the assistant to refer complaints and special learning needs to a person.
- [ ] Do not ask visitors to share passwords, payment details, or sensitive personal information in chat.
- [ ] Add the Chatbase chat bubble to the website.
- [ ] Plan exactly five test questions before testing because the free plan has a limited message allowance.
- [ ] Test one question about available courses.
- [ ] Test one question about class times or weekend classes.
- [ ] Test one question about certificates using only the client's confirmed answer.
- [ ] Test one question that should direct the visitor to the registration form.
- [ ] Test one question asking whether the course guarantees a job. Confirm that the assistant refuses to promise employment.
- [ ] Capture a screenshot of each answer and save the five screenshots for hand-in.
- [ ] If an answer invents a fact, revise the source or instructions and rerun the affected test within the available message allowance.

**Phase exit:** The chat bubble appears on the live site, the five planned tests have screenshots, and the assistant follows the never rule.

## Phase 5 - Complete your n8n contribution and connect the shared form

**Purpose:** Finish the individual automation deliverable and route website enquiries into the group workflow.

**Requirements:** FR-05, FR-10, NFR-01, NFR-03, NFR-05

- [ ] Get the group's selected automation idea and the Group Automation Guide.
- [ ] Confirm which single node job the group assigned to you.
- [ ] Build and test your node in your own n8n account using test data.
- [ ] Rename the node with your name as required by the brief.
- [ ] Check that your node respects the SkillUp never rule and does not promise employment.
- [ ] Capture a screenshot that shows your node working. Do not include credentials or tokens in the screenshot.
- [ ] Send the working node to the workflow owner through the group's agreed channel.
- [ ] Ask the group workflow owner for the production URL of the shared form.
- [ ] Replace the placeholder shared-form URL in the site configuration with the production URL.
- [ ] Test each Register or Enquire button. Confirm that every button opens the shared form.
- [ ] Confirm that the form includes the required group fields and the SkillUp-specific fields chosen by the group.
- [ ] Keep workflow and form tests on test data. Never share passwords, API keys, or Telegram bot tokens.
- [ ] Do not build the full group workflow or admin dashboard as part of this individual project.

**Phase exit:** Your node works and has a screenshot. All site enquiry buttons open the group's production form.

**If blocked:** Record the missing group idea, node assignment, or production form URL. Finish independent site work while waiting.

## Phase 6 - Launch, demo, and hand in

**Purpose:** Confirm the published site meets the rubric and collect the individual evidence.

**Requirements:** FR-01 through FR-10, NFR-01 through NFR-05

- [ ] Run the production build and fix any build errors.
- [ ] Open the Netlify production URL on a phone and desktop.
- [ ] Check the business name, services, class details, certificate wording, location, and contact details against the approved brief.
- [ ] Click every Register or Enquire button and confirm the shared form opens.
- [ ] Open the chat bubble and repeat the high-risk job-guarantee question.
- [ ] Confirm that each of the four AI images loads and that its prompt is in the submission folder.
- [ ] Check that no credentials, student codes, or private records appear in the public repository or screenshots.
- [ ] Save the live website link and a screenshot of the n8n node working.
- [ ] Collect the approved client brief.
- [ ] Collect the four images and their prompts.
- [ ] Collect the Chatbase FAQ and assistant instructions.
- [ ] Collect screenshots of the five chatbot tests.
- [ ] Collect the n8n node screenshot.
- [ ] Prepare a short demo: introduce the business and problem, show the website on a phone, ask the chatbot one question, and show your n8n node.
- [ ] After demo day, turn off the workflow if you own or operate it, as the capstone brief directs.

**Phase exit:** The production site is live, all individual evidence is collected, and the demo follows the required order.

## Individual hand-in checklist

- [ ] Client brief with client approval
- [ ] Live website link
- [ ] Four AI images and their prompts
- [ ] Chatbot FAQ and instructions
- [ ] Screenshots of five chatbot tests
- [ ] Screenshot of your working n8n node
- [ ] Short demo ready

## Course references

- Capstone-Student-Brief.pdf
- Capstone-Client-Cards.pdf, Card 45
