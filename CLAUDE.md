# CLAUDE.md

## Project summary
Chapterverse is a mobile-friendly web app that takes book club logistics out of the group chat: meeting schedule and RSVP, venue/activity polls, host sign-up, a yearly reading plan, reminders, and calendar sync. It is a portfolio project run like a mini startup. The design partner is the founder's 12-person club. The first meeting run in the app is Jan 31, 2027 if the build is ready by about Jan 10, otherwise Feb 28. Success is measured by the end of April 2027. Real-time chat is intentionally out of scope; Messenger stays for friend conversation.

**Status:** Build plan approved (`docs/build-plan.md`); no code yet. Stack: Next.js + TypeScript on Vercel, Postgres + Drizzle, Twilio (Verify + toll-free number), Vitest + Playwright.

**Never commit secrets or real member data** (names, phone numbers). Use fake seed data.

## Docs
- `docs/PRD.md`: problem, users, jobs to be done, goals/non-goals, metrics, risks, open questions
- `docs/MVP-scope.md`: must-have vs. later vs. cut
- `docs/build-plan.md`: proposed stack, data model, and schedule for MVP steps 1–4
- `docs/decision-log.md`: dated decisions with the options considered and the reasoning. Add an entry for every scope or architecture decision.

## Domain sketch (from the founder, not final)
`Bookclub` has: members, admin(s), a meeting cadence, a reading plan (book of the month), and meetings generated from the cadence. Each meeting has a date and time, venue, activity, host, RSVPs, and a venue/activity poll. The club also has saved go-to places. Members open the app through personal links that land on the Book of the Month page.

## Working agreements
- **Plan before implementing.** Propose an approach and get agreement before writing code for any feature.
- **Stay in scope.** Check `docs/MVP-scope.md` first. Anything marked Later or Cut needs a decision-log entry before it gets built.
- **Small commits.** Make one logical change per commit, with clear messages.
- **Tests are required once code exists.** New behavior ships with tests, and tests must pass before committing.
- **Label assumptions.** Anything not confirmed by the founder is marked "Assumption" in the docs.
- **Keep docs short.** Each doc stays under about one page. Update docs when decisions change.
- **Design for the least tech-comfortable member:** no downloads, no passwords, as few taps as possible.
