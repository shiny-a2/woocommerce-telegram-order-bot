# Public release notes

## 2026-12-26 — Four-column brand worksheets · 2026.12.26.1

Staff can use brand worksheets without a combined tab for both selling-price and stock exports and requested reference prices. The tool reads the price from column D in the new layout or E in the existing five-column layout. It checks a summary tab when present and ignores blank rows with a leftover unit. The prompts identify the detected price column and warn staff to use partial updates for incomplete lists. Both exports remain local files for review before upload.

## 2026-12-23 — Full and partial stock lists · 2026.12.23.1

The Digikala workbook tool separates complete stock lists from partial updates. For a complete list, a missing eligible model now gets zero seller stock while its price and active flag stay unchanged. Partial updates preserve items outside the file. The export summary identifies the rows that changed so staff can review them before upload.

## 2026-12-22 — Brand worksheets for Digikala exports · 2026.12.22.1

The prepared update checks each brand worksheet against the optional summary and flags conflicting prices before generating a file. Staff can review duplicate variants and unusually large price changes by row number. Separate prompts explain which seller template to use for stock and selling prices, and which to use for requested reference prices. Validation covered both flows with a simulated messaging transport. No marketplace upload was performed.

## 2026-11-30 — Club credit on staff order receipts

Prepared a receipt update that labels club credit separately from coupons and other payments so staff can reconcile the final amount. The receipt check used synthetic orders and produced no real messages. Deployment is pending coordinated invoice-print verification.

## Prepared source observations and recovery · November 25, 2026

The existing supplier worker can observe a trusted source amount before financial
approval, refresh its preview from the resulting site revision, and distinguish
source checks from actual price changes in its history. Unknown results are
reconciled from receipts; only proven non-commit permits a bounded retry.
Preparation of new references continues independently of another row's receipt
wait, using the existing catalog queue. Candidate 2026.11.25.4 also retains the
reviewed complete-list reader and exact numeric-cell handling.

Validation includes supplier regressions, temporary SQLite recovery and the real
producer against an isolated WooCommerce adapter with a killed transaction. No
production supplier messages or financial records were created. The candidate
is not deployed, does not activate every supplier, and does not implement
unconditional product publication. Full production acceptance remains pending.

## Scheduled coverage follows the active source registry · November 25, 2026

The existing rival collection task now resolves its source selection from the
active registry instead of a second hardcoded list. Twenty configured sources
were absent from that task's list. Future configured sources are included on
its next normal execution, with existing refusal, cooldown and partial-data
rules preserved.

The single wrapper change is installed and hash-verified. An integration test
runs its actual arguments through the collector CLI for both the current
registry and an added synthetic source; all sources are selected and each
completed result is published separately. Four routing regression tests pass.
The existing task interpreter imports the current collector and sees the full
active registry. No task was started, recreated or rescheduled, and no service
restart or paid API call was required. Upstream-inaccessible data remains
explicitly incomplete.

## Bounded recovery of product-page interruptions · November 25, 2026

A transient timeout or temporary server error now gets one retry within the
existing capture deadline and a small shared retry budget. Missing or invalid
pages remain incomplete; explicit access or rate refusals stop queued work.
Previously read rows and the source's retry advice are retained.

Collector 1.4.12 is installed. 167 targeted checks pass, including complete
recovery, bounded failures, deadlines, refusal and partial-row preservation.
Native source hashes and unchanged dependencies were checked. No new worker,
restart, scheduled job, paid API or catalogue-access bypass was added. Full
recovery of upstream-blocked catalogues is not claimed.

## Explicit competitor source failures · November 25, 2026

The collector distinguishes hosting suspension and inaccessible robots policy
from product availability. A bounded hosting check stops before a product
snapshot is written, records a retry through the existing status path and
preserves earlier observations. A complete inventory with a bounded analysis
sample stays complete in the paired management screen.

The three source files are installed after their compatible receiver, without
a service restart or a new scheduled task. 162 targeted checks pass. Four
fresh attempts confirmed upstream failures, the receiver accepted their
statuses and original snapshots were unchanged. This release does not claim
full catalogue recovery for sites that still refuse access.

## Supplier file review recovery · November 25, 2026

An older company spreadsheet can retain an empty review after its reader gains
support for that layout. Managers can now recheck the original file in its
existing review record, with file integrity and the earlier review history
preserved. A repeated upload points to that record instead of opening a second
one. The update passed 124 supplier tests and was installed on the existing bot.
Four previously empty reviews now show 470 product rows in total. Their price
and availability changes remain held for a dated preview and the normal approval
checks; this update did not change store prices or stock.

## Catalogue review continuity · November 24, 2026

An Excel request can include a model already present in the store. The
review workbook should still reach staff for the genuinely new models, and
source retries for products available in a branch should retain their
priority. The change passed 43 local catalogue tests. The bot update and
priority markers on eight existing requests were installed and read back.
The affected workbook is still waiting for its remaining product data.

## Stocked catalogue requests · November 24, 2026

Released: catalogue requests backed by verified store stock can move ahead
within the existing Excel review queue. The worker keeps brand rotation,
workbook approval and retry handling. This helps staff review products that
customers can already buy in a branch without creating duplicate requests.

The change passed 39 local catalogue tests and a read-only scheduling
simulation. The bot source and 216 existing request markers were installed
and read back. Product publication still depends on workbook approval and
image processing; this release does not claim that those steps completed.

## Supplier order and invoice review · November 24, 2026

The management pilot groups company orders, stock lists, financial documents, and product research in separate report topics. When a supplier announces a sales closure, new dispatches wait while staff can continue tracking orders already sent.

For supported spreadsheets, the invoice preview checks quantities, prices, discounts and line totals. It identifies items that match the reference and quantity actually requested from that supplier. Receipts stay available for accounting review. Local tests covered closed sales, duplicate announcements, supplier isolation, invoice arithmetic and the report destination. These checks used simulated deliveries.

The supplier review update is now running alongside the current intake rules. Release verification checked the restarted worker, the installed files and creation of the sales-status table in an isolated database. The invoice preview remains a review step for accounting.

## Staff handoffs · November 24, 2026

When a colleague takes over an operational role, open work and future supplier workbooks can follow the new assignment. Completed work keeps its original attribution. Staff retirement also stops group actions and follow-up reminders for the former operator.

Tests covered group access after retirement and workbook delivery with a simulated recipient. A read-only production check confirmed the updated assignment and permissions.

## Supplier campaign workbooks · November 24, 2026

Retail teams can send an accounting stock export, a list of available models, or a campaign offer sheet to the existing supplier intake. When the same model, quantity and discount appear twice in one offer sheet, the reader keeps one offer and records both row numbers. Conflicting entries stay visible for review. The review also distinguishes a regular retail price from a percentage discount.

Validation covered 190 supplier tests and a separate replay of real workbooks. The replay checked the repeated-row case, explicit zero stock and the distinction between a family price and a full model reference.


## 2026-11-24 — Official catalogue images and review

Watches identified as available in a supplier catalogue can enter the existing product and image queue. The integration matches the exact supplier reference and keeps the original photo for Photoshop. Smaller official photos carry a review requirement into the upload step. A repeated intake reuses the existing job for the same brand and reference.

Source checks covered real catalogue entries and image files. Regression tests exercised supplier intake and the desktop image bridge.


## 2026-11-15 — Warranty-derived supplier locations

Order cards identify companies matched from warranty providers for eligible,
available supplier-stock products. Physical branch stock and explicit staff
assignments keep their existing precedence. Mixed orders retain per-item
companies; missing or ambiguous providers never become guessed assignments.

Eleven location/producer-to-consumer checks and 21 existing special-order and
financial display tests pass with synthetic data. The companion operations form
also passes mobile and desktop interactions. Publication verification checks
source hashes, real read-only contracts and the bot task. No fabricated order,
test group message or forced historical replay is used.


## 2026-11-14 — Branch-aware order cards

Order cards now show the named stock branch from the order operations record or
recorded item allocation. Mixed orders include item-level locations. Current
product stock is labelled as an inference, and unknown branches are never guessed.
The same source is used when an existing card is updated; older stores retain the
previous fallback behavior.

Eight synthetic producer-to-consumer and caption/update checks pass, alongside
21 existing special-order and financial display checks. The companion operations
form retains who changed the location and when, and uses normal order polling to
refresh cards. Publication checks cover deployed hashes, task health and read-only
contract output. No real test order or group message is created, and historical
cards are not forcibly replayed.


## 2026-11-04 — Tissot preorder stock accuracy

Some public WooCommerce catalogues mark a product as orderable while also
flagging it as a backorder. The competitor collector now treats an explicit
backorder as unavailable on hand, so preorder offers stay out of comparisons
intended for products available from both stores.

Forty-four local tests passed, including the shared and Tissot-only collection
paths and snapshot valuation. A bounded source refresh and management-panel
readback confirmed the corrected classification. Stock changes caused by this
interpretation update are labelled suspect rather than candidate sales. Public
stock declarations remain website observations, not physical inventory checks.

## 2026-11-03 — Three more Tissot retailers

Three more Iranian retailers were added to the Tissot competitor view.
Their public listings use full manufacturer references and reported stock.
One retailer asks customers to call for prices, so it contributes stock
observations without a price comparison. The dealer view is unchanged.

Thirty-nine focused tests passed. Three bounded public-only scans and three
bounded production scans completed without source errors, and public product
pages were sampled. The management panel independently confirmed all three
same-day sample-quality snapshots. A refreshed comparison workbook now covers
43 observed rival sources. Public stock and prices are observations rather
than physical inventory guarantees.

## 2026-11-03 — More Tissot retailer coverage

Four further Iranian retailers were added to the Tissot competitor view. Their
public listings are matched by full manufacturer reference; products sold as
two-watch sets are excluded from single-watch price comparisons. One retailer
shows stock publicly but asks customers to call for prices, so its hidden API
prices are left out of the comparison. The dealer view is unchanged.

Thirty-nine focused tests passed. Four bounded local scans and five bounded
production scans completed without source errors; the fifth refreshed an
existing Tissot source. The management panel confirmed the five same-day
sample-quality snapshots. A refreshed comparison workbook was checked for
formula errors and now covers 40 observed rival sources. This is observed
public stock and pricing, not a guarantee of physical inventory.

## 2026-11-03 — Broader Tissot competitor coverage

The watch comparison workflow now supports public Tissot listings from three
more Iranian retailers and deeper brand listings at four existing retailers.
It compares offers only when the full manufacturer reference matches, keeps
Mathey Tissot separate, and leaves unclear prices or stock out of exact price
comparisons. Brand-specific collection stays in the competitor view.

Thirty-five focused tests passed. Following a backed-up activation, seven
bounded source scans completed and the management panel confirmed their
availability counts with sample-quality labels. The observations reflect each
retailer's public listing at collection time, not a guarantee of its physical
stock.

A follow-up corrected the daily scheduled route for the brand-specific
competitor sources. The installed entry point passed a simulated routing check
for those sources and the existing dealer route without contacting retailers,
sending messages or changing snapshots. The next live scheduled run has not
yet been observed.

## 2026-10-29 — Exact catalog source routes for two watch brands

The catalog connector now reads the official collection pages for selected
Orient and Orient Star models, and maps verified case specifications from an
additional retailer for a Philipp Plein model. Product identity must match the
full model code before facts enter a review workbook. The new retailer is a
fourth data source for that brand; existing higher-priority sources remain in
place.

Forty-four focused tests passed. Live source checks found exact product facts
and images for the sampled models. The change was deployed with backups, and
four existing catalog jobs were resumed. Workbook approval is still required
before any draft is created; image processing and publication were not part of
this release.

## 2026-10-28 — More exact watch images and reviewable specifications

The catalog worker now has an image fallback for several Tornado models absent
from the official regional stores. It accepts a retailer image only when the
complete model code matches and the image comes from the reviewed delivery
host. Two explicit case fields from a separate watch source now map to the
existing review workbook columns, while unverified warranty and origin text
remain for staff review.

The image fallback matched five live models, and a sample image passed the
file-quality check. A live Caterpillar record produced two mapped case fields.
Twenty-one focused source and mapping tests passed. The changes were deployed
with backups and the affected discovery jobs were resumed. Final product
creation still requires workbook approval; image processing, attachment, and
publication remain separate steps and were not verified by this release.

## 2026-10-27 — Additional official watch-image route deployed

The connector reads one official watch site's product record and
accepts images only when its model identifier and brand match the requested
watch. It keeps the product's own gallery and excludes unrelated page images.
Two live models returned valid image files, while a model absent from that
regional catalog was correctly left unresolved. Focused tests passed. After
a backed-up deployment, the administrator's last image fallback for this
brand was changed to the reviewed official route. Two existing review jobs
then found exact product images without creating new jobs; one raw file had
downloaded at the first post-requeue check. Photoshop processing, storefront
attachment and publication are still pending.

## 2026-10-27 — Source audit follow-up

Read-only checks of several administrator-selected fallback sites found an
expired certificate, unavailable product catalog endpoints, and a current
catalog unrelated to watches. The audit records which routes are unverified
so they are not described as working image or data sources. Existing source
priorities and product records were left untouched during the audit. A later,
separately approved rollout installed a reviewed official image connector.

## 2026-10-27 — Aztorin image route deployed

The image connector serves an administrator-selected watch brand whose
official catalog has collection pages but no usable product sitemap. It
matches the exact model on a collection card and product page, then keeps
only full-size gallery images belonging to that product. Three live models
from separate collections returned exact matches and valid first images; one
model's main and gallery images both passed file checks. Focused regression
tests passed. Following a backed-up deployment, the installed worker returned
two matching images for the sampled model and validated the first file.
Administrator source priorities were preserved. Product data, Photoshop
processing and publication were not tested.

## 2026-10-27 — Official watch-gallery route

The image engine can use an official watch catalog's public product search
when its product titles show color names rather than model codes. The route
requires an exact SKU and keeps only gallery files bearing that model code.
It also removes repeated image URLs before download. Two live model searches
returned matching images; one gallery's unrelated packaging photo was
excluded. Focused tests passed. After a backed-up deployment, both models
returned two valid images each through the installed route and the worker
remained healthy. Product-data extraction was not verified for this source.

## 2026-10-27 — Two administrator-selected source routes

An adapter now reads a retailer's visible brand listing and exact product
card when its sitemap cannot be used. Gallery images are tied to that card's
internal product identifier, and specifications come from its own labelled
panel. A second retailer uses the existing public product API with a visible
brand check, avoiding a slow generic catalog scan.

Live samples for the configured brands returned exact product facts and
validated images where the retailer supplied enough resolution. Some sampled
images were too small and remain subject to the existing source fallback.
The first retailer's public listing does not cover every older model, and
four other configured domains remain inaccessible to the bot's normal
requests. Focused regression tests passed. After a backed-up deployment, live
checks of both installed routes found exact product facts and qualifying
images, and the existing worker was running. Historical catalog coverage,
manual approval and publication remain separate verification steps.

## 2026-10-26 — Shared retailer brand matching

A watch retailer selected in the administrator's source settings now matches
one brand shown in Latin on product pages to its Persian catalog name. The
alias applies only to that brand, while its shared sitemap index serves both
image and product-data searches. Live samples for two brands returned exact
model pages, decoded images and visible specifications; focused connector and
transport tests passed.

The established review intake accepted missing models and routed existing
products needing images into the image queue after a database backup. Three
ambiguous storefront matches were held for identity review. The restarted
service reported a current worker; Excel approval, image processing and
publication are still pending for these items.

## 2026-10-26 — Complete shared multi-brand catalog scan

Another retailer already configured for several watch brands now uses one
complete product sitemap cache across those brand and data routes. Its public
search endpoint was unavailable to the bot, and the default catalog deadline
ended before all product maps loaded. The bounded route now finishes that
scan before searching exact model references. Live data checks for three
brands returned detailed product facts, and focused connector and transport
tests passed.

The established intake queued missing products and reused existing image
jobs, including references already waiting in earlier review batches. The
service was running after deployment. Excel approval, image processing and
publication remain separate pending steps.

## 2026-10-26 — Shared catalog for three configured brands

An Iranian retailer already selected in the administrator settings now uses
its complete product sitemap for three watch brands. The public product
search endpoint did not permit the bot's query, so the source uses a bounded
catalog scan shared across the brand and image/data routes. A model-specific
image filter excludes an unrelated gallery file. Live checks found exact
models, decoded product photos and visible specifications for sampled items;
focused connector and transport tests passed.

The existing review intake accepted products absent from the storefront and
created image work for incomplete existing products. One reference with an
ambiguous storefront lookup was held for manual identity review instead of
creating a duplicate. Reused jobs kept their earlier review-batch assignment.
The service remained healthy; review, Photoshop work and publication are
pending for the newly queued items.

## 2026-10-26 — Additional configured watch images

An administrator-selected retailer now participates in image discovery for
the configured watch brand. Its product pages use a different URL pattern and
its image filenames are opaque, so matching requires the full model on the
exact product page and the visible brand name. Accessory paths are excluded.
A live sample supplied a decoded high-resolution image; focused regression
tests and the restarted service health check passed.

The existing intake queued models absent from the storefront and routed
incomplete existing products to image work without duplicating a job already
in progress. Human review, Photoshop processing, attachment and publication
remain pending for the newly queued items.

## 2026-10-26 — Exact watch versus accessory matching

An administrator-selected official watch catalog now supplies tested images
and product specifications through its existing brand-source setting. Its
product pages and accessory pages can carry the same base model code, so the
source route excludes accessory paths and requires the complete model suffix.
It also reads labelled facts only from the exact product description. Live
checks covered a base model and a color variant; connector and transport
regression tests passed.

Missing references and existing products needing images entered the established
Excel review and image workflows after a database backup. Complete galleries
were skipped. The service restarted successfully; review, image processing
and publication for these queued products are still pending. Other configured
retailers remain under review and are not claimed as fully supported here.

## 2026-10-26 — Shared watch retailer brand matching

The catalog engine now accepts a retailer's expanded brand label only when
the requested brand is visible on the exact product page. This restored tested
image and specification discovery for two watch brands while leaving source
priorities under administrator control. The retailer's product sitemap is
cached across its image and data routes to avoid repeating a large catalog
scan. Two other administrator-selected stores already worked through the
generic connector and required no duplicate scraper.

Live reference checks and focused regression tests passed. Missing products
and existing products needing images entered the existing review workflow;
complete galleries were skipped. The generated review workbook and downstream
publication are still pending for the newly queued items.

## 2026-10-26 — Administrator-selected retailer coverage

The image and product-data engine now recognizes more retailer layouts already
selected in the brand-source settings. Tested routes include two watch stores
with WooCommerce catalog endpoints and four stores with different product URL
or image patterns. Model matching and image selection stay tied to the exact
reference; a shared retailer's brand hint is scoped to the intended brand.
Existing source priorities and the human Excel approval step are preserved.

Live product lookups and focused regression tests passed, and the restarted
service health check reported a running worker. References absent from the
storefront entered the existing review intake, while products with sufficient
images were skipped. The review workbook, Photoshop processing, final image
attachment and publication are still pending for those newly queued items.
Some configured retailers remain unverified, so this release does not claim
complete coverage of every brand-source setting.

## 2026-10-26 — Additional watch-source routes prepared

The source update added a supplemental Omax catalog route and a Louis Frrier retailer route. Both were checked against exact model references and real product images from the bot host. The Omax route uses a shared catalog cache for image and data lookups; the Louis Frrier route handles the retailer's compact model search and relative product links. Image selection rejects filenames for neighboring models on these routes, and duplicated hidden specification fields are excluded from the Louis Frrier data. Focused regression tests and production source lookups passed. After a database backup, the existing Excel intake queued the missing references without duplicate intake keys; a scheduled worker tick produced review workbooks while keeping product creation behind explicit approval. The image service remained healthy. The current Romanson retailer catalog did not cover the sampled older models, so no replacement route was registered. Product creation, image upload, and publication remain unverified for these new routes.

## 2026-10-26 — First priority watch-source batch

A reviewed official Omax source connector now supports product image and specification discovery. It accepts specifications only when the page's model matches the requested reference, reducing the risk of attaching another model's details. Two live models returned exact image matches and detailed specifications after deployment; the service health check passed. The current catalog covers only part of the historical Omax request list. Sampled older Romanson references and the Louis Frrier catalog did not yet yield a reliable live source, so no unverified fallback was added. Product creation, image upload, and publication were outside this source validation.

## 2026-10-25 — Pair-watch catalog sync

The daily supplier sync now recognizes a two-watch set by its two exact references. It updates the individual watches first, then derives the set's displayed price from their combined valid prices and its sellable quantity from the lower available quantity. An incomplete or ambiguous pair stays out of automatic pricing and appears in a separate review sheet. If either member update fails, the dependent set update is withheld. The production catalog was checked without customer transactions; the guarded reconciliation completed with no write or verification errors.

## 2026-10-19 — Supplier sync control

The administrator-only Telegram command for a supplier catalog feed now shows its actual status and offers explicit on/off controls in private chat. The switch coordinates the existing feed reader and scheduled catalog update, helping staff avoid a misleading menu item that previously did nothing. The feed remains off until an authorized administrator turns it on.

## 2026-10-19 — Topic-based content workspace

The internal manager now supports dedicated Telegram forum topics for caption and scenario drafts, a weekly plan preview, Instagram insights, competitor review and reports. This makes the content workflow easier to find and review in a busy group. A separate CRM topic can be reserved for the existing manager-only customer lookup. Topics are connected by an authorized manager inside the group; an invite link by itself does not establish access. The weekly Instagram summary can also reach its assigned reports topic. Existing private owner reports remain private, and drafts do not create tasks or publish posts.

If the optional Instagram analytics source is offline, the bot labels its last saved snapshot with its date and does not present old competitor figures as current performance.

The designated reports topic can also show today's staff performance and the monthly trend. Its daily staff summary is delivered there automatically after binding; private owner financial details remain outside the group.

## 2026-10-27 — Fair catalog discovery across brands

When a large workbook contains several brands, older references from one brand could occupy every scheduled discovery slot. The catalog worker now rotates those slots across waiting brands while retaining the original order within each brand. It continues to prioritize approved drafts and due source retries.

Thirty-one catalog tests passed with a temporary database. After a backed-up production deployment, the first scheduled run advanced two brands in the same cycle. A reference from the previously waiting brand produced an editable review row with specifications from its configured source. Product creation still waits for review and approval of the combined workbook; image processing and publication were not part of this validation.

## 2026-10-27 — Catalog review queue fix deployed

A large product workbook can remain unsent when a few reference sites fail repeatedly while other models are still being researched. The catalog update gives due retries a place in each processing cycle and, after three unsuccessful source searches, keeps the affected model as an editable row in the original combined workbook. Staff can complete that row's specifications and return the same workbook for the existing approval step. Draft creation and publication remain subject to their separate checks.

Thirty catalog tests passed with a temporary database, including retry fairness, a combined workbook with a manual row, and the absence of product creation before approval. The production worker resumed after a backed-up deployment, and its first run processed a due retry alongside new references. The complete workbook, Telegram delivery, and resulting product imports still await the remaining source checks and staff approval.

## 2026-10-27 — Bounded cache for empty source catalogs

A source with a complete but empty product sitemap was being read again for every unmatched model in a large workbook. The image and data source engine now reuses that specific empty result for five minutes. Incomplete or failed sitemap requests still trigger their normal retry path, and non-empty catalogs keep their existing cache lifetime.

Thirty-five connector tests passed. After a backed-up production deployment, a live source lookup took about 39 seconds on its first read and returned immediately from cache on a second read. This confirms less repeated work for that fallback; completion of the workbook, product creation, image editing and publication remain subject to their existing steps.

## 2026-10-27 — Faster reference checks on a configured watch source

A configured retailer's brand listing was downloaded again for every model in a large review batch. The source connector now reuses a valid list of product links for ten minutes while checking each model against its own product page. Empty listings and source failures are not cached, so a temporary problem can still be retried. This speeds repeated checks without broadening the source's catalog coverage or changing the approval workflow.

Fifty-three focused connector tests passed. After a backed-up deployment, a read-only production check found 17 allowed links and read the same listing from cache on a second request. The scheduled worker and image API were running with a healthy worker. Product import, Photoshop processing and publication were not part of this source-only check.

## 2026-10-27 — Combined workbook progress in the bot

The bot previously directed operators to a status command that was not registered. Authorized operators can now use that command in private chat to see the existing image pipeline dashboard. It also shows how many rows of each pending combined workbook are ready, queued, being retried or need manual specifications. This makes the reason for a delayed workbook visible without splitting the review into many files.

Two focused progress tests passed. After a backed-up deployment, the running bot registered the command and rendered counts from the live queue without sending a test message. The pending workbooks still have source checks outstanding; this release did not approve data, create products or publish them.

## 2026-10-27 — Recovering a watch missing from a source sitemap

A configured watch retailer listed a model on its public brand collection but omitted it from the product sitemap. The catalog connector now checks that collection when the sitemap has no exact match, then verifies the individual product page. A narrowly scoped image check also accepts a small, valid compressed WebP from that reviewed source while retaining resolution and duplicate checks.

Fifty-six focused tests passed. On the running production worker, the affected model gained an editable review row and one validated raw image tied to its existing job. The image API returned healthy after the backed-up deployment. Product creation, Photoshop editing and publication still require the normal review and image steps.

## 2026-10-27 — Clearer catalog source failures

When several configured reference sites were unavailable, catalog jobs reported only a generic system error. They now record the affected source domains and short failure codes while keeping the existing retries and editable manual row after repeated failures. This makes it easier to decide whether to wait or fill in the specifications in the combined workbook.

Thirty-two catalog tests passed. After a backed-up production deployment, an actual retry recorded specific source failures and the existing worker and image API remained healthy. No product was approved, imported or published by this diagnostic change.

## 2026-10-27 — More exact watch data recovered for review

A configured retailer labeled one watch brand in both Persian and English. Its pages had exact model SKUs, but the source check interpreted that label as a different brand and discarded the product data. The source profile now recognizes that retailer's reviewed label for the affected brand while retaining exact model and brand checks.

Twenty-one focused tests passed. A live source check found nine previously rejected references with exact product pages and structured specifications. After a backed-up deployment, those same nine jobs produced editable review files in the existing combined intake. The source's sample image was below the configured resolution threshold, so it was not accepted as an image source. The workbook still needs operator approval; no products were created or published.

## 2026-10-27 — Clean supplier photos for a watch review batch

A configured image source had exact product photos, but each photo carried the same supplier logo below the watch. The image pipeline now removes that verified footer for the affected brand and rejects an unfamiliar footer for review. Other image sources keep their existing quality checks.

Twenty-four focused tests passed. After a backed-up deployment, three live model matches each produced a clean, validated image saved under its existing job. The image worker and intake service were running. The product workbooks still need approval and the photos still need the normal manual editing step; this update did not create or publish products.

## 2026-10-27 — Image downloads follow workbook readiness

Photo prefetch previously sorted new imports ahead of older products whose editable workbooks were already ready. It now gives those reviewable rows the first turn, then keeps the recent-import order within each stage. Retry timers, source checks and the operator's approval step remain in place.

Thirty-two focused catalog tests passed. After a backed-up deployment, the live selector placed twelve due workbook rows ahead of unprepared references. The image service and worker were running with a healthy heartbeat. Existing jobs for two watch brands were retried through the same queue, and review rows began to appear. The remaining draft products had categories but no featured images, so this release did not publish any product. Two processed images remain under an identity check because their hashes were already linked to other products.

## 2026-10-27 — Publish approved drafts with unique featured images

An exact duplicate in an optional gallery image previously stopped the entire image job, even when the featured image belonged uniquely to the approved product. The worker now skips and records that gallery duplicate while retaining the strict identity check for featured images. This lets complete, approved drafts continue through media SEO, attachment and publication without reusing another product's gallery photo.

Thirty-nine worker tests passed. In a backed-up production run, two previously held jobs each skipped one duplicate gallery photo, uploaded their unique featured image and remaining gallery, completed product SEO, and recorded successful publication. The scheduled worker was restored after the controlled run.

## 2026-10-27 — Ready image returns get the first turn

The image worker previously waited for catalog and source searches before uploading processed photos. A slow source could delay an approved product even when its edited image was already back from the desktop. The existing worker now checks ready uploads and attachments first, then runs its normal catalog and discovery work. It retains the later pass for jobs that become ready during the same run.

Forty worker tests passed, including a stage-order check. The backed-up production installation matched the reviewed source hash; the running worker had a fresh heartbeat and the image API responded successfully. No additional product was published in this deployment because the remaining approved drafts still need their manually edited images returned from the desktop.

## 2026-10-27 — Keep desktop photo delivery moving past filename conflicts

The desktop image queue could stall when its first few jobs shared filenames with photos already delivered for earlier reviews. The service still holds those ambiguous jobs, but now scans the rest of the ready queue for safe work. This lets other approved images reach the existing manual editing workflow without risking an attachment to the wrong product.

All 27 bridge integration tests passed, including the collision case. After a backed-up deployment, the live image API and worker were running and a ten-job desktop poll returned ten eligible jobs where the same poll had previously stopped at six. Separately, two approved drafts with individually reviewed featured photos completed the existing image and publication pipeline. Other drafts still await manual photo editing; the remaining filename conflicts require exact ownership review.

## 2026-10-27 — Recognize identical photos with different JPEG metadata

Some approved photo jobs were held because an earlier desktop handoff and the approved product held different JPEG files, even though the visible pixels were identical. The existing reuse step now accepts that exact pixel match after verifying both files and their ownership. Different views remain held for review.

Forty-eight reuse and worker tests passed. A read-only check of six live photo pairs accepted four exact matches and held two different views. After a backed-up deployment, the image worker and API were healthy. The pending products still require the operator's Photoshop output and return before publication; this update did not publish another product.

## 2026-10-28 — Clear image jobs already completed on the storefront

Some older image jobs still waited for desktop editing after their products had already gained a featured image, a complete gallery, and published status. The existing worker now checks the current product identity and image state before closing those jobs, while retaining incomplete galleries and missing images for the normal workflow. A temporary lookup failure leaves the job untouched.

The 42-test worker suite passed. After a backed-up deployment, a live readback closed 19 previously stale jobs and retained 19 incomplete ones. No product, media item, or approval was changed by this reconciliation. New products still require the reviewed workbook and the existing manual photo workflow before publication.

## 2026-10-28 — Resume gallery work after a featured image arrives

Five older jobs had gained a featured image through another approved route while their galleries were still short of the configured minimum. Their original empty-image policy would have skipped any later gallery attachment. The worker now moves only an exact, published product with that condition to the existing append policy, preserving its job and manual editing step.

The 43-test worker suite passed. After a backup and deployment, a live check moved exactly five gallery jobs to the append route and kept 14 drafts without a featured image in their prior states. No photo was uploaded or product published by this policy update; those outcomes still depend on reviewed desktop output.
