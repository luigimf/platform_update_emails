# SD-3727 — Engineers platform update email — template

Epic: SD-3725 · Brief: `EMAIL-BRIEF.md` §1 · Template: `emails/18-platform-update-engineers.html`

## Settings
| Field | Value |
|---|---|
| Subject | A new timesheet is coming to your Castillians dashboard |
| Preview text | Log your hours with a short description of the work you've done. |
| From | Existing platform sender (Castillians) |
| Reply-to | humancapital@castillians.com |
| Merge fields | None |

## Content (in order)
1. Logo → https://castillians.com
2. H1 "A new timesheet is coming to your dashboard" + intro paragraph
3. H2 "How our new subscription model works" — 3 ticks + closing sentence
4. H2 "What's changing for you" — illustrated items:
   - A new timesheet in your dashboard (`18-eng-timesheet.png`)
   - A short description for every entry (`18-eng-description.png`)
   - An updated Invoices page (`18-eng-invoices.png`)
5. H2 "When you'll start using it" — "dashboard" links to https://castillians.com/login
6. Button **Go to Your Dashboard** → https://castillians.com/login
7. "If you have any questions, just reply to **humancapital@castillians.com**." (`mailto:`, bold #141313, no underline)
8. Thanks, The Castillians Team
9. Footer (receiving reason, address, fictional-names line)

## Rules
- Use the HTML as is; don't let the sending tool rewrite styles or wrap it in its own layout.
- Keep the hidden preheader span; keep all alt texts.

## Test cases
1. Send to self → subject, preview text, sender, reply-to as above.
2. Click every link and both buttons/addresses → correct destination.
3. Width 375px → single column, images full width.
4. Search the sent source for `{{` → no matches.
