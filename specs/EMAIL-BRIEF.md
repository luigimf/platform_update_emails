# Platform Update Emails — brief

Epic: SD-3725. Stories cite the sections below by number.

## 1. Emails

| | Engineers (SD-3727) | Clients (SD-3728) |
|---|---|---|
| Template | `emails/18-platform-update-engineers.html` | `emails/18-platform-update-clients.html` |
| Subject | A new timesheet is coming to your Castillians dashboard | Our platform is now built for engineering capacity subscriptions |
| Preview text | Log your hours with a short description of the work you've done. | Virtual Benches, subscription usage, work logs and performance, all in your manager dashboard. |
| Reply-to | humancapital@castillians.com | brand@castillians.com |
| CTA button | Go to Your Dashboard → https://castillians.com/login; quick links Work Log → /work-log, Invoices → /invoices | None |
| Deadline notice | Hours must be logged by the last day of the calendar month or they are not paid for that month | None |
| Illustrations | 3 | 4 |
| Personalisation | None | None |

Shared build rules:

- Table-based HTML, inline styles, 600px card on #F4F4F4, Arial. Mobile layout below 620px (`.wrap`, `.pad`, `.h1`).
- Text colours: headings #141313, body #787878, footer #9A9A9A. Ticks (✓) and email addresses in body copy are bold #141313; email addresses have no underline. In-text links are underlined #787878.
- Each illustrated item: image (512px wide, 12px radius) → bold heading → body text, separated by 1px #E5E5E5 rules.
- Footer: reason for receiving, company address, and the italic line "The names of people, companies and brands shown in the images are fictional and used for illustration only."
- The hidden preheader in each HTML file matches the preview text above.

## 2. Assets

| File | Email | Shows |
|---|---|---|
| `18-eng-timesheet.png` | Engineers | Timesheet entries list |
| `18-eng-description.png` | Engineers | Work description field + Log Hours |
| `18-eng-invoices.png` | Engineers | Invoices page, earnings by Virtual Bench |
| `18-cli-benches.png` | Clients | Virtual Bench card: capacity, subscription, usage |
| `18-cli-worklogs.png` | Clients | Engineer work logs on a bench |
| `18-cli-invite.png` | Clients | Invite a member: bench access and role |
| `18-cli-partners.png` | Clients | Partner brand members with bench access |

- All PNG, 1024 × 540 (2× for 512px display), transparent rounded corners.
- Hosted at `https://app.castillians.com/assets/<file>`, next to `castillians-logo.png`. Public, no auth, never renamed or removed.
- Images are crops of the real platform UI on a soft brand-glow panel, with a cursor at the edge of the control being described. All names, brands and figures are fictional.

## 3. Audiences

- **Engineers:** every engineer account with GT Status = Vetted in Zoho, read at send time.
- **Clients:** every client manager account, all roles (Admin, Manager, Viewer) and all brands, with or without an active subscription.
- Both: exclude deactivated/deleted accounts and suppressed addresses; deduplicate by email (case-insensitive).
- One-off manual broadcast per email. Not triggered by any platform event; never repeated.

## 4. QA

- Test sends to an internal list before the broadcast.
- Clients: Gmail (web, iOS, Android), Outlook (Windows desktop, web, iOS), Apple Mail (macOS, iOS).
- Check: subject/preview, images, spacing, links, footer, mobile (≤ 620px), dark mode, images off (alt text).
- Product owner signs off before SD-3729 sends.
