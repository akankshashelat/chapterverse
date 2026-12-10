# Build Plan: MVP steps 1–4

_Status: **Proposed**, not yet approved · 2026-12-10 · Target: usable by about Jan 10, 2027_

## Recommended stack
| Layer | Choice | Why |
|---|---|---|
| App | Next.js + TypeScript, mobile-first | One codebase for pages and server logic; a common, readable stack for a portfolio. |
| Hosting | Vercel | Free tier, preview links for each change, built-in scheduled jobs. |
| Database | Postgres (Neon or Supabase, free tier) + Drizzle ORM | The data is relational (club → meetings → RSVPs). |
| Texts | Twilio: Verify for one-time codes, Messaging for reminders | Verify has built-in fraud protection; one vendor for all texts. |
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
| Jan 4–10 | Poll, host sign-up, go-to places, reading plan entry. You and another admin test it end to end. |
| ~Jan 10–17 | Send January links. The poll for February opens mid-January. |

**What gives if we're late:** reading plan entry becomes a seed script (no admin screen), and phone + code sign-in is admins-only. If the poll or host sign-up isn't ready by Jan 10, January runs on Partiful, as already decided.

## Biggest risk: getting approved to send texts
US carriers require app-to-person SMS registration before an app can text people at scale. Approval can take days to weeks, and unregistered texts get blocked. This is on the critical path for Jan 10. Costs for 12 members are small: registration fees plus well under $5/month in texts _(approximate; to verify)_. Members must agree to receive texts, so the first text is a welcome message with an opt-out ("STOP").

## Decisions needed from you
1. **Country:** are all member phone numbers in the US? This decides the SMS registration.
2. **Budget:** is about $20–50 one-time plus a few dollars a month for texts and hosting okay? _(Estimate, to verify.)_
3. **Stack:** okay with the recommendation, or do you have preferences (e.g. a stack you want to show on your portfolio)?
4. **Test partner:** which other admin will test it with you during Jan 4–10?
5. **Twilio account:** the SMS registration has to be in your name (or your business's), so you'll need to create the account and submit it yourself.
