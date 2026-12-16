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
   - A new timesheet in your dashboard (`18-eng-timesheet.png`) — ends with link "Open Work Log" → https://castillians.com/work-log
   - A short description for every entry (`18-eng-description.png`)
   - An updated Invoices page (`18-eng-invoices.png`) — ends with link "Open Invoices" → https://castillians.com/invoices
5. H2 "When you'll start using it" — "dashboard" links to https://castillians.com/login
6. **Monthly deadline notice** (red #D01329 4px left bar, #FDF2F3 fill, #F5C6CC 1px border, 8px corners): bold "Log your hours by the last day of each month", then "It's critical that all your hours for a month are logged by the **last day of that calendar month**. Hours not logged by then **will not be paid** for that month."
7. Button **Go to Your Dashboard** → https://castillians.com/login
8. "Quick links" (14px #787878) + two outline buttons (1px #141313, 4px corners): **Work Log** → https://castillians.com/work-log · **Invoices** → https://castillians.com/invoices
9. "If you have any questions, just reply to **humancapital@castillians.com**." (`mailto:`, bold #141313, no underline)
10. Thanks, The Castillians Team
11. Footer (receiving reason, address, fictional-names line)

## Rules
- Use the HTML as is; don't let the sending tool rewrite styles or wrap it in its own layout.
- Keep the hidden preheader span; keep all alt texts.

## Test cases
1. Send to self → subject, preview text, sender, reply-to as above.
2. Click every link, all three buttons and the address → correct destination.
3. Width 375px → single column, images full width.
4. Search the sent source for `{{` → no matches.
5. Work Log and Invoices links → logged-out users land on login, then on that page.
