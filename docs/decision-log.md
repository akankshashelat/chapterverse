# Decision Log

Newest entries go at the bottom. Each entry has a date, the decision, the options considered, and the reasoning.

---

### 2026-12-10: Scope the MVP to logistics; cut real-time chat
**Decision:** The MVP covers scheduling + RSVP, book voting, and an announcements feed. Real-time chat is cut.
**Options:** (a) logistics only; (b) logistics + in-app chat; (c) a full social/community app.
**Reasoning:** The pain is logistics getting buried in chat, not a lack of conversation. Messenger is a habit members won't leave, so an in-app chat would compete with it and split attention. Keeping the scope narrow means it can ship before the Jan 2027 meeting.
_The "book voting" part was revised by the next entry._

### 2026-12-10: Replace book voting with a venue/activity poll + annual reading plan
**Decision:** Remove the monthly book vote. Add a venue/activity poll that the app prompts mid-month for the following month, host sign-up, and a yearly reading plan.
**Options:** (a) keep the monthly book vote; (b) build the anonymous suggestion night into the app; (c) poll on venue/activity and display the reading plan.
**Reasoning:** The club picks all 12 books once a year at an in-person, anonymous suggestion night. The decision members actually make every month by majority is where to meet and what to do. Option (b) is deferred because the in-person version works and is part of the fun.

### 2026-12-10: Web app with passwordless sign-in
**Decision:** A mobile-friendly web app with no download. Sign-in uses a phone number + one-time code and no passwords.
**Options:** (a) native app; (b) web app with email + password; (c) web app with phone + one-time code; (d) web app with an email sign-in link.
**Reasoning:** Some members aren't app-savvy and won't download an app or create yet another account. The founder prefers phone sign-in. **Assumption / to confirm:** texts cost money and attract SMS fraud, so we need rate limits and a budget cap. An email sign-in link is the cheaper fallback. RSVP from a link should work even before someone signs in.

### 2026-12-10: Founder's club is the only MVP user; other-club pilot deferred
**Decision:** Validate with the founder's 12-person club only. Piloting with other clubs moves to Later.
**Options:** (a) design partner + 2–3 pilot clubs; (b) design partner only.
**Reasoning:** The candidate clubs want looser, city-wide community rather than a structured club, so they wouldn't test this scope. This is logged as a market risk.

### 2026-12-10: Admin-defined cadence generates the yearly plan
**Decision:** When creating the club, an admin sets a meeting cadence (for example, the last Sunday of each month) and the app generates the year's meetings. Admins can override individual dates.
**Options:** (a) create each meeting by hand; (b) generate from the cadence, with overrides.
**Reasoning:** This matches how the club already plans a year at a time, and it removes the monthly setup work for organizers. Overrides cover exceptions such as weddings, travel, or the early December meeting.

### 2026-12-10: Skip Partiful for the January 2027 meeting
**Decision:** The app is the only place to RSVP for January. Messenger remains the backup channel.
**Options:** (a) run Partiful and the app side by side; (b) app only.
**Reasoning:** Running both means members RSVP twice, and they'd default to the familiar tool, which would make the test meaningless.
