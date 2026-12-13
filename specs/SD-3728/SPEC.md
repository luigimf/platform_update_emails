# SD-3728 — Clients platform update email — template

Epic: SD-3725 · Brief: `EMAIL-BRIEF.md` §1 · Template: `emails/18-platform-update-clients.html`

## Settings
| Field | Value |
|---|---|
| Subject | Our platform is now built for engineering capacity subscriptions |
| Preview text | Virtual Benches, subscription usage, work logs and performance, all in your manager dashboard. |
| From | Existing platform sender (Castillians) |
| Reply-to | brand@castillians.com |
| Merge fields | None |

## Content (in order)
1. Logo → https://castillians.com
2. H1 "Our platform is now built for engineering capacity subscriptions" + intro paragraph
3. H2 "What's new" — illustrated items:
   - Your Virtual Benches in one place (`18-cli-benches.png`) + 3 ticks
   - Engineer work logs on every bench (`18-cli-worklogs.png`)
   - Invite your team (`18-cli-invite.png`)
   - Support for channel partners (`18-cli-partners.png`)
4. "For any engineering capacity needs, reach out to **brand@castillians.com** to book a call." (`mailto:`, bold #141313, no underline)
5. Thanks, The Castillians Team
6. Footer (receiving reason, address, fictional-names line)

No CTA button.

## Rules
- Use the HTML as is; don't let the sending tool rewrite styles or wrap it in its own layout.
- Keep the hidden preheader span; keep all alt texts.

## Test cases
1. Send to self → subject, preview text, sender, reply-to as above.
2. Click the logo and brand@ address → correct destination.
3. Width 375px → single column, images full width.
4. Search the sent source for `{{` → no matches.
