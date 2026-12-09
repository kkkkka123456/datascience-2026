COVID-19
================
Kaman Chen
2026-12-9

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [The Big Picture](#the-big-picture)
- [Get the Data](#get-the-data)
  - [Navigating the Census Bureau](#navigating-the-census-bureau)
    - [**q1** Load Table `B01003` into the following tibble. Make sure
      the column names are
      `id, Geographic Area Name, Estimate!!Total, Margin of Error!!Total`.](#q1-load-table-b01003-into-the-following-tibble-make-sure-the-column-names-are-id-geographic-area-name-estimatetotal-margin-of-errortotal)
  - [Automated Download of NYT Data](#automated-download-of-nyt-data)
    - [**q2** Visit the NYT GitHub repo and find the URL for the **raw**
      US County-level data. Assign that URL as a string to the variable
      below.](#q2-visit-the-nyt-github-repo-and-find-the-url-for-the-raw-us-county-level-data-assign-that-url-as-a-string-to-the-variable-below)
- [Join the Data](#join-the-data)
  - [**q3** Process the `id` column of `df_pop` to create a `fips`
    column.](#q3-process-the-id-column-of-df_pop-to-create-a-fips-column)
  - [**q4** Join `df_covid` with `df_q3` by the `fips` column. Use the
    proper type of join to preserve *only* the rows in
    `df_covid`.](#q4-join-df_covid-with-df_q3-by-the-fips-column-use-the-proper-type-of-join-to-preserve-only-the-rows-in-df_covid)
- [Analyze](#analyze)
  - [Normalize](#normalize)
    - [**q5** Use the `population` estimates in `df_data` to normalize
      `cases` and `deaths` to produce per 100,000 counts \[3\]. Store
      these values in the columns `cases_per100k` and
      `deaths_per100k`.](#q5-use-the-population-estimates-in-df_data-to-normalize-cases-and-deaths-to-produce-per-100000-counts-3-store-these-values-in-the-columns-cases_per100k-and-deaths_per100k)
  - [Guided EDA](#guided-eda)
    - [**q6** Compute some summaries](#q6-compute-some-summaries)
    - [**q7** Find and compare the top
      10](#q7-find-and-compare-the-top-10)
  - [Self-directed EDA](#self-directed-eda)
    - [**q8** Drive your own ship: You’ve just put together a very rich
      dataset; you now get to explore! Pick your own direction and
      generate at least one punchline figure to document an interesting
      finding. I give a couple tips & ideas
      below:](#q8-drive-your-own-ship-youve-just-put-together-a-very-rich-dataset-you-now-get-to-explore-pick-your-own-direction-and-generate-at-least-one-punchline-figure-to-document-an-interesting-finding-i-give-a-couple-tips--ideas-below)
    - [Aside: Some visualization
      tricks](#aside-some-visualization-tricks)
    - [Geographic exceptions](#geographic-exceptions)
- [Notes](#notes)

*Purpose*: In this challenge, you’ll learn how to navigate the U.S.
Census Bureau website, programmatically download data from the internet,
and perform a county-level population-weighted analysis of current
COVID-19 trends. This will give you the base for a very deep
investigation of COVID-19, which we’ll build upon for Project 1.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

*Background*:
[COVID-19](https://en.wikipedia.org/wiki/Coronavirus_disease_2019) is
the disease caused by the virus SARS-CoV-2. In 2020 it became a global
pandemic, leading to huge loss of life and tremendous disruption to
society. The New York Times (as of writing) publishes up-to-date data on
the progression of the pandemic across the United States—we will study
these data in this challenge.

*Optional Readings*: I’ve found this [ProPublica
piece](https://www.propublica.org/article/how-to-understand-covid-19-numbers)
on “How to understand COVID-19 numbers” to be very informative!

# The Big Picture

<!-- -------------------------------------------------- -->

We’re about to go through *a lot* of weird steps, so let’s first fix the
big picture firmly in mind:

We want to study COVID-19 in terms of data: both case counts (number of
infections) and deaths. We’re going to do a county-level analysis in
order to get a high-resolution view of the pandemic. Since US counties
can vary widely in terms of their population, we’ll need population
estimates in order to compute infection rates (think back to the
`Titanic` challenge).

That’s the high-level view; now let’s dig into the details.

# Get the Data

<!-- -------------------------------------------------- -->

1.  County-level population estimates (Census Bureau)
2.  County-level COVID-19 counts (New York Times)

## Navigating the Census Bureau

<!-- ------------------------- -->

**Steps**: Our objective is to find the 2018 American Community
Survey\[1\] (ACS) Total Population estimates, disaggregated by counties.
To check your results, this is Table `B01003`.

1.  Go to [data.census.gov](data.census.gov).
2.  Scroll down and click `View Tables`.
3.  Apply filters to find the ACS **Total Population** estimates,
    disaggregated by counties. I used the filters:

- `Topics > Populations and People > Counts, Estimates, and Projections > Population Total`
- `Geography > County > All counties in United States`

5.  Select the **Total Population** table and click the `Download`
    button to download the data; make sure to select the 2018 5-year
    estimates.
6.  Unzip and move the data to your `challenges/data` folder.

- Note that the data will have a crazy-long filename like
  `ACSDT5Y2018.B01003_data_with_overlays_2020-07-26T094857.csv`. That’s
  because metadata is stored in the filename, such as the year of the
  estimate (`Y2018`) and my access date (`2020-07-26`). **Your filename
  will vary based on when you download the data**, so make sure to copy
  the filename that corresponds to what you downloaded!

### **q1** Load Table `B01003` into the following tibble. Make sure the column names are `id, Geographic Area Name, Estimate!!Total, Margin of Error!!Total`.

*Hint*: You will need to use the `skip` keyword when loading these data!

``` r
## TASK: Load the census bureau data with the following tibble name.
library(tidyverse)
library(readr)

df_pop <- read_csv(
  "./data/ACSDT5Y2018.B01003-Data.csv",
  skip = 2,
  col_names = c(
    "id",
    "Geographic Area Name",
    "Estimate!!Total",
    "Margin of Error!!Total"
  )
)
```

    ## Rows: 3220 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (3): id, Geographic Area Name, Margin of Error!!Total
    ## dbl (1): Estimate!!Total
    ## lgl (1): X5
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_pop <- df_pop %>%
  select(-X5)

head(df_pop)
```

    ## # A tibble: 6 × 4
    ##   id             `Geographic Area Name` `Estimate!!Total` Margin of Error!!Tot…¹
    ##   <chr>          <chr>                              <dbl> <chr>                 
    ## 1 0500000US01001 Autauga County, Alaba…             55200 *****                 
    ## 2 0500000US01003 Baldwin County, Alaba…            208107 *****                 
    ## 3 0500000US01005 Barbour County, Alaba…             25782 *****                 
    ## 4 0500000US01007 Bibb County, Alabama               22527 *****                 
    ## 5 0500000US01009 Blount County, Alabama             57645 *****                 
    ## 6 0500000US01011 Bullock County, Alaba…             10352 *****                 
    ## # ℹ abbreviated name: ¹​`Margin of Error!!Total`

*Note*: You can find information on 1-year, 3-year, and 5-year estimates
[here](https://www.census.gov/programs-surveys/acs/guidance/estimates.html).
The punchline is that 5-year estimates are more reliable but less
current.

## Automated Download of NYT Data

<!-- ------------------------- -->

ACS 5-year estimates don’t change all that often, but the COVID-19 data
are changing rapidly. To that end, it would be nice to be able to
*programmatically* download the most recent data for analysis; that way
we can update our analysis whenever we want simply by re-running our
notebook. This next problem will have you set up such a pipeline.

The New York Times is publishing up-to-date data on COVID-19 on
[GitHub](https://github.com/nytimes/covid-19-data).

### **q2** Visit the NYT [GitHub](https://github.com/nytimes/covid-19-data) repo and find the URL for the **raw** US County-level data. Assign that URL as a string to the variable below.

``` r
## TASK: Find the URL for the NYT covid-19 county-level data
url_counties <- "https://raw.githubusercontent.com/nytimes/covid-19-data/refs/heads/master/us-counties.csv"
```

Once you have the url, the following code will download a local copy of
the data, then load the data into R.

``` r
## NOTE: No need to change this; just execute
## Set the filename of the data to download
filename_nyt <- "./data/nyt_counties.csv"

## Download the data locally
curl::curl_download(
        url_counties,
        destfile = filename_nyt
      )

## Loads the downloaded csv
df_covid <- read_csv(filename_nyt)
```

    ## Rows: 2502832 Columns: 6
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr  (3): county, state, fips
    ## dbl  (2): cases, deaths
    ## date (1): date
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

You can now re-run the chunk above (or the entire notebook) to pull the
most recent version of the data. Thus you can periodically re-run this
notebook to check in on the pandemic as it evolves.

*Note*: You should feel free to copy-paste the code above for your own
future projects!

# Join the Data

<!-- -------------------------------------------------- -->

To get a sense of our task, let’s take a glimpse at our two data
sources.

``` r
## NOTE: No need to change this; just execute
df_pop %>% 
  glimpse()
```

    ## Rows: 3,220
    ## Columns: 4
    ## $ id                       <chr> "0500000US01001", "0500000US01003", "0500000U…
    ## $ `Geographic Area Name`   <chr> "Autauga County, Alabama", "Baldwin County, A…
    ## $ `Estimate!!Total`        <dbl> 55200, 208107, 25782, 22527, 57645, 10352, 20…
    ## $ `Margin of Error!!Total` <chr> "*****", "*****", "*****", "*****", "*****", …

``` r
df_covid %>%
  glimpse()
```

    ## Rows: 2,502,832
    ## Columns: 6
    ## $ date   <date> 2020-01-21, 2020-01-22, 2020-01-23, 2020-01-24, 2020-01-24, 20…
    ## $ county <chr> "Snohomish", "Snohomish", "Snohomish", "Cook", "Snohomish", "Or…
    ## $ state  <chr> "Washington", "Washington", "Washington", "Illinois", "Washingt…
    ## $ fips   <chr> "53061", "53061", "53061", "17031", "53061", "06059", "17031", …
    ## $ cases  <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, …
    ## $ deaths <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …

``` r
df_pop %>% 
  summary()
```

    ##          id       Geographic Area Name Estimate!!Total   
    ##  Length   :3220   Length   :3220       Min.   :      75  
    ##  N.unique :3220   N.unique :3220       1st Qu.:   11214  
    ##  N.blank  :   0   N.blank  :   0       Median :   25951  
    ##  Min.nchar:  14   Min.nchar:  16       Mean   :  101332  
    ##  Max.nchar:  14   Max.nchar:  42       3rd Qu.:   66552  
    ##                                        Max.   :10098052  
    ##  Margin of Error!!Total
    ##  Length   :3220        
    ##  N.unique :  64        
    ##  N.blank  :   0        
    ##  Min.nchar:   2        
    ##  Max.nchar:   5        
    ## 

To join these datasets, we’ll need to use [FIPS county
codes](https://en.wikipedia.org/wiki/FIPS_county_code).\[2\] The last
`5` digits of the `id` column in `df_pop` is the FIPS county code, while
the NYT data `df_covid` already contains the `fips`.

### **q3** Process the `id` column of `df_pop` to create a `fips` column.

``` r
## TASK: Create a `fips` column by extracting the county code
df_q3 <- 
  df_pop %>%
  mutate(
    fips = str_extract(id, "\\d{5}$")
    )
df_q3
```

    ## # A tibble: 3,220 × 5
    ##    id      `Geographic Area Name` `Estimate!!Total` Margin of Error!!Tot…¹ fips 
    ##    <chr>   <chr>                              <dbl> <chr>                  <chr>
    ##  1 050000… Autauga County, Alaba…             55200 *****                  01001
    ##  2 050000… Baldwin County, Alaba…            208107 *****                  01003
    ##  3 050000… Barbour County, Alaba…             25782 *****                  01005
    ##  4 050000… Bibb County, Alabama               22527 *****                  01007
    ##  5 050000… Blount County, Alabama             57645 *****                  01009
    ##  6 050000… Bullock County, Alaba…             10352 *****                  01011
    ##  7 050000… Butler County, Alabama             20025 *****                  01013
    ##  8 050000… Calhoun County, Alaba…            115098 *****                  01015
    ##  9 050000… Chambers County, Alab…             33826 *****                  01017
    ## 10 050000… Cherokee County, Alab…             25853 *****                  01019
    ## # ℹ 3,210 more rows
    ## # ℹ abbreviated name: ¹​`Margin of Error!!Total`

Use the following test to check your answer.

``` r
## NOTE: No need to change this
## Check known county
assertthat::assert_that(
              (df_q3 %>%
              filter(str_detect(`Geographic Area Name`, "Autauga County")) %>%
              pull(fips)) == "01001"
            )
```

    ## [1] TRUE

``` r
print("Very good!")
```

    ## [1] "Very good!"

### **q4** Join `df_covid` with `df_q3` by the `fips` column. Use the proper type of join to preserve *only* the rows in `df_covid`.

``` r
## TASK: Join df_covid and df_q3 by fips.
df_q4 <- 
  df_covid %>%
  left_join(
    df_q3, by = "fips"
    )

df_q4 %>% arrange()
```

    ## # A tibble: 2,502,832 × 10
    ##    date       county      state  fips  cases deaths id    `Geographic Area Name`
    ##    <date>     <chr>       <chr>  <chr> <dbl>  <dbl> <chr> <chr>                 
    ##  1 2020-01-21 Snohomish   Washi… 53061     1      0 0500… Snohomish County, Was…
    ##  2 2020-01-22 Snohomish   Washi… 53061     1      0 0500… Snohomish County, Was…
    ##  3 2020-01-23 Snohomish   Washi… 53061     1      0 0500… Snohomish County, Was…
    ##  4 2020-01-24 Cook        Illin… 17031     1      0 0500… Cook County, Illinois 
    ##  5 2020-01-24 Snohomish   Washi… 53061     1      0 0500… Snohomish County, Was…
    ##  6 2020-01-25 Orange      Calif… 06059     1      0 0500… Orange County, Califo…
    ##  7 2020-01-25 Cook        Illin… 17031     1      0 0500… Cook County, Illinois 
    ##  8 2020-01-25 Snohomish   Washi… 53061     1      0 0500… Snohomish County, Was…
    ##  9 2020-01-26 Maricopa    Arizo… 04013     1      0 0500… Maricopa County, Ariz…
    ## 10 2020-01-26 Los Angeles Calif… 06037     1      0 0500… Los Angeles County, C…
    ## # ℹ 2,502,822 more rows
    ## # ℹ 2 more variables: `Estimate!!Total` <dbl>, `Margin of Error!!Total` <chr>

``` r
df_q4 %>%
  summary()
```

    ##       date                  county              state        
    ##  Min.   :2020-01-21   Length   :2502832   Length   :2502832  
    ##  1st Qu.:2020-10-13   N.unique :   1932   N.unique :     56  
    ##  Median :2021-04-23   N.blank  :      0   N.blank  :      0  
    ##  Mean   :2021-04-22   Min.nchar:      3   Min.nchar:      4  
    ##  3rd Qu.:2021-11-02   Max.nchar:     35   Max.nchar:     24  
    ##  Max.   :2022-05-13                                          
    ##                                                              
    ##         fips             cases             deaths                id         
    ##  Length   :2502832   Min.   :      0   Min.   :    0.0   Length   :2502832  
    ##  N.unique :   3220   1st Qu.:    382   1st Qu.:    6.0   N.unique :   3211  
    ##  N.blank  :      0   Median :   1773   Median :   33.0   N.blank  :      0  
    ##  Min.nchar:      5   Mean   :  10034   Mean   :  161.6   Min.nchar:     14  
    ##  Max.nchar:      5   3rd Qu.:   5884   3rd Qu.:  101.0   Max.nchar:     14  
    ##  NAs      :  23678   Max.   :2908425   Max.   :40267.0   NAs      :  28822  
    ##                                        NAs    :57605                        
    ##  Geographic Area Name Estimate!!Total    Margin of Error!!Total
    ##  Length   :2502832    Min.   :      75   Length   :2502832     
    ##  N.unique :   3211    1st Qu.:   11620   N.unique :     63     
    ##  N.blank  :      0    Median :   26719   N.blank  :      0     
    ##  Min.nchar:     16    Mean   :  101992   Min.nchar:      2     
    ##  Max.nchar:     42    3rd Qu.:   68460   Max.nchar:      5     
    ##  NAs      :  28822    Max.   :10098052   NAs      :  28822     
    ##                       NAs    :28822

Use the following test to check your answer.

``` r
## NOTE: No need to change this
if (!any(df_q4 %>% pull(fips) %>% str_detect(., "02105"), na.rm = TRUE)) {
  assertthat::assert_that(TRUE)
} else {
  print(str_c(
    "Your df_q4 contains a row for the Hoonah-Angoon Census Area (AK),",
    "which is not in df_covid. You used the incorrect join type.",
    sep = " "
  ))
  assertthat::assert_that(FALSE)
}
```

    ## [1] TRUE

``` r
if (any(df_q4 %>% pull(fips) %>% str_detect(., "78010"), na.rm = TRUE)) {
  assertthat::assert_that(TRUE)
} else {
  print(str_c(
    "Your df_q4 does not include St. Croix, US Virgin Islands,",
    "which is in df_covid. You used the incorrect join type.",
    sep = " "
  ))
  assertthat::assert_that(FALSE)
}
```

    ## [1] TRUE

``` r
print("Very good!")
```

    ## [1] "Very good!"

For convenience, I down-select some columns and produce more convenient
column names.

``` r
## NOTE: No need to change; run this to produce a more convenient tibble
df_data <-
  df_q4 %>%
  select(
    date,
    county,
    state,
    fips,
    cases,
    deaths,
    population = `Estimate!!Total`
  )
```

# Analyze

<!-- -------------------------------------------------- -->

Now that we’ve done the hard work of loading and wrangling the data, we
can finally start our analysis. Our first step will be to produce county
population-normalized cases and death counts. Then we will explore the
data.

## Normalize

<!-- ------------------------- -->

### **q5** Use the `population` estimates in `df_data` to normalize `cases` and `deaths` to produce per 100,000 counts \[3\]. Store these values in the columns `cases_per100k` and `deaths_per100k`.

``` r
## TASK: Normalize cases and deaths
df_normalized <-
  df_data %>%
  mutate( 
    cases_per100k  = cases / population * 100000,
    deaths_per100k = deaths / population * 100000 )
```

You may use the following test to check your work.

``` r
## NOTE: No need to change this
## Check known county data
if (any(df_normalized %>% pull(date) %>% str_detect(., "2020-01-21"))) {
  assertthat::assert_that(TRUE)
} else {
  print(str_c(
    "Date 2020-01-21 not found; did you download the historical data (correct),",
    "or just the most recent data (incorrect)?",
    sep = " "
  ))
  assertthat::assert_that(FALSE)
}
```

    ## [1] TRUE

``` r
if (any(df_normalized %>% pull(date) %>% str_detect(., "2022-05-13"))) {
  assertthat::assert_that(TRUE)
} else {
  print(str_c(
    "Date 2022-05-13 not found; did you download the historical data (correct),",
    "or a single year's data (incorrect)?",
    sep = " "
  ))
  assertthat::assert_that(FALSE)
}
```

    ## [1] TRUE

``` r
## Check datatypes
assertthat::assert_that(is.numeric(df_normalized$cases))
```

    ## [1] TRUE

``` r
assertthat::assert_that(is.numeric(df_normalized$deaths))
```

    ## [1] TRUE

``` r
assertthat::assert_that(is.numeric(df_normalized$population))
```

    ## [1] TRUE

``` r
assertthat::assert_that(is.numeric(df_normalized$cases_per100k))
```

    ## [1] TRUE

``` r
assertthat::assert_that(is.numeric(df_normalized$deaths_per100k))
```

    ## [1] TRUE

``` r
## Check that normalization is correct
assertthat::assert_that(
              abs(df_normalized %>%
               filter(
                 str_detect(county, "Snohomish"),
                 date == "2020-01-21"
               ) %>%
              pull(cases_per100k) - 0.127) < 1e-3
            )
```

    ## [1] TRUE

``` r
assertthat::assert_that(
              abs(df_normalized %>%
               filter(
                 str_detect(county, "Snohomish"),
                 date == "2020-01-21"
               ) %>%
              pull(deaths_per100k) - 0) < 1e-3
            )
```

    ## [1] TRUE

``` r
print("Excellent!")
```

    ## [1] "Excellent!"

## Guided EDA

<!-- ------------------------- -->

Before turning you loose, let’s complete a couple guided EDA tasks.

### **q6** Compute some summaries

Compute the mean and standard deviation for `cases_per100k` and
`deaths_per100k`. *Make sure to carefully choose **which rows** to
include in your summaries,* and justify why!

``` r
## TASK: Compute mean and sd for cases_per100k and deaths_per100k

dfs <- 
  df_normalized %>%
  filter(date == "2022-05-13") %>%
  summarize(
    casemean = mean(cases_per100k, na.rm = TRUE),
    casesd = sd(cases_per100k, na.rm = TRUE),
    deathmean = mean(deaths_per100k, na.rm = TRUE),
    deathsd = sd(deaths_per100k, na.rm = TRUE)
  )
  
dfs
```

    ## # A tibble: 1 × 4
    ##   casemean casesd deathmean deathsd
    ##      <dbl>  <dbl>     <dbl>   <dbl>
    ## 1   24774.  6233.      375.    160.

- Which rows did you pick?
  - I pick the lastest date with no NAs number record for cases and
    deaths.
- Why?
  - I chose the row because I want all the data come from the same date
    and all valid for a consistent comparison of the distribution of
    cases and deaths. The most recent date recorded have highest number
    of cases, which help analyze the impact of the COVID-19 with the
    number of cases and deaths during the data collection period.

### **q7** Find and compare the top 10

Find the top 10 counties in terms of `cases_per100k`, and the top 10 in
terms of `deaths_per100k`. Report the population of each county along
with the per-100,000 counts. Compare the counts against the mean values
you found in q6. Note any observations.

``` r
## TASK: Find the top 10 max cases_per100k counties; report populations as well
df_normalized %>%
  filter(date == "2022-5-13") %>%
  slice_max(cases_per100k, n = 10) %>%
  select(c(date, county, state, population, cases_per100k))
```

    ## # A tibble: 10 × 5
    ##    date       county                   state        population cases_per100k
    ##    <date>     <chr>                    <chr>             <dbl>         <dbl>
    ##  1 2022-05-13 Loving                   Texas               102       192157.
    ##  2 2022-05-13 Chattahoochee            Georgia           10767        69527.
    ##  3 2022-05-13 Nome Census Area         Alaska             9925        62922.
    ##  4 2022-05-13 Northwest Arctic Borough Alaska             7734        62542.
    ##  5 2022-05-13 Crowley                  Colorado           5630        59449.
    ##  6 2022-05-13 Bethel Census Area       Alaska            18040        57439.
    ##  7 2022-05-13 Dewey                    South Dakota       5779        54317.
    ##  8 2022-05-13 Dimmit                   Texas             10663        54019.
    ##  9 2022-05-13 Jim Hogg                 Texas              5282        50133.
    ## 10 2022-05-13 Kusilvak Census Area     Alaska             8198        49817.

``` r
Maxcase <- df_normalized %>%
  group_by(county) %>%
  summarise(
    max= max(cases_per100k, na.rm = TRUE),
    population = max(population, na.rm = TRUE),
  ) %>%
  arrange(desc(max))%>%
  slice_head(n = 10)
```

    ## Warning: There were 24 warnings in `summarise()`.
    ## The first warning was:
    ## ℹ In argument: `max = max(cases_per100k, na.rm = TRUE)`.
    ## ℹ In group 214: `county = "Bristol Bay plus Lake and Peninsula"`.
    ## Caused by warning in `max()`:
    ## ! no non-missing arguments to max; returning -Inf
    ## ℹ Run `dplyr::last_dplyr_warnings()` to see the 23 remaining warnings.

``` r
 Maxcase 
```

    ## # A tibble: 10 × 3
    ##    county                       max population
    ##    <chr>                      <dbl>      <dbl>
    ##  1 Loving                   192157.        102
    ##  2 Chattahoochee             69527.      10767
    ##  3 Nome Census Area          62922.       9925
    ##  4 Northwest Arctic Borough  62542.       7734
    ##  5 Crowley                   59449.       5630
    ##  6 Bethel Census Area        57439.      18040
    ##  7 Dewey                     54317.       5779
    ##  8 Dimmit                    54019.      10663
    ##  9 Jim Hogg                  50133.       5282
    ## 10 Kusilvak Census Area      49817.       8198

``` r
## TASK: Find the top 10 deaths_per100k counties; report populations as well
df_normalized %>%
  filter(date == "2022-5-13") %>%
  slice_max(deaths_per100k, n = 10) %>%
  select(c(date, county, state, population, deaths_per100k))
```

    ## # A tibble: 10 × 5
    ##    date       county            state        population deaths_per100k
    ##    <date>     <chr>             <chr>             <dbl>          <dbl>
    ##  1 2022-05-13 McMullen          Texas               662          1360.
    ##  2 2022-05-13 Galax city        Virginia           6638          1175.
    ##  3 2022-05-13 Motley            Texas              1156          1125.
    ##  4 2022-05-13 Hancock           Georgia            8535          1054.
    ##  5 2022-05-13 Emporia city      Virginia           5381          1022.
    ##  6 2022-05-13 Towns             Georgia           11417          1016.
    ##  7 2022-05-13 Jerauld           South Dakota       2029           986.
    ##  8 2022-05-13 Loving            Texas               102           980.
    ##  9 2022-05-13 Robertson         Kentucky           2143           980.
    ## 10 2022-05-13 Martinsville city Virginia          13101           946.

``` r
Maxdeath <- df_normalized %>%
  group_by(county) %>%
  summarise(
    max= max(deaths_per100k, na.rm = TRUE),
    population = max(population, na.rm = TRUE),
  ) %>%
  arrange(desc(max))%>%
  slice_head(n = 10)
```

    ## Warning: There were 100 warnings in `summarise()`.
    ## The first warning was:
    ## ℹ In argument: `max = max(deaths_per100k, na.rm = TRUE)`.
    ## ℹ In group 8: `county = "Adjuntas"`.
    ## Caused by warning in `max()`:
    ## ! no non-missing arguments to max; returning -Inf
    ## ℹ Run `dplyr::last_dplyr_warnings()` to see the 99 remaining warnings.

``` r
 Maxdeath 
```

    ## # A tibble: 10 × 3
    ##    county              max population
    ##    <chr>             <dbl>      <dbl>
    ##  1 McMullen          1360.        662
    ##  2 Galax city        1175.       6638
    ##  3 Motley            1125.       1156
    ##  4 Hancock           1054.      75690
    ##  5 Emporia city      1022.       5381
    ##  6 Towns             1016.      11417
    ##  7 Jerauld            986.       2029
    ##  8 Loving             980.        102
    ##  9 Robertson          980.      69344
    ## 10 Martinsville city  946.      13101

casemean casesd deathmean deathsd 24773.98 6232.789 375.1242 159.7369

**Observations**:

- Most of the Top 10 cases_per100k and deaths_per100k counties have
  relatively small populations. Most of the counties in both rank have
  the population under 10k. Hancock County has a population of 75,690,
  which is the county have largest population in the ranking. However,
  it is still below the median population (101,332) for the counties in
  the dataset.

- The values of Top 10 cases_per100k measure on the same date, which is
  the last date of the dataset show the rate drop significantly from
  192156.86 of Loving county, Texas to 69527.26 of Chattahoochee county,
  Georgia. The population also change significantly, it increase from
  102 of loving county, Texas to 10767 of Chattahoochee county, Georgia.
  The rates then decrease by several thousand across the remaining
  counties in the top 10. This suggests that Loving county, Texas’s case
  value are unusually high compared with the overall data again.
  Similarly, the Top 2 of deaths_per100k ranking show a noticeable drop
  from 1359 to 1175 compare with the following counties’ value and
  population increase from 662 to 6638.

- When did these “largest values” occur?

  - The largest values of cases_per100k occur in the latest day, which
    is May 13 2022. However the largest values of deaths_per100k occur
    earlier in February 2022.

## Self-directed EDA

<!-- ------------------------- -->

### **q8** Drive your own ship: You’ve just put together a very rich dataset; you now get to explore! Pick your own direction and generate at least one punchline figure to document an interesting finding. I give a couple tips & ideas below:

Question : - Between 2020 and 2022, how did COVID-19 case trends vary
across U.S. states with with the largest and smallest populations?

``` r
toppop <- 
  df_normalized %>%
  group_by(state) %>%
  summarise(
    population = mean(population, na.rm = TRUE)
    ) %>%
  arrange(desc(population)) %>%
  head(3) %>%
  pull(state)
toppop
```

    ## [1] "California"           "District of Columbia" "Massachusetts"

``` r
lowpop <- 
  df_normalized %>%
  group_by(state) %>%
  summarise(
    population = mean(population, na.rm = TRUE)
    ) %>%
  arrange(population) %>%
  head(3) %>%
  pull(state)
lowpop
```

    ## [1] "South Dakota" "North Dakota" "Montana"

``` r
# Plot COVID-19 case rates over time for these 10 states
df_normalized %>%
  filter(state %in% c(toppop, lowpop)) %>%
  group_by(state, date) %>%
  summarise(
     cmean = mean(cases_per100k, na.rm = TRUE),
    .groups = "drop"
  ) %>%
  ggplot(aes(x = date, y = cmean, color = state)) +
  geom_line() +
  labs(
    title = "COVID-19 Case Rates of top 3 popluation states and lowest popluation states",
    x = "Date",
    y = "Cases per 100,000 people"
  )
```

![](c06-covid19-assignment_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

``` r
df_normalized %>%
  filter(state %in% c(toppop, lowpop)) %>%
  group_by(state) %>%
  summarise(
    avg_cases = mean(cases_per100k, na.rm = TRUE)
  ) %>%
  ggplot(aes(x = reorder(state, avg_cases),
             y = avg_cases)) +
  geom_col() +
  coord_flip()
```

![](c06-covid19-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

The chart shows that the states with the highest peaks in the pandemic
were North Dakota and South Dakota, followed by Montana. All three of
the states have relatively small populations. The outbreaks in these
states began later but grew more rapidly later. States with larger
populations, such as the District of Columbia and Massachusetts, saw
outbreaks begin earlier but grow more slowly. However, the number of
confirmed cases in each state began to rise sharply in November 2020 ,
the rate of increase slowed after January 2021. The next sharp increase
occurred after January 2022, but stabilized very soon again. The second
chart show there are more avg_cases for low population states. All 3
states are over 10k and north and south dakota is over 12k. For the
states who have larger population, the ave case stay around 8000. \###
Ideas <!-- ------------------------- -->

- Look for outliers.
- Try web searching for news stories in some of the outlier counties.
- Investigate relationships between county population and counts.
- Do a deep-dive on counties that are important to you (e.g. where you
  or your family live).
- Fix the *geographic exceptions* noted below to study New York City.
- Your own idea!

**DO YOUR OWN ANALYSIS HERE**

### Aside: Some visualization tricks

<!-- ------------------------- -->

These data get a little busy, so it’s helpful to know a few `ggplot`
tricks to help with the visualization. Here’s an example focused on
Massachusetts.

``` r
## NOTE: No need to change this; just an example
df_normalized %>%
  filter(
    state == "Massachusetts", # Focus on Mass only
    !is.na(fips), # fct_reorder2 can choke with missing data
  ) %>%

  ggplot(
    aes(date, cases_per100k, color = fct_reorder2(county, date, cases_per100k))
  ) +
  geom_line() +
 # scale_y_log10(labels = scales::label_number_si()) +
  scale_color_discrete(name = "County") +
  theme_minimal() +
  labs(
    x = "Date",
    y = "Cases (per 100,000 persons)"
  )
```

![](c06-covid19-assignment_files/figure-gfm/ma-example-1.png)<!-- -->

*Tricks*:

- I use `fct_reorder2` to *re-order* the color labels such that the
  color in the legend on the right is ordered the same as the vertical
  order of rightmost points on the curves. This makes it easier to
  reference the legend.
- I manually set the `name` of the color scale in order to avoid
  reporting the `fct_reorder2` call.
- I use `scales::label_number_si` to make the vertical labels more
  readable.
- I use `theme_minimal()` to clean up the theme a bit.
- I use `labs()` to give manual labels.

### Geographic exceptions

<!-- ------------------------- -->

The NYT repo documents some [geographic
exceptions](https://github.com/nytimes/covid-19-data#geographic-exceptions);
the data for New York, Kings, Queens, Bronx and Richmond counties are
consolidated under “New York City” *without* a fips code. Thus the
normalized counts in `df_normalized` are `NA`. To fix this, you would
need to merge the population data from the New York City counties, and
manually normalize the data.

# Notes

<!-- -------------------------------------------------- -->

\[1\] The census used to have many, many questions, but the ACS was
created in 2010 to remove some questions and shorten the census. You can
learn more in [this wonderful visual
history](https://pudding.cool/2020/03/census-history/) of the census.

\[2\] FIPS stands for [Federal Information Processing
Standards](https://en.wikipedia.org/wiki/Federal_Information_Processing_Standards);
these are computer standards issued by NIST for things such as
government data.

\[3\] Demographers often report statistics not in percentages (per 100
people), but rather in per 100,000 persons. This is [not always the
case](https://stats.stackexchange.com/questions/12810/why-do-demographers-give-rates-per-100-000-people)
though!
