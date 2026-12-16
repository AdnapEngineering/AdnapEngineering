### Hi, I'm Justin 👋

I'm a full-stack engineer who likes working on growth: signup, onboarding, activation, and the experiments that show whether a change helped. Before I joined BILL's engineering team I ran customer support operations at Invoice2go, so I've seen firsthand where users get stuck. For four years at BILL I shipped fintech SaaS in React and TypeScript, with backend work in its Java, GraphQL and DynamoDB services.

**Stack:** TypeScript · React · Angular · GraphQL · Java · Node · Python · PostgreSQL · DynamoDB · AWS · Jest · Playwright<br>
**Growth tooling:** LaunchDarkly · Mixpanel · Segment · Datadog RUM

### Projects

[**fendr**](https://github.com/AdnapEngineering/fendr) ([live site](https://fendr.adnapengineering.workers.dev/)): a mobile-first web app where you swipe on real cars to find your kind of car. The deck adapts as you like and pass, and after 12 to 20 swipes it names the body styles you like, suggests cars with a reason for each, and lists every other model that fits, out of 457 sold new in the US since 2016. The scoring is plain, explainable code with no AI, and tests run it on simulated people: the top style has to be right for at least 95% of them, and at most 10% of those who swipe at random may get a result. It installs as an app, works offline, and needs no account: swipes stay on the device. React 19, TypeScript, Vite, Tailwind, Playwright in Chromium and WebKit with axe accessibility checks, deployed to Cloudflare on every merge.

[**job-search-pipeline**](https://github.com/AdnapEngineering/job-search-pipeline): I built my own job search as a funnel. Each run streams about 1.3 million postings from company ATS boards, plus Indeed, Glassdoor, Remote OK, Jobicy, Himalayas, We Work Remotely, HN "Who is hiring?" and the career sites of companies you choose to watch. It filters on location, title, pay and experience, fetches each full description (through the ATS's JSON API where there is one), applies drop rules and a keyword score, then has an AI command-line tool (Claude Code, Codex or agy) grade the best against a 12-point rubric. A top evidence grade needs a word-for-word quote from the posting, which Python checks, and Python, not the model, computes the final match and verdict. Matches land in an HTML digest, Notion, Obsidian or a text file, with an ntfy push. Guided setup writes every career-specific rule to `config.json`, so it works for any field. Python, uv, cron, idempotent re-runs.

[**astro-baby-item-recalls**](https://github.com/AdnapEngineering/astro-baby-item-recalls) ([live site](https://adnapengineering.github.io/astro-baby-item-recalls/)): a small public-service site built with [Astro](https://astro.build) that puts children's product recalls in one searchable list: every U.S. Consumer Product Safety Commission (CPSC) recall that matches a children's-product keyword, plus NHTSA car seat recalls from 2021 on, which never appear in CPSC data. Browse by product type or hazard, or search with typo tolerance and product-type, hazard and remedy filters that live in the URL; each recall page leads with what to do. A daily GitHub Actions job pulls the CPSC API and NHTSA's recalls file into Turso and rebuilds the static site, retrying the CPSC API's fake "200 OK" outages so a bad fetch never publishes half the data. Astro, React, TypeScript, Drizzle, Zod, Playwright + axe accessibility checks (WCAG 2.2 AA).

[**resume-tailor**](https://github.com/AdnapEngineering/resume-tailor): an agent skill for Claude Code, Codex and Antigravity that tailors a resume to a job posting without overclaiming, for any career. Setup reads the resume you have (Word, PDF, Markdown or LaTeX), and every claim traces to an evidence bank with attribution ceilings; a requirement the bank can't back becomes a question or a recorded gap, never a new bullet. A Python gate compiles the LaTeX PDF and checks page count, the ATS text layer, keywords, metric survival and scope before a variant ships, and a second script reads the Greenhouse, Lever or Ashby application form to flag a cover letter field or written questions. Worked example, tests and CI included.

[**expo-taskflow**](https://github.com/AdnapEngineering/expo-taskflow): a small Expo (React Native) task app for iOS, Android and web, with Expo Router, expo-sqlite on native and localStorage on web, swipe gestures and light/dark theming.

### Elsewhere

I'm open to **senior full-stack** roles, especially on **growth and product** teams, US-remote.

[LinkedIn](https://www.linkedin.com/in/justin-karcher/)
