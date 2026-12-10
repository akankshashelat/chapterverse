# Chapterverse PRD (MVP)

_Last updated: 2026-12-10 · Owner: founder/PM · Status: Draft_

## Problem
A 12-person book club meets monthly, usually on the last Sunday at 12pm. The members agree on the venue and a themed, low-cost activity by majority in a Facebook Messenger group chat. RSVPs go through a Partiful invite, and the reading plan lives in Google Sheets. Logistics get buried in everyday chat. Members forget to RSVP or forget where the meeting is, a headcount takes days, and the few organized members end up chasing everyone. Some members aren't comfortable with apps, so any new tool has to be close to effortless.

## Target users
- **Primary: club members.** They RSVP, vote on the venue/activity, volunteer to host, and check where and when. The design has to work for the least tech-comfortable member.
- **Secondary: admins (several per club).** The organized members who set the meeting cadence, edit the reading plan, change dates, and make the final call on ties and venues.
- **Design partner:** the founder's own club. Other clubs are out of scope for the MVP.

## Jobs to be done
1. *When a meeting is coming up,* I want to know when, where, and what we're doing without scrolling the chat.
2. *When I get a reminder,* I want one tap to open this month's book and RSVP, with no download and no password.
3. *When we're choosing next month's spot,* I want a quick vote on venue/activity so the majority decides.
4. *When we need a place to meet,* I want to volunteer to host or see our go-to places.
5. *As an admin,* I want to set our cadence once and have the year's meetings and books laid out.

## Goals
- Take all meeting logistics out of the group chat. Messenger stays for friend conversation.
- Make the **Book of the Month page** the habit: the place members open for the book, the meeting, the RSVP, and the vote.
- Replace Partiful (meetings/RSVP) and Sheets (reading plan) for this club.

## Non-goals (MVP)
- Real-time chat or any replacement for Messenger.
- Monthly book voting. Books are chosen once a year, in person and anonymously.
- Other clubs and city-wide community features. Native apps.

## Long-term vision (not MVP)
Members track their progress on the month's book, rate it, and browse the club's reading history with average ratings. This is what keeps members opening the app beyond logistics.

## Success metrics
North Star: **by the end of April 2027, all of the club's logistics happen in the app.**
| Meeting | Target | Failure |
|---|---|---|
| Feb 28, 2027 | At least 9 of 12 RSVP in the app; final headcount 3 or more days before | 6 or fewer RSVP in the app |
| Mar 28, 2027 | Venue/activity poll and host decided in the app; at least 75% of members vote | Poll or host settled in Messenger |
| Apr 25, 2027 | Zero logistics questions in Messenger during meeting week | Messenger still the main logistics channel |

If the build is ready by about Jan 10, January 31 becomes an early first run. *(Assumption: the January result informs the work but doesn't count against these targets.)*

## Key risks
- **Adoption:** members who aren't app-savvy ignore the link and fall back to Messenger.
- **Two places to look:** the app has to be clearly where logistics live, or it adds friction.
- **Organizer dependency:** the app prompts admins (poll, host); it doesn't wait for them.
- **Forwarded personal links:** someone else could RSVP as a member. Accepted for MVP; links expire and admins can reissue them.
- **SMS cost and fraud:** reminders and one-time codes cost money per text and attract abuse, so they need rate limits and a spending cap.
- **Market:** the clubs available for a pilot want community, not structure, so the product is unproven beyond the design partner.

## Open questions
1. How long should a personal link stay valid? *(Assumption: until the next meeting.)*
2. Does the anonymous book-suggestion night ever move into the app, with the "guess who suggested it" reveal?
3. Will any member object to texts and need email instead?
