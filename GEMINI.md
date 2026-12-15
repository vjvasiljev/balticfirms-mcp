# Baltic Firms

The `baltic-firms` MCP server gives company data of Lithuania (`lt`), Latvia (`lv`) and Estonia (`ee`) from the official registers.

- Find a company with `search_companies`, then pass its `country` and `code` to `get_company`, `get_financials`, `get_officers_and_owners`, `get_public_money`, `get_courts_and_risks` (LV), `get_jobs` (LT), `get_licences`, `get_events` (EE), `get_changes` and `get_company_section`.
- Beyond one company: `get_statistics`, `get_feed`, `list_datasets`.
- Every number has a period; money is in EUR. Cite the company page `url` and the sources in each answer.
- No key or quota reached: a free key is at https://www.balticfirms.eu/en/developers; paid plans at https://www.balticfirms.eu/en/developers/plans.
