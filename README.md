# Visualizing the January 2025 Palisades and Eaton Fires

<p align="center">
  <img width="2000" height="1334" alt="palisades_fire" src="https://github.com/user-attachments/assets/813863c5-656b-4c9e-b5b6-a668d742aa6d">
  <br>
  <em>High winds on January 7, 2025, send the Palisades Fire ravaging through a Pacific Palisades neighborhood.</em>
  <br>
  <a href="https://www.theatlantic.com/photo/2025/01/photos-palisades-fire-los-angeles-california/681241/">Source: The Atlantic</a>
</p>

## About 
On January 7, 2025, the Eaton and Palisades fires began and burned through different areas of Los Angeles County, destroying thousands of homes and leaving communities struggling in the aftermath. This analysis examines both fires from two perspectives. Part 1 uses a Landsat 8 image captured on February 23, 2025, to map the burn scars of each fire using false color imagery. Part 2 combines the fire perimeters with the Environmental Justice Index (EJI) to explore the social dimensions of the fires, looking at how the percentage of the population below 200% of the poverty line differs within the two fire perimeters.

## Repository Overview
- `fire-analysis.ipynb`: Jupyter notebook containing all code, maps, and written interpretation for blog post.
- `false-color-imagery.ipynb`: Jupyter notebook containing earlier exploratory work creating false color imagery of the burn scars. Kept for reference, but the complete analysis is in `fire-analysis.ipynb`. 
- `data/`: All data used in the analysis. This folder is listed in .gitignore.

```
eaton-palisades-fire-analysis
├── README.md
├── fire-analysis.ipynb
├── false-color-imagery.ipynb
└── .gitignore
```
## About the Data

- **Landsat imagery:** Landsat 8 Collection 2 Level-2 surface reflectance data from the Microsoft Planetary Computer, using the red, green, blue, near-infrared, and shortwave infrared bands.

- **Fire perimeters:** Dissolved fire perimeters for the 2025 Palisades and Eaton fires from the County of Los Angeles.

- **Environmental Justice Index (EJI):** Tool produced by the Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR) that measures the cumulative impacts of environmental burden on human health and health equity at the census tract level. In this analysis, we use California data collected in 2024 and focused on social vulnerability variables (like racial and ethnic minority status, socioeconomic status, household characteristics, and housing type).

## Author
Sarah A. Hinkley: [GitHub Profile](https://github.com/sarahhinkley)

## References

Centers for Disease Control and Prevention & Agency for Toxic Substances and Disease Registry. (2024). *Environmental Justice Index*. https://www.atsdr.cdc.gov/place-health/php/eji/index.html.

County of Los Angeles. (2025). *Palisades and Eaton Dissolved Fire Perimeters (2025)* County of Los Angeles. https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about

Czachor, Emily Mae. (2025, January 9). *Images show Palisades Fire in Los Angeles and other Southern California blazes*. CBS News. https://www.cbsnews.com/news/palisades-fire-los-angeles-california-blazes-images/

Taylor, Alan. (2025, January 8). *Photos: The Palisades Fire Scorches Parts of Los Angeles*. The Atlantic. https://www.theatlantic.com/photo/2025/01/photos-palisades-fire-los-angeles-california/681241/

U.S. Geological Survey. *Landsat 8 Collection 2 Level-2* Accessed via Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

