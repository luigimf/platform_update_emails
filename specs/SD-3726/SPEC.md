# SD-3726 — Host the platform update email images

Epic: SD-3725 · Brief: `EMAIL-BRIEF.md` §2

## Task
Upload the 7 PNGs in `emails/assets/` unchanged to `https://app.castillians.com/assets/` (same folder as `castillians-logo.png`).

| File | Used by |
|---|---|
| 18-eng-timesheet.png | SD-3727 |
| 18-eng-description.png | SD-3727 |
| 18-eng-invoices.png | SD-3727 |
| 18-cli-benches.png | SD-3728 |
| 18-cli-worklogs.png | SD-3728 |
| 18-cli-invite.png | SD-3728 |
| 18-cli-partners.png | SD-3728 |

## Rules
- Exact names and case; no query strings, no renaming, no re-compression that changes dimensions (1024 × 540).
- Public: 200, `Content-Type: image/png`, no auth/cookies/redirects. Long cache headers are fine.
- Permanent: never delete or overwrite after the send.

## Test cases
1. `curl -I https://app.castillians.com/assets/18-eng-timesheet.png` → `200`, `image/png` (repeat for all 7 + logo).
2. Open each URL in a private window → image shows, no sign-in.
3. Open both templates in a browser → all images load.
