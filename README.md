<p align="center"><img src="assets/banner.svg" width="100%" alt="open.canada.ca: 3,722 API endpoints for AI agents. agentpopulation.com."></p>

# open.canada.ca API endpoints

**3,722 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/open_canada_ca_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,722.

Selection rule: rows of one service, `open.canada.ca` (https://open.canada.ca); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-16 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/open_canada_ca_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,722 |
| `data/open_canada_ca_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/open_canada_ca_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| open.canada.ca | open.canada.ca | 3,722 |

## Examples

- [Open Government Analytics](https://open.canada.ca/data/api/3/action/datastore_search?resource_id=02a92b0f-b26d-4fbd-9601-d27651703715&limit=5) · open.canada.ca · 2026-12-16
- [Canada Workers Benefit (CWB) (2024 Tax Year)](https://open.canada.ca/data/api/3/action/datastore_search?resource_id=bfbd68c2-89d4-4001-ac05-b528f3f7401a&limit=5) · open.canada.ca · 2026-12-16
- [Individual Income Tax Return Statistics (2024 tax year)](https://open.canada.ca/data/api/3/action/datastore_search?resource_id=73fd99a7-4672-48af-b540-e41de737d803&limit=5) · open.canada.ca · 2026-12-16
- [Fish Community - Prince Edward Island](https://open.canada.ca/data/api/3/action/datastore_search?resource_id=518a381a-a1fc-4305-aad2-2408721f283b&limit=5) · open.canada.ca · 2026-12-16
- [COVID-19 Emergency Loan Program](https://open.canada.ca/data/api/3/action/datastore_search?resource_id=fdadd2b7-e93f-4808-ac5b-1f597f05a538&limit=5) · open.canada.ca · 2026-12-16

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,720, geojson 2.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
