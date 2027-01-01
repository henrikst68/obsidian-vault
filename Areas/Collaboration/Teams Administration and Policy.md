---
created: '2027-01-01'
status: active
tags:
  - teams
  - collaboration
  - microsoft365
type: reference
updated: '2027-01-01'
---
# Teams administration and policy changes

> Extracted on 2027-01-01 from the Collaboration Morning Briefs (2026-05-07 to 2026-11-11). Those briefs are automated news summaries.
> Items are **unverified news** unless marked **Verified**. Dates may have moved since. Check the Message Center or Microsoft Learn before you act. Links in brackets point to the source brief (MM-DD, 2026).

## External access and security

- External meeting bots: organizers can hold detected bots in the lobby until approved ([[Collaboration Morning Brief 2026-07-15|07-15]])
- External meeting bots: a policy can block all identified bots automatically. General availability October 2026 ([[Collaboration Morning Brief 2026-09-24|09-24]], [[Collaboration Morning Brief 2026-09-25|09-25]])
- PowerShell controls for federated chat, off by default: external access restrictions (2026-08-14) and mutual federation (2026-09-30) ([[Collaboration Morning Brief 2026-08-05|08-05]])
- QR codes in images from external users are hidden by default from early October ([[Collaboration Morning Brief 2026-10-06|10-06]])
- AI phishing detection for first contact from external users (MC1519866). General availability early to mid December ([[Collaboration Morning Brief 2026-10-27|10-27]], [[Collaboration Morning Brief 2026-11-06|11-06]])
- Detection of synthetic audio and video (deepfakes) by third-party providers, planned ([[Collaboration Morning Brief 2026-10-09|10-09]], [[Collaboration Morning Brief 2026-10-26|10-26]])
- Conditional Access for selected sensitive meetings ([[Collaboration Morning Brief 2026-10-06|10-06]])
- Owner approval for joining private teams with a join code, from late August ([[Collaboration Morning Brief 2026-08-26|08-26]])
- File sharing in external chats. The briefs disagree: Microsoft stopped the change on 10-15, but the brief of 10-20 says it is on by default from late October. Check the tenant ([[Collaboration Morning Brief 2026-10-16|10-16]], [[Collaboration Morning Brief 2026-10-20|10-20]])

## Meeting AI, recording and retention

- "Meeting AI" switch: licensed organizers and presenters turn Copilot, Facilitator and recap on or off during a meeting ([[Collaboration Morning Brief 2026-07-14|07-14]], [[Collaboration Morning Brief 2026-07-21|07-21]])
- The Copilot meeting policy is split into two controls: MeetingAI and TranscriptionWithMeetingAI. Existing settings are mapped automatically ([[Collaboration Morning Brief 2026-11-09|11-09]])
- Facilitator can search the web and answer without being asked. Off by default, switched on per meeting, and all participants see the answers, external guests included ([[Collaboration Morning Brief 2026-07-14|07-14]], [[Collaboration Morning Brief 2026-09-16|09-16]])
- Retention: older Teams retention policies no longer cover Copilot interactions. A separate Copilot retention policy is needed ([[Collaboration Morning Brief 2026-10-13|10-13]], [[Collaboration Morning Brief 2026-10-14|10-14]])
- AI meeting archive: a summary file per eligible meeting in tenant-owned SharePoint Embedded, default retention five years ([[Collaboration Morning Brief 2026-08-17|08-17]])
- Recording and transcription are on by default in the global calling policy, for new tenants and existing tenants that never changed it ([[Collaboration Morning Brief 2026-09-10|09-10]])
- Meeting recordings can inherit the sensitivity label of the meeting ([[Collaboration Morning Brief 2026-07-31|07-31]])
- Copilot mobile can record in-person meetings, on by default. Can be disabled through Intune ([[Collaboration Morning Brief 2026-08-12|08-12]])

## Agents, apps and data processing

- Teams Core agents such as Facilitator are managed in the Teams admin center ([[Collaboration Morning Brief 2026-09-28|09-28]])
- Third-party agents can be governed in the Teams admin center, planned for October 2026 ([[Collaboration Morning Brief 2026-09-08|09-08]])
- Standard users can create agent blueprints from 2026-11-04 unless an admin turns it off ([[Collaboration Morning Brief 2026-11-03|11-03]])
- "Advanced package uploads" in the Copilot control system is on by default. Review date was 2026-10-25 ([[Collaboration Morning Brief 2026-10-15|10-15]])
- OpenAI as subprocessor in Microsoft 365: enabled by default for eligible commercial tenants from 2026-07-24 unless opted out ([[Collaboration Morning Brief 2026-07-30|07-30]], [[Collaboration Morning Brief 2026-08-10|08-10]])
- Work IQ access to real-time transcripts changes on 2026-11-14 ([[Collaboration Morning Brief 2026-11-02|11-02]])

## Operations and telephony

- Org-wide "Meetings & Calls" live view in the Teams admin center. Meetings show when at least one participant has Teams Premium or Rooms Pro ([[Collaboration Morning Brief 2026-09-08|09-08]])
- Multi-line for Teams Phone: up to 10 numbers per user ([[Collaboration Morning Brief 2026-08-31|08-31]])
- Voicemail by email can be sent from your own domain, with SPF, DKIM and DMARC ([[Collaboration Morning Brief 2026-10-21|10-21]])
- Town halls: audio and video offloading for attendees on VDI ([[Collaboration Morning Brief 2026-10-12|10-12]])
- Event organizers can share video directly from OneDrive, planned from December 2026 ([[Collaboration Morning Brief 2026-10-19|10-19]])
- Microsoft Places: check-in through office Wi-Fi. Off by default, and users can decline ([[Collaboration Morning Brief 2026-06-25|06-25]], [[Collaboration Morning Brief 2026-07-09|07-09]])
- The Copilot web app moved to `copilot.cloud.microsoft`. Proxy, firewall and Conditional Access rules must allow it ([[Collaboration Morning Brief 2026-10-01|10-01]])
- "What's New in Teams" changed from monthly to quarterly publication ([[Collaboration Morning Brief 2026-10-02|10-02]])

## Log

- 2027-01-01: Created from the briefs.
