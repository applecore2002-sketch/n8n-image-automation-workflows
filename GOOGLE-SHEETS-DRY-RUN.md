# Batch image generation in n8n: test five Google Sheets rows before spending a render

A campaign sheet can look ready while one title is missing and another row is still a draft. Here's how we check those cases at LocaFact. This dry run uses synthetic rows, makes no network calls and needs no credentials.

## Run a two-node rehearsal

1. Start a **new, empty** n8n workflow with a Manual Trigger connected to a JavaScript Code node. Set it to **Run Once for All Items**. Leave the Code node disconnected from any downstream action.
2. Paste the snippet below and run the Code node. It mirrors the required fields of the [five-row sample CSV](./sample-campaign-sheet.csv). No spreadsheet connection is needed for this step.
3. Compare the output with the table below. For your own test, change the synthetic titles and versions first. Keep private campaign data out of examples you share.

```js
// Standalone rehearsal for the first preview pass. No writes or API calls.
const rows = [
  ["cmp-001", "approved", "Autumn Product Release", "Acme Studio", "v1"],
  ["cmp-002", "approved", "Q4 Partner Toolkit", "Northwind Labs", "v1"],
  ["cmp-003", "approved", "Annual Workshop Pass", "Harbor Academy", "v1"],
  ["cmp-004", "approved", "", "Acme Studio", "v1"],
  ["cmp-005", "draft", "Internal Draft Only", "Acme Studio", "v1"]
];

const fields = ["row_id", "status", "title", "brand", "version"];
let previews = 0;
return rows.map((values, index) => {
  const cells = fields.map((_, i) => String(values[i] ?? "").trim());
  const missing = fields.filter((_, i) => !cells[i]);
  let action = "skip";
  if (cells[1].toLowerCase() === "approved") {
    if (missing.length) action = "fix " + missing.join(", ");
    else if (previews >= 3) action = "hold for preview limit";
    else {
      previews += 1;
      action = "preview";
    }
  }
  return { json: { sheet_row: index + 2, row_id: cells[0], action } };
});
```

| Sample row | Rehearsal result | What to do |
| --- | --- | --- |
| cmp-001 to cmp-003 | preview | Check the longest title, contrast and margins on the actual previews. |
| cmp-004 | fix title | Supply the missing title. It becomes the fourth valid row, so the rehearsal will hold it at the three-preview limit. |
| cmp-005 | skip | Keep drafts out of the render queue. |

The rehearsal shows **every** decision. The [full Google Sheets workflow](./sheets-to-social-images.n8n.json) drops drafts from its output, writes validation hints to the sheet and sends eligible rows to the renderer. It also checks previous results, which the first-pass snippet deliberately leaves out.

## Avoid a duplicate batch

Before running the full workflow, copy the sheet, give every row a unique `row_id`, and configure the sheet and Drive destination in the [setup guide](./README.md). Start in `free_test` mode. Use synthetic rows only. **The promo template can show sample prices, a discount and a SPRING40 coupon.** Check every field before sharing an image. Never connect this test directly to a publishing step. Running the full workflow sends the selected content to LocaFact and uses watermarked previews.

- After a successful preview, check that `version` matches `rendered_version`, `output_url` points to the expected file and `render_status` is `done_preview`. With those fields intact, the same preview run skips that row.
- For a new creative, change the title **and** bump the version. Changing only the title can leave the old image in place.
- If a request times out, set the row's `status` to `hold` and inspect Drive and usage before retrying. Switching to paid mode can render preview rows again.

[Try the LocaFact Render workflow and see the sample output](https://locafact.com/workflows?utm_source=github&utm_medium=guide&utm_campaign=n8n_five_rows_v1). The optional $39 pack includes 3,000 watermark-free renders in total. Credits do not expire or refill monthly.
