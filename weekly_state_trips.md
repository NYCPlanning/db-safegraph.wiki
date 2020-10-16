### Table name: social_distancing/weekly_state_trips

Output the number of trips between NYC and each state.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| date              | `IYYY-IW`    | year_week               | 2020-30    | The week of the year and the year |
| -              | `text`    | state             | 06    | Two character FIPS code of the state that is either an origin or destination of a trip to or from NYC |
|-              | `numeric`    | to_nyc               | 100    | The number of trips coming into NYC from the given state |
|-         | `numeric`    | from_nyc              | 500     | The number of trips going out of NYC to the given state |
| -              | `numeric`    | net_nyc             | -400    | The net number of trips between NYC and the given state for the week |