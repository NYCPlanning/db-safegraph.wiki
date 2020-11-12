## poi/daily_zip_poivisits_by_subsector 

Contains the number of visits to POIs in a given NAICS subsector
   per day. The data is aggregated to the zipcode level.


| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| poi_cbg | `text` | borough | Manhattan | Borough for the aggregate data |
| poi_cbg | `int` | zipcode | 10032 | 5-digit zip code for the aggregate data |
| poi_cbg | `int` | fips_county | 36061 | Borough for the aggregate data |
| date_range_start / date_range_end  | `YYYY-MM-DD`    | date             | 2020-08-12    | Day of the week |
| naics_code           | `text`    |  subsector            |  611  | NAICS 3-digit subsector code |
| visits_by_day       | `int`    | total_visits             | 100     | Number of visits made to POIs in that subsector |