# IndiaMART Verified Supplier, Exporter & Price Scraper (API & MCP)

Extract verified Indian manufacturers, wholesalers, and exporters from **IndiaMART** in structured JSON, CSV, or Excel—no login, no cookies, and zero headless browser overhead.

👉 **[Run Live on Apify Store (Try for Free)](https://apify.com/interconnected_thought/indiamart-verified-supplier-scraper)**

---

## What Data You Get Per Lead

- **Company Identity:** `companyName`, `supplierId`, `companyUrl`, `city`, `state`, `country`
- **Verification Badges:** `gstVerified`, `gstNumber` (when public), `trustSeal`
- **Wholesale Pricing:** `productName`, `priceText`, `priceNumericInr`, `priceUnit`, `moq`, `productUrl`

## Sample JSON Output

```json
{
  "companyName": "Tricon Steel & Alloys",
  "supplierId": "201818658",
  "productName": "3 Inch Round 316 Stainless Steel Pipe",
  "priceText": "₹ 300 / Kg",
  "priceNumericInr": 300,
  "priceUnit": "Kg",
  "city": "Mumbai",
  "state": "Maharashtra",
  "country": "India",
  "gstVerified": true,
  "trustSeal": true,
  "companyUrl": "[https://export.indiamart.com/company/201818658/](https://export.indiamart.com/company/201818658/)",
  "productUrl": "[https://export.indiamart.com/products/?id=2856718644573](https://export.indiamart.com/products/?id=2856718644573)"
}
```

## Quick Start (Python `apify-client`)

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

run_input = {
    "searchQueries": ["stainless steel pipe", "corrugated packaging boxes"],
    "maxItems": 100,
    "gstVerifiedOnly": True,
    "onePerSupplier": True,
}

run = client.actor("interconnected_thought/indiamart-verified-supplier-scraper").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["companyName"], "|", item["priceText"], "|", item["city"], item["state"])
```

## AI Agents & MCP Integration (Claude / Cursor / Make / n8n)

Works natively with the **Apify MCP Server** so Claude, Cursor, n8n, and Make.com workflows can source verified Indian suppliers autonomously:
- **Actor ID:** `interconnected_thought/indiamart-verified-supplier-scraper`
- **Store Link:** https://apify.com/interconnected_thought/indiamart-verified-supplier-scraper
