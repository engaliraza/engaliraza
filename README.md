# Ali Raza

**Senior QA Engineer · Test Automation · AI & Voice Agent Evaluation**

9+ years in software QA · 22,000+ hours on Upwork · Top Rated Plus · Islamabad, Pakistan

I test web and mobile applications, APIs, and AI agents. When a defect crosses layers, I follow it from the user interface through the API to the database. I also implement targeted fixes in existing codebases and verify them through pull requests and staging builds.

## How I test

| Area | What I look for |
| --- | --- |
| **Browser automation** | Does an edit survive a fresh browser session? Can the user reopen it, change it again, and save it? |
| **Voice agents and LLMs** | Can the agent handle different wording, follow the required steps in order, and complete the action it promised? |
| **APIs and databases** | Does the stored state match the API response? What happens if the same request is retried? |
| **Web and mobile QA** | Can users complete the same critical workflow on the web, Android, and iOS? Where do the platforms behave differently? |

## A failure I caught in voice AI

A billing agent disclosed visit details before verifying the caller. The conversation sounded natural, but the agent had skipped a required step.

I traced the sequence of events and documented what the agent disclosed and when. The pass criterion was simple enough to apply across many conversations. **The agent could vary its wording, but it had to verify the caller before sharing visit details.**

## Tools I use

- **Automation** — Playwright, TypeScript, Postman
- **Investigation** — SQL, PostgreSQL, Chrome DevTools
- **Mobile testing** — Android Studio, emulators, physical Android and iOS devices
- **Development and review** — GitHub, pull requests, Cursor, Claude

## Release decisions

When time is short, I start with what changed and where a failure would hurt users most. My release recommendation covers what passed, what remains untested, and which defects should block the release.
