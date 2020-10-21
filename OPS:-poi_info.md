## ops/poi_info

Contains information for POIs coming from the core_poi safegraph dataset. Also contains flags indicating whether a POI is within a COVID hotspot zone.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| safegraph_place_id              | `text`    |       safegraph_place_id          |  sg:a09007d34fce49208fcb8287d31d6ae9	  | Unique Safegraph ID |
| location_name | `text` | poi | Hospital For Special Surgery | Name of the POI |
| naics_code | `text` | naics_code | 446110 | 6-digit NAICS industry code |
| top_category | `text` | top_category | Health and Personal Care Stores | The label associated with the first 4 digits of the POI’s NAICS category |
| sub_category | `text` | sub_category | Pharmacies and Drug Stores | The label associated with all 6 digits of the POI’s NAICS category |
| latitude | `numeric` | latitude | 42.833231 | Latitude of the POI |
| longitude | `numeric` | longitude | -73.950567 | Longitude of the POI |
| area_square_feet| `numeric` | area_square_feet | 1436 | Estimated square footage of the POI |
| includes_parking_lot | `bool` | includes_parking_lot | false | Whether or not the polygon includes the parking lot or just the building |
| is_synthetic | `bool` | is_synthetic | false | Whether geometry is an inferred polygon from an accurate centroid, category-based radius, and heuristics like avoiding overlap with roads |
| zonename | `text` | zonename | Brooklyn | Name of COVID hotspot zone |
| zonecolor | `text` | zonecolor | Orange | Color (severity) of COVID hotspot zone |