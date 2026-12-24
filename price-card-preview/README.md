# Check the price before you batch-render product cards

A changed headline can sit next to an old discount. The card template fills in missing offer fields with sample values. Use this small n8n example to check a single offer before you connect a catalog.

[Download the workflow JSON](https://raw.githubusercontent.com/applecore2002-sketch/n8n-image-automation-workflows/main/price-card-preview/price-card-preview.n8n.json) · [View the PNG](./sample.png)

![Synthetic example showing an $80 daypack reduced to $60 with a 25% discount and the sample code SAMPLE25](./sample.png)

### Run one preview

1. Save the JSON file and import it in n8n. Keep the workflow inactive and use the manual trigger.
2. Open **Render one watermarked PNG** and inspect the JSON body. The example sends synthetic product information to LocaFact. No Google account, spreadsheet or LocaFact API key is needed. Free preview limits apply.
3. Run once and inspect the binary output named `data`. The expected image is 1200 × 628. This workflow has no publication, storage or automatic retry step.

### Change an offer safely

Set all four values together, including currency signs. For this fictional example the discount is ($80 − $60) ÷ $80 = 25%.

| Field | Example | What to verify |
|---|---|---|
| `oldPrice` | $80 | Original price for this exact item |
| `newPrice` | $60 | Current amount in the same currency |
| `discount` | 25% OFF | Recalculate it from both amounts |
| `code` | SAMPLE25 | A sample label only. Never advertise an unverified code |

If the offer has no coupon, choose a layout without a coupon box. Leaving the code blank can bring back a sample code. Inspect long names and prices for clipping before sharing.

We generated the PNG above by sending the included HTTP request directly to LocaFact Render. The workflow file was checked separately. An import into your n8n version and a complete run with your data still need local verification.

[Explore the LocaFact Render workflows](https://locafact.com/workflows?utm_source=github&utm_medium=template&utm_campaign=price_check_01). The separate Google Sheets example does not map these four offer fields. Add and validate the mappings before using a catalog.
