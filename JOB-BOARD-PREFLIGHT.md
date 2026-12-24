# Catch a wrong city or a sample byline before you batch job cards

Use the first, middle and longest rows from a spreadsheet to check your layout. These three examples are fictional. Keep publishing disconnected.

## Check the headline and the brand

[Open LocaFact Render’s three-card preview](https://locafact.com/workflows?utm_source=github&utm_medium=guide&utm_campaign=job_card_preflight_01#try3). Select **Editorial Blog OG**, use `example.org` as the brand and paste one line per headline.

```text
J01 | QA Analyst | Denver
J02 | Platform Engineer | Toronto
J03 | Senior Product Designer, Design Systems and Accessibility | London
```

Select **Render My 3 PNGs Free**. On each watermarked preview, match the ID to its city. Look for London at the end of the longest title and check the brand at the bottom right.

**Stop before sharing.** The headline form leaves sample editorial details on the card. A correct title can still have the wrong author, date and reading time.

## Check the other fields in n8n

In a disconnected copy of your workflow, set the HTTP Request body to fixed JSON for one test row. This example uses the same `og-blog` template as the RSS workflow in this repository.

```json
{
  "template": "og-blog",
  "format": "png",
  "response": "binary",
  "params": {
    "title": "J03 | Senior Product Designer, Design Systems and Accessibility | London",
    "brand": "example.org",
    "category": "SAMPLE VACANCY",
    "author": "Example Careers",
    "date": "Layout check",
    "readTime": "Not a real opening",
    "accent": "#10b981"
  }
}
```

Check the top label and the two footer lines against the example. Before connecting a sheet, map all six text fields to approved values. Reject a row if any field is missing or if two rows share an ID. Check the longest row again after changing the copy.
