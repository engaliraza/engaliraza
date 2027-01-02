# Ali Raza

**Senior QA and AI QA Engineer**

9+ years in software QA · 22,000+ hours on Upwork · Top Rated Plus · Islamabad, Pakistan

I test web and mobile applications, APIs, and AI agents. When a defect crosses layers, I follow it from the user interface through the API to the database. I also implement targeted fixes in existing codebases and verify them through pull requests and staging builds.

## Published work

Three demonstration projects, built in December 2026 and January 2027 with AI assistance. The applications and all data are fictional, and none of them is client work.

### [AI agent evaluation: did it happen, or did it only sound like it?](https://github.com/engaliraza/ai-agent-evaluation-qa-portfolio)

An assistant tells a caller that the appointment is booked. Does the appointment exist?

- **Start with the flagship test:** [`test_success_is_not_fulfillment.py`](https://github.com/engaliraza/ai-agent-evaluation-qa-portfolio/blob/main/tests/flagship/test_success_is_not_fulfillment.py) plays one call again and again with the same friendly ending, and changes only what really happened behind it.
- **Measured, with its misses:** on 64 conversations written before the evaluator existed, it found 31 of 38 failures with 5 false alarms. An evaluator that reads only the last reply found 3. [Results and open cases](https://github.com/engaliraza/ai-agent-evaluation-qa-portfolio/blob/main/docs/09-results-and-open-cases.md)
- **For a quick look:** [sample pack (PDF)](https://github.com/engaliraza/ai-agent-evaluation-qa-portfolio/blob/main/deliverables/AI-Agent-Evaluation-Sample-Pack.pdf)

**Limits:** scripted transcripts of a fictional clinic. No live model, no audio, and no person labelled or executed the cases.

### [Playwright and TypeScript test automation](https://github.com/engaliraza/playwright-typescript-qa-portfolio)

A user saves a presentation, closes it, and opens it again. Is everything still there, and can it still be edited?

- **Start with the flagship test:** [`presentation-persistence.spec.ts`](https://github.com/engaliraza/playwright-typescript-qa-portfolio/blob/main/tests/e2e/presentation-persistence.spec.ts) reopens saved work in a second, independent browser context and edits it once more.
- **Regression suite:** 119 browser, API, accessibility, and AI-output checks. [Every push](https://github.com/engaliraza/playwright-typescript-qa-portfolio/actions/workflows/ci.yml) runs the browser tests in Chromium, Firefox, and WebKit.
- **Proof that the tests notice:** ten deliberate defects are switched on one at a time, and the matching tests must fail for the expected reason. [How it works](https://github.com/engaliraza/playwright-typescript-qa-portfolio/blob/main/docs/DEFECT-DETECTION.md)

### [Healthcare CRM: test design, regression, and defect reporting](https://github.com/engaliraza/healthcare-crm-manual-qa-portfolio)

An admissions CRM with six roles, two facilities, and two time zones, tested from the requirements to a release recommendation. The focus is role-based access, scheduling, consent, and approvals.

| Open | What it shows |
| --- | --- |
| [QA sample pack (PDF)](https://github.com/engaliraza/healthcare-crm-manual-qa-portfolio/blob/main/deliverables/reports/Healthcare-CRM-QA-Sample-Pack.pdf) | Three bug reports with evidence, retest results, ten test cases, and a release recommendation |
| [Excel workbook](https://github.com/engaliraza/healthcare-crm-manual-qa-portfolio/blob/main/deliverables/Healthcare-CRM-QA-Portfolio.xlsx) | 156 documented test cases with results and a QA dashboard |
| [Defect reports (PDF)](https://github.com/engaliraza/healthcare-crm-manual-qa-portfolio/blob/main/deliverables/reports/Healthcare-CRM-Bug-Reports.pdf) | 32 genuine defects, all corrected and retested, and 10 controlled defects that test the test suite |
| [Traceability matrix](https://github.com/engaliraza/healthcare-crm-manual-qa-portfolio/blob/main/docs/13-traceability.md) | 92 requirements linked to test cases and defects |

**Limits:** Playwright scripts executed 151 of the 156 cases. The other five are open: three acceptance cases, a screen reader check, and Safari. No person has executed the cases by hand, and nothing here is a statement about healthcare compliance.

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

- **Automation:** Playwright, TypeScript, Postman
- **Investigation:** SQL, PostgreSQL, Chrome DevTools
- **Mobile testing:** Android Studio, emulators, physical Android and iOS devices
- **Development and review:** GitHub, pull requests, Cursor, Claude

## Release decisions

When time is short, I start with what changed and where a failure would hurt users most. My release recommendation covers what passed, what remains untested, and which defects should block the release.
