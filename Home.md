Welcome to the rprocrasternation wiki!
- https://3mw.albert-rapp.de/p/epoxy-intro > souped up 'glue' package for formatting text
- https://github.com/koenderks/aRtsy > generative art
- https://twitter.com/rappa753/status/1710294007606128923 > Pro tip: Instead of writing long texts into the labs() function of your ggplot, try assembling the text with snippets using the glue function. LEFT: Everything in labs() RIGHT: split into multiple lines and saved into a variable
- https://www.youtube.com/watch?v=nDa6aHxiSYQ > Stop making messy line charts and create meaningful plots instead
- https://www.youtube.com/watch?v=Ya38ZYH68is&t=1s > Empowering change with creative 3D data visuals and maps I 2023
- https://www.youtube.com/watch?v=3exV7ZjarxA > Fix stacked bar charts in seconds
- https://geocompx.org/post/2023/rgdal-retirement/
- https://www.youtube.com/watch?v=E0I-G6rWESQ&t=2s > for using & parsing variable and column names in functions


## Mapping
- https://github.com/gkaramanis/30DayMapChallenge/tree/main/2022 > in particular ```01-points-cities5000```, ```02-lines-railways```
- https://twitter.com/neilcfd1/status/1592802240527757312 ```points-cities``` but with lighthouses with data from Data from [https://msi.nga.mil](https://t.co/Jdefnp5cTd) except for North America (from AmeriGEOSS)
- https://twitter.com/researchremora/status/1587773469277966341 ```lighthouses but with rayrender based on code above 01-points-cities```
- https://twitter.com/researchremora/status/1588135926575792129 ```tterence spinning shaded globe of railways```
- https://github.com/gkaramanis/mappromptmonday/tree/master/2023/2023-week_30 ```Aurora forecast```
- https://github.com/gkaramanis/mappromptmonday/tree/master/2023/2023-week_06 ```global temperature map```
- https://github.com/gkaramanis/mappromptmonday/tree/master/2023/2023-week_12 ```more global surface temps```
- https://mhinfographics.com/2023/01/06/tutorial-visualizing-global-temperature-step-by-step/ ```tutorial related to the above```
- https://github.com/gkaramanis/mappromptmonday/tree/master/2023/2023-week_14 ```geotagged photos```
- https://github.com/tashapiro/TidyTuesday/blob/master/2023/W6/tt-big-tech.R
- https://github.com/gkaramanis/tidytuesday/tree/master/2023/2023-week_06
- https://www.youtube.com/watch?v=D5OBWBM5kwk example using ggplot

- https://paleolimbot.github.io/ggspatial/ good for adding basemaps to rstats ```ggspatial::annotation_map_tile()```


```
An interactive map in a single tweet:

tidycensus::get_acs(
  geography = "tract",
  variables = "B19013_001",
  state = "IL",
  geometry = TRUE
) |>
  mapview::mapview(
    zcol = "estimate",
    [http://layer.name](https://t.co/tTyKyICGu9) = "Median household income"
  )
```

- https://statisticsglobe.com/table-r
- https://www.business-science.io/code-tools/2023/07/06/kmeans-clustering.html?el=twitter
- https://www.business-science.io/code-tools/2023/04/30/chatgpt-prompt-osmdata.html
- https://github.com/faridrashidi/kaggle-solutions



## Packages
- ```janitor``` for data cleaning e.g., creating clean names, remove empty/constants cells from excel files, converting excel dates, finding duplicates https://twitter.com/rappa753/status/1663908243666530304   https://sfirke.github.io/janitor/
- https://business-science.github.io/tidyquant/ for financial analysis
- clustering: Tidyclust
- officedown: Make Microsoft word reports from R
- https://hypebright.nl/index.php/en/2023/07/25/building-serverless-shiny-apps-with-webr-a-step-by-step-guide/

