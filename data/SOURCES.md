# Sources and their licences

Copyright (c) 2026 Stephane Ngugi.

This list covers every outside source used in "Ebola in Africa: 2014 to 2026", which includes the storyboard, the dashboard, the film and the article. Data and images taken from these sources keep the licence of their source, and that licence applies to them instead of the licence on the rest of the repository (see [`LICENSE`](../LICENSE) and [`LICENSE-CONTENT.md`](../LICENSE-CONTENT.md)). Where a source states no open licence, the tracker uses only facts and figures from it, cites it, and reproduces none of its text or images, so copyright in that material stays with its publisher.

The files `data/outbreaks.json`, `data/timeline_2026.json` and `data/travel_restrictions.json` record the source of each row in their own source fields.

## Satellite imagery and terrain

| Source | Used for | Licence | Notes |
|---|---|---|---|
| Sentinel-2 cloudless 2024 by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2024), https://s2maps.eu | Satellite base of the maps, stills and film | CC BY-NC-SA 4.0 | Non-commercial only; images that include this imagery must be shared under the same licence. |
| NASA Blue Marble Next Generation and VIIRS Black Marble, through NASA GIBS, https://earthdata.nasa.gov/gibs | Day and night Earth views | Not copyrighted (NASA data policy; treated as CC0) | Credit NASA; no NASA endorsement is implied. |
| Terrain Tiles on AWS, https://registry.opendata.aws/terrain-tiles/ : SRTM and GMTED2010 elevation | Relief and 3D terrain | Public domain (USGS) | USGS asks for credit. |
| Terrain Tiles on AWS: ETOPO1 | Relief at continental scale | Public domain (NOAA) | |

## Boundaries and map layers

| Source | Used for | Licence | Notes |
|---|---|---|---|
| Natural Earth, https://www.naturalearthdata.com | Country borders, coastlines and labels | Public domain | |
| geoBoundaries, DR Congo provinces (ADM1), https://www.geoboundaries.org | Province outlines and case maps | Open Database License (ODbL) | Derived from OpenStreetMap; credit "© OpenStreetMap contributors". The packed vector file `docs/data/vectors.bin` includes these boundaries, so that part of it stays under ODbL. |
| geoBoundaries, Uganda regions (ADM1) | Region outlines and case maps | Open Database License (ODbL) | Derived from OpenStreetMap; same notes as above. |
| geoBoundaries, Kenya counties (ADM1) | County outlines | Public domain | Original data from RCMRD. |

## Case data and official reports

| Source | Used for | Licence | Notes |
|---|---|---|---|
| World Health Organization: Disease Outbreak News (including DON615 and DON622), WHO Africa situation reports and statements on the end of transmission in Sierra Leone, Guinea and Liberia | Case and death counts, dates, outbreak history | WHO publications are CC BY-NC-SA 3.0 IGO | Only facts and figures are used, each one cited; no WHO text, logos or images are reproduced. |
| WHO Kenya Emergency Preparedness and Response weekly situation report, week 41 | Route of the Kenyan case | CC BY-NC-SA 3.0 IGO | As above. |
| European Centre for Disease Prevention and Control (ECDC), outbreak pages for DRC and Uganda, and Uganda 2022 to 2023 | Confirmed cases and deaths by province | CC BY 4.0 (ECDC reuse policy) | Credit: "Dataset provided by ECDC based on data provided by public health authorities". The figures in the tracker are an adaptation of ECDC data. |
| US Centers for Disease Control and Prevention (CDC): outbreak history and situation summary | Outbreak history and 2026 figures | Public domain (work of the US federal government) | No CDC endorsement is implied. |
| Kenya Ministry of Health statements | Kenyan cases | No open licence stated | Facts cited only. |
| UK Health Security Agency (UKHSA) | Background on the virus species | Open Government Licence v3.0 (expected for UK government material; not checked page by page) | Facts cited only. |
| ReliefWeb (WHO reports reposted) and allAfrica (WHO report reposted) | Uganda 2025 and Kasaï 2025 outbreaks | Licence of the original WHO report | Facts cited only. |

## News and other reference sources

Reuters, Al Jazeera, Gulf News and the Saudi Press Agency, The Star (Kenya), a New York Times Opinion graphic, RIVM, mappr, ebolamap, Fragomen (travel restrictions) and the Government of Canada (travel advice). The tracker uses only facts and figures from these sources, cites each one, and reproduces none of their text or images; copyright stays with the publishers. Wikipedia, used for background only, is CC BY-SA 4.0 for its text, and none of that text is reproduced.

## Images

| Source | Used for | Licence | Notes |
|---|---|---|---|
| NIAID micrograph of Zaire ebolavirus, through Wikimedia Commons | Virus image for the Zaire chapters | The licence shown on the Commons file page (NIAID images are usually CC BY 2.0 or public domain) | Check the file page before reuse. |
| NIAID micrographs of Sudan and Bundibugyo virus, through Unsplash | Virus images for the Sudan and Bundibugyo chapters | Unsplash License | Free to use; credit NIAID. |

## Code and fonts

| Item | Used for | Licence |
|---|---|---|
| three.js r128 | 3D maps | MIT |
| d3 v7.9.0 | Charts and the dashboard | ISC |
| KaTeX (bundled in `docs/vendor/katex`) | Formulas in the article | MIT |
| flag-icons | Country flags in the travel table | MIT |
| Fira Sans, Source Sans 3, Source Serif 4 | Type | SIL Open Font License 1.1 |
