# weather-data-ifs-0p25

ECMWF IFS **0.25°** preprocess output for the heatmap viewer at
https://subhrajitjubu.github.io/srcc/geoheatmap.html and
https://subhrajitjubu.github.io/srcc/geomap_multiple.html.

This is the faster 0.25° (25 km) IFS feed alongside the 0.1° (10 km) repo
`weather-data-ifs`. One workflow (`ifs0p25.yml`) schedules all four cycles from
one notebook (`src/singlelevel.ipynb`): it maps the cron schedule to
`IFS_CYCLE=00/06/12/18` and the notebook picks the cycle time (forecast horizon
is capped at 72 h for every cycle) and uses the newest published run for that
cycle time. Manual runs accept a `cycle` input.

Data is served from this public repo via
`https://raw.githubusercontent.com/subhrajitjubu/weather-data-ifs-0p25/main/IFS0P25/`.
