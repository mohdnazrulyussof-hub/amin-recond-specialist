<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Application architecture
- Keep warranty policy in the browser-safe warranty helper and enforce it with database write triggers; public reads and locked admin fields must never trust editable warranty copy.
- Render supplied sales hero artwork as one uncropped, proportionally scaled image on every viewport with a single compact action row; preserve the real portrait and embedded lettering without generative alterations.
- Build per-application loan ZIPs in the browser via the existing current-admin-checked document downloads; retain individual files, disambiguate duplicate filenames, and offer a fresh download click on touch devices to preserve user activation.
- Share normalized Stock ID checks through a browser-safe helper for live editor validation and a fresh pre-save inventory check; exclude only the edited vehicle to avoid false duplicate locks.
- Apply action-button depth through shared Button variants and semantic global CSS tokens; green button faces and lips share the Submit Loan tokens, non-green variants retain their overrides, and navigation list links stay unframed so visual updates never change destinations or data flows.
- Pass stock IDs through the online-loan vehicle search parameter and resolve them against the loaded catalog; estimates use current catalog prices rather than URL-supplied amounts.
- Keep online loan checklists and validation in a browser-safe helper; private documents upload individually with expiring hashed capabilities, retry-safe file IDs, and current-admin-only no-store downloads so interruptions do not require restarting or expose sensitive files.
- Keep /login as the sole admin sign-in page, with /auth redirect-only for old bookmarks; protected-route redirects, recovery links and sign-out must all target /login.
- Serve the typographic brand logo at /logo-amin.svg and its favicon at /favicon.svg, configured in the root route head; TanStack Start has no index.html entry point.
- Keep Trade-In brand/model choices and available-stock model deduplication in a browser-safe helper; dependent dropdowns and tests must share the same selection rules.
- Keep reusable dealership UI in src/components/dealership, with file-based TanStack content routes; this preserves shared navigation and route-specific SEO.
- Store inventory/settings/leads in Cloud tables, roles only in user_roles, and customer submissions through validated server functions; this keeps persistence and private data access authoritative.
- Keep vehicle photo storage private and resolve read-authorized signed URLs; workspace policy disallows public buckets.
- Calculate loan estimates from current price and inputs rather than persisting derived amounts; estimates cannot become stale when price changes.
- Scope fixed price/rate and roadtax/deposit/tenure editing to the detail calculator opt-in; keep standalone inputs unchanged. Featured/detail inquiries use buildStockInquiryUrl for the fixed financing quote; other inquiries retain buildWhatsAppUrl.
- Keep vehicle gallery selection local to a reusable browser-safe component with fixed-size scrolling thumbnails and horizontal-only touch swipes; gallery interactions must not alter inventory data.
- Serialize the Query cache as JSON through router dehydrate/hydrate hooks; this prevents first-load hydration mismatches without introducing incompatible Query core versions.
- Generate sitemap paths from route staticData decisions, using public-only paginated vehicle reads and omitting demo records; this keeps published indexing aligned with actual content.
- Store chassis identifiers separately with visibility-scoped reads; hidden identifiers must not leak through public catalog or the Data API.
- Apply editable bilingual copy through the shared language provider and validate theme overrides before emitting semantic CSS variables; saved settings must preserve default presentation when unset.
- Duplicate stock photos into independent vehicle-scoped storage paths and leave chassis identity empty; deleting a duplicate must not delete the original unit's photos.
- Serve customer photos only through an authenticated, current-admin-checked server function with no-store responses and browser-local previews; direct storage signing would outlive role revocation.
- Derive insurance, handling and OTR via otrBreakdown; its optional roadtax keeps detail calculations and fixed stock quotes aligned without changing standalone/catalog defaults.
- Store customer delivery gallery photos in delivery_photos (public reads only visible rows) with files under delivery/ in the private vehicle-photos bucket, signed server-side; workspace disallows public buckets.

- Keep upload completion separate from admin loan workflow; atomic admin-only RPCs persist tracking and delete child records before parents.
- Deliver and share private loan documents as original single files or per-selection ZIPs only; asynchronous preparation exposes a fresh file action and never substitutes text or document links.
- Hide removed Add Car optional fields only for new units; preserve existing edit values and identifier visibility.

- Stock photos: keep one drag-sortable order for saved and new images, with index 0 always the cover; deduplicate actual bytes with SHA-256 before adding. Drive imports parse the complete public embedded folder view, return 100-file pages and fetch original bytes without Google credentials; retain dealership-admin checks and small download/upload batches. Classify imported angles with admin-only streamed AI Vision batches; auto-sort 360°, retain failures for manual review and never alter original bytes.

- Parse combined vehicle identity and year/displacement hints in a browser-safe helper; preserve unchanged legacy identity columns and use controlled year/CC fields so manual overrides and roadtax remain synchronized.
