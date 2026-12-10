# Decision Log

Newest entries go at the bottom. Each entry has the decision, the options considered, and the reasoning. Entries aren't edited after the fact; a later entry that changes an earlier one says so.

### 2026-12-10: Scope the MVP to logistics; cut real-time chat
**Decision:** The MVP covers scheduling + RSVP, book voting, and an announcements feed. Real-time chat is cut. _Book voting and the feed were revised below._
**Options:** logistics only · logistics + in-app chat · a full social app.
**Reasoning:** The pain is logistics getting buried in chat, not a lack of conversation. Messenger is a habit members won't leave, so an in-app chat would compete with it and lose.

### 2026-12-10: Replace book voting with a venue/activity poll + reading plan
**Decision:** No monthly book vote. Instead, a venue/activity poll the app prompts mid-month, host sign-up, and the yearly reading plan.
**Options:** monthly book vote · anonymous suggestions in the app · venue/activity poll.
**Reasoning:** The club picks its 12 books once a year at an in-person, anonymous suggestion night. The decision members make every month is where to meet and what to do.

### 2026-12-10: Founder's club only; other-club pilot deferred
**Options:** design partner + 2–3 pilot clubs · design partner only.
**Reasoning:** The candidate clubs want looser, city-wide community, so they wouldn't test this scope. Logged as a market risk.

### 2026-12-10: Admin cadence generates the yearly plan; several admins
**Decision:** Admins set the cadence (e.g. last Sunday, 12pm) and the app generates the year's meetings, with per-meeting overrides. A club can have several admins. Admins break poll ties, make the final venue call, change dates, and edit the reading plan. Go-to places and past venues are saved as poll suggestions.
**Options:** meetings created by hand · flat club · one admin.
**Reasoning:** This matches how the club works today: a year planned at once, decisions by majority, and a few organized members who step in. Overrides cover exceptions such as weddings or travel.

### 2026-12-10: Web app; personal links open the Book of the Month page
**Decision:** A web app with no download and no passwords. Each member's personal link opens the Book of the Month page already signed in, and the phone stays signed in. RSVP is one tap; clicking the link never RSVPs automatically. Phone number + one-time code is used only by admins or when visiting the site directly.
**Options:** native app · email + password · one-time code for everyone · a link that RSVPs automatically.
**Reasoning:** Members who aren't app-savvy never see a login screen, fewer paid texts get sent, and it builds the habit of opening the Book of the Month page, which later features (progress, ratings) depend on. Auto-RSVP would inflate the headcount. Accepted risks: a forwarded link lets someone RSVP as another member (links expire and admins can reissue them), and SMS cost and fraud need rate limits and a spending cap.

### 2026-12-10: Reminders by text, a week before and on the day
**Decision:** One week before at 12pm, and on meeting day at 9–10am (meetings are usually at 12pm).
**Reasoning:** Members live on their phones, and most "where is it again?" questions come on the day itself.

### 2026-12-10: Launch needs build steps 1–4; skip Partiful for the first meeting in the app
**Decision:** Launch requires setup, the Book of the Month page with RSVP and calendar, reminders, and the poll with host sign-up. If they're ready by about Jan 10, Jan 31 is the first meeting in the app; otherwise it's Feb 28 and January stays on Partiful. Checkpoints are Feb, Mar and Apr 2027; the North Star is the end of April. Failure line: 6 or fewer of 12 RSVP in the app.
**Options:** launch with whatever is ready · run Partiful alongside the app · app only, once the build is complete.
**Reasoning:** A half-built app tests the wrong thing. Running Partiful alongside the app means members RSVP twice and default to the tool they know.

### 2026-12-10: Announcements feed moved to Later
**Decision:** A "latest update" note on the meeting page replaces the feed. **Assumption:** proposed and not objected to.
**Reasoning:** It cuts build scope before January; reminders and the meeting page cover the need.

### 2026-12-10: Link expiry, contact channel, anonymous suggestions
**Decision:** Personal links stay valid until the next meeting. The MVP contacts members by phone number only; member profiles and other channels come later. The anonymous suggestion night will move into the app after the MVP, keeping today's process (anonymous suggestions, books arranged by month, the reveal after reading).
**Options:** email as well as text in the MVP · digitize suggestions for this December.
**Reasoning:** One channel keeps the build small, and phone numbers are already needed for sign-in. This year's suggestion night (Dec 13) is too soon, so the next chance is December 2027.

### 2026-12-10: Build stack and texting setup for Canada
**Decision:** Next.js + TypeScript on Vercel, Postgres + Drizzle, Vitest + Playwright. Twilio Verify for sign-in codes and a verified toll-free number for reminders. The Twilio account and verification are in the founder's name. Real member data never goes in git.
**Options:** unregistered Canadian long code · toll-free number · short code (costly and slow) · email instead of texts (rejected earlier).
**Reasoning:** All members have Canadian numbers, and carriers filter texts from unregistered long codes. Toll-free verification is the practical route for 12 members. Verify sends codes from Twilio's own senders, so sign-in doesn't wait on our verification. CASL requires consent, identifying the sender, and an opt-out.
