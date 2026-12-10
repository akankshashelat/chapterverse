# Build Plan: MVP steps 1–4

_Status: **Approved** 2026-12-10 (time zone still to confirm) · Target: usable by about Jan 10, 2027_

## Recommended stack
| Layer | Choice | Why |
|---|---|---|
| App | Next.js + TypeScript, mobile-first | One codebase for pages and server logic; a common, readable stack for a portfolio. |
| Hosting | Vercel | Free tier, preview links for each change, built-in scheduled jobs. |
| Database | Postgres (Neon or Supabase, free tier) + Drizzle ORM | The data is relational (club → meetings → RSVPs). |
| Texts | Twilio: Verify for one-time codes; a verified toll-free number for reminders | Verify sends from Twilio's own registered senders, so sign-in codes don't wait on our registration. Toll-free is the sender Twilio recommends for Canada. |
| Calendar | Generated .ics files | Works with every calendar app, no integrations needed. |
| Tests | Vitest (logic), Playwright (link → RSVP flow) | Tests are required once code exists (see CLAUDE.md). |

## Data model
- **Club:** name, time zone, cadence rule (e.g. last Sunday), default time (12:00)
- **Member:** club, name, phone, role (admin or member), date they agreed to receive texts
- **Meeting:** club, start time, whether it was moved off the cadence, place, activity, host, update note
- **Book:** club, month, title, author, Goodreads link, theme
- **RSVP:** meeting, member, yes/no/maybe
- **Place:** club, name, address, type (go-to or visited)
- **Poll:** meeting, opens, closes, winner · **PollOption:** place/activity · **Vote:** member, option
- **LinkToken:** member, stored as a hash, expires after the next meeting
- **Session:** member, device, expiry
- **MessageLog:** member, meeting, kind, sent time; a member gets each reminder for a meeting at most once.

## How the key pieces work
- **Personal links:** a long random token is sent by text. Tapping it signs the member in and opens the Book of the Month page. The phone stays signed in for about 90 days. The token works until the meeting is over, then expires.
- **Phone sign-in:** a one-time code through Twilio Verify, for admins and direct visits. Rate-limited.
- **Scheduler:** an hourly job sends any reminders that are due (one week before at 12pm, meeting day at 9:30am, in the club's time zone), opens polls mid-month, and asks admins to pick a place when no one has volunteered to host 10 days out. The message log keeps a retry from sending a text twice.
- **Calendar:** an "Add to calendar" file for each meeting, plus a personal calendar feed members can subscribe to, so a moved date updates on its own. Google can take up to a day to pick up changes.
- **Members are added by admins** (name and phone). Anyone can volunteer to host or vote, but there's no public sign-up.

## Schedule (about 4 weeks, including the holidays)
| Week | Work |
|---|---|
| Dec 11–17 | **Start SMS registration on day 1.** Project setup, data model, meeting dates generated from the cadence (with tests), seed your club. |
| Dec 18–24 | Book of the Month page, personal links, sign-in that stays, RSVP, calendar files and feed. |
| Dec 28–Jan 3 | Text reminders, phone + code sign-in, scheduled job, admin screen for dates and update notes. |
| Jan 4–10 | Poll, host sign-up, go-to places, reading plan entry. You test it end to end. A second admin joins after the build is done. |
| ~Jan 10–17 | Send January links. The poll for February opens mid-January. |

**What gives if we're late:** reading plan entry becomes a seed script (no admin screen), and phone + code sign-in is admins-only. If the poll or host sign-up isn't ready by Jan 10, January runs on Partiful, as already decided.

## Biggest risk: getting approved to send texts
All members have Canadian numbers. Canadian carriers heavily filter or block app-sent texts from unregistered numbers. Twilio recommends a **verified toll-free number** or a short code; we'll use toll-free. Verification can take days to weeks, so it has to be submitted this week. It's on the critical path for reminders, but sign-in codes don't depend on it. Under Canada's anti-spam law (CASL), members must give express consent, and every text needs to identify the sender and offer an opt-out ("STOP"). The first text is a welcome message that does this. _Assumption: the exact verification requirements and costs still need checking in Twilio's console._

## Decisions (2026-12-10)
- Members are in **Canada**; reminders come from a verified toll-free number.
- **Budget** of about $20–50 one-time plus a few dollars a month: approved.
- **Stack** approved as recommended.
- **Testing:** the founder tests alone; a second admin joins after the build.
- **Twilio account** is in the founder's name; the founder submits the verification.
- **Real member data never goes in git.** Development uses fake seed data; real members are entered through the admin screen.
- _Open:_ the club's city/time zone. _Assumption:_ America/Toronto.
