# n8n Image Automation Workflows

Deterministic, branded marketing PNGs for n8n — rendered synchronously at the edge by `https://locafact.com/v1/render`, using only official built-in n8n nodes (no unverified community packages required).

![Ecommerce promo card rendered from a Google Sheets row](https://locafact.com/v1/img?template=ecommerce-promo&title=Autumn%20Product%20Release&subtitle=Deterministic%20PNGs%20from%20spreadsheet%20rows&badge=CAMPAIGN&accent=%2310b981)

---

## Flagship Workflow: Approved Google Sheets Rows to Branded PNGs in Google Drive

- **Workflow file:** [`sheets-to-social-images.n8n.json`](./sheets-to-social-images.n8n.json)
- **Synthetic 5-row test sheet:** [`sample-campaign-sheet.csv`](./sample-campaign-sheet.csv)
- **Nodes used:** Built-in n8n nodes only (`Manual Trigger`, `Set`, `Google Sheets`, `Code`, `IF`, `Split In Batches`, `HTTP Request`, `Wait`, `Google Drive`, `Sticky Note`). Compatible with both n8n Cloud and self-hosted n8n.

### What it does
1. **Validates & filters rows** using stable `row_id`, `status`, `version`, `title`, and `brand`.
2. **Skips unapproved rows** (`status != approved`) and **skips unchanged versions** (`rendered_version == version` with an existing `output_url`) so reruns do not duplicate files or spend extra quota.
3. **Writes actionable fix hints** (`render_status = needs_fix`, `error_note`) back to rows missing required fields.
4. **Supports safe free testing & production credentials:**
   - Default `mode = free_test`: runs without an API key, capped at **3 watermarked previews** via `POST https://locafact.com/v1/render`.
   - Production `mode = paid`: uses n8n **HTTP Bearer Auth** credentials on `Render Production PNG via LocaFact` (never hardcoded keys).
5. **Handles 429 rate limits and timeouts safely:**
   - HTTP `429` retries with capped exponential backoff (max 3 retries), then marks `rate_limited`.
   - Unresolved timeouts / ambiguous transport failures do **not** auto-retry — they mark `manual_review` so you can verify usage and Drive output before retrying to avoid duplicate charges.
6. **Saves PNGs to Google Drive** as `{row_id}-{version}.png` and writes `output_url`, `rendered_version`, `render_status`, and `error_note` back to the source sheet matched by `row_id`.

### Expected 5-row synthetic test (`sample-campaign-sheet.csv`)
- `cmp-001`, `cmp-002`, `cmp-003` (`approved`, valid) → 3 PNGs uploaded to Drive + `output_url` and `rendered_version = v1` written back (`render_status = done`).
- `cmp-004` (`approved`, missing `title`) → skipped from render, `render_status = needs_fix` and `error_note = Missing required field(s): title` written back.
- `cmp-005` (`draft`) → skipped completely (untouched).
- Immediate second run → **0 new renders, 0 new Drive files**.

---

## Additional Reference Workflows

| File | Input | Output | Template |
| --- | --- | --- | --- |
| `sheets-to-social-images.n8n.json` | Google Sheets rows | Branded promo PNGs in Drive + sheet write-back | `ecommerce-promo` |
| `airtable-reviews-to-testimonials.n8n.json` | Airtable records | Branded quote/review card PNGs | `testimonial-card` |
| `rss-to-og-cards.n8n.json` | Blog RSS feed | OpenGraph social preview PNGs | `og-blog` |

---

## Pricing

| Option | Price | Renders | Notes |
| --- | --- | --- | --- |
| Free tier | $0 | Up to 50/month | Subtle corner watermark; test directly in n8n |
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
