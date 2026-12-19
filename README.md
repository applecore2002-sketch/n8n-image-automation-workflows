# n8n Image Automation Workflows

Deterministic, branded marketing PNGs for n8n — rendered synchronously at the edge by `https://locafact.com/v1/render`.

Three ready-to-import n8n workflows that turn **Google Sheets rows**, **Airtable reviews**, and **blog RSS items** into branded PNGs. No polling job IDs, no headless Chrome crashes, no garbled AI text.

If you're looking for an **n8n Bannerbear alternative**, a way to **generate social media images in n8n**, or **automated OG images**, this repo is a drop-in starting point.

![Ecommerce promo card rendered from a Google Sheets row](https://locafact.com/v1/img?template=ecommerce-promo&title=Summer%20Launch%202026&subtitle=Auto-generated%20from%20Google%20Sheets%20in%20100ms&badge=N8N%20WORKFLOW&accent=%2310b981)

![Testimonial card rendered from an Airtable review](https://locafact.com/v1/img?template=testimonial-card&title=Cut%20our%20client%20image%20pipeline%20from%202%20hours%20to%2010%20seconds.&subtitle=Maya%20Chen%20%E2%80%94%20Ops%20Lead&badge=5.0%20VERIFIED%20REVIEW&accent=%236366f1)

![OpenGraph card rendered from an RSS item](https://locafact.com/v1/img?template=og-blog&title=Automated%20Blog%20OG%20Cards%20at%20the%20Edge&subtitle=Zero%20headless%20Chrome%20%C2%B7%20Deterministic%20PNGs&badge=NEW%20ARTICLE&accent=%230ea5e9)

> The three images above are live renders from the same endpoint the workflows call. Reload the page and they re-render.

---

## Workflows in this repository

| File | Input | Output | Template |
| --- | --- | --- | --- |
| `sheets-to-social-images.n8n.json` | Google Sheets rows | Batch branded promo PNGs | `ecommerce-promo` |
| `airtable-reviews-to-testimonials.n8n.json` | Airtable customer reviews | Branded 5.0 testimonial PNGs | `testimonial-card` |
| `rss-to-og-cards.n8n.json` | Blog RSS feed | Automatic OpenGraph social preview PNGs | `og-blog` |

---

## Import in 30 seconds

1. Download one of the `.n8n.json` files above.
2. In n8n: **Workflows → Import from File** and select the JSON.
3. Connect your credential (Google Sheets / Airtable / RSS feed URL) and set your render parameters.
4. **Execute Workflow** — the PNG arrives as binary data on the HTTP Request node.

The render step is a single **HTTP Request** node:

- **Method:** `POST`
- **URL:** `https://locafact.com/v1/render`
- **Response Format:** `File` (`responseFormat: "file"`)
- **Binary property:** `data`

The response body *is* the image. There is no job ID to poll, no callback to wire up, and no second node to fetch the result.

---

## Why synchronous rendering matters

| | Generative AI | Headless Chrome | Deterministic Edge Template |
| --- | --- | --- | --- |
| Output | Non-deterministic images | Deterministic, but brittle | Deterministic |
| Text accuracy | Text is frequently garbled | Correct | Correct |
| Runtime | GPU inference, seconds to minutes | Chromium startup + screenshot per render | Edge render, synchronous response |
| Failure modes | Prompt drift, banned outputs, rate limits | Crashes, font and emoji gaps, timeouts | Typed template parameters |
| n8n integration | Async job + polling loop | Script node or external service | One HTTP Request node, `responseFormat: "file"` |
| Cost shape | Per-image, recurring | Infrastructure you operate | Free tier, one-time credit pack, or monthly plans |

Rendering runs on Cloudflare Edge using `@resvg/resvg-wasm` with bundled **Inter** and **JetBrains Mono** fonts, so text renders identically on every run and in every region.

---

## Pricing

| Option | Price | Renders | Notes |
| --- | --- | --- | --- |
| Free tier | $0 | Test directly inside n8n, zero signup | Includes a subtle corner watermark |
| Credit pack | $39 one-time | 3,000 watermark-free production renders | Never expires — compare to a recurring $49/month Bannerbear Starter |
| Starter | $29/mo | 3,000/mo | For steady pipelines |
| Pro | $79/mo | 15,000/mo | For steady agency pipelines |
| Scale | $199/mo | 60,000/mo | For steady agency pipelines |

---

## Links

- **Web Hub & downloads:** https://locafact.com/workflows
- **Zero-signup template playground (14 templates):** https://locafact.com/#studio

---

## Honest limitations

- **Deterministic SVG templates, not generative photography.** You get branded typographic layouts, not lifestyle product shots.
- **PNG/SVG output only.** No JPEG, WebP, or video.
- **Bundled fonts only.** Inter and JetBrains Mono. Custom font uploads are not supported.
- **Template parameters are fixed per template.** Layout changes mean picking a different template rather than free-form design.
- **The free tier watermarks output.** Use a credit pack or monthly plan for production assets.

---

## License

MIT. See [LICENSE](./LICENSE).

Built with [locafact.com](https://locafact.com) — deterministic image rendering at the edge.