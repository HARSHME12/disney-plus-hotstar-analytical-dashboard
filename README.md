# disney-plus-hotstar-dashboard
## Project Overview
   This Power BI dashboard provides an analytical overview of Disney+ Hotstar shows and movies. It visualizes the distribution ko total content, genres, release yearss, ratings, and 
   directors, helping users understand content trends and platform compostiion at a glance.

## Dashboard Preview

   <img width="1048" height="603" alt="Image" src="https://github.com/user-attachments/assets/a863c0cf-7c56-4f11-bf3d-262c4fc47c2f" />

## Objective
   The main objective of this project is to analyze Disney+ Hotstar's content library to identify patterns in movie vs TV show distribution, release trends, and audience ratings. The goal
   is to deliver insights that support better  content management and strategic decisions.

## Data Source
   import kagglehub

### Download latest version
path = kagglehub.dataset_download("shivamb/disney-movies-and-tv-shows")

print("Path to dataset files:", path)
### Format : Excel (csv)

## Data Cleaning & Transformation
   1. Some not needed columns removed as (cast, country)
   2. Some columns renamed as (type as 'Total Shows', director as 'Directors List', listed_in as 'Genre', title as 'Shows List', and description as'About Shows')
   3. Add two columns named as TV Shows, and Movies
   4. Formatting all columns

## Dashboard Features
  1. Total Shows Card: Displays the overall number of shows available on the platform.
  2. Movies vs. TV Shows Ratio: Highlights the percentage distribution between movies (73%) and TV shows (27%).
  3. Genre Filter: Allows dynamic filtering of content by genre.
  4. Release Shows by Year Chart: Shows how many movies and shows were telecasted between 2019–2021.
  5. Rating Chart: A pie chart showing the proportion of content across different ratings (TV-G, PG, TV-14, etc.).
  6. Directors List: Interactive filter to explore content by directors.
  7. Duration & About Sections: Provide details of the show duration and summaries.

## Tools Used
   1. Power BI Desktop
   2. Power Query
   3. Excel (Data Source)

## Key Insights
   1. The platform contains 1,450 total titles, with a higher focus on movies (73%) compared to TV shows.
   2. Most telecasts occurred in 2019, indicating a significant content addition that year.
   3. TV-G and TV-PG rated content dominate, suggesting a focus on family-friendly entertainment.
   4. Action-Adventure and Nature-related genres are among the most common categories.
   5. The dashboard allows quick filtering to analyze shows by genre, duration, rating, and director for deeper insights.

## How to use
   1. Download the .pbix file from this repository.
   2. Open it in Power BI Desktop.
   3. Enable data refresh if source files are included.

## Conclusion
   Rquirement to focus on marketing efforts in the western region. Need to change in the pricing.

## Author
   HARSH KUMAR VERMA
   https://linkedin.com/in/harsh121996/
   https://github.com/HARSHME12/disney-plus-hotstar-dashboard
