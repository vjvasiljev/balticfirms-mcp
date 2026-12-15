---
name: baltic-firms
description: Look up companies of Lithuania, Latvia and Estonia in the official registers with the Baltic Firms MCP tools - search by name, registration code or VAT number, then read the profile, annual financials, officers and owners, public contracts and grants, court rulings, licences, notices and register history. Use for due diligence, KYC, supplier checks, market research on Baltic companies.
---

# Baltic Firms

Company data of Lithuania (`lt`), Latvia (`lv`) and Estonia (`ee`) from the official registers, tax and statistics offices. The tools come from the remote MCP server `https://www.balticfirms.eu/mcp` (configured by this plugin's `.mcp.json`; the key is read from the `BALTICFIRMS_API_KEY` environment variable).

## How to work

1. Find the company with `search_companies` (name, registration code or VAT number; or filter by country, NACE activity and size).
2. Use its `country` and `code` with the other tools:
   - `get_company` – registry profile, key figures with their period, counts of every section
   - `get_financials` – annual reports by fiscal year, in EUR
   - `get_officers_and_owners` – companies and (EE, LV) persons in roles
   - `get_public_money` – public contracts won and grants received
   - `get_courts_and_risks` – court rulings (Latvia)
   - `get_jobs` – job ads (Lithuania)
   - `get_licences` – licences and permits
   - `get_events` – official notices (Estonia)
   - `get_changes` – register history
   - `get_company_section` – names, activities, statuses, ratios, signals, checks, risk events, trademarks and more
3. Beyond one company: `get_statistics` (industries, places, legal forms), `get_feed` (companies registered or closed per day), `list_datasets` (sources and licences).

## Rules

- Every number has a period; money is in EUR. Say the period when you quote a figure.
- Cite the company page (`url`) and the sources each answer gives.
- An empty list where a source does not cover a country does not mean "nothing": the answer says when a section is closed or not covered.
- Lists return an exact `total` and a `next_cursor` / `next_offset`; check the total in `get_company` before walking a long section.
- Each call counts once against the key's monthly quota. If the key is missing, tell the user to get a free one at https://www.balticfirms.eu/en/developers and set `BALTICFIRMS_API_KEY`.
