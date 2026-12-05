# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: curious W&L students of any major, with no CAD or 3D-printing experience needed, who want to know what the group is and whether they can join. Photographers, writers and organizers are explicitly welcome.
Secondary: people who find the group's Instagram (@enablewlu) and want more than a photo grid; people asking "what is that thing you're printing?" about the IQ Center work.
Maintainers: the officers who keep the site, and whoever runs the club next.

## Product Purpose
The group's one-page home. It says who e-NABLE at W&L is, shows what the group does (printing, assembling and adjusting e-NABLE's free, open-source prosthetic hand designs at W&L's IQ Center) and sends interested students to Instagram. Success: a curious student understands the group and feels able to join. [inferred] No metric is stated.

## Positioning
A student initiative at Washington and Lee working from e-NABLE's open designs. Not an official e-NABLE chapter and no claim of university recognition (MEDIA.md: the community logo "does not represent chapter listing or university recognition"). Leads with people and their work, not a mission statement. The e-NABLE quote is attributed and refers to the global community.

## Operating Context
- The club is small and works at W&L's IQ Center.
- The only contact route is Instagram. No confirmed inbox or meeting schedule exists, so the page promises none and does not promise monitored DMs.
- Hand requests are not accepted yet; the FAQ points to the e-NABLE Hub.
- Photos and video are by group members, with publication consent from everyone pictured (confirmed by the organizer, Oct 9, 2026). MEDIA.md tracks origin, date and consent. Originals live in the club's Box folder, not the repo.
- Static HTML and CSS plus a small `site.js`, no build step. GitHub Pages serves `docs/` from `main`; pushing to `main` redeploys.
- Live at https://onionviolet.github.io/enable-wlu-site/

## Capabilities and Constraints
- One page: hero with team photo, a people photo set, a sideways build gallery with one silent video (loads only on play), a three-question FAQ, Contact, footer.
- Claims are deliberately modest: no build counts, recipients, partnerships or outcomes. No captions, since the wording might be wrong. Alt text describes only what is visible.
- Self-hosted Source Serif 4 is the only font file (SIL OFL). No trackers or third-party requests.
- Must work with JavaScript off and with reduced motion on. Checked at 320, 390 and 1440 px.
- No license file (all rights reserved on code and photos). The e-NABLE name, logo and quote belong to Enabling the Future.
- [open] Handover: the next officers need repo and Instagram access; no group-owned arrangement exists yet.

## Brand Commitments
Name: "e-NABLE at W&L". Plain, student-written voice (headline: "W&L students learning to build prosthetic hands"). Show real members and real work with consent. Never imply official e-NABLE or W&L endorsement. The e-NABLE logo is kept as an asset but intentionally not displayed.

## Evidence on Hand
Real, consented photos and one silent video in `docs/media/`, with a provenance table in MEDIA.md. The e-NABLE mission quote, attributed to Enabling the Future. Absent: build counts, recipients, partners, testimonials, a meeting schedule, an email address. Do not invent any.

## Product Principles
1. People first: the group and its members lead, then the work.
2. Claim only what is verified; omit numbers, outcomes and partnerships.
3. Welcome newcomers: any major, no experience needed, with a clear next step (Instagram).
4. Route honestly: send hand requests to the e-NABLE Hub rather than imply the club takes them.
5. Light and handover-friendly: static, tracker-free, easy for future officers to maintain. [inferred]

## Accessibility & Inclusion
Stated practice: skip link, readable with JS off, reduced motion respected, keyboard-operable gallery, descriptive alt text and video label. Welcomes all majors and skill levels. [open] No formal standard such as WCAG AA is recorded.
