# Performance diagnosis and hardscaping/excavating plan (2026-12-16)

**Limits of this analysis.** I have no Search Console, Google Analytics or Google Business Profile data. The only numbers I have are from the original brief (Aug 31 to Sep 27: 1,894 impressions, 28 clicks, versus 958 and 33 the period before). Nothing here proves why traffic moved. Items are labelled **Verified** (I checked it on the live site or in WordPress revision history) or **Hypothesis** (needs Search Console data to confirm).

## 1. What the numbers actually say
- **Verified:** the site is new. WordPress revision history shows the first edits on 2026-08-01, heavy building through Aug 10, and the first sitemap entries on Aug 8. Both comparison windows fall in its first 8 weeks.
- Clicks went from 33 to 28 (a change of 5 clicks), which is within normal noise. Impressions doubled while click-through rate fell from about 3.4% to about 1.5%. That pattern means Google was testing the pages for more, broader queries, but not for the ones that earn clicks. It is not evidence that demand fell.
- **Verified:** I cannot see what happened after Sep 27, and the later drop you describe is not in any data I was given.

## 2. Likely causes (ranked)
1. **Relevance mismatch from the mowing content (Hypothesis, strong).** A mowing page was listed in the sitemap from about Aug 8 (the sitemap's last-modified stamp for it). By Oct 1 it was in the WordPress trash and returned 404, yet it was still listed in the sitemap until the cache was purged after Oct 1. The exact date it was removed is not recorded in anything I can read. Footers, forms, a testimonial and schema also advertised lawn care for the same period. Those pages likely drew impressions for "lawn mowing"-type searches that had no matching page or intent. Check: Search Console, Pages report and the Queries report filtered for "mow" and "lawn".
2. **My Oct 1 cleanup (Verified change, effect unknown).** Removing lawn-care wording on Oct 1 was intended to cut those impressions. If impressions fell after Oct 1, that is expected, not a new problem. Compare queries before and after Oct 1 to separate the two.
3. **Hardscaping and excavating pages have almost no proof (Verified).**
   - The patio, retaining-wall and excavating pages each carry one image. The patio and wall pages' only image is the stock-looking `services-patios-1.jpg` / `services-walls-1.jpg`.
   - There is no on-page form; each service page has a "Request Estimate" card with a button instead (corrected after the visual review below).
   - Visible text is roughly 530 to 620 words including nav and footer, so little unique body copy.
   - Real patio and fire pit before/after photos were added to the portfolio on Nov 2, but they are not on the patio page.
4. **No analytics at all (Verified).** The homepage, service pages and contact page contain no Google Analytics, Tag Manager or call-tracking code. The business info file lists the analytics ID as missing. Calls and form fills therefore cannot be measured from the site, which is why "calls are down" can't be tested.
5. **Weak titles and thin, near-duplicate local pages (Verified).**
   - The five service-area pages have default titles such as "Sango, TN - JD Lawn and Landscape", with no service keyword.
   - Those pages run about 270 to 290 words and are 61 to 67% similar to each other.
   - The blog index, service-areas index and blog posts also use the default "JD Lawn and Landscape" title format, which doesn't match the brand name used elsewhere.
6. **Local competition is mostly directories and the map pack (partly Verified).** For "landscapers clarksville tn", "retaining wall contractor clarksville tn", "excavating grading contractor clarksville tn" and "paver patio fire pit installation clarksville tn", the web results were mostly Angi, HomeAdvisor, BBB, Thumbtack, MapQuest, Porch and Procore, with few contractor sites. My search tool is not Google's local results and isn't personalized, so treat this as indicative only. JD's site did not appear in them.
7. **Google Business Profile unverified (Hypothesis).** A search for the business name returned a verified Google profile named "JD Lawn & Landscaping LLC" (4.3 stars, 12 reviews) whose reviews talk about mulching and ongoing yard upkeep. I cannot confirm it belongs to this business, which categories it uses, or whether it still lists lawn care. If it is categorised as lawn care, it will not compete for hardscaping and excavating map searches.
8. **Not a technical problem (Verified).** All 21 pages return 200, are indexable, redirect http and www to https, load in about 0.8 to 1.1 seconds, and have clean sitemaps. The one thing I could not test is Core Web Vitals (the Google test hit its daily quota).

## 3. What a competitor does differently
Gamble's Lawn Service (named in the brief) has a dedicated hardscape page that explains why patios fail (shallow base, poor compaction, unplanned drainage), lists its build steps (excavation, base prep, install, polymeric sand, edge restraint, cleanup), offers a free design consultation, and gives hours and the towns it serves. A Clarksville hardscaper's page returned in the patio search also publishes price ranges and timelines. JD's pages say little about process, materials or cost.

## 4. Recommended changes, in order
**Week 1: measure and fix local presence**
1. **Add analytics.** Needs a GA4 ID. Track phone-link clicks and form submissions as conversions, and link GA4 to Search Console. I can install it through the existing Fluent Snippets plugin once I have the ID.
2. **Audit the Google Business Profile.** Confirm it is JD's, use the exact business name, and set the primary category to a landscaping or hardscaping one. Add excavating and hardscape categories and services (verify names in the profile editor). Remove lawn care and mowing. Add real project photos. Ask recent hardscaping and excavating customers for reviews. Use the profile's own Performance report for call counts.
3. **Fix titles.** Give each service-area page a title with the service and town (for example "Landscaping & Excavating in Sango, TN | JD's Lawn & Landscaping"), and use one brand name everywhere.

**Weeks 2 to 4: make the money pages credible**
4. **Rebuild the patio, retaining-wall and excavating pages** around real projects: the Nov 2 patio and fire pit photos, the stone-block edging, the gravel drive, the grading and drain-trench photos. Add process steps, materials, typical timeline, drainage approach, upkeep and an FAQ. Add a short estimate form to each page, so visitors don't have to leave to the contact page. **Needs JD's facts:** materials, wall heights, depths, timelines, what is and isn't offered, and any price ranges he is willing to publish.
5. **Replace or confirm the two stock-looking images** on the patio and wall pages. Real photos only.
6. **Differentiate or merge the service-area pages.** Each needs facts that are true only of that town (typical lot slope, soil and drainage problems, jobs done there). If JD has no such facts, point those pages at Clarksville content instead of expanding to more towns.
7. **Turn the real photos into project write-ups** (scope, town, materials) linked from the matching service page, instead of generic tip posts.

**Months 1 to 3: authority**
8. Claim and complete the directory listings that dominate these results (BBB, Angi/HomeAdvisor, Thumbtack, Nextdoor, Chamber) with identical name, phone and website. Do not submit anything until JD approves each one.
9. Ask real material suppliers and project customers for useful links, and pitch one genuine community project to Clarksville Now.

## 5. What I need
- A Search Console export (Performance, Queries and Pages, Aug 3 to today) for the domain property, plus the property it came from.
- The GA4 measurement ID, or approval to create one.
- Confirmation of the Google Business Profile and access to its Performance data (calls, direction requests, searches).
- JD's hardscaping and excavating facts for step 4, and which images are real.
- **Security:** the WordPress application password shared in chat on 2026-10-01 still works as of today. Revoke it.

## 6. Visual review (headless Chrome, 2026-12-16)
I rendered the home, patio, retaining-wall, excavating and portfolio pages on desktop and mobile. The layout is clean and works on a phone. What it showed:
- **No project photos in the body of any service page.** The only imagery is a dimmed header banner. The patio banner (people around a fire pit at dusk) and the wall banner look like stock or AI images. The excavating banner is a dark backyard.
- **The homepage hero is a striped, mown lawn** under the headline "Quality landscaping You can count on." After removing mowing, that image still signals lawn care. Replace it with a real hardscape or excavation project photo, and say "hardscaping and excavating" in the headline.
- **Odd wording on the patio page:** a heading reads "Silo Integration & Custom Landscaping" (SEO jargon visible to customers). Rewrite it.
- **Unverified claims on the service pages** that JD must confirm or cut: "our professional stone-masons", "reinforced foundations", "hydrostatic gravel drainage", "heavy-duty geotextile fabric separator", "mini excavator work".
- **"100% 5-Star Reviews" in the homepage hero.** If the Google profile found earlier is JD's, it shows 4.3 stars from 12 reviews. Verify before keeping this claim.
- The hero also says "5+ yrs in business" while the About page says "10+ years" of experience. These can both be true (founded 2021 versus total experience), but word them so they don't read as a contradiction.

## Sources
- [Search: landscapers clarksville tn](https://www.angi.com/companylist/us/tn/clarksville/landscaping.htm) (Angi, among the directory results)
- [Search: retaining wall contractors](https://www.homeadvisor.com/tloc/Clarksville-TN/Retaining-Wall-Install/) (HomeAdvisor)
- [Search: excavating contractors](https://www.angi.com/companylist/us/tn/clarksville/excavating.htm) (Angi)
- [Gamble's hardscape page](https://gamble-lawn.pages.dev/hardscape.html)
- [Google Business profile result for JD Lawn & Landscaping LLC](https://business.google.com/v/jd-lawn-landscaping-llc/01533387776453315590/5833/_/rev) (unconfirmed it is this business)
