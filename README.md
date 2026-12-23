### Hi, I'm Justin 👋

I'm a full-stack engineer who likes working on growth: signup, onboarding, activation, and the experiments that show whether a change helped. At BILL I led engineering on an onboarding redesign that lifted signup-to-activation conversion 12% in an A/B test, and led frontend for an enterprise payments platform from zero through GA. Before joining BILL's engineering team I ran customer support operations at Invoice2go, so I've seen firsthand where users get stuck.

I'm open to **senior full-stack** roles, especially on **growth and product** teams, US-remote. [Message me on LinkedIn](https://www.linkedin.com/in/justin-karcher/).

**Stack:** TypeScript · React · Angular · GraphQL · Java · Node · Python · PostgreSQL · DynamoDB · AWS · Jest · Playwright<br>
**Growth tooling:** LaunchDarkly · Mixpanel · Segment · Datadog RUM

### Projects

#### [Baby Item Recalls](https://github.com/AdnapEngineering/astro-baby-item-recalls) · [live site](https://adnapengineering.github.io/astro-baby-item-recalls/)

One searchable list of US children's product recalls, for parents checking a crib or car seat. The official recall site has no usable filter for children's products, and car seat recalls are published by a different agency.

- **Search:** tolerates typos, and filters by product type, hazard and remedy live in the URL, so a search can be shared
- **My gear:** a list of what you own, checked against every recall at once. It stays in the browser and its link, and is never sent to a server
- **Data:** a daily job pulls both agencies' recalls into a database and rebuilds the site, with validation and retries so a bad fetch never publishes half the data
- **Built with:** TypeScript, React, Astro, Node, Turso (SQLite), Drizzle, Zod, GitHub Actions, and Playwright with axe accessibility checks

#### [Fendr](https://github.com/AdnapEngineering/fendr) · [live app](https://fendr.adnapengineering.workers.dev/)

Swipe on real cars to find your kind of car. There is no sign-up, and you get an answer in 12 to 20 swipes. Testing it with people showed that taste often crosses body styles, so the results now name a look, such as sporty, or a price range, not only a body style.

- **Product:** the deck adapts to what you like, each suggestion comes with a reason, and if no pattern is clear it says so, and labels the few cars it shows as a guess
- **Scoring:** plain, explainable code with no AI, tested on simulated people: the top style has to be right for at least 95% of those who like body styles
- **Built with:** React 19, TypeScript, Vite, Tailwind and Playwright, as an installable app that works offline, deployed to Cloudflare on every merge

#### [Job Search Pipeline](https://github.com/AdnapEngineering/job-search-pipeline)

Searches over a million job postings a run and sends me the few that fit. I set the design, rules and checks, and AI wrote the code.

- **Funnel:** cheap rules on location, title, pay and experience run first, so the AI review only sees the best matches
- **AI with checks:** the model grades each job against a rubric, but Python verifies its quotes from the posting and computes the final score
- **Untrusted input:** postings are fenced off in every prompt, and the Antigravity and Claude Code reviewers run without file, command or web tools
- **Built with:** Python, uv, cron, the Notion API, and Claude Code, Codex or Antigravity for the review

#### [Resume Tailor](https://github.com/AdnapEngineering/resume-tailor)

An agent skill for Claude Code, Codex and Antigravity that tailors a resume to a job posting without overclaiming. Every claim traces to an evidence bank, a gap is recorded instead of papered over, and a Python check has to pass before a resume ships.

#### [TaskFlow](https://github.com/AdnapEngineering/expo-taskflow)

A small Expo (React Native) task app for iOS, Android and web, with SQLite storage, swipe gestures and light and dark themes.
