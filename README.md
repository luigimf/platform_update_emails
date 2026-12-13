# Platform Update Emails

Two one-off broadcast emails announcing the updated Castillians platform for engineering capacity subscriptions.

Jira epic: **SD-3725**

> **On hold: do not pick up yet.** Likely February 2027, once the January parallel run has gone well and the emails have been presented to and confirmed by the team in the product meeting.

| Email | Audience | Template |
|---|---|---|
| Engineers: "A new timesheet is coming to your dashboard" | Every engineer with GT Status = Vetted | `emails/18-platform-update-engineers.html` |
| Clients: "Our platform is now built for engineering capacity subscriptions" | Every client manager, with or without a subscription | `emails/18-platform-update-clients.html` |

## Layout

```
emails/
  18-platform-update-engineers.html   send-ready HTML (engineers)
  18-platform-update-clients.html     send-ready HTML (clients)
  assets/                             7 illustrations, hosted at https://app.castillians.com/assets/
specs/
  EMAIL-BRIEF.md                      shared rules (copy, assets, audiences, QA)
  HANDOFF-LOG.md                      dated design decisions
  SD-3726/SPEC.md                     Host the email images
  SD-3727/SPEC.md                     Engineers email — template
  SD-3728/SPEC.md                     Clients email — template
  SD-3729/SPEC.md                     Audiences and broadcast send
  SD-3730/SPEC.md                     Test sends and email client QA
```

## Previewing

The templates load images from their production URLs (`https://app.castillians.com/assets/…`). Until SD-3726 is done, open the "Platform Update Emails" page in the Castillians Platform Engine design project to preview them with images.

## Rules

- The HTML in `emails/` is the source of truth. Any copy or layout change is made here first, then re-tested (SD-3730), and logged in `specs/HANDOFF-LOG.md`.
- No personalisation or merge fields in either email.
- Names of people, companies and brands in the images are fictional; the footer of each email says so.
