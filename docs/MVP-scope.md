# MVP Scope

_Last updated: 2026-12-10. Items marked **Assumption** haven't been confirmed by the founder._

## Must-have, in build order
Launch needs all four steps. Target: ready by about **Jan 10** to run the January 31 meeting; otherwise the first meeting run in the app is **Feb 28** and January stays on Partiful.

| # | Feature | Notes |
|---|---|---|
| 1 | Club setup | Members and several admins. Admins set the cadence (e.g. last Sunday, 12pm) and the app creates the year's meetings. Admins can move a single meeting off the cadence (weddings, travel, an early December). |
| 2 | Book of the Month page | The app's home: the book, meeting details (when, where, activity, host), RSVP, and the poll. Admins can add a short "latest update" note. |
| 2 | Personal links + sign-in | Each member's link opens the Book of the Month page already signed in, and the phone stays signed in. Links expire after the next meeting. Admins and direct visits use phone number + one-time code. No passwords. |
| 2 | One-tap RSVP | A large "I'm in" button. The link doesn't RSVP automatically, so the headcount stays accurate. |
| 2 | Add to calendar | A standard calendar file (.ics) so any calendar app works. |
| 3 | Text reminders | One week before at 12pm, and on meeting day at 9–10am. Club's local time. *Assumption:* the day-of text goes at 9:30am. |
| 4 | Venue/activity poll | The app prompts mid-month for next month; majority wins; an admin breaks ties. Suggestions come from the club's go-to places and past venues. |
| 4 | Host sign-up | Any member can volunteer. *Assumption:* if no one has 10 days out, the app asks admins to pick a go-to place. |
| 4 | Go-to places | A saved list of the club's regular spots and previously visited venues. |
| 5 | Reading plan | Admins enter the year's book per month with a Goodreads link and theme. A simple list is fine at first. |

## Later
- Reading progress, book ratings, and the club's reading history with average ratings
- Announcements feed (the "latest update" note covers it for now). *Assumption:* you didn't object to moving it.
- Anonymous suggestion night in the app, matching today's process: members suggest anonymously, admins arrange books by month (theme, length), the meeting date can move when needed, and the suggester is revealed after the club reads the book. *Not before Dec 2027:* this year's night is Dec 13.
- Help placing books into months (by theme or length)
- Member profiles and other ways to be contacted (email etc.); the MVP uses phone numbers only
- Support for multiple clubs, pilots with other clubs, city-wide community features
- Native mobile app; book details from an API; notifications through Messenger

## Explicitly cut
| Cut | Reason |
|---|---|
| Real-time chat | Messenger already owns friend conversation; competing with it would split attention and lose. |
| Monthly book voting | The club picks books once a year, in person and anonymously. |
| RSVP automatically on link click | Taps just to check details would inflate the headcount and the success metric. |
| Partiful/Sheets integration | We're replacing these tools, not syncing with them. |
| Username + password accounts | Another password is exactly the barrier that loses members who aren't app-savvy. |
| Payments or splitting costs | Activities are cheap, and the club hasn't raised money as a pain point. |
