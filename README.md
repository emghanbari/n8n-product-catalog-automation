# Product Catalog Automation with n8n and PostgreSQL

Six n8n workflows compare supplier prices and stock levels with a PostgreSQL catalog. An employee reviews changes in Excel and replies by email. When a value is missing, the supplier receives a form for that specific request. Approved changes are applied to the catalog and recorded in its change history.

<img width="2183" height="1041" alt="image" src="https://github.com/user-attachments/assets/f18aec5a-5343-4d92-962a-fda8a3bffa0e" />
*The workflow compares supplier prices and stock levels with PostgreSQL and emails an Excel report to the reviewer.*

<img width="2199" height="1286" alt="image" src="https://github.com/user-attachments/assets/2d4ffbab-f5dd-44df-ba9e-16b559b73b4c" />
*Approved changes update the product catalog and its change history. Rows marked `needs_info` trigger a follow-up email asking the supplier for the missing price or stock quantity.*

## Workflows

| Workflow file | What it does |
|---|---|
| `initialize-catalog-public.json` | Creates the products, follow-up and change-history tables and the indexes used to prevent duplicate active requests. |
| `supplier-catalog-update-public.json` | Reads the supplier workbook, matches products by ID and emails the rows requiring review as `catalog_review.xlsx`. |
| `catalog-review-decisions-public.json` | Reads the employee's Excel reply, applies approved changes with complete values and opens supplier requests for rows marked `needs_info`. |
| `supplier-follow-up-response-public.json` | Receives a price or stock value through a token-linked form and marks the matching open request as pending review. |
| `supplier-response-approval-public.json` | Runs manually and emails pending supplier responses to the employee as `stock_review.xlsx`. |
| `process-price-and-stock-review-decisions-public.json` | Processes the second review. Approval updates the product and closes the request. Rejection starts a correction request for the supplier. |

## Setup

1. Import all six `-public.json` files into n8n. Connect every PostgreSQL node to the same demo database and configure the Gmail credentials for both sending and receiving mail.
2. Replace `reviewer@example.com` in the email recipients and Gmail sender filters with the reviewing employee's address. Replace `supplier@example.com` with the supplier test address.
3. Publish the supplier response forms. Copy their production URLs into the supplier emails in both decision-processing workflows, replacing the price and stock placeholder URLs. Keep the `response_token` query parameter in both links.
4. Enable the Gmail triggers and publish the supplier upload form. Run **Initialize Catalog** once.
5. For the sample run, execute the following SQL in the same fresh demo database. Existing product IDs are skipped.

```sql
INSERT INTO public.products (id, title, price, stock)
VALUES
    (78, 'Apple MacBook Pro 14 Inch Space Grey', 2499.99, 24),
    (79, 'Asus Zenbook Pro Dual Screen Laptop', 1799.99, 45),
    (82, 'New DELL XPS 13 9300 Laptop', 1499.99, 74),
    (81, 'Lenovo Yoga 920', 1099.99, 50)
ON CONFLICT (id) DO NOTHING;
```

## Run the four-product example

1. Upload [supplier_update_test.xlsx](supplier_update_test.xlsx) through the supplier catalog form. The expected first report contains three rows.
2. Reply to the **Catalog Review – Approval Required** email from the configured reviewer address. Attach the completed report. For this sample, [catalog_review_test.xlsx](catalog_review_test.xlsx) is a ready-to-use first reply.

| Product | Supplier update | Sample decision |
|---|---|---|
| 78 · Apple | Price rises from 2499.99 to 2599.99 and stock from 24 to 30 | `approved` applies both changes |
| 79 · Asus | Price and stock are unchanged | Omitted from the report |
| 82 · Dell | Stock is missing | `needs_info` requests a stock quantity |
| 81 · Lenovo | Price is missing | `needs_info` requests a price |

3. Open the links in the supplier emails and submit the missing values. Run **Supplier Response Approval** to generate a workbook containing the pending responses.
4. Reply to **Supplier Price and Stock Review – Approval Required** with the generated `stock_review.xlsx`. Keep its follow-up IDs and enter `approved` or `rejected` in `review_decision`. The final workflow uses those IDs to process each decision.
5. Inspect `products` for current values, `catalog_followups` for request status and `catalog_change_history` for the recorded changes.

The repository also includes `catalog_current.json`, a catalog sample from an earlier version. The current comparison workflow reads its baseline from PostgreSQL.
