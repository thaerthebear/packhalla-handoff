# Packhalla: project handoff
**Snapshot date: December 5, 2026 (UTC)**

[Public Packhalla preview](https://packhalla.com/)

This repository is a public, documentation-only handoff for understanding the project and planning future development. It is not a runnable source release or an assertion that the application is production-ready. The engineering repository, unpublished work, customer records, credentials, private infrastructure, and third-party licensed assets are intentionally excluded. No additional license has been granted.

## Product
Packhalla is a web-first collectible-card experience. Its intended journey is: browse packs, choose a pack or multi-pack box, open it with an interactive tear animation, review the revealed collectible, keep it in a personal vault, or review available sale and shipping options. The project also includes collection browsing, catalog and inventory management, support operations, and an administrative dashboard.

The deployed preview uses practice credits and synthetic card inventory. Real purchases, cash-out and fulfillment are disabled. A public preview is not a real-money launch, and sample card descriptions and practice credit amounts are not offers to sell physical stock.

## Architecture and design
- TypeScript monorepo, React/Vite web application and a Node.js HTTP API.
- PostgreSQL persistence and a shared typed database/schema layer; separate worker processes for background operations.
- Cloudflare hosts the public web edge; API hosting and database are separate. The authentication design uses WorkOS.
- Shared domain types and money representations keep the browser and API consistent. The server is authoritative for availability, price, receipts, account ownership, and actions.
- Pack presentation: original Packhalla slab branding, light collector's table, colored edition accents, single-pack and nine-pack ETB experiences. The tear gesture and card reveal are real interactive UI rather than a prerecorded whole opening.
- Backend design includes receipt recovery, duplicate-request handling, inventory reservation, controlled admin roles, and auditable operations. These are design goals and tested behaviors, not a certification that any deployment has no security flaws.
- Public practice mode and isolated synthetic test environments are distinct; never substitute real funds or customer inventory for practice fixtures.

## Deployment record
At the Dec. 4 public practice audit, 10 live hosted-practice checks passed, including the public application, API readiness, practice catalog, signed-out behavior, and disabled money rails. A separate source-provenance check did not pass. The exact deployed API build must be reconciled with the engineering source before another release. Development was paused by the owner on Dec. 5; this handoff does not deploy or modify the website.

The current public catalog read on Dec. 5 showed five sample editions at one practice credit apiece. Do not confuse this with the desired future price ladder below.

## Proposed ten-edition practice ladder
The earlier project design and competitor review inspired these original Packhalla edition names. The owner selected ten levels, not an earlier eleventh reserve edition. These are **proposed practice-credit amounts**, not the current live price, actual retail pricing, promised card values, or offers.

| Edition | Practice credits |
| --- | ---: |
| Evidence Zero | 1.00 |
| Origin Vault | 2.50 |
| Prism Vault | 5.00 |
| Legacy Case | 10.00 |
| Retro Case | 25.00 |
| Echo Archive | 50.00 |
| Cipher Vault | 100.00 |
| Obsidian Case | 250.00 |
| Rune Vault | 500.00 |
| Sovereign Case | 1,000.00 |

An isolated synthetic API rehearsal passed the ten-amount catalog check and a practice-opening accounting check. The browser/label verification was interrupted when development was paused. The live catalog was not changed. Real stock, actual valuations, offer disclosures, and legal/payment approval remain separate requirements.

## Evidence and limitations
- Historical isolated tests verified practice receipt recovery, retries without a second charge, one winner for competing claims on the same final sample card, and continued availability of support during an emergency pause.
- A separate historical on-screen opening loop completed 100 practice openings. This is not proof of a current live release or physical iPhone acceptance.
- A private candidate previously passed thousands of local tests, type checks, and cross-browser checks on the developer machine. The hosted browser and lint release checks are not yet green on the pending candidate. Do not merge, deploy, or represent the candidate as released until ordinary required checks pass.
- An encrypted backup restore matched table counts and practice accounting. Scheduled backup operation, independent recovery access and key custody still need verification.
- A previous iPhone practice opening passed basic persistence; a physical rotation test mid-tear remains separate and incomplete.
- No real card inventory sign-off, live deposits or payouts, or real shipment is evidenced by these rehearsals.

## Development priorities when the owner resumes
1. Establish exact source provenance for the deployed web and API, preserve the rollback baseline, and review the pending candidate under ordinary release checks.
2. Complete the ten-edition synthetic practice catalog and verify the displayed and server prices match. Preserve historical receipts and clear practice-only labels.
3. Finish recovery readiness, independent access, automatic backups, and a real iPhone mid-tear rotation check.
4. Continue UX and accessibility polish: responsive ETB/single-pack parity, clear card decisions, reduced motion, and resilient return-to-opening behavior.
5. Before any commercial launch, have the owner and qualified advisers confirm inventory, valuation and disclosures, legal requirements, consumer safeguards, payment and fulfillment arrangements. Keep real-money features disabled in the meantime.

## Reading guidance for Grok or another reviewer
Treat this as the public handoff, not as a complete source repository. Separate what exists, what was tested in isolation, what was observed live, and what is still proposed. Do not assume a feature is enabled merely because a design or test exists. Suggest prioritized improvements with acceptance criteria, and avoid exposing or requesting credentials, private customer data, or operational details. The next engineering handoff should use a separately reviewed, sanitized source snapshot from precisely identified deployed revisions. Do not convert the private repository or its full git history to public without a dedicated disclosure review.

