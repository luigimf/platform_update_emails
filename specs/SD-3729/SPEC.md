# SD-3729 — Audiences and broadcast send

Epic: SD-3725 · Brief: `EMAIL-BRIEF.md` §3

## Lists
| Email | Include | Source |
|---|---|---|
| Engineers (SD-3727) | Engineer accounts with GT Status = Vetted | Zoho, read at send time |
| Clients (SD-3728) | All client manager accounts — Admin, Manager, Viewer — all brands, with or without a subscription | Platform user records |

Exclude from both: deactivated/deleted accounts, suppressed addresses (bounce, complaint, unsubscribe). Deduplicate by lower-cased email.

## Send
- One-off, manual, at a date/time confirmed by the product owner. Never repeated; not tied to any platform event.
- Before: share both recipient counts with the product owner; SD-3730 signed off.
- After: share a send log per email — recipients, delivered, bounced, failed.

## Edge cases
- Person with both an engineer and a manager account → one copy of each email.
- Engineer whose GT Status changes before send → list is built at send time, so the current status applies.
- Manager on several brands → one copy.

## Test cases
1. Engineers list contains only Vetted engineers (spot-check 5 non-Vetted are absent).
2. Clients list includes a manager with no subscription.
3. No duplicate addresses in either list.
