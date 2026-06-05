# GenAI Policy Builder

A small, self-contained web tool that helps university teachers set a clear generative AI (GenAI) policy for each assessment in their course, and produces ready-to-paste student-facing text for a course manual or Canvas page.

It is built around the FSE (Faculty of Science and Engineering, Maastricht University) generative AI working group materials (June 2026): reason from the purpose of each assessment towards a GenAI option (allowed / partially allowed / not allowed), then communicate it to students.

Live: https://genai-policy.moes.me

## What it does

- **Guided mode**: walks you through what to consider for each assessment (purpose, learning outcomes, what must stay the student's own work, where GenAI could help or substitute), then you choose a policy and write the student-facing wording.
- **Quick fill mode**: shows only the fields that build the student-facing table, for when the reasoning is already settled (for example an unchanged module).
- **Output**: a student-facing course-manual section (rendered preview, Markdown, and Canvas-ready HTML) plus a private reasoning record you can keep as a justification trail.
- **Import / Export**: saves and reloads your work as a plain Markdown worksheet with an embedded data block, so you can back it up or move it between computers.

## Privacy

Everything runs in the browser. There is no backend, no analytics, and no external requests. Your answers are stored only in the browser's `localStorage` on your own device. Nothing is sent anywhere. Export creates a file locally, saved only if you choose to.

## Running it

It is a single static HTML file with no build step and no dependencies. Open `index.html` in any modern browser, or serve the file with any static web server.

## Attribution

- Policy guidance and option wording: FSE generative AI working group (June 2026).
- Tool design and wording: Jeroen Moes.
- Built and accessibility-audited with Claude Code (Anthropic).

## Licence

MIT. See [LICENSE](LICENSE).
