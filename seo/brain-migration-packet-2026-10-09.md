# DayStar Brain migration packet: JD's Lawn & Landscaping
Prepared 2026-10-09. **Not yet saved to Brain.** The Brain tools were not available in the session that prepared this (no DayStar connector; only Asana, Atlassian, Figma, Gmail, Google Calendar, Intercom, Linear, Notion and Slack were configured). Import it once Brain is connected.

Before importing, run the comparison step: list and search clients (name, domain, external ID), pull the current profile, projects, memories, tasks, activity and handoffs, and let any newer Brain record win. Every item below carries an idempotency key so a repeat import creates no duplicates.

## Client
- **External ID:** `jds-lawn-and-landscaping`
- **Search by:** name "JD's Lawn & Landscaping" (variants seen: "JD's Lawn and Landscaping", "JD Lawn and Landscape"); domain `jdslawnandlandscaping.com`; external ID above.
- **Verified:** website https://jdslawnandlandscaping.com; phone (931) 801-6180; Clarksville, TN; established 2021 (per `client-info/business-info.md`); plan: Presence; service-area towns: Clarksville, Sango, Oak Grove KY, Hopkinsville KY, Springfield, Pleasant View.
- **Needs verification:** street address, hours, owner name, Google Business Profile URL, analytics ID (see Conflicts).
- **Repo:** `daystardigitalllc/jd-lawncare`. Work branch `claude/intelligent-meitner-7o9agf`, last commit `48a3e05` (2026-10-01). Default branch `main` last commit `31e4a96` (2026-08-09). No newer upstream commits as of 2026-10-09.

## Memories
| Key | Type | Content | Source / date |
| :--- | :--- | :--- | :--- |
| `jdl-stack-2026-10-09` | technical | WordPress on Cloudways. Theme Astra 4.13.6, no child theme. Active plugins: Elementor 4.3.3, Essential Addons for Elementor Lite 6.8.5, Fluent Snippets (folder `easy-code-manager` 10.56), Rank Math SEO 1.0.280, Header Footer Elementor 2.9.5, Breeze 2.6.0. Inactive: Akismet, Hello, Wordfence 9.0.2. One custom snippet: "Disable wpautop on Pages" (PHP, everywhere, published 2026-08-01). Pages are mostly raw HTML deployed from the repo via `development/deploy_wp_pages.py`. | Live REST read, 2026-10-09 |
| `jdl-service-scope-2026-10-01` | decision | **Mowing is NOT offered.** Business focus is landscaping and hardscaping: landscape design/build, mulch and soil, retaining walls, patios and hardscaping, excavating and grading. Do not recreate mowing pages, offers or schema. | Owner decision in chat, 2026-10-01 |
| `jdl-seo-baseline-2026-09-27` | seo | Search Console, Aug 31 to Sep 27 2026: 1,894 impressions and 28 clicks, versus 958 and 33 in the prior period. `landscapers clarksville tn`: 28 impressions, 2 clicks, average position 6.8. Which GSC property produced these numbers is unconfirmed. | Client brief |
| `jdl-gsc-properties` | technical | Two Search Console properties exist: a domain property and a URL-prefix `https://` property. Owner was told to keep both, use the domain property for 28/56/84-day comparisons, and submit `sitemap_index.xml`. | Chat, 2026-10-01 |
| `jdl-sitemap-structure` | technical | Rank Math sitemap index is `https://jdslawnandlandscaping.com/sitemap_index.xml` (page sitemap and Elementor header/footer sitemap). `sitemap.xml` redirects to it. | Live check, 2026-10-09 |
| `jdl-confirmed-claims` | content | Owner confirmed on 2026-10-01 that these claims are accurate: licensed and insured, 10+ years' experience, commercial work. "Natural Grass Restoration" is a real project. | Chat, 2026-10-01 |
| `jdl-portfolio-photos` | content | Live portfolio has 19 photos. Real hardscape-type work shown: stone-block bed edging, a gravel drive with timber edging, river rock beds, drain-trench work. There is no real patio or retaining-wall photo. Two images (`services-patios-1.jpg` firepit patio at dusk and `services-walls-1.jpg` terraced wall) look like stock or AI images and are unconfirmed. | Photo review, 2026-10-01 |
| `jdl-competitors` | seo | Local scope comparisons named in the brief: Gamble's Lawn Service, Destined Landscapes. | Client brief |
| `jdl-working-rules` | process | Do not invent services, prices, credentials, reviews, locations or rankings. Verify a listing exists before creating one. No outreach or form submissions without separate approval. Back up before CMS changes. Keep CRLF line endings when editing repo HTML (mixed endings). | Brief, 2026-10-01 |

## Completed work (activity)
All on 2026-10-01 unless noted. Report: `seo/implementation-report-2026-10-01.md`.
| Key | Activity |
| :--- | :--- |
| `jdl-act-verify-live-2026-10-01` | Verified live: `/services/weekly-lawn-mowing/` 404 (page id 59 already in trash) and `/hello-world/` indexable. Initial report committed on the work branch (the later updates through `48a3e05`). |
| `jdl-act-repo-mowing-removal` | Repo: deleted `services-lawn.html`; removed all links, schema offers, sitemap and deploy-script entries; reworded lawn-care copy; homepage title now "Clarksville, TN Landscapers & Hardscaping". Commit `a9a7295`. |
| `jdl-act-live-cleanup` | Live: backed up all pages and posts; moved `/hello-world/` to trash (404); removed mowing wording from 21 pages (footers, home testimonial and form option, contact form option, about, Oak Grove, mulch); updated Rank Math descriptions on about, portfolio and contact. |
| `jdl-act-sitemap-schema` | Owner purged sitemap cache and updated the organization description. Verified 2026-10-01: sitemaps no longer list the mowing or hello-world URLs; schema reads "Landscaping and hardscaping in Clarksville, TN...". Re-verified 2026-10-09: both URLs still 404 and still absent. |
| `jdl-act-portfolio-alt` | Live portfolio: rewrote 14 photo alt texts to match the images (fixed an earlier duplicate-alt mistake) and added links to the five service pages. |
| `jdl-act-live-pull-2026-10-09` | Pulled live state: no page changed after 2026-10-01 18:29:58 UTC; plugin list and snippet recorded above. |

## Tasks (open)
| Key | Task | Status / blocker |
| :--- | :--- | :--- |
| `jdl-task-resubmit-sitemap` | Submit `sitemap_index.xml` in Search Console and remove stale `sitemap.xml`, `page-sitemap.xml` and `post-sitemap.xml` entries | Owner was given steps; completion unverified |
| `jdl-task-revoke-app-passwords` | Revoke the WordPress application password shared in chat, and rotate the credential committed in `MASTER_START_PROMPT.md` (remove from repo history) | Open. Security. |
| `jdl-task-photo-authenticity` | Confirm whether the firepit patio and terraced wall images are real JD's jobs; replace with real photos if not; keep the "every project is a real homeowner's" claim honest | Blocked on owner |
| `jdl-task-hardscape-content` | Strengthen patio, retaining-wall and design/build pages with real project photos, scope, materials, wall heights, drainage and upkeep facts, plus portfolio links | Blocked on owner photos and facts |
| `jdl-task-nap-verify` | Confirm public address, hours and one canonical business-name form; reconcile `client-info/business-info.md` with the live schema | Blocked on owner |
| `jdl-task-listings-check` | Research (do not create yet) citations: Google Business Profile, Bing Places, Apple Business Connect, Yelp, Facebook, BBB, Chamber, Nextdoor and others. Record URL, NAP match, status, date. | Not started |
| `jdl-task-listing-mowing-sweep` | Check Facebook, GBP and other listings for leftover mowing mentions | Not started |
| `jdl-task-gsc-measurement` | Set up 28/56/84-day GSC comparison, branded vs non-branded | Needs GSC access or export |
| `jdl-task-repo-sync` | Repo static `portfolio.html` no longer matches the live gallery; decide whether to sync the repo to live | Open, low priority |

## Handoff (save only if newer than any existing handoff)
Key `jdl-handoff-2026-10-09`. State: mowing fully removed from repo and live; `/hello-world/` trashed; sitemaps and schema clean; portfolio alt text and service links done. Live site unchanged since 2026-10-01 18:29:58 UTC. Next: owner answers on photo authenticity, NAP and hardscape project facts; then draft patio and retaining-wall copy. Open risk: shared application password still needs revoking. Branch `claude/intelligent-meitner-7o9agf` at `48a3e05`, no PR opened.

## Conflicts and items needing verification
1. **Address and hours:** live schema shows 3213 Old Sango Rd, Clarksville, TN 37043, open Mon to Sun 9:00 to 17:00; `client-info/business-info.md` has only "Clarksville, TN" and hours missing. Unresolved.
2. **Business name:** three spellings are in use.
3. **GSC numbers:** property they came from is unknown.
4. **Stock vs real photos:** unconfirmed.
5. **Sitemap resubmission in GSC:** whether done is unknown.
6. **Technical notes drift:** `development/technical-notes.md` (older) lists Elementor 4.1.4, Rank Math 1.0.273, Wordfence active, Fluent Snippets 10.55, Hayes Template Library and UAE. The live 2026-10-09 read is newer and wins: Wordfence is now inactive and Hayes and UAE are absent.
7. **Shrub trimming and seasonal cleanups:** wording was in the old schema description; owner never confirmed these services. Not saved as services.

## Deliberately not saved
- Both WordPress application passwords (the one in `MASTER_START_PROMPT.md` and the one shared in chat) and the admin username of the credential.
- Personal and business email addresses, and the owner's Gmail.
- Unapproved drafts (patio and wall copy placeholders, suggested listings) as facts.
- The full conversation.
