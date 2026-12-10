# Chapterverse PRD (MVP)

_Last updated: 2026-12-10 · Owner: founder/PM · Status: Draft_

## Problem
A 12-person book club meets monthly (usually the last Sunday). The members agree on the venue and a themed, low-cost activity by majority in a Facebook Messenger group chat. RSVPs go through a Partiful invite, and the reading plan lives in Google Sheets. Logistics get buried in everyday chat. Members forget to RSVP or forget where the meeting is, a headcount takes days, and the few organized members end up chasing everyone. Some members aren't comfortable with apps, so any new tool has to be close to effortless.

## Target users
- **Primary: club members.** They RSVP, vote on the venue/activity, volunteer to host, and check where and when. The design has to work for the least tech-comfortable member.
- **Secondary: club admins/organizers.** One or a few organized members who set up the club and its meeting schedule and step in when needed.
- **Design partner:** the founder's own club (12 members). Other clubs are out of scope for the MVP (see Non-goals).

## Jobs to be done
1. *When a meeting is coming up,* I want to know when, where, and what we're doing without scrolling the chat, so I show up at the right place.
2. *When I get an invite,* I want to RSVP in one tap from a link, so I don't forget or need another account.
3. *When we're choosing next month's spot,* I want a quick vote on venue/activity, so the majority decides without a 40-message thread.
4. *When we need a home to meet in,* I want to see whether someone has volunteered to host and offer to host myself.
5. *As an organizer,* I want to set our cadence once and have the year's meetings and books laid out, so I stop rebuilding the plan in Sheets and Partiful.
6. *When a meeting is close,* I want a reminder and the meeting in my own calendar, so I don't miss it.

## Goals
- Take all meeting logistics out of the group chat. Messenger stays for friend conversation.
- Get members to RSVP without being chased, from a link, with no download and no password.
- Replace Partiful (meetings/RSVP) and Sheets (reading plan) for this club.

## Non-goals (MVP)
- Real-time chat or any replacement for Messenger.
- Monthly book voting. Books are chosen once a year, in person and anonymously.
- Supporting other clubs or building city-wide community features.
- Native mobile apps.

## Success metrics
North Star: **by the end of March 2027, all logistics for the club happen in the app.** Checkpoints:
| Meeting | Target |
|---|---|
| Jan 2027 (Partiful skipped) | At least 9 of 12 RSVP in the app; final headcount 3 or more days before the meeting |
| Feb 2027 | Venue/activity poll and host sign-up both done in the app; at least 75% of members vote |
| Mar 2027 | Zero logistics questions in Messenger during meeting week |

Stop/pivot criteria: **not yet defined** (open question).

## Key risks
- **Adoption:** members who aren't app-savvy ignore the link and fall back to Messenger. Mitigations: no download, no password, reminders, calendar sync.
- **Two places to look:** if the app runs alongside the chat and isn't clearly the source of truth, it adds friction instead of removing it.
- **Organizer dependency:** if admins stop posting meetings and polls, the app goes stale. The app needs to prompt them, not wait for them.
- **SMS login cost and abuse:** phone + one-time-code login costs money per text and attracts fraud (see decision log).
- **Market:** the clubs available for a pilot want looser community, not structure, so it's unproven that structured logistics apply beyond the design partner.

## Open questions
1. What result by March makes us stop or pivot?
2. Reminder channel and timing: SMS, email, or both? How many days before? *(Assumption: SMS, 1 week and 1 day before.)*
3. How do poll ties and "no host volunteered" get resolved? *(Assumption: an admin breaks ties or picks a go-to venue.)*
4. Does the anonymous book-suggestion night ever move into the app, including the "guess who suggested it" reveal?
5. Is the announcements feed needed, or do reminders plus the meeting page cover it? *(Assumption: keep a minimal feed.)*
