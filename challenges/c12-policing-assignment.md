Massachusetts Highway Stops
================
Kaman Chen
2026-12-3

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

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

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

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

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "./data/yg821jf8611_ma_statewide_2020_04_01.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data %>%
  glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
df_data %>%
  summary()
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

**Observations**:

- From January 1, 2007, to December 31, 2015, Massachusetts had a total
  of 3,416,238 vehicular records covering 14 counties and 350 towns or
  cities. There are 6,666 records had unknown locations.
- This dataset includes information on each individual’s age, gender,
  and race; the vehicle type, state of registration, and reason for the
  record, as well as details on searches, contraband, and the outcome.
- Most of the column contain NAs value.
- The age range of those record start from 10 to 94.

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
df_data %>%
  pull(subject_race) %>%
  levels()
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

``` r
df_data %>%
  pull(raw_Race) %>%
  as.factor() %>%
  levels()
```

    ## [1] "A"                                            
    ## [2] "American Indian or Alaskan Native"            
    ## [3] "Asian or Pacific Islander"                    
    ## [4] "Black"                                        
    ## [5] "Hispanic"                                     
    ## [6] "Middle Eastern or East Indian (South Asian)"  
    ## [7] "None - for no operator present citations only"
    ## [8] "White"

**Observations**:

- What are the unique values for `subject_race`? other and unknown
- What are the unique values for `raw_Race`? A,American Indian or
  Alaskan Native, Middle Eastern or East Indian (South Asian) and None -
  for no operator present citations only
- What is the overlap between the two sets? black, hispanic, and white
- What is the difference between the two sets? raw_Race is more specify
  on the race, it included the category of native american and south
  asian. \### **q4** Check whether `subject_race` and `raw_Race` match
  for a large fraction of cases. Which of the two hypotheses above is
  most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
df_data %>% 
  count(raw_Race)
```

    ## # A tibble: 9 × 2
    ##   raw_Race                                            n
    ##   <chr>                                           <int>
    ## 1 A                                                   2
    ## 2 American Indian or Alaskan Native               11006
    ## 3 Asian or Pacific Islander                      102292
    ## 4 Black                                          351610
    ## 5 Hispanic                                       338317
    ## 6 Middle Eastern or East Indian (South Asian)     64550
    ## 7 None - for no operator present citations only   17017
    ## 8 White                                         2529780
    ## 9 <NA>                                             1664

``` r
df_data %>% 
  count(subject_race)
```

    ## # A tibble: 7 × 2
    ##   subject_race                 n
    ##   <fct>                    <int>
    ## 1 asian/pacific islander  166842
    ## 2 black                   351610
    ## 3 hispanic                338317
    ## 4 white                  2529780
    ## 5 other                    11008
    ## 6 unknown                  17017
    ## 7 <NA>                      1664

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- `race_Raw` could be an unprocessed version of `subject_race` is most
  plausible because they get the same counts on Black, White, Hispanic
  and NAs values, which are the overlap categories.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_age)) %>%
  group_by(subject_age) %>%
    summarise(age = mean(arrest_made == TRUE) *100) %>%
  ggplot(aes(x = subject_age, y = age, fill = age)) +
  geom_col() +
  geom_text(
    aes(label = ifelse(age >= 3, paste0(round(age, 2), "%"), "")),
    vjust = 1.5,
    size = 5
  ) +
  labs(
    x = "race",
    y = "Arrest rate in %"
  )
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
table <- df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_age)) %>%
  group_by(subject_age) %>%
    summarise(age = mean(arrest_made == TRUE) *100)
table
```

    ## # A tibble: 85 × 2
    ##    subject_age   age
    ##          <int> <dbl>
    ##  1          10 0.251
    ##  2          11 0.252
    ##  3          12 1.15 
    ##  4          13 2.91 
    ##  5          14 4.90 
    ##  6          15 9.28 
    ##  7          16 5.12 
    ##  8          17 1.93 
    ##  9          18 1.92 
    ## 10          19 2.01 
    ## # ℹ 75 more rows

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_sex)) %>%
  group_by(subject_sex) %>%
  summarise(sex = mean(arrest_made == TRUE) *100) %>%
  ggplot(aes(subject_sex, sex)) +
  geom_col() +
  geom_text(
    aes(label = paste0(round(sex, 2), "%")),
   vjust = 1.5,
    size = 5, 
   color = 'white'
  ) +
  labs(
    x = "sex",
    y = "Arrest rate in %"
  )
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

``` r
df_data %>%
  filter(!is.na(arrest_made), subject_race != 'unknown') %>%
  group_by(subject_race) %>%
  summarise(race = mean(arrest_made == TRUE) *100) %>%
  ggplot(aes(subject_race, race)) +
  geom_col() +
  geom_text(
    aes(label = paste0(round(race, 2), "%")),
   vjust = 1.5,
    size = 5, 
   color = 'white'
  ) +
  labs(
    x = "race",
    y = "Arrest rate in %"
  )
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - The arrest_rate tend to be higher for younger age and decrease as
    age number increase.
  - The max arrest_rate is 9.28% at age 15.
  - The arrest_rate start a very low at age 10. It began to rise rapidly
    starting at age 13. After reaching max at age 15, it declined
    rapidly until ages 17 and 18. Then it start rose again gradually
    until reaching max at age 28. It continued to decline gradually
    after age 28.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - The male arrest_rate is higher then female.
- How does `arrest_rate` tend to vary with `subject_race`?
  - Hispanic group have the highest arrest_rate, follow by black and
    other race group. Asian/pacific islander have the lowest
    arrest_rate.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - Black
- Which `subject_race` levels have terms in the model?
  - White and Hispanic

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race
fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      mutate(
        subject_race = fct_relevel(subject_race, "white")
        ) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - The Hispanic group have the highest probability of being arrested,
    Black group have lower and the White group have the lowest
    probability of being arrested.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - Hispanic group might have higher contraband found rate.
  - Race may be a impact factor in the police’s decision whether to make
    an arrest.
  - Some town/city in Massachusetts may have very strict traffic. The
    police in that town have a high arrest rate.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - The reason of stopping, contraband of alcohol, drug, weapon and
    other, and the county of record.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           0.103    0.00807      12.8  3.19e- 37
    ## 2 subject_age           0.00495  0.000188     26.3  1.38e-151
    ## 3 subject_racehispanic  0.0582   0.00673       8.65 5.40e- 18
    ## 4 subject_racewhite     0.0106   0.00567       1.87 6.13e-  2
    ## 5 subject_sexfemale    -0.0625   0.00526     -11.9  1.50e- 32
    ## 6 contraband_foundTRUE  0.131    0.00405      32.3  3.20e-226

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - The estimate value get closer to 0. Hispanic drop from 0.51 to 0.058
    and white increase from -0.38 to 0.01. Both Hispanic and White have
    higher estimate than black with contraband_found added, which mean
    the contraband_found is one of the factor that affect the
    arrest_rate between races.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - It tell us the contraband is being found in a record or not and
    might be the reason of arrest. However, it didn’t tell us whether
    race is a factor affecting arrest or body searches.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

**Observations**:

``` r
fit_q9 <-
  glm(
    glm(
    formula = arrest_made ~ county_name,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )
  ) 

fit_q9 %>% tidy()
```

    ## # A tibble: 14 × 5
    ##    term                         estimate std.error statistic   p.value
    ##    <chr>                           <dbl>     <dbl>     <dbl>     <dbl>
    ##  1 (Intercept)                  0.0235    0.000528    44.5   0        
    ##  2 county_nameBerkshire County -0.00721   0.000704   -10.2   1.28e- 24
    ##  3 county_nameBristol County    0.0271    0.000652    41.6   0        
    ##  4 county_nameDukes County      0.00149   0.00247      0.603 5.46e-  1
    ##  5 county_nameEssex County      0.0208    0.000622    33.5   6.84e-246
    ##  6 county_nameFranklin County  -0.00851   0.000744   -11.4   3.07e- 30
    ##  7 county_nameHampden County    0.00739   0.000595    12.4   1.88e- 35
    ##  8 county_nameHampshire County -0.00775   0.000776    -9.98  1.87e- 23
    ##  9 county_nameMiddlesex County  0.00335   0.000579     5.80  6.78e-  9
    ## 10 county_nameNantucket County  0.0243    0.00223     10.9   1.27e- 27
    ## 11 county_nameNorfolk County   -0.000660  0.000620    -1.07  2.87e-  1
    ## 12 county_namePlymouth County   0.00602   0.000666     9.04  1.61e- 19
    ## 13 county_nameSuffolk County   -0.00289   0.000577    -5.02  5.21e-  7
    ## 14 county_nameWorcester County  0.00260   0.000567     4.58  4.71e-  6

``` r
fit_q10 <-
  glm(
    glm(
    formula = arrest_made ~ subject_race + county_name,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )
  ) 

fit_q10 %>% tidy()
```

    ## # A tibble: 16 × 5
    ##    term                         estimate std.error statistic   p.value
    ##    <chr>                           <dbl>     <dbl>     <dbl>     <dbl>
    ##  1 (Intercept)                  0.0353    0.000596    59.3   0        
    ##  2 subject_racehispanic         0.0231    0.000396    58.3   0        
    ##  3 subject_racewhite           -0.0136    0.000297   -45.7   0        
    ##  4 county_nameBerkshire County -0.00725   0.000702   -10.3   5.20e- 25
    ##  5 county_nameBristol County    0.0240    0.000651    36.9   1.36e-298
    ##  6 county_nameDukes County      0.00156   0.00246      0.632 5.27e-  1
    ##  7 county_nameEssex County      0.0165    0.000621    26.6   2.54e-156
    ##  8 county_nameFranklin County  -0.00881   0.000743   -11.9   1.83e- 32
    ##  9 county_nameHampden County    0.000953  0.000595     1.60  1.09e-  1
    ## 10 county_nameHampshire County -0.00894   0.000774   -11.5   8.13e- 31
    ## 11 county_nameMiddlesex County  0.000110  0.000578     0.191 8.48e-  1
    ## 12 county_nameNantucket County  0.0200    0.00222      8.98  2.61e- 19
    ## 13 county_nameNorfolk County   -0.00468   0.000620    -7.55  4.42e- 14
    ## 14 county_namePlymouth County   0.00402   0.000664     6.05  1.45e-  9
    ## 15 county_nameSuffolk County   -0.00803   0.000577   -13.9   6.04e- 44
    ## 16 county_nameWorcester County -0.000768  0.000566    -1.36  1.75e-  1

- Document your question and findings Question: How is the arrest_rate
  change by county? What about with subject_race?

- The result tell us that some of the town like Bristol County,
  Nantucket County and Essex County have higher arrest rate, and
  Counties like Berkshire, Franklin and Hampshire have very low arrest
  rate.

- The Dukes and Norfolk are not statistically significant

- With subject_race in the model, Most of the counties estimate
  decrease. So The counties arrest rate did impact by race.

- Dukes, Norfolk, Worcester and Hampshire are not statistically
  significant with subject_race within the model.
  <!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
