<p align="center"><img src="assets/banner.svg" width="100%" alt="Sidewalks and footpaths: 12,903 API endpoints for AI agents. agentpopulation.com."></p>

# Sidewalks and footpaths API endpoints

**12,903 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,655 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Sidewalks_and_footpaths_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 12,903.

Selection rule: rows whose title contains one of these words: `sidewalk, sidewalks, footpath, pedestrian, crosswalk`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Sidewalks_and_footpaths_API_Endpoints_AgentPopulation_part01.csv.gz` | 12,903 |
| `data/Sidewalks_and_footpaths_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Sidewalks_and_footpaths_API_Services_AgentPopulation.csv` | 2,655 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.cityofnewyork.us | data.cityofnewyork.us | 147 |
| ArcGIS organization 4qIOeADCgonipFEW | services.arcgis.com | 134 |
| ArcGIS organization tuxY7TQIaDhLWARO | services6.arcgis.com | 130 |
| devapps.fehrandpeers.com | devapps.fehrandpeers.com | 121 |
| gisweb.charlottesville.org | gisweb.charlottesville.org | 112 |
| gis.cityofpa.us | gis.cityofpa.us | 99 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 91 |
| ArcGIS organization qr14biwnHA6Vis6l | services1.arcgis.com | 88 |
| gss-webserv.regina.ca | gss-webserv.regina.ca | 87 |
| ArcGIS organization ImYoiBnIj5kSaAsi | services3.arcgis.com | 84 |

## Examples

- [Elliott Bay Trail - Combined Pedestrian Bicycle and Scooter Counter](https://cos-data.seattle.gov/resource/4qej-qvrz.json?$limit=5) · cos-data.seattle.gov · 2026-12-16
- [Sidewalks](https://services7.arcgis.com/HmmKF15vmZEMBWMP/arcgis/rest/services/Walking_and_cycling_dashboardview_394924de722a44be8fbd7aed8a8235e5/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization HmmKF15vmZEMBWMP · 2026-12-19
- [City of Ocala Sidewalks](https://services1.arcgis.com/oMGpBoZpy1Db2sAl/arcgis/rest/services/Transportation_and_Community_Features_WFL1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Geographic Information Systems - Marion County, Florida (ArcGIS Online) · 2026-12-19
- [\#2Salinas Sidewalk Art - Reflection Questions (Tree of Stories)](https://services1.arcgis.com/jOKMO9vKmc98J4JC/arcgis/rest/services/survey123_11739a5071ab489c954636e2592c2ee7/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization jOKMO9vKmc98J4JC · 2026-12-20
- [Cartegraph/Eng / Sidewalk](https://maps.slc.gov/mapservices/rest/services/Cartegraph/Eng/MapServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.slc.gov · 2026-12-24

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,587, xml 128, geojson 109, csv 79.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
