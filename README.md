# Dancing With The Stars 

ISA 401 Final Project, Fall 2026, Team 3, Section A

```{=html}
<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->
```

## Submission

| Item                                                | Link   |
|-----------------------------------------------------|--------|
| Dashboard (Tableau Public or Power BI)              | [https://public.tableau.com:9443/views/FinalPresentationBreakdown/FinalPresentation?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link] |
| Recorded technical presentation (YouTube, unlisted) | [(https://youtu.be/fZ0KPJGxJ-E)] |
| This repository                                     | [link] |

## Team

| Member | What I built | Portfolio project entry |
|------------------------|------------------------|------------------------|
| [Aashna Bhargava] | [Helped create the code for the age for each contestant at the start of the season, as well as worked on the age visuals for the winners and total contestants and worked on the Readme] | [<https://USERNAME.github.io/portfolio/#>...] |
| [Olivia Smith] | [Created 3 visualzations answering 2 subquestions- "Does Dance Style Impact Score" and "Do Certain Pros Place Consistently?", uploaded all images into Tableau to complile storyboard, assisted in the slide deck for the main presentation and technical presentation, helped with key insights, Why the question is worth studying, data sources used, and assisted in stats from season 35, putting the data sources into the README] | [ ] |
| [Katie Sanuk] | [All mainline R code building (acquiring, cleaning, transforming, validating, and merging across Seasons 1–35), Average Placement Percentile by Profession visualization, Finish Tier Distribution by Profession visualization, Athlete Performance Across Olympic Years visualization, Actor Finish Tier Breakdown by Age Bracket visualization, Athlete Sub-Group Performance by Sport visualization, technical presentation covering acquisition methods and R data cleaning/transformation/merging/validation, contributing to the project README, and building the in-class presentation slides for project relevance, key insights, and Season 35 predictions. ] | [ ] |

Each member adds this project to their own portfolio site, in their own words, with a link back to this repository and the dashboard, and updates the Skills section of their portfolio and of their `business_intelligence` README with skills they used in this project.

## The Question

**How do celebrity characteristics and competition factors influence performance and overall success on Dancing with the stars?**

- How does dance style impact score

- How does the celebrity’s profession influence their final placement?

  - Do certain professions tend to do better than others?

- Do certain pros tend to place better than others consistently

- How does the celebrities age impact their chances of winning?

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API, LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---------------|---------------|---------------|---------------|---------------|
| [Wikipedia — Dancing with the Stars (U.S.) Season Cast Tables (Seasons 1–35)] | [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](through%20_season_35)] | [web scraping ] | [One celebrity contestant in one season (dwts_casts.csv)] | `isa401-project-group3/DWTS.Rmd` |
| [Wikipedia — Dancing with the Stars (U.S.) Season Weekly Scoring Tables (Seasons 1–35)] | [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](through%20_season_35)] | [web scraping ] | [One dance performance/score entry for a couple in a given week and season (dwts_weekly.csv) ] | `isa401-project-group3/DWTS.Rmd` |
| [Wikipedia — Individual Contestant Biography Pages (Infoboxes)] | [<https://en.wikipedia.org/wiki/Trista_Sutter>] | [web scraping ] | [Season 1 celebrity contestant's hometown (from) and age at season premiere (season_1_full) ] | [(data/processed/dwts_cast_and age_andbirthplace.Rmd)] |
| [Wikipedia — MediaWiki Action API (`opensearch` module)] | [<https://en.wikipedia.org/w/api.php?action=opensearch>] | [REST API (`httr` + `jsonlite`)] | [One fallback search query returning the top matching Wikipedia article URL when a direct celebrity URL slug fails] | `isa401-project-group3/DWTS.Rmd` |

## Pipeline

| Step                       | File and Header             | What it does |
|----------------------------|-----------------------------|--------------|
| 1\. Acquire | `isa401-project-group3/DWTS.Rmd`<br>• `1. ACQUIRE` (Season Cast & Weekly Score Pulls)<br>• `1. ACQUIRE - Part B: Celebrity Birth Dates` (Biography Page & OpenSearch API Birth-Date Lookups) | Scrapes Wikipedia season pages (Seasons 1–35) for cast rosters and weekly scoring tables (`rvest`/`httr`), queries individual celebrity biography pages (`span.bday`) with MediaWiki OpenSearch API fallback (`jsonlite`), and exports raw tables (`dwts_casts_raw.csv`, `dwts_weekly_raw.csv`, `raw_bday_lookup.csv`) to `data/raw/`. |
| 2\. Clean and transform | `isa401-project-group3/DWTS.Rmd`<br>• `2. CLEAN AND TRANSFORM - Part A: Season Tables` (Cast & Weekly Table Standardization)<br>• `2. CLEAN AND TRANSFORM - Part B: Birth Date Parsing` (Birth-Date Formatting) | Standardizes dynamic column names across seasons, strips footnote brackets, separates couple names into celebrity and pro columns, combines multi-column judge scores, and parses raw birth-date strings into standard `Date` objects (`lubridate::ymd`). |
| 3\. Merge | `isa401-project-group3/DWTS.Rmd`<br>• `3. MERGE - Join Casts + Birth Dates & Calculate Age` | Joins cleaned cast records (`dwts_casts_raw`) with parsed celebrity birth dates (`bday_lookup`), extracts elimination/finale status dates to impute season start dates, calculates contestant age at premiere (`age_on_show`), and exports final datasets (`dwts_casts.csv`, `dwts_weekly.csv`) to `data/processed/`. |
| 4\. Validate and summarize | `isa401-project-group3/DWTS.Rmd`<br>• `4. VALIDATE AND SUMMARIZE - Season Coverage Check` | Verifies full season coverage (`35 of 35` seasons captured for both casts and weekly tables) and prints warnings if any season fails to match expected cast or scoring tables. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. **R version & packages:** R version `4.6.1 (2026-06-24 ucrt)`. Required packages (loaded in the setup chunk of `DWTS.Rmd`): `rvest`, `httr`, `jsonlite`, `dplyr`, `stringr`, `tidyr`, and `lubridate`.
2. **API keys:** None required — all data is scraped from public Wikipedia pages (`rvest`/`httr`) and queried via Wikipedia's open MediaWiki OpenSearch API (`jsonlite`), so no `.Renviron` file or authentication key is needed.
3. **Run & knit:** Open `isa401-project-group3/DWTS.Rmd` in RStudio and click **Knit** (or run all chunks sequentially from top to bottom). The script automatically creates `data/raw/` and `data/processed/` and outputs the final cleaned datasets (`dwts_casts.csv` and `dwts_weekly.csv`) ready for Tableau.

## The Final Dataset

- File[s]: `data/[dwts_casts_final].csv`, `data/[dwts_weekly_final].csv`

- Casts

  - One row is: [ the celebrity, and their profession along with how they placed in their season and their age when on the show]
  - Rows and columns: [ 438 rows, 5 columns]

| Column | Type | Description | Source |
|-----------------|-----------------|----------------------|-----------------|
| Celebrity Name | String / Character (Nominal) | First name of the celebrity contestant. | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1){.uri}] |
| Profession | String / Character (Nominal) | Occupation, background, or nobility title that brought them onto the show. | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1){.uri}] |
| Placement | String / Factor (Ordinal) | Final rank or outcome on the show (e.g., 1st, 2nd, 3rd, Eliminated). | Web scraped from [[https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars\_(American_TV_series)\_competitors](https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars_(American_TV_series)_competitors){.uri}] |
| Age on the Show | Integer / Numeric (Quantitative Ratio) | Age of the celebrity contestant at the time they competed on the show. | Web scraped from [<https://en.wikipedia.org/wiki/Carrie_Ann_Inaba> ] |
| Season | Integer (Ordinal) | The season number of Dancing with the Stars in which the contestant competed. | Web scraped from [[https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars\_(American_TV_series)\_competitors](https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars_(American_TV_series)_competitors){.uri}] |

**The links in the data above is just focused on season one, but its a similar link for the different seasons and names**

- Weekly
  - One row is: [A single dance routine performed by a celebrity couple in a specific week of a season ]
  - Rows and columns: [ 3693 rows, 7 columns]

| Column | Type | Description | Source |
|----------------|----------------|------------------------|----------------|
| Celebrity Name | String / Character (Nominal) | Full name of the celebrity contestant. | Web scraped from [[https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars\_(American_TV_series)\_competitors](https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars_(American_TV_series)_competitors){.uri}] |
| Professional Dancer Name | String / Character (Nominal) | First name of the professional dance partner. | Web scraped from [[https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars\_(American_TV_series)\_competitors](https://en.wikipedia.org/wiki/List_of_Dancing_with_the_Stars_(American_TV_series)_competitors){.uri}] |
| Score | Integer / Numeric (Quantitative Ratio) | Total numerical score awarded by the judges for that week's performance. | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1#Week_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1#Week_1){.uri}] |
| Dance Style | String / Character (Nominal) | The specific category or style of dance performed (e.g., Cha-Cha, Tango, Samba). | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1#Week_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1#Week_1){.uri}] |
| Season | Integer (Ordinal) | The season number of Dancing with the Stars. | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1){.uri}] |
| Week | Integer (Ordinal) | The week number within the season (e.g., Week 1, Week 2). | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1#Week_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1#Week_1){.uri}] |
| Result | String / Factor (Ordinal / Nominal) | The elimination status or outcome for the couple that week (e.g., Safe, Bottom 2, Eliminated). | Web scraped from [[https://en.wikipedia.org/wiki/Dancing_with_the_Stars\_(American_TV_series)\_season_1](https://en.wikipedia.org/wiki/Dancing_with_the_Stars_(American_TV_series)_season_1){.uri}] |

**The links in the data above is just focused on season one, but its a similar link for the different season/weeks**

## Data Issues and How We Handled Them

When finding the information on where they were born, some of the formats on Wikipedia said "born" and then others said "grew up", so I had to edit the code to include both formats. Similarly, for age, we wanted the celebrity's age when they were on the show, not their current age, so we subtracted their current age from the show air date to get the actual age. There was a season where they brought back the winners from past seasons, so we made sure to only include each name of the celebrity once, so as not to skew the data or have duplicates when talking about professions.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|------|--------------------|-------------|
| **Failed birth-date join (`age_on_show` cannot be `NA`)** | **45 of 437 rows** had `NA` for `age_on_show` after scraping: all **13 Season 15 All-Stars contestants** (e.g., `Pamela AndersonSeason 10`, `Joey FatoneSeason 4`, `Shawn JohnsonSeason 8`) because Wikipedia appended their prior season to the `Celebrity` string, plus **32 contestants** across other seasons whose biography pages lacked a `<span class="bday">` element or failed OpenSearch matching (e.g., `Kenny Mayne`, `George Hamilton`, `Brandy`, `The Situation`, `William Levy`, `Charlie White`, `Amber Glenn`). | Manually looked up each of the 45 contestants' birth dates from Wikipedia/public records, calculated their exact age at season premiere, and populated `age_on_show` in `dwts_casts_final.csv` (`0` missing values remaining; valid range `14`–`82`). |

## Limitations

The dataset can't answer how popular each celebrity was, as social media growth from the start of the show to the end was data we couldn't grab. Also if there were any errors or aspects of an episode that swayed the voting were outside factors that we couldn't add to our data.] [Assumptions, gaps in the data, and what the dataset cannot answer.
