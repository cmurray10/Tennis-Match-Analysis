# How do Court Surfaces Affect Tennis Matches


## Introduction

As a big tennis fan, I have always been interested in the effects of the
different court types on matches. The tennis world always argues over
who is the best on each surface and I find it interesting how each
surface can almost be its own seperate sport. I decided to dive into how
each court affects matches by looking at their relationships to upsets
as well as their relationship to match duration.

Research Questions: - Does surface type affect the likelihood of an
upset? - How does surface type affect the duration of matches? - How
does player rank difference affect the duration of matches? - How does
player age difference affect the duration of matches? - How do the
different tournament levels affect the likelihood of an upset?

## Data

``` python
import pandas as pd
import plotly.express as px
import statsmodels.api as sm
from plotnine import *
```

``` python
tennis = pd.read_csv("C:/Users/colin/Downloads/atp_matches_2024.csv")
```

After uploading the data I decided to take a look at the different
columns using describe. The columns of interest for me are surface,
tourney_level, winner_rank, loser_rank, winner_age, and loser_age. The
different surface types are grass, clay, or hard. For the tournament
levels, M is Masters 1000 which consists of 9 different tournaments
where the winner receives 1000 ranking points. G is for Grand Slams
which include the Australian Open, French Open (commonly referred to as
Roland Garros), Wimbledon, and the US Open. D is the Davis Cup which is
essentially the World Cup of tennis. F refers to tour finals. O refers
to other events, which for this specific year is the Paris Olympics.
Finally, A refers to other ATP events.

``` python
tennis.describe(include='all')
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | tourney_id | tourney_name | surface | draw_size | tourney_level | tourney_date | match_num | winner_id | winner_seed | winner_entry | ... | l_1stIn | l_1stWon | l_2ndWon | l_SvGms | l_bpSaved | l_bpFaced | winner_rank | winner_rank_points | loser_rank | loser_rank_points |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| count | 3076 | 3076 | 3076 | 3076.000000 | 3076 | 3.076000e+03 | 3076.000000 | 3076.00000 | 1294.000000 | 477 | ... | 3016.000000 | 3016.000000 | 3016.000000 | 3015.000000 | 3016.000000 | 3016.000000 | 3059.000000 | 3059.000000 | 3036.000000 | 3036.000000 |
| unique | 160 | 160 | 3 | NaN | 6 | NaN | NaN | NaN | NaN | 10 | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| top | 2024-580 | Australian Open | Hard | NaN | A | NaN | NaN | NaN | NaN | Q | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| freq | 127 | 127 | 1769 | NaN | 1519 | NaN | NaN | NaN | NaN | 236 | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| mean | NaN | NaN | NaN | 62.909623 | NaN | 2.024057e+07 | 253.215865 | 156539.21684 | 8.112828 | NaN | ... | 50.416446 | 34.012268 | 14.492042 | 12.362189 | 4.728117 | 8.300729 | 80.115724 | 1931.958483 | 109.737813 | 1197.309289 |
| std | NaN | NaN | NaN | 45.207737 | NaN | 3.056902e+02 | 100.295577 | 44881.60462 | 7.351917 | NaN | ... | 18.937630 | 14.175500 | 6.945412 | 4.119986 | 3.297673 | 4.162465 | 137.350934 | 2162.141004 | 170.333317 | 1297.308468 |
| min | NaN | NaN | NaN | 2.000000 | NaN | 2.024010e+07 | 1.000000 | 100644.00000 | 1.000000 | NaN | ... | 2.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 1.000000 | 2.000000 | 1.000000 | 1.000000 |
| 25% | NaN | NaN | NaN | 32.000000 | NaN | 2.024030e+07 | 218.750000 | 111442.00000 | 3.000000 | NaN | ... | 37.000000 | 24.000000 | 10.000000 | 9.000000 | 2.000000 | 5.000000 | 17.000000 | 688.000000 | 34.000000 | 555.000000 |
| 50% | NaN | NaN | NaN | 32.000000 | NaN | 2.024053e+07 | 280.000000 | 133954.00000 | 6.000000 | NaN | ... | 47.000000 | 32.000000 | 13.000000 | 11.000000 | 4.000000 | 8.000000 | 45.000000 | 1066.000000 | 64.000000 | 830.000000 |
| 75% | NaN | NaN | NaN | 128.000000 | NaN | 2.024083e+07 | 297.000000 | 207213.00000 | 11.000000 | NaN | ... | 61.000000 | 42.000000 | 18.000000 | 15.000000 | 7.000000 | 11.000000 | 85.000000 | 2270.000000 | 109.250000 | 1293.500000 |
| max | NaN | NaN | NaN | 128.000000 | NaN | 2.024122e+07 | 401.000000 | 212721.00000 | 32.000000 | NaN | ... | 138.000000 | 99.000000 | 52.000000 | 29.000000 | 21.000000 | 27.000000 | 1643.000000 | 11830.000000 | 2102.000000 | 11245.000000 |

<p>11 rows × 49 columns</p>
</div>

## Methods

The first question I wanted tackle was whether the surface types can
contribute to a higher likelihood of upsets. I first created a copy of
the dataframe called tennis_ranked where I dropped rows where
winnner_rank or loser_rank were missing. I decided to make a copy of it
rather than dropping them from the original dataframe because I was
assuming that the missing values could simply just be unranked players
so I didn’t want to completely disregard those matches in future
modeling.

``` python
tennis_ranked = tennis.dropna(subset=['winner_rank', 'loser_rank'])
tennis_ranked['Upset'] = (tennis_ranked['winner_rank'] > tennis_ranked['loser_rank']).astype(int)
```

I also wanted to look at the overall upset percentage within the
dataframe to get a sense of how many upsets were actually occuring.

``` python
upset_perc = tennis_ranked['Upset'].mean()*100
print(upset_perc)
```

    36.13861386138614

I then decided to then visualize the upsets vs. non-upsets. As expected
there is a fair share of upsets but there are far more non-upsets.

``` python
(ggplot(tennis_ranked, aes(x='factor(Upset)'))
+geom_bar(fill='blue')
+labs(
    title = 'Upsets vs Non-Upsets',
    x = 'Match Result',
    y = 'Number of Matches'
)
+scale_x_discrete(labels=['No Upset', 'Upset'])
+ theme_minimal()
)
```

<img src="readme_files/figure-commonmark/cell-7-output-1.png"
width="336" height="240" />

After seeing the distribution of upsets vs. non-upsets, I wanted to take
a deeper dive into the relationship through a logistic regression.

``` python
model1 = sm.formula.logit('Upset~C(surface)', data=tennis_ranked)
fitted_model1 = model1.fit()
fitted_model1.summary()
```

    Optimization terminated successfully.
             Current function value: 0.654130
             Iterations 4

Next I wanted to start taking a look at the different factors affecting
match duration. The first step was to subset the data to only include
matches that were best of 3 as the dataset including both best of 3 and
best of 5 matches and obviously best of 5 matches take longer than best
of 3. I could’ve left them in but I didn’t want any potential bias if
some court types tend to have more best of 5 matches than others.

``` python
best_of_3 = tennis[tennis['best_of'] == 3]
```

I also had to drop any rows that were missing values in the minute
column and then I wanted to group by surface and then calculate the mean
duration.

``` python
best_of_3= best_of_3.dropna(subset=['minutes'])
duration = best_of_3.groupby('surface')['minutes'].mean()
```

I wanted to plot the mean duration for each surface type using a bar
chart to get a better feel for the differences before attempting to
model it.

``` python
(ggplot(
    duration.reset_index(), aes(x='surface', y='minutes')
)
+geom_col(fill='orange')
+labs(title= 'Average Duration Per Court Surface',
x = 'Court Surface',
y = 'Duration (Minutes)'
)
+theme_minimal()
)
```

<img src="readme_files/figure-commonmark/cell-11-output-1.png"
width="336" height="240" />

I opted to use a linear regression to see the relationship between
duration and surface type.

``` python
model2 = sm.formula.ols('minutes~C(surface)', data=best_of_3)
fitted_model2 = model2.fit()
fitted_model2.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | minutes          | R-squared:          | 0.011     |
| Model:            | OLS              | Adj. R-squared:     | 0.011     |
| Method:           | Least Squares    | F-statistic:        | 14.07     |
| Date:             | Fri, 04 Dec 2026 | Prob (F-statistic): | 8.39e-07  |
| Time:             | 14:23:13         | Log-Likelihood:     | -12064.   |
| No. Observations: | 2444             | AIC:                | 2.413e+04 |
| Df Residuals:     | 2441             | BIC:                | 2.415e+04 |
| Df Model:         | 2                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|                       |          |         |        |          |         |         |
|-----------------------|----------|---------|--------|----------|---------|---------|
|                       | coef     | std err | t      | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept             | 112.4392 | 1.206   | 93.197 | 0.000    | 110.073 | 114.805 |
| C(surface)\[T.Grass\] | -10.4592 | 2.672   | -3.914 | 0.000    | -15.699 | -5.220  |
| C(surface)\[T.Hard\]  | -7.1145  | 1.494   | -4.761 | 0.000    | -10.045 | -4.184  |

|                |        |                   |          |
|----------------|--------|-------------------|----------|
| Omnibus:       | 78.425 | Durbin-Watson:    | 1.951    |
| Prob(Omnibus): | 0.000  | Jarque-Bera (JB): | 86.754   |
| Skew:          | 0.426  | Prob(JB):         | 1.45e-19 |
| Kurtosis:      | 3.353  | Cond. No.         | 4.98     |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

Next, I wanted to look into the relationship between difference in
rankings and match duration. I created a new column called
rank_difference where I subtracted the winner rank from the loser rank
and took the absolute values.

``` python
best_of_3['rank_difference'] = abs(best_of_3['winner_rank'] - best_of_3['loser_rank'])
```

I then used another linear regression model to look at the relationship
further.

``` python
model3 = sm.formula.ols('minutes~rank_difference', data=best_of_3)
fitted_model3 = model3.fit()
fitted_model3.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | minutes          | R-squared:          | 0.005     |
| Model:            | OLS              | Adj. R-squared:     | 0.005     |
| Method:           | Least Squares    | F-statistic:        | 12.77     |
| Date:             | Fri, 04 Dec 2026 | Prob (F-statistic): | 0.000360  |
| Time:             | 14:23:13         | Log-Likelihood:     | -11873.   |
| No. Observations: | 2404             | AIC:                | 2.375e+04 |
| Df Residuals:     | 2402             | BIC:                | 2.376e+04 |
| Df Model:         | 1                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|                 |          |         |         |          |         |         |
|-----------------|----------|---------|---------|----------|---------|---------|
|                 | coef     | std err | t       | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept       | 108.9544 | 0.797   | 136.683 | 0.000    | 107.391 | 110.518 |
| rank_difference | -0.0167  | 0.005   | -3.573  | 0.000    | -0.026  | -0.008  |

|                |        |                   |          |
|----------------|--------|-------------------|----------|
| Omnibus:       | 87.502 | Durbin-Watson:    | 1.925    |
| Prob(Omnibus): | 0.000  | Jarque-Bera (JB): | 98.657   |
| Skew:          | 0.452  | Prob(JB):         | 3.77e-22 |
| Kurtosis:      | 3.410  | Cond. No.         | 197\.    |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

After seeing the results of the rank difference and surface models, I
wanted to investigate to see if the relationship between age difference
and match duration changes based on surface type.

``` python
model4 = sm.formula.ols('minutes~rank_difference*C(surface)', data=best_of_3)
fitted_model4 = model4.fit()
fitted_model4.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | minutes          | R-squared:          | 0.017     |
| Model:            | OLS              | Adj. R-squared:     | 0.014     |
| Method:           | Least Squares    | F-statistic:        | 8.068     |
| Date:             | Fri, 04 Dec 2026 | Prob (F-statistic): | 1.47e-07  |
| Time:             | 14:23:13         | Log-Likelihood:     | -11859.   |
| No. Observations: | 2404             | AIC:                | 2.373e+04 |
| Df Residuals:     | 2398             | BIC:                | 2.377e+04 |
| Df Model:         | 5                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|  |  |  |  |  |  |  |
|----|----|----|----|----|----|----|
|  | coef | std err | t | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept | 114.1435 | 1.470 | 77.657 | 0.000 | 111.261 | 117.026 |
| C(surface)\[T.Grass\] | -11.9773 | 3.090 | -3.876 | 0.000 | -18.037 | -5.918 |
| C(surface)\[T.Hard\] | -7.0435 | 1.787 | -3.942 | 0.000 | -10.547 | -3.540 |
| rank_difference | -0.0205 | 0.011 | -1.931 | 0.054 | -0.041 | 0.000 |
| rank_difference:C(surface)\[T.Grass\] | 0.0226 | 0.017 | 1.294 | 0.196 | -0.012 | 0.057 |
| rank_difference:C(surface)\[T.Hard\] | 0.0030 | 0.012 | 0.246 | 0.805 | -0.021 | 0.027 |

|                |        |                   |          |
|----------------|--------|-------------------|----------|
| Omnibus:       | 79.946 | Durbin-Watson:    | 1.948    |
| Prob(Omnibus): | 0.000  | Jarque-Bera (JB): | 89.495   |
| Skew:          | 0.429  | Prob(JB):         | 3.69e-20 |
| Kurtosis:      | 3.399  | Cond. No.         | 1.02e+03 |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.<br/>[2] The condition number is large, 1.02e+03. This might indicate that there are<br/>strong multicollinearity or other numerical problems.

Next, I wanted to look at the relationship between the difference in
player ages and match duration. I did this by creating an age_diff
column where I subtracted the winner age from the loser age and took the
absolute value.

``` python
best_of_3['age_diff'] = abs(best_of_3['winner_age'] - best_of_3['loser_age'])
```

Once again, I opted to use a linear regression model to view the
relationship further.

``` python
model5 = sm.formula.ols('minutes~age_diff', data=best_of_3)
fitted_model5 = model5.fit()
fitted_model5.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | minutes          | R-squared:          | 0.001     |
| Model:            | OLS              | Adj. R-squared:     | 0.000     |
| Method:           | Least Squares    | F-statistic:        | 1.317     |
| Date:             | Fri, 04 Dec 2026 | Prob (F-statistic): | 0.251     |
| Time:             | 14:23:13         | Log-Likelihood:     | -12067.   |
| No. Observations: | 2442             | AIC:                | 2.414e+04 |
| Df Residuals:     | 2440             | BIC:                | 2.415e+04 |
| Df Model:         | 1                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|           |          |         |        |          |         |         |
|-----------|----------|---------|--------|----------|---------|---------|
|           | coef     | std err | t      | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept | 106.3249 | 1.133   | 93.861 | 0.000    | 104.104 | 108.546 |
| age_diff  | 0.2075   | 0.181   | 1.147  | 0.251    | -0.147  | 0.562   |

|                |        |                   |          |
|----------------|--------|-------------------|----------|
| Omnibus:       | 85.350 | Durbin-Watson:    | 1.930    |
| Prob(Omnibus): | 0.000  | Jarque-Bera (JB): | 95.189   |
| Skew:          | 0.447  | Prob(JB):         | 2.14e-21 |
| Kurtosis:      | 3.369  | Cond. No.         | 10.5     |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

Based on the results of the previous two models, I wanted to further
investigate the affects on duration using both age difference and rank
difference using a multiple regression model.

``` python
model6 = sm.formula.ols('minutes~age_diff+rank_difference', data=best_of_3)
fitted_model6 = model6.fit()
fitted_model6.summary()
```

|                   |                  |                     |           |
|-------------------|------------------|---------------------|-----------|
| Dep. Variable:    | minutes          | R-squared:          | 0.006     |
| Model:            | OLS              | Adj. R-squared:     | 0.006     |
| Method:           | Least Squares    | F-statistic:        | 7.743     |
| Date:             | Fri, 04 Dec 2026 | Prob (F-statistic): | 0.000445  |
| Time:             | 14:23:13         | Log-Likelihood:     | -11872.   |
| No. Observations: | 2404             | AIC:                | 2.375e+04 |
| Df Residuals:     | 2401             | BIC:                | 2.377e+04 |
| Df Model:         | 2                |                     |           |
| Covariance Type:  | nonrobust        |                     |           |

OLS Regression Results {.simpletable quarto-postprocess="true"}

|                 |          |         |        |          |         |         |
|-----------------|----------|---------|--------|----------|---------|---------|
|                 | coef     | std err | t      | P\>\|t\| | \[0.025 | 0.975\] |
| Intercept       | 107.5261 | 1.178   | 91.289 | 0.000    | 105.216 | 109.836 |
| age_diff        | 0.3049   | 0.185   | 1.647  | 0.100    | -0.058  | 0.668   |
| rank_difference | -0.0177  | 0.005   | -3.746 | 0.000    | -0.027  | -0.008  |

|                |        |                   |          |
|----------------|--------|-------------------|----------|
| Omnibus:       | 86.503 | Durbin-Watson:    | 1.927    |
| Prob(Omnibus): | 0.000  | Jarque-Bera (JB): | 97.423   |
| Skew:          | 0.449  | Prob(JB):         | 7.00e-22 |
| Kurtosis:      | 3.408  | Cond. No.         | 293\.    |

<br/><br/>Notes:<br/>[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

I wanted to look at whether the different tournament levels have a
higher likelihood for an upset.

``` python
model7 = sm.formula.logit('Upset~C(tourney_level)', data=tennis_ranked)
fitted_model7 = model7.fit()
fitted_model7.summary()
```

    Optimization terminated successfully.
             Current function value: 0.649516
             Iterations 5

Finally, I wanted to look at the relationship between upsets and
tournament level while accounting for surface type and the relationship
between upsets and surface type while accounting for tournament level.

``` python
model8 = sm.formula.logit('Upset~C(tourney_level)+C(surface)', data=tennis_ranked)
fitted_model8 = model8.fit()
fitted_model8.summary()
```

    Optimization terminated successfully.
             Current function value: 0.649290
             Iterations 5

## Results

When modeling the relationship between upsets and surface type my
overall model p-value was not statistcally significant showing no real
relationship between the different court types and the likelihood of an
upset. For my surface type and match duration model I had a statistcally
significant p-value with clay courts has the longest match duration.
However, the R-squared for the model was only 0.011 so surface type does
not completely explain differing match durations. I then ran my model on
match duration and rank difference and found that rank duration is
statistically significant with a coefficient of -0.0167 but it had an
R-squared of 0.005 so the relationship was weak overall. In my model
exploring the interaction between rank difference and surface type on
match duration I found that the interaction between rank difference and
grass courts were insignificant. I also found the interaction between
rank difference and hard courts to be insignificant. Next I looked at
how age difference affects match duration and found that age difference
had no affect on match duration. I then looked at a model testing age
difference and rank difference together as predictors for match duration
and found that rank difference is a much more useful predictor for match
duration. After, I looked at how the different tournament levels
affected the likelihood of an upset and found that tournament level was
a significantly significant predictor and that Grand Slams, Master 1000
matches, and Olympic matches had the lowest odds for an upset. Finally,
I looked at combining tournament type and surface type as predictors for
upsets and found the model to be significantly significant with
tournament level being the stronger predictor. Interestingly, accounting
for surface type slightly changed the results for Master 1000s matches,
making them no longer statistically significant.

## Discussion

After running all my model, I found that court surface type was
associated with match duration. I also found tournament level to be a
solid predictor for upsets. I initially thought that age difference
would be a solid predictor for match duration, figuring really old
competitors would struggle against younger competitors but I was proven
wrong as the model was not significant. I also found that rank
difference was a significant for prediciting match duration which makes
a lot of sense as someone in the top 10 is usually going to be able to
beat someone near rank 100 relatively quickly.

Some next steps for this project would be to look at these models within
a larger data set. This model is only looking at the 2024 season. I
would be interested to look at it over a 30 year period to see some of
the patterns and how things have changed as well.
