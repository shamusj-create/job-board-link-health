# Check a job board for expired Greenhouse and Ashby listings

A daily inventory check helps a job board editor find stale vacancies before the next newsletter or feed refresh. Start with jobs that are live today. The checker can then distinguish a missing posting from a temporary feed failure and queue confirmed closures for human review. Your existing listing IDs appear in the output, ready to join to your inventory.

[Open the Expired Job Apply Link Checker](https://apify.com/changeable_peddler/expired-job-apply-link-checker) · [Pricing](https://apify.com/changeable_peddler/expired-job-apply-link-checker/pricing)

## First check

If you edit a jobs newsletter, start with the [newsletter check on Apify](https://apify.com/changeable_peddler/expired-job-apply-link-checker/examples/job-newsletter-expired-link-check). Its default mode returns three sample decisions with zero Actor event fees. You can also inspect the [sample CSV](sample-review.csv) without an account.

To check one of your jobs, copy the example to your account, replace the illustrative CSV row with your own listing ID and posting URL, then choose **Check my listings**. Use a direct link from job-boards.greenhouse.io, boards.greenhouse.io or jobs.ashbyhq.com. Check that **Maximum cost per run** is $0.002 before starting. Keep the same listing ID for the next check.

For larger batches use the CSV columns `listingId` and `applyUrl`. One run supports up to 1,000 rows from 50 boards. Allow $0.002 per unique supported posting in the run maximum. Only a verified open or confirmed closed result incurs that fee. Unknowns and duplicates have zero result fees.

| Result | Next step for the editor |
| --- | --- |
| open | Keep the listing. Its posting ID appears on the employer's board. |
| unknown | Keep the last confirmed value. Check the reason and revisit after at least 24 hours. |
| closed | Review the source link before removing the listing. A previously verified job has been missing from two complete board responses at least 24 hours apart. |

A job that was already missing at first import stays unknown until the checker has seen it live. A returning job can reopen. These checks establish presence on the published board. They do not submit applications.

## Daily review with Google Sheets and n8n

1. Create an Inventory tab with the headers listingId and applyUrl. Add your first few jobs. Create a separate Review tab with the headers listingId, applyUrl, checkedAt, status, lastConfirmed, action and reason.
2. Import the [n8n workflow](job-link-review.n8n.json). Select your Google Sheets credential, document and tab in both Sheets nodes. Select an HTTP Header Auth credential for Apify with header name Authorization and your own Bearer token stored in n8n's credential manager.
3. Execute manually once and inspect Review. The workflow caps a run at $0.002 times the supplied row count, up to $2. It neither removes source rows nor submits applications. A completed retry returns the saved result and skips a second review-sheet append.
4. After verifying your first run, activate the daily trigger in your own n8n instance. Give the checker at least 24 hours between complete missing observations. Check your n8n timezone. If a request times out, inspect the original Apify run before retrying. If the sheet write alone fails, resume from the failed write in n8n.

## Use with an AI assistant

**Preview without an Apify account.** Add this URL as a remote MCP server in your assistant.

```text
https://mcp.apify.com/?tools=search-actors,fetch-actor-details&telemetry-enabled=false
```

Ask your assistant, “Use `fetch-actor-details` for `changeable_peddler/expired-job-apply-link-checker`. Show me which job boards it covers, what counts as a confirmed closure and the price for two links.” This connection can search the catalog and read product details. You can also open the [sample review CSV](sample-review.csv) to see what an editor receives.

**Run a check with a spending cap.** When you're ready, connect your assistant to the following server URL and sign in to your own Apify account when prompted.

```text
https://mcp.apify.com/?tools=search-actors,fetch-actor-details,call-actor,get-actor-run,get-dataset-items
```

Supply two real employer posting URLs and their listing IDs. Ask your assistant, “Use `changeable_peddler/expired-job-apply-link-checker` to check these two job postings for my review sheet. Keep my listing IDs, cap the run at $0.004, and show me anything I should review.” The corresponding `call-actor` arguments are shown below with placeholder URLs.

```json
{
  "actor": "changeable_peddler/expired-job-apply-link-checker",
  "input": {
    "mode": "live",
    "listings": [
      {"listingId": "board-1", "applyUrl": "https://job-boards.greenhouse.io/example/jobs/123456"},
      {"listingId": "board-2", "applyUrl": "https://job-boards.greenhouse.io/example/jobs/123457"}
    ]
  },
  "callOptions": {"maxTotalChargeUsd": 0.004}
}
```

Use call-actor once, retain the run ID, then read its default dataset. Review unknowns separately. The qualified Actor can also be selected directly in an Apify MCP connection. [Apify MCP documentation](https://docs.apify.com/mcp)
