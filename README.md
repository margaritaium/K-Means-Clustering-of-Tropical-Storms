# K-Means Clustering of Tropical Storms
Interactive R Shiny app using K-means clustering to explore Atlantic tropical storm intensity, pressure, and geographic tracks (1975–2024).

## App Description

The K-Means Clustering of Tropical Storms Shiny app performs K-means clustering on Atlantic tropical storm
observations from the built-in dplyr ‘storms’ data set. (https://dplyr.tidyverse.org/reference/storms.html)

### Controls: 

The drop-down menu allows the user to choose the X and Y variables (wind speed, air pressure,
latitude and longitude). 

The first slider allows the user to select the year observations were made (1975 - 2024),
while the second slider sets the number of clusters (k).

### Plot: 

The interactive plot groups storm observations into k clusters, marked by color. The user can hover over any
point on the plot to see the storm’s name and official status (tropical depression, hurricane, etc.).

### Insights/Observations: 

Exploration of the outlined variables reveals how storms naturally group into intensity
tiers, how storm activity fluctuates across the years, and how geographic tracks cluster along common Atlantic
storm corridors
