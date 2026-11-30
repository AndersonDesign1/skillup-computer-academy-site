# Product requirements: SkillUp Computer Academy website

## Product summary

Build a public, mobile-friendly website for SkillUp Computer Academy in Uselu, Benin City. The site must help parents and young people understand the available courses and take the next step by submitting an enquiry through the group's shared form.

The individual capstone also includes a Chatbase assistant, four AI-generated images with saved prompts, and one working n8n node assigned by the group. The group owns the complete n8n workflow, shared form, and admin dashboard.

## Problem

SkillUp receives about 40 enquiries a week, with more after WAEC, but many parents and young people do not come in to register. They want information about courses, weekend classes, and certificates. The website should answer routine questions and make the enquiry step clear.

These business details come from Card 45 and must be confirmed with the client actor before publication. In particular, the card says customers want certificates. It does not confirm the exact certificate, accreditation, current class times, or availability.

## Intended users

- Parents looking for computer, design, or coding courses for their children.
- Young people looking for training after school or WAEC.
- SkillUp staff who need enquiries routed through the group's shared process.

## Goals and success measures

- A visitor can identify the business, its location, and the courses it offers from the first page view.
- A visitor can find approved class, certificate, and registration information without relying on the chatbot.
- Every Register or Enquire button opens the group's production form.
- The Chatbase assistant answers routine questions from client-approved information and never promises employment.
- The site works on phones and is available at a live Netlify URL.
- The student submits the individual capstone evidence listed in the course brief.

## Scope

### In scope

- One public website for SkillUp Computer Academy.
- Course descriptions, class times, certificate details, registration instructions, location, and approved contact information.
- Four consistent AI-generated images: one hero image and three course or service images.
- A Chatbase assistant trained on a 5 to 8 question client-approved FAQ.
- Links from all registration calls to action to the group's shared enquiry form.
- One working n8n node assigned to the student as part of the group idea.
- A public GitHub repository and Netlify deployment.
- Screenshots and other individual capstone hand-in evidence stored in the local, git-ignored submission folder.

### Out of scope

- The complete group n8n workflow, which the group assembles.
- The group admin dashboard.
- A separate SkillUp registration database or custom enquiry form.
- User accounts, authentication, staff login, or an admin area.
- Online payment, guaranteed admission, course completion guarantees, or job placement promises.
- A multi-business website or shared group website.
- Provisioning Neon Postgres or Better Auth for this version.

## Product requirements

Each requirement has an ID. The phase checklist in [phase.md](phase.md) maps each requirement to a build phase and its acceptance check.

### Functional requirements

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-01 | Identify the business and its problem. | The page names SkillUp Computer Academy, identifies Uselu, Benin City, and explains what the centre teaches in one clear line. |
| FR-02 | Explain the available courses. | The page lists each client-approved course with a plain description. It includes basic computer, graphic design, and coding for kids only if the client confirms they are current offerings. |
| FR-03 | Explain classes and weekend availability. | The page shows client-approved class times. It may note that weekend classes fill quickly, but it must not imply that a seat is available or confirmed. |
| FR-04 | Explain certificates accurately. | The page describes certificates only as the client confirms. It makes no accreditation claim unless the client approves that exact claim. |
| FR-05 | Route registration enquiries to the shared form. | Every Register or Enquire button opens the group's production form. The site makes clear that submitting the form is an enquiry, not a confirmed registration. |
| FR-06 | Provide location and contact details. | The page shows the approved Uselu location, directions, and contact methods. It does not publish personal details without approval. |
| FR-07 | Provide four consistent AI images and saved prompts. | The site uses at least one hero image and three course or service images. All four share an agreed style, and the local submission folder contains each final image and its prompt. The site does not present generated images as real SkillUp students, staff, or classes. |
| FR-08 | Answer common questions with Chatbase. | The embedded assistant uses a client-approved FAQ with 5 to 8 questions. It answers only with confirmed information, directs registration questions to the shared form, refers complaints and special learning needs to a person, and never promises a job after a course. |
| FR-09 | Present the site clearly on mobile. | At 360 px, 768 px, and 1280 px widths, the site has no horizontal overflow. Text, images, navigation, buttons, and the chat bubble remain readable and usable. |
| FR-10 | Deliver one working n8n node. | The student builds and tests the node assigned by the group, names it with their name, shares it with the workflow owner, and submits a screenshot showing it working without exposing credentials. |

### Quality and safety requirements

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-01 | Keep all business claims accurate and respect the never rule. | The client actor approves the one-page brief. Public copy and chatbot answers match approved facts. Neither the website nor the assistant promises that a course leads to a job. |
| NFR-02 | Support accessible use on common devices. | A visitor can use the site by keyboard, see visible focus, read text that meets WCAG 2.2 AA contrast, follow a logical heading order, and understand image alternatives and link labels. |
| NFR-03 | Minimize data collection. | The site does not create its own account system, store enquiry records, or ask for sensitive information in chat. Enquiries go to the group's shared form. |
| NFR-04 | Keep the site available at a public URL. | Netlify builds the app from the public GitHub repository, deploys main to production, creates deploy previews for pull requests, and provides a working production URL. |
| NFR-05 | Keep credentials and private data out of public artifacts. | The public repository and submitted screenshots contain no passwords, API keys, Telegram bot tokens, student codes, or unapproved client records. Use test data for workflow tests. |

## User journeys

### Find a course and enquire

1. A parent or student opens the website.
2. The visitor sees the business, location, and course summary.
3. The visitor reads the relevant course, class, and certificate details.
4. The visitor selects Register or Enquire.
5. The browser opens the group's shared production form.
6. The visitor submits an enquiry. SkillUp confirms any place or registration details separately.

### Ask a routine question

1. A visitor opens the Chatbase bubble.
2. The visitor asks about courses, class times, certificates, or registration.
3. The assistant answers from the approved FAQ.
4. The assistant sends registration questions to the shared enquiry form.
5. The assistant refers complaints and special learning needs to a person.
6. If a visitor asks whether a course guarantees a job, the assistant does not promise a job and directs the visitor to speak with SkillUp.

## Content and client approval

The client actor must approve a one-page brief before public claims are finalized. The brief must cover the business and owner, problem, weekly enquiry count and handling time, never rule, 5 to 8 frequent customer questions, and planned website and chatbot content.

Card 45 provides the starting facts:

- About 40 enquiries a week, with more after WAEC.
- Popular courses include basic computer, graphic design, and coding for kids.
- Weekend classes fill first.
- Customers want certificates at the end.
- Complaints and students with special learning needs require a person.
- Never promise a job after a course.

Confirm course availability, current class times, certificate details, and any contact information with the client actor.

## Technical approach

- Framework: TanStack Start with React and TypeScript.
- Source control: a dedicated public GitHub repository named skillup-computer-academy-site.
- Hosting: Netlify, connected to the GitHub repository using the current official TanStack Start Netlify integration.
- Chatbot: Chatbase embed with the approved FAQ and never-rule instructions.
- Enquiry flow: Register and Enquire links open the production URL of the group's shared n8n form.
- Automation contribution: one student-owned n8n node, assigned by the group.
- Authentication and data: no auth or app-owned database in this version. Do not provision Neon Postgres or Better Auth. Do not repurpose the capstone-business-picker Neon project.

The shared form URL and the student's assigned n8n node are external dependencies. The site cannot pass final acceptance until the group provides the production form URL. The n8n requirement cannot pass until the group selects its idea and assigns a node job.

## Risks and responses

| Risk | Response |
| --- | --- |
| The client has not confirmed a course, schedule, certificate, or contact claim. | Leave the claim out until the client actor confirms it. |
| The group has not published its production form URL. | Keep a clearly marked development placeholder. Do not mark FR-05 complete or publish a final CTA until the production URL works. |
| Chatbase invents a fact or violates the never rule. | Limit its source to approved FAQ content, tighten its instructions, and repeat the affected test. |
| A generated image could be mistaken for real student photography. | Use generated images that do not claim to depict actual SkillUp students, staff, or classes. Save the prompts. |
| A public repository or screenshot exposes a secret. | Use test data, keep credentials in provider settings, and inspect public artifacts before sharing them. |

## Capstone evidence

Submit these individual items:

- Client brief with the client's approval.
- Live website link.
- Four AI images and their prompts.
- Chatbot FAQ and instructions.
- Screenshots of five chatbot tests.
- Screenshot of your working n8n node.



