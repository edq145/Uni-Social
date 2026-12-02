# Uni-Social — Requirements

**Status:** Draft v2  
**Scope:** Portfolio project, designed so it could later be launched publicly.

---

## 1. Overview

Uni-Social is a social hub for university students. Students sign up with their university email, follow each other, post, message, and find organisations (societies, clubs, sports teams) and events at their university.

### 1.1 University spaces

- Each university is an independent **space**. Users, posts, organisations, events and search results belong to exactly one university space.
- A user only ever sees content from their own university's space.
- Uniqueness rules (organisation handles, organisation names) apply **within a space**, not globally. Two universities can each have a "Men's Football" organisation.
- A cross-university board is a future feature (see section 9).

### 1.2 Architecture principle

The system is a **backend API** plus a **web client**. All features are exposed through the API so a mobile app can be added later without changing the backend.

---

## 2. Glossary

| Term | Meaning |
|---|---|
| Space | One university's isolated instance of the platform. |
| User | A verified person with an account in a space: student, staff or alumni. |
| Handle | A unique identifier (`@name`) for a user or organisation within a space. Used in URLs and mentions. |
| Display name | A free-text name shown on a profile. Does not need to be unique. |
| Follower | A user who follows another user or an organisation and sees their posts in their feed. |
| Member | A user who belongs to an organisation and holds a role in it. Members are different from followers. |
| Mutual | Two users who follow each other. |
| Verified (organisation) | An organisation the platform has confirmed is recognised by the university. Shown with a tick. |
| Verified (staff) | A user confirmed as university staff. Shown with a staff tick and job title. |
| Alumni | A former student whose account is kept after graduation. Shown with an alumni tag. |
| Moderator | A user with permission to review reports and act on content within a space. |
| University admin | A member of the admin team appointed by a university to run its space: approving staff sign-ups and organisation verification, and appointing moderators. The platform admin sets up the first accounts when the university gets in touch. |
| Platform admin | A system-wide administrator who manages spaces. Until a university has its own university admins, the platform admin does their job. |

---

## 3. Priorities and milestones

Each requirement has a **priority** (MoSCoW) and a **milestone**.

- **Must:** needed for the milestone to be usable.
- **Should:** important, but the milestone works without it.
- **Could:** nice to have.
- **Won't (for now):** explicitly out of scope, recorded so it isn't forgotten.

| Milestone | Contents |
|---|---|
| **M1: Core** | Accounts and verification, profiles, privacy, following, posts, likes, comments, following feed, blocking, basic reporting |
| **M2: Engagement** | Notifications, direct messaging, sharing, search |
| **M3: Organisations and events** | Organisations, roles, verification, events |
| **M4: Moderation and discovery** | Moderation dashboard, moderator actions, appeals, recommendations |
| **M5: Compliance and safeguarding** | UK GDPR, data export, retention, age-related safeguarding, accessibility audit |
| **Future** | Cross-university board, mobile app |

---

## 4. Functional requirements

### 4.1 Accounts and verification (ACC)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| ACC-01 | A user can sign up with a university email address. The email domain determines which university space they join. | Must | M1 |
| ACC-02 | Sign-up is only possible for email domains on the platform's list of supported universities. | Must | M1 |
| ACC-03 | The user must verify their email with a one-time link or code before the account is active. Codes expire after a short period (e.g. 15 minutes). | Must | M1 |
| ACC-04 | One university email address can be linked to at most one account. | Must | M1 |
| ACC-05 | At sign-up the user must choose a unique handle, a display name, their course and their year of study. | Must | M1 |
| ACC-06 | Year of study is chosen from a fixed list: Foundation, Year 1, Year 2, Year 3, Year 4+, Placement / Year in Industry, Year Abroad, Postgraduate Taught, Postgraduate Research. | Must | M1 |
| ACC-07 | A user can log in with their email and password and log out. | Must | M1 |
| ACC-08 | A user who has forgotten their password can request a reset link by email. The link is single-use and expires. | Must | M1 |
| ACC-09 | Every 12 months, every user must re-verify their email (students and staff use their university email; alumni use their personal email, see ACC-11). They receive reminders from 30 days before the deadline. | Should | M2 |
| ACC-10 | If a user does not re-verify by the deadline, their account is **disabled**: it can't be logged into, and its profile and posts are hidden. Re-verifying restores it. | Should | M2 |
| ACC-10a | An account that stays disabled for 12 months is permanently deleted, following the same rules as SET-06 to SET-08. A warning is sent to the account's email 30 days beforehand. | Should | M2 |
| ACC-11 | A student can add a personal (non-university) email address before graduating and convert their account to **alumni**. An alumni account gets an alumni tag and stays in its university's space. It then re-verifies yearly through the personal email instead. What alumni can do is set out in section 4.15. | Should | M2 |
| ACC-12 | A student who moves to another university signs up again with their new university email. This creates a new account in the new space. The old account is disabled through ACC-10 once its email can no longer be verified. | Should | M2 |
| ACC-13 | At sign-up, the user chooses **Student** or **Staff**. Student accounts become active as soon as the email is verified. | Must | M1 |
| ACC-13a | A staff sign-up also asks for a job title and department. After email verification the account stays **pending** until a university admin (or, before the university has any, a platform admin) approves it. | Should | M2 |
| ACC-13b | A pending staff account can't post, follow, message or be found in search. The applicant is told by email when they're approved or declined. If declined, they can sign up again as a student. | Should | M2 |
| ACC-13c | An approved staff account shows a staff tick and the job title. Staff don't choose a course or year of study (this overrides ACC-05 and ACC-06 for staff). | Should | M2 |
| ACC-13d | A student who also works for the university (e.g. a PhD student who teaches) can apply for the staff tick from settings at any time. The application goes through the same approval as ACC-13a. If approved, the account keeps its course and year, and shows both the staff tick and the job title. | Should | M2 |
| ACC-13e | Once per academic year, students in Postgraduate Research get a notification and an email inviting them to apply for the staff tick if they teach or demonstrate. *(Possible refinement: only invite them from their second year.)* | Could | M2 |
| ACC-14 | A user can turn on two-factor authentication with an authenticator app. | Could | M5 |

### 4.2 Profiles (PRO)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| PRO-01 | A profile shows the display name, handle, profile picture, bio, course, year, tags (alumni, staff), follower count, following count and the user's posts. | Must | M1 |
| PRO-02 | Bio and profile picture are optional. | Must | M1 |
| PRO-03 | A user can edit their display name, bio, profile picture, course and year. | Must | M1 |
| PRO-04 | A user can change their handle, as long as the new one is free in their space. | Should | M1 |
| PRO-05 | Display names, bios and profile pictures must follow the content guidelines (no harassment or explicit content). They can be reported (REP-01). | Must | M1 |

### 4.3 Privacy (PRV)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| PRV-01 | Every account is either **public** or **private**. New accounts are **private** by default. | Must | M1 |
| PRV-01a | Straight after sign-up, the user gets a notification saying their account is private and explaining what that means. Tapping it opens the privacy setting so they can make the account public. | Must | M1 |
| PRV-02 | On a **public** account, anyone in the same space can see its posts, and follows are accepted straight away. | Must | M1 |
| PRV-03 | On a **private** account, only approved followers can see its posts. Anyone else sees the profile header (name, handle, picture, bio, counts) but no posts. | Must | M1 |
| PRV-04 | Changing from private to public accepts every pending follow request. Changing from public to private keeps existing followers. | Must | M1 |
| PRV-05 | Content is never visible to logged-out visitors or to users from other spaces. | Must | M1 |

### 4.4 Following (FOL)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| FOL-01 | A user can follow and unfollow another user in the same space. | Must | M1 |
| FOL-02 | Following a public account takes effect straight away. | Must | M1 |
| FOL-03 | Following a private account creates a follow request. The account owner can accept or decline it. The requester can cancel it while it's pending. | Must | M1 |
| FOL-04 | A user can remove someone from their own followers without blocking them. | Should | M1 |
| FOL-05 | A user can see their own followers and following lists. They can see other users' lists if they're allowed to see that user's posts. | Should | M1 |

### 4.5 Posts, likes and comments (PST)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| PST-01 | A user can create a post containing text, one or more images (up to 10), or both. A post must have at least text or one image. | Must | M1 |
| PST-02 | Post text has a maximum length (e.g. 2,200 characters). Images have a maximum file size and allowed formats (JPEG, PNG, WebP). | Must | M1 |
| PST-03 | A user can edit the text of their own post. Edited posts are marked as edited. | Should | M1 |
| PST-04 | A user can delete their own post. Deleting it also removes its likes, comments and shares. | Must | M1 |
| PST-05 | A user can like and unlike any post they're allowed to see. The post shows its like count. | Must | M1 |
| PST-06 | A user can comment on any post they're allowed to see, unless the author has turned comments off for that post. | Must | M1 |
| PST-07 | A commenter can delete their own comment. A post author can delete any comment on their post. | Must | M1 |
| PST-08 | A post author can turn comments on or off for each post. | Should | M1 |
| PST-09 | A user can share a post to another user by direct message. The recipient only sees the post content if they're allowed to see the original post. Otherwise they see "This post is unavailable". | Should | M2 |
| PST-10 | A user can reply to a comment, one level deep. | Could | M2 |

### 4.6 Feed (FED)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| FED-01 | The home page shows a **following feed** containing every post from the users and organisations the user follows, with paging or infinite scroll. The feed is ordered newest first, except as set out in FED-01a. | Must | M1 |
| FED-01a | Posts from organisations the user is a **member** of are ranked higher. Any recent post from a member organisation that the user hasn't seen yet (e.g. from the last 48 hours) appears above other posts. Once the user has seen it, or the time limit passes, it drops back into the normal newest-first order. | Should | M3 |
| FED-02 | The home page has a **discover** tab with recommended posts, organisations and upcoming events from the user's space. | Could | M4 |
| FED-03 | The first version of recommendations is simple: popular recent posts, organisations related to the user's course, and events many people are interested in. | Could | M4 |

### 4.7 Notifications (NTF)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| NTF-01 | A user is notified in the app about: new followers, follow requests, accepted follow requests, likes and comments on their posts, new messages and message requests, organisation invites, and reminders for events they're going to. | Must | M2 |
| NTF-02 | Notifications show on a notifications page, with an unread count in the navigation. | Must | M2 |
| NTF-03 | A user can turn each notification type on or off. | Should | M2 |
| NTF-04 | A user can opt in to email notifications for selected types (e.g. event reminders). | Could | M3 |
| NTF-05 | Push notifications (mobile app). | Won't | Future |

### 4.8 Direct messaging (MSG)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| MSG-01 | A user can send one-to-one text messages to another user in the same space, subject to MSG-02 and MSG-03. | Must | M2 |
| MSG-02 | Mutuals can message each other directly. | Must | M2 |
| MSG-03 | A user who isn't a mutual can message a **public** account. The first message goes to the recipient's **message requests**, and the recipient can accept or delete it. **Private** accounts only receive messages from mutuals. | Must | M2 |
| MSG-04 | A user can delete a message they sent ("unsend"). | Should | M2 |
| MSG-05 | A user can send images in messages. | Could | M2 |
| MSG-06 | The messages page lists conversations with the newest first and shows unread markers. | Must | M2 |
| MSG-07 | Messages arrive in real time without a page refresh. | Should | M2 |
| MSG-08 | Group chats. | Won't | Future |

### 4.9 Blocking (BLK)

If user X blocks user Y:

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| BLK-01 | Neither X nor Y can see the other's profile, posts or comments. | Must | M1 |
| BLK-02 | Any follow relationship between them is removed in both directions, and neither can follow the other. | Must | M1 |
| BLK-03 | Neither can message the other. Their existing conversation is hidden from both. | Must | M2 |
| BLK-04 | Y's existing likes and comments on X's posts are hidden from X. | Should | M1 |
| BLK-05 | Y is not notified that they have been blocked. | Must | M1 |
| BLK-06 | X can see and manage their blocked users in settings, and can unblock someone. Unblocking does not restore removed follows. | Must | M1 |
| BLK-07 | A user can block an organisation. They then don't see its posts or events. | Should | M3 |
| BLK-08 | A user can mute another user or organisation, so their posts don't show in the feed. The muted account is not told. | Could | M2 |

### 4.10 Reporting and moderation (REP)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| REP-01 | A user can report a user, post, comment, message, organisation or event. | Must | M1 |
| REP-02 | A report needs a reason chosen from a list (harassment or bullying, explicit content, hate speech, spam, impersonation, self-harm concern, other), plus optional details. | Must | M1 |
| REP-03 | The reporter can't be identified by the person they report. | Must | M1 |
| REP-04 | Each space has one or more **moderators**, appointed by a university admin. Until a university has appointed its own, the platform admin moderates that space. Reports are only visible to that space's moderators and to the platform admin. | Must | M4 |
| REP-05 | Moderators review reports in a queue. They can dismiss a report, remove content, warn the user, suspend the account temporarily, or ban it. | Must | M4 |
| REP-06 | The reported user is told when action is taken against them and why. | Should | M4 |
| REP-07 | A user can appeal a moderator's action once. A different moderator reviews the appeal. | Could | M4 |
| REP-08 | Every moderator action is logged: who did it, what they did, when, and why. | Should | M4 |
| REP-09 | In M1, before the dashboard exists, reports are stored, and the developer reviews them directly in the database or admin panel. | Must | M1 |

### 4.11 Account settings (SET)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| SET-01 | A user can switch their account between public and private. | Must | M1 |
| SET-02 | A logged-in user can **change** their password by entering their current password and a new one. | Must | M1 |
| SET-03 | A user can change their display name and handle (PRO-03, PRO-04). | Must | M1 |
| SET-04 | A user can add or change their personal email address (needed for alumni, ACC-11). | Should | M2 |
| SET-05 | A user can delete their account (see SET-06 to SET-08). They must confirm with their password. Deletion happens after a 14-day grace period, and logging in during that period cancels it. | Must | M1 |
| SET-06 | Deleting an account removes the user's profile, posts, likes, comments, follows and uploaded images. | Must | M1 |
| SET-07 | Messages the deleted user sent stay in the other person's conversation, attributed to "Deleted user". | Should | M2 |
| SET-08 | A user who is the only Owner of an organisation can't delete their account until they transfer ownership (ORG-09) or delete the organisation. | Must | M3 |
| SET-09 | A user can log out of all other devices. | Should | M1 |
| SET-10 | A user can download a copy of their data. | Should | M5 |

### 4.12 Organisations (ORG)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| ORG-01 | Any user (student, staff or alumni) can create an organisation in their space, with a unique handle, a display name, a description, a category (society, sport, academic, school / department, other) and an optional picture. | Must | M3 |
| ORG-01a | An organisation shows a tag based on who its Owners are: **Run by students** if every Owner is a student or alumni; **Run by staff** if every Owner is approved staff; **Run by staff and students** if they're mixed. The tag updates automatically when Owners change. | Should | M3 |
| ORG-01b | Only an organisation run by staff can use the **school / department** category (e.g. School of Computer Science). | Should | M3 |
| ORG-02 | An organisation handle is unique in its space. A display name must also be unique among **verified** organisations in that space. | Must | M3 |
| ORG-03 | An organisation is **unverified** by default. Its Owner can apply for verification by uploading proof that the university or students' union recognises the group, and proof that they hold a committee position. A university admin (or a platform admin) reviews the application. | Must | M3 |
| ORG-04 | A verified organisation shows a tick next to its name. If an unverified organisation has the same display name, the verified one keeps the name, and the unverified one has to change its display name. | Should | M3 |
| ORG-05 | An organisation profile shows its name, handle, tick, description, picture, member count, follower count, posts and events. | Must | M3 |
| ORG-06 | Any user can follow an organisation to see its posts and events in their feed. Following does not make them a member. | Must | M3 |
| ORG-06a | Joining an organisation automatically follows it. A member can unfollow it to remove its posts from their feed, and they stay a member. | Should | M3 |
| ORG-07 | Each organisation sets how people join: **open** (anyone can join straight away), **request** (an Admin or Owner approves) or **invite only**. | Must | M3 |
| ORG-08 | Every organisation starts with three roles: **Owner**, **Admin** and **Member**. | Must | M3 |
| ORG-09 | Owners can do everything: manage settings, verification, roles, members, posts and events; transfer ownership; and delete the organisation. There must always be at least one Owner. | Must | M3 |
| ORG-10 | By default, Admins can post, create events, manage members and edit the description and picture. They can't change roles at their own level or above, or delete the organisation. | Must | M3 |
| ORG-11 | By default, Members can see members-only posts and events and can leave the organisation. | Must | M3 |
| ORG-12 | Owners can create custom roles below Admin and choose each role's permissions (post, create events, manage members, edit profile). | Could | M3 |
| ORG-13 | A user can only change the role of members below their own role. | Must | M3 |
| ORG-14 | Organisation posts work like user posts (PST-01 to PST-08). They're posted as the organisation, and the posting member is recorded internally. A post can be public or members-only. | Must | M3 |
| ORG-15 | Deleting an organisation: an Owner starts the deletion, and all members are told. The organisation is deleted after 7 days unless an Owner cancels. If there are several Owners, all of them have to confirm before the 7 days start. | Must | M3 |
| ORG-16 | An organisation can be reported (REP-01) and blocked (BLK-07). | Must | M3 |
| ORG-17 | Owners can send a message or announcement to all members at once. | Could | M3 |

### 4.13 Events (EVT)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| EVT-01 | A member with permission can create an event for their organisation, with a title, description, start and end date and time, location (a place or an online link), an optional cover image and an optional capacity. | Must | M3 |
| EVT-02 | An event can be public (anyone in the space can see it) or members-only. | Must | M3 |
| EVT-03 | A user can mark themselves as **Interested** or **Going**, and can remove that mark. The event shows a count for each. | Must | M3 |
| EVT-04 | If an event has a capacity, users can't mark themselves as Going once it's full. Joining a waitlist is a Could. | Should | M3 |
| EVT-05 | Users marked as Going get a reminder (NTF-01) before the event, e.g. 24 hours before. | Should | M3 |
| EVT-06 | An organiser can edit or cancel an event. Users marked as Interested or Going are notified of the change or cancellation. | Must | M3 |
| EVT-07 | An events page lists upcoming events in the space, which can be filtered by date and category. | Must | M3 |
| EVT-08 | Users can create personal events that don't belong to an organisation. | Won't | Future |
| EVT-09 | Users can export events to their calendar (.ics file). | Could | M3 |

### 4.14 Search (SRC)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| SRC-01 | A user can search their space for users (by handle or display name), organisations and events. | Must | M2 |
| SRC-02 | Search results are grouped by type and can be filtered by type. | Must | M2 |
| SRC-03 | Before typing, the search page suggests recent searches and popular organisations. | Could | M4 |
| SRC-04 | Search results never include users or content that are blocked, or that the user isn't allowed to see. | Must | M2 |
| SRC-05 | A user can search post text and hashtags. | Could | M4 |

### 4.15 Alumni (ALM)

Alumni follow the same rules as students, except where this section says otherwise. In general, alumni need someone's approval before joining anything new.

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| ALM-01 | An alumni account keeps every organisation membership and role it had when it converted (ACC-11). | Should | M3 |
| ALM-02 | When an alumni user tries to join an organisation, it always creates a join request for the organisation's Admins and Owners to approve, even if the organisation's join setting is **open** (ORG-07). | Should | M3 |
| ALM-03 | Join requests from alumni are marked with the alumni tag, so admins can see who they're from. | Should | M3 |
| ALM-04 | Alumni follow other accounts under the normal rules: they can follow public users and organisations straight away, and following a private account creates a follow request (FOL-02, FOL-03). | Should | M2 |
| ALM-05 | When alumni message someone who isn't a mutual, the message always goes to that person's message requests (MSG-03). | Should | M2 |
| ALM-06 | Alumni can mark themselves as Interested or Going on public events (EVT-03). Members-only events require them to be members. | Should | M3 |

---

## 5. Pages

| Page | Purpose | Milestone |
|---|---|---|
| Landing | What the site is, with links to log in and sign up. | M1 |
| Sign up / verify email | ACC-01 to ACC-06, plus the Student / Staff choice (ACC-13). | M1 |
| Staff approval pending | Shown to a pending staff account (ACC-13b). | M2 |
| Log in / forgot password | ACC-07, ACC-08. | M1 |
| Home | Following feed (FED-01); discover tab later (FED-02). | M1 |
| Profile | User profile (PRO-01). The organisation profile reuses the same layout with organisation-specific parts: member count, join button and events tab. | M1 / M3 |
| Create post | Write the text, upload images, turn comments on or off, choose who can see it (for organisations). Opened from a "New post" button in the navigation. | M1 |
| Post | A single post with its comments. Linked from notifications and shares. | M1 |
| Follow requests | Pending requests for private accounts. | M1 |
| Settings | Account, privacy, password, email, notifications, blocked users, delete account. | M1 |
| Notifications | NTF-02. | M2 |
| Messages | Conversation list and message requests (MSG-06). | M2 |
| Conversation | A one-to-one message thread. | M2 |
| Search / search results | SRC-01 to SRC-03. | M2 |
| Organisation management | Members, roles, join settings, verification, deletion. | M3 |
| Events / event | Events list (EVT-07) and a single event page. | M3 |
| Moderation dashboard | Report queue and action log (REP-04 to REP-08). | M4 |
| University admin | The space's queues for staff approvals and organisation verification, plus moderator appointments. | M2 / M3 |
| Platform admin | Supported universities and their university admins. The platform admin can also open any space's university admin page. | M2 |

---

## 6. Non-functional requirements (NFR)

| ID | Requirement | Priority | Milestone |
|---|---|---|---|
| NFR-01 | Passwords are hashed with a modern algorithm (Argon2id or bcrypt) and are never stored or logged in plain text. | Must | M1 |
| NFR-02 | All traffic is over HTTPS. | Must | M1 |
| NFR-03 | Login, sign-up, password reset and verification endpoints are rate-limited to prevent brute-force attacks and email spam. | Must | M1 |
| NFR-04 | Every API request is checked on the server against privacy, block and role rules. The client is never trusted to enforce them. | Must | M1 |
| NFR-05 | Uploaded images have EXIF metadata (including location) removed, are resized, and are stored in object storage rather than the database. | Must | M1 |
| NFR-06 | Input is validated on the server, and output is escaped to prevent XSS. All database queries are parameterised. | Must | M1 |
| NFR-07 | The web client is responsive and works on mobile browsers. | Must | M1 |
| NFR-08 | The API is versioned (e.g. `/api/v1/...`) so that a future mobile app keeps working when the API changes. | Must | M1 |
| NFR-09 | Feed and list endpoints are paginated. | Must | M1 |
| NFR-10 | Automated tests cover privacy, blocking and permission rules. | Should | M1 |
| NFR-11 | Images are automatically scanned for explicit content before they are published. | Should | M4 |
| NFR-12 | UK GDPR compliance: a privacy policy, a lawful basis for each kind of data, data export (SET-10), retention periods for disabled accounts and logs, and a documented erasure process. | Must | M5 |
| NFR-13 | Safeguarding: date of birth is collected at sign-up. Users under 18 can't make their account public and can only receive messages from mutuals. | Must | M5 |
| NFR-14 | The web client meets WCAG 2.2 AA. | Should | M5 |

---

## 7. Proposed tech stack

Instagram runs Python/Django, with PostgreSQL as its main database, Redis for feeds and sessions, Amazon S3 for photos and a CDN. At its scale it also uses Cassandra and many other systems, but those aren't needed here. This stack follows the same core design:

| Layer | Choice | Why |
|---|---|---|
| Backend API | **Python + Django + Django REST Framework** | The same framework Instagram started on and still uses. It includes an ORM, migrations, an admin panel (useful for REP-09 and verification queues) and authentication. |
| Database | **PostgreSQL** | Relational data (users, follows, roles) fits it well. It's the industry standard. |
| Cache / real-time | **Redis** | Caches feeds and counts, handles rate limiting (NFR-03), and acts as the message broker for real-time messaging (via Django Channels and WebSockets). |
| Background jobs | **Celery** (using Redis) | Sends emails, processes images, sends event reminders and runs the yearly re-verification checks. |
| Media storage | **S3-compatible object storage** (AWS S3, Cloudflare R2 or MinIO locally) | Keeps images out of the database and works with a CDN. |
| Web client | **React + TypeScript** (Vite or Next.js) | The industry standard, and what Instagram's web client uses. |
| Mobile (future) | **React Native** | Reuses React skills and the same API. |
| Auth | Session cookies for the web client; token auth (e.g. JWT) for the mobile app later | Cookie sessions are the safer default in browsers. |
| Dev / deploy | **Docker Compose** locally; GitHub Actions for CI | One command starts the API, database and Redis. |

---

## 8. Open questions

| ID | Question | Current assumption |
|---|---|---|
| — | No open questions. Add new ones here as they come up. | — |

### 8.1 Decisions log

| ID | Decision | Requirements |
|---|---|---|
| D1 | Students and staff are distinguished by a Student / Staff choice at sign-up. Staff are approved manually: by the platform admin at first, then by each university's own admins. | ACC-13 to ACC-13c |
| D2 | A disabled account is permanently deleted after 12 months. | ACC-10a |
| D3 | Relationship status has been dropped. | — |
| D4 | New accounts are private by default, and the user is told so after sign-up with a link to change it. | PRV-01, PRV-01a |
| D5 | Alumni keep their existing memberships, need approval to join any organisation, and follow and message other accounts under the normal rules. | ALM-01 to ALM-06 |
| D6 | A student who also teaches keeps one account and applies for the staff tick. Postgraduate Research students are invited to apply once a year. | ACC-13d, ACC-13e |
| D7 | Staff can create organisations under the same rules as students. Each organisation is tagged Run by students, Run by staff, or Run by staff and students. School / department organisations must be run by staff. | ORG-01 to ORG-01b |
| D8 | Until a university gets in touch, the platform admin handles its approvals. Once it does, the platform admin sets up accounts for the university's appointed admin team. | Glossary, section 5 |
| D9 | The developer, as platform admin, moderates every space until that university appoints its own moderators. | REP-04, REP-09 |
| D10 | Every post from an organisation the user follows appears in their feed. Posts from organisations they're a member of are ranked higher. | FED-01, FED-01a, ORG-06a |

---

## 9. Future ideas

- **Cross-university board:** a shared board where only verified organisations can post, e.g. inter-university competitions and national society events. Users from every space can see it.
- **Mobile app** (React Native) using the same API.
- **University single sign-on** for login and staff verification.
- Group chats, personal events, stories.
