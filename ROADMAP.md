# PrivTrade building roadmap

Date: 29 December 2026
Target submit: 14 January 2027, with 15 January 2027 as spare time
Method: the user 12 phase hackathon methodology

## Idea in easy words

Main product: trade memecoins and other BNB tokens in private with Hinkal.

Helper feature: Top 10 list of BNB tokens people are buying most, for 5m, 1h, 6h and 24h.

## How we work

User: explains the idea, makes product decisions, reviews research, approves direction, architecture and tasks, tests the app, makes final decisions. Codes on the laptop in the terminal with OpenCode.

Muse: challenges the idea, researches and shows evidence, writes the product plan, explains and documents the technical design, guides one scoped task at a time, diagnoses errors, maintains docs and this roadmap.

Rules:
1. No rush from idea to code.
2. No next major phase without findings presented and user approval.
3. Facts, assumptions and recommendations must be labelled as different things.
4. One task at a time: Understand, Inspect, Plan, Review, Approve, Implement, Test, Verify.
5. Honest status labels only: not implemented; implemented but not tested; tested but partially working; fully implemented and verified.
6. Easy words. The user must understand what we are building, not only copy commands.
7. No seed phrase or private key in chat, OpenCode, code or GitHub.
8. No real money move without user approval in their wallet, tiny amount first.
9. No public step without a clear yes: push, deploy, post, submit.

## Current status at a glance

Setup: fully implemented and verified. Laptop folder C:\Users\DELL\privtrade, Node.js v24.21.0, npm 11.19.0, git 2.55.0, OpenCode 1.19.6, empty public repo https://github.com/samtraileblazer/privtrade, HackQuest Hinkal track selected.

Phase 1 Understand the hackathon: tested but partially working, approved by the user on 29 December 2026. Official facts checked live and written in phase-1-understand-the-hackathon.md. Hinkal judging weights and some rules are not shown on the official page.
Phase 2 Understand the idea: tested but partially working, approved by the user on 29 December 2026. Main user is active memecoin and token traders. Leaderboard kept as small helper feature. Assumptions still need research and proof.
Phase 3 Research problem and existing solutions: tested but partially working, approved by the user on 29 December 2026. Research written in phase-3-research-problem-and-existing-solutions.md. Direct user interviews not done.
Phase 4 Gap and differentiation: tested but partially working, approved by the user on 29 December 2026. Gap written in phase-4-gap-and-differentiation.md. Differentiation is focused flow and proof, not new privacy technology.
Phase 5 Define the product: implemented but not tested with the user, approved by the user on 29 December 2026. Product definition written in phase-5-define-the-product.md.
Phase 6 Define the MVP: implemented but not tested with the user, approved by the user on 29 December 2026. MVP is 4 main steps: shield, pick token, private buy, unshield. Leaderboard helper only.
Phase 7 Product design and UX: implemented but not tested with the user, approved by the user on 29 December 2026 after minimal text revision and platform research. Design in phase-7-design-research-and-revision.md. No laptop code yet.
Phase 8 Technical architecture: tested but partially working. Architecture and proof plan written in phase-8-technical-architecture.md on 29 December 2026 and presented for approval. Feasibility proof tests not run yet. No laptop code yet.
Phase 9 Development roadmap: this document. Approved by the user on 29 December 2026. Phase 1 check started the same day.
Phase 10 Incremental implementation: not implemented on the laptop. A draft prototype made by Muse earlier is not the product and is not proof.
Phase 11 Testing and validation: not implemented for the laptop build. No real wallet flow tested.
Phase 12 Demo and submission: not implemented.

## Phase 1: Understand the hackathon

Tasks:
1. Verify official rules, eligibility, deadline and submission items on HackQuest.
2. Verify Hinkal track judging weights.
3. Verify required technology and the mainnet end to end flow rule.
4. Check what organizers expect and what strong submissions look like.
5. Check other Hinkal track projects already submitted.

Depends on: nothing.
Expected outcome: one page of verified facts with sources.
Testing: every claim checked on the official page, deadline conflict resolved.
Completion criteria: user can say the rules, weights, deadline and hard rule in easy words, and approves Phase 1.

## Phase 2: Understand the idea

Tasks:
1. Write what exactly PrivTrade is and is not.
2. Problem, why it exists, who has it, how serious it is.
3. How people trade today and why that is not enough.
4. What happens if unsolved.
5. List every assumption that needs verification. Examples: users want private entry, Hinkal swap works for memecoins, Top 10 data is good enough, fees are acceptable.

Depends on: Phase 1 approval.
Expected outcome: problem statement and assumption list.
Testing: challenge each assumption, mark fact or assumption.
Completion criteria: user approves the problem statement and assumption list.

## Phase 3: Research the problem and existing solutions

Tasks:
1. Existing private trading tools on BNB Chain and other chains.
2. Hinkal own app and docs: what it already gives users.
3. Token discovery tools: DexScreener, GeckoTerminal, Four.meme, PancakeSwap and similar.
4. Open source projects, hackathon submissions, protocols and infrastructure.
5. Real user complaints and discussions about copy trading, wallet watching, front running and privacy.
6. Limits of each existing solution.

Depends on: Phase 2 approval.
Expected outcome: research table with sources, strengths, weaknesses and users.
Testing: no novelty claim from a quick search, each claim has a source.
Completion criteria: user reviews evidence and approves Phase 3.

## Phase 4: Identify the gap and differentiation

Tasks:
1. Compare existing solutions with PrivTrade.
2. What they do well, poorly and miss.
3. Name the gap in one sentence.
4. Test if differentiation is meaningful or only a feature.
5. Decide keep, improve, or reconsider the idea.

Depends on: Phase 3 approval.
Expected outcome: gap statement and differentiation, with honest weakness list.
Testing: try to prove the gap is false with existing products.
Completion criteria: user approves the gap and the decision to continue.

## Phase 5: Define the product

Tasks:
1. Product overview, problem statement, target audience, value proposition.
2. Core functionality and user journey.
3. How it works from the user side and behind the scenes.
4. Expected outcomes, differentiation, why Hinkal matters.
5. For each feature: user action, system action, user result.

Depends on: Phase 4 approval.
Expected outcome: product definition document in easy words.
Testing: a new person can understand the product from the document alone.
Completion criteria: user approves and freezes the product definition.

## Phase 6: Define the MVP

Tasks:
1. Must-have list. Draft: Top 10 list, pick token or paste address, connect wallet, shield, private buy, unshield, privacy explainer, error states.
2. Important but optional list.
3. Future list.
4. Unnecessary for demo list.
5. Cut anything that does not show the central value.

Depends on: Phase 5 approval.
Expected outcome: frozen MVP scope.
Testing: each must-have maps to the central value or a judging rule.
Completion criteria: user approves MVP scope. No new feature after this without a clear yes and a roadmap update.

## Phase 7: Product design and UX

Tasks:
1. User flow map.
2. Page structure and navigation. Draft: one main page.
3. Wireframe in easy form: list area, trade panel, privacy explainer.
4. Interactions: time filters, token pick, amount input, quote, confirm, cancel.
5. Loading, empty, error, success, wrong network and no balance states.

Depends on: Phase 6 approval.
Expected outcome: wireframe and state list the user can picture.
Testing: walk the full journey on paper, every action has an outcome.
Completion criteria: user approves the design before code.

## Phase 8: Technical architecture

Tasks:
1. Frontend, backend if any, database if any, APIs, wallet connection, Hinkal integration, data flow, security, deployment.
2. Stack choice based on needs, with reasons and trade-offs.
3. Feasibility proof for the riskiest part, Hinkal private buy on BNB Chain, in small tests before building around it.
4. Feasibility proof for Top 10 data quality and limits.
5. Fee, liquidity and token route risks.

Depends on: Phase 7 approval.
Expected outcome: architecture document and proof results with evidence.
Testing: small proof scripts or test pages, labelled with honest status. No money until the tiny real flow step with user approval.
Completion criteria: user approves architecture and proof results, or we change the plan.

## Phase 9: Development roadmap

Tasks:
1. Break implementation into small tasks in correct order.
2. Each task: objective, dependencies, files or components, expected result, testing, completion criteria.
3. Update this roadmap as tasks finish, with honest status labels.

Depends on: Phase 8 approval.
Expected outcome: task list ready for OpenCode, one task at a time.
Testing: no task depends on unfinished work.
Completion criteria: user approves the task order.

Draft task order for Phase 10, to be confirmed in Phase 9:
1. Project setup and app shell.
2. Top 10 data fetch and ranking, with estimated labels.
3. Top 10 list UI and time filters.
4. Token pick and paste address.
5. Wallet connect and BNB Chain switch.
6. Hinkal session and private balance read.
7. Shield flow.
8. Private buy quote.
9. Private buy execute with confirm step.
10. Unshield flow.
11. Privacy explainer and risk warnings.
12. Error, loading and empty states.
13. Polish and responsive check.

## Phase 10: Incremental implementation

Cycle for every task: Understand, Inspect, Plan, Review, Approve, Implement, Test, Verify.

Tasks: follow the Phase 9 task list in order, in the terminal with OpenCode on the user laptop. Muse gives one exact command or prompt at a time and checks the result.

Depends on: Phase 9 approval.
Expected outcome: working MVP, feature by feature, with local git commits after verified tasks.
Testing: run the app after each task, test that feature, fix errors before moving on.
Completion criteria: full user journey works in the app, each feature labelled with honest status.

## Phase 11: Testing and validation

Tasks:
1. Test each feature and the full journey from the user side.
2. Test data accuracy, wallet steps, Hinkal steps, error handling and security assumptions.
3. Tiny real mainnet flow with user wallet approval. Save transaction hashes and links.
4. Test wrong network, low balance, bad address, cancelled approval, illiquid token.
5. Fix, retest, update status labels.

Depends on: Phase 10.
Expected outcome: validation report with evidence.
Testing: real checks only, no claim without evidence.
Completion criteria: core flow fully implemented and verified, with mainnet proof.

## Phase 12: Demo and submission

Tasks:
1. Deploy live app and check link as a stranger.
2. Push code to GitHub with README: problem, solution, architecture, Hinkal use, differentiation, transaction proof, limits.
3. Pitch deck, demo video, X post in user voice.
4. HackQuest submission with all links.
5. Final check of every link and every claim.

Depends on: Phase 11.
Expected outcome: submitted project with saved submission proof.
Testing: open every link fresh, watch the video, read the README as a judge.
Completion criteria: submitted before deadline, claims match reality.

## Rough time plan

29 to 31 Dec: Phases 1 to 6 checked and approved together, Phase 7 design.
1 to 3 Jan: Phase 8 architecture and proof tests, Phase 9 task list.
4 to 9 Jan: Phase 10 build feature by feature.
10 to 11 Jan: Phase 11 testing and tiny real flow.
12 to 13 Jan: Phase 12 deploy, README, deck, video, X post.
14 Jan: submit. 15 Jan spare only.

Dates can move. Phase gates cannot be skipped.

## Next step

User reviews this building roadmap. If approved, we start Phase 1 properly: Muse presents verified hackathon facts with sources, user reviews and approves, then Phase 2. No code until Phase 10.
