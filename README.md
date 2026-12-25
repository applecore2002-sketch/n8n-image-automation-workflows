# n8n Image Automation Workflows

Deterministic, branded marketing PNGs for n8n — rendered synchronously at Cloudflare Edge by `https://locafact.com/v1/render`, using only official built-in n8n nodes (no headless Chrome, no AI text typos, no unverified community packages required).

- **Try in browser right now (3 custom headlines, no signup, no API key):** https://locafact.com/workflows#try3
- **Pricing:** Free tier (`50 watermarked previews/month, no signup, no API key`) · **$39 one-time for 3,000 watermark-free renders total — credits never expire (no monthly refill)** → https://locafact.com/pricing

## 60-Second Zero-Credential Proof (No API Key, No Google Account)

Verify a real PNG render inside n8n before connecting any spreadsheet or credentials:

1. Download [`price-card-preview/price-card-preview.n8n.json`](./price-card-preview/price-card-preview.n8n.json) ([direct raw JSON](https://raw.githubusercontent.com/applecore2002-sketch/n8n-image-automation-workflows/main/price-card-preview/price-card-preview.n8n.json)) — 2 built-in nodes (`Manual Trigger` → `HTTP Request` to `POST https://locafact.com/v1/render`, no credentials required).
2. In n8n, open a new workflow → menu (`...`) → **Import JSON** (*Import from File* on older n8n versions). Keep the workflow inactive.
3. Click **Execute Workflow** and view or download the returned **binary PNG** (`data`, 1200×628, subtle corner watermark) directly in the `Render one watermarked PNG` node output.

> **Use synthetic data only. Check every image before sharing.** The sample Sheets workflow leaves the template's example prices, discount and SPRING40 coupon in the image. The RSS example may show a sample byline and date. The Airtable example assumes five stars and may show a placeholder quote. Keep automatic publishing disconnected.

![Ecommerce promo card rendered from a Google Sheets row](https://locafact.com/v1/img?template=ecommerce-promo&title=Autumn%20Product%20Release&subtitle=Deterministic%20PNGs%20from%20spreadsheet%20rows&badge=CAMPAIGN&accent=%2310b981)

## Pick a small test before connecting live data

| What could go wrong? | Start here |
| --- | --- |
| Draft rows slip into a batch | [Check five synthetic rows in n8n without a render request](./GOOGLE-SHEETS-DRY-RUN.md) |
| An old coupon appears on a new offer | [Inspect one sample price card and its four offer fields](./price-card-preview/README.md) |
| A job card shows a sample author or the wrong city | [Check three job headlines and replace the editorial defaults](./JOB-BOARD-PREFLIGHT.md) |

Keep publishing disconnected. The image previews send sample text to LocaFact. Use only fictional rows for these checks.

---

## Flagship Workflow: Approved Google Sheets Rows to Branded PNGs in Google Drive

- **Workflow file:** [`sheets-to-social-images.n8n.json`](./sheets-to-social-images.n8n.json)
- **Synthetic 5-row test sheet:** [`sample-campaign-sheet.csv`](./sample-campaign-sheet.csv)
- **Nodes used:** Built-in n8n nodes only (`Manual Trigger`, `Set`, `Google Sheets`, `Code`, `IF`, `Split In Batches`, `HTTP Request`, `Wait`, `Google Drive`, `Sticky Note`). Compatible with both n8n Cloud and self-hosted n8n.

### What it does
1. **Validates & filters rows** using stable `row_id`, `status`, `version`, `title`, and `brand`.
2. **Checks approval, version, output link and completion status.** Only approved rows qualify. For a matching nonempty version and an existing output link, free_test skips both `done_preview` and `done`. Paid mode skips only `done`. Switching to paid can spend credits on previously previewed rows.
3. **Writes actionable fix hints** (`render_status = needs_fix`, `error_note`) back to rows missing required fields.
4. **Supports safe free testing & production credentials:**
   - Default `mode = free_test`: runs without an API key, capped at **3 watermarked previews** via `POST https://locafact.com/v1/render`.
   - Production `mode = paid`: uses n8n **HTTP Bearer Auth** credentials on `Render Production PNG via LocaFact` (never hardcoded keys).
5. **Handles 429 rate limits and timeouts safely:**
   - HTTP `429` retries with capped exponential backoff (max 3 retries), then marks `rate_limited`.
   - An ambiguous timeout may leave a row marked `manual_review`. A new run can still pick up that row. Set its `status` to `hold`, check usage and Drive, and restore `approved` only if a new render is needed.
6. **Saves PNGs to Google Drive** as `{row_id}-{version}.png` and writes `output_url`, `rendered_version`, `render_status`, and `error_note` back to the source sheet matched by `row_id`.

### Expected 5-row synthetic test (`sample-campaign-sheet.csv`)
- `cmp-001`, `cmp-002`, `cmp-003` (`approved`, valid) → 3 PNGs uploaded to Drive + `output_url` and `rendered_version = v1` written back (`render_status = done_preview` for free_test or `done` for paid).
- `cmp-004` (`approved`, missing `title`) → skipped from render, `render_status = needs_fix` and `error_note = Missing required field(s): title` written back.
- `cmp-005` (`draft`) → skipped completely (untouched).
- For a second free_test run, first confirm all three rows have matching versions, working output links and `done_preview`. With those fields intact and the sample unchanged, expect zero new renders. If a link is missing, check Drive before restarting.

---

## Additional Reference Workflows

> **Airtable sample only. Keep it disconnected from live reviews.** The example sends a fixed 5.0 badge without checking the rating. It also sends title and subtitle where the card expects quote and author. Use synthetic data only. Verify the rating, quote, author and permission to publish before sharing any review.

| File | Input | Output | Template |
| --- | --- | --- | --- |
| `sheets-to-social-images.n8n.json` | Google Sheets rows | Branded promo PNGs in Drive + sheet write-back | `ecommerce-promo` |
| `airtable-reviews-to-testimonials.n8n.json` | Airtable records | Example only, pending field and rating checks | `testimonial-card` |
| `rss-to-og-cards.n8n.json` | Blog RSS feed | OpenGraph social preview PNGs | `og-blog` |

---

## Pricing

| Option | Price | Renders | Notes |
| --- | --- | --- | --- |
| Free tier | $0 | 50 watermarked previews/month | No signup, no API key; subtle corner watermark; test directly in n8n |
| 3,000-Render Credit Pack | $39 once | 3,000 watermark-free renders total | Credits never expire · No monthly refill |
| Starter Monthly | $29/mo | 3,000 renders/mo | Includes Batch API & custom SVG |
| Pro Monthly | $79/mo | 15,000 renders/mo | For recurring pipelines |
| Scale Monthly | $199/mo | 60,000 renders/mo | High-volume agency pipelines |

---

## Honest limitations

- **Deterministic SVG templates, not generative photography.**
- **PNG/SVG output only.** No JPEG, WebP, or video.
- **Bundled fonts only** (Inter and JetBrains Mono).
- **Free test mode adds a subtle watermark** and is capped at 3 rows per run in this workflow.

---

## Links & License

- **Web Hub & downloads:** https://locafact.com/workflows
- **Zero-signup template playground (14 templates):** https://locafact.com/#studio
- **License:** MIT — see [LICENSE](./LICENSE).
