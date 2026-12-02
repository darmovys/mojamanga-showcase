<div align="center">

<img src="docs/logo.webp" alt="MojaManga website logo" width="110" />

# MojaManga (Моя Манга)

**Project Status:** In active development · Pre-Beta

`React` · `TypeScript` · `TanStack Start` · `ElysiaJS` · `Prisma` · `PostgreSQL`

A web platform for reading manga, manhwa, manhua, and comics in Ukrainian. Users power the site themselves: they form scanlation teams, submit titles for translation, and add creators (authors and artists), while moderators ensure everyone follows the site rules. The interface supports full keyboard navigation, is touch-friendly, and features rich animations.

<p>
  <b>English</b> · <a href="README.uk.md">Українська</a>
</p>

<img src="docs/screenshots/homepage.webp" width="100%" alt="MojaManga · Homepage" />

</div>

## Concept & Key Features

The platform is built around team-based scanlation and content pre-moderation.

- **Team-based translation:** users create teams, manage members, and claim titles. Multiple teams can translate the same title in parallel.
- **Pre-moderation:** submissions for new titles, authors and artists (creators), and new teams go through a moderation queue. This helps reduce duplicates and spam.
- **Submission statuses:** authors can track the status of each request (_Pending_, _Approved_, _Rejected_) in their personal dashboard.

<br />

## What's Implemented

### Homepage & Themes

A responsive homepage layout featuring a Hero slider for recommended titles and a feed of the latest updates. _(Currently displays mock data until the catalog and reader modules are completed.)_

> _[Insert video 1: scrolling through the Hero slider, updates feed, and switching themes]_

---

### Image Upload & Cropping

A custom interactive image cropper with keyboard navigation support.

Technical details:

- Built from scratch using the Canvas API with no third-party UI libraries, preserving aspect ratios on window resize. Includes a red highlight to indicate when the crop area reaches one of the image boundaries.
- The client converts images to WebP and optimizes them before uploading to S3 storage. Static images are cropped client-side to avoid unnecessary server load.
- Supports cropping animated GIFs while preserving animation. Unlike static images, GIFs are processed on the server since every individual frame must be cropped, which would take significantly longer in the browser.

> _[Insert video 2: custom image cropper in action inside a form]_

---

### Content Crowdsourcing & Moderation

- **Submitting titles:** a request form for adding new titles with localized names, descriptions, metadata, genres, tags, linked authors and artists, external links, and team selection.
- **Submitting creators and teams:** request forms for adding authors, artists, and new scanlation teams.
- **Moderator dashboard:** category-based navigation for submissions, detailed request view, and actions: approve, request changes, or reject.
- **My Requests:** a dashboard for tracking submitted requests across different statuses.

Technical details:

- Complex form logic is reused across creation, editing, and revision flows for various entity types (titles, teams, creators, etc.).

> _[Insert video 3: filling out the title submission form and opening the help guide]_
>
> _[Insert video 4: moderation cycle — moderator approving a request and the status updating in "My Requests"]_

---

### User & Team Profiles

- **User profile:** avatar with a banner image, stats, role badges, list of teams, and personal account settings.
- **Scanlation teams:** public team page displaying titles in progress, along with basic team info editing.

> _[Insert video 5: navigating from a user profile to a team page and its settings]_

---

### Authentication, Security & Sessions

- Sign up, sign in (via email or username), email verification, password reset, and email change with double confirmation.
- **Active session management:** view the current and other active devices (browser, OS, IP address, last active time) and revoke all other sessions in one click.
- **Transactional emails:** custom HTML email templates for account verification, email changes, and password resets.
- Custom 403 and 404 error pages.

Technical details:

- Server-side authentication and role-based access control (RBAC) powered by Better Auth.
- API endpoints and public forms are protected against abuse via rate limiting (`rate-limiter-flexible`). Select routes also use Cloudflare Turnstile Captcha.

> _[Insert video 6: viewing the "Devices" tab and terminating other sessions]_

<details>
<summary>Screenshots of authentication, emails, and error pages</summary>

#### Sign In & Sign Up

![Sign In](docs/screenshots/login.webp)
![Sign Up](docs/screenshots/signup.webp)

#### Transactional Emails

![Email verification template](docs/screenshots/verify-email-request.webp)
![Email change confirmation template](docs/screenshots/change-email-request.webp)
![Password reset confirmation template](docs/screenshots/password-reset-request.webp)

#### 403 / 404 Pages

![403 Page](docs/screenshots/403.webp)
![404 Page](docs/screenshots/404.webp)

</details>

<br />

## Roadmap

### Phase 1: Core Completion & Beta Launch

- [x] Authentication, active session management, and transactional emails
- [x] Profile settings and custom image cropper
- [x] Creating teams, creators, and titles with pre-moderation
- [x] Personal submission tracking dashboard (teams, titles)
- [ ] Team management: reviewing join requests, managing members and their roles
- [ ] Title page: cover art, synopsis, metadata, scanlation teams, and chapter list
- [ ] Reader: chapter page viewer (vertical strip and single-page modes, chapter navigation)
- [ ] Comments: discussions on titles, chapters, etc.
- [ ] Catalog & search: filtering by genres, tags, statuses, release years, and live search
- [ ] Content editing: proposing edits to existing titles and creators with moderation
- [ ] Notifications: notification center and delivery preferences
- [ ] Adapting all animations for users sensitive to motion (`prefers-reduced-motion`)
- [ ] Public Beta release

### Phase 2: Community Growth (Post-Beta)

- [ ] Site news and announcements section
- [ ] Community discussion forum
- [ ] Comment reporting system and user permission management
- [ ] More to come...

<br />

## Tech Stack

| Category               | Technologies                             |
| :--------------------- | :--------------------------------------- |
| **Frontend**           | React, TypeScript, TanStack Start        |
| **Routing & Data**     | TanStack Router, TanStack Query          |
| **Forms & Validation** | TanStack Form, Zod                       |
| **UI & Styling**       | Base UI, SCSS Modules, Motion            |
| **Backend**            | Node.js, ElysiaJS, rate-limiter-flexible |
| **Database**           | PostgreSQL, Prisma ORM, Neon             |
| **Authentication**     | Better Auth                              |
| **Storage**            | AWS SDK for S3                           |
| **Email**              | Resend, React Email                      |
| **Other**              | Embla Carousel, Lucide, date-fns, MDX    |

<br />

## Application Architecture

- Full end-to-end type safety for client-server communication using ElysiaJS and Eden Treaty.
- Centralized protection against losing unsaved changes during navigation via the `useNavigationGuard` hook.

<br />

## Accessibility & Animations

### Accessibility

- Full keyboard navigation support across the entire website.
- Every button has a minimum touch target of 48 × 48 px, even when visually smaller, handled by the `ClickTargetHelper` component.
- Icon-only buttons include a `VisuallyHidden` component describing their action for screen readers.
- Most components from Base UI (including Dialog, Select, Combobox, Menu, and Tooltip) come with built-in accessibility features. For example, Dialog traps focus within the component, locks page scrolling, renders outside the app root via React portals to avoid stacking context issues regardless of where it's invoked, closes with the `Esc` key, and returns focus to its trigger button.
- CSS logical properties (`block-size` instead of `height`, etc.) are used by default, and `rem` units are preferred over `px` in most cases (with exceptions like `border`).

### Animations

Exit animations on unmount are handled natively by Base UI components. All other animations are powered by Motion.
