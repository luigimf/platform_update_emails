# SD-3730 — Test sends and email client QA

Epic: SD-3725 · Brief: `EMAIL-BRIEF.md` §4

## Matrix
| Client | Engineers | Clients |
|---|---|---|
| Gmail web | ☐ | ☐ |
| Gmail iOS | ☐ | ☐ |
| Gmail Android | ☐ | ☐ |
| Outlook Windows desktop | ☐ | ☐ |
| Outlook web | ☐ | ☐ |
| Outlook iOS | ☐ | ☐ |
| Apple Mail macOS | ☐ | ☐ |
| Apple Mail iOS | ☐ | ☐ |

## Check in every client
- Subject and preview text
- All images load; rounded corners; no gaps or stray borders
- Text, ticks, spacing match the "Platform Update Emails" design page
- Links, button and `mailto:` addresses work
- Footer including the fictional-names line
- Mobile ≤ 620px: single column, no horizontal scroll
- Dark mode: text readable; logo and images legible
- Images off: alt text shows; email still reads in order

## Process
Log each issue with a screenshot → fix in `emails/*.html` → add a line to `HANDOFF-LOG.md` → re-test. Product owner signs off before SD-3729 sends.
