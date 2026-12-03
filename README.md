# Investigating the relationship between protein levels and recipe ratings, and an analysis into minutes of recipes

**Authors:** Austin Li, Yanhao Wu

## Introduction
As health becomes increasingly popular and trendy, the food we consume has been subject to lots of change. Besides things like artificial sweetener and organic food, protein has been one of the hottest topics in health. People have been shifting towards consuming a higher level of protein, which can be seen by many snack companies introducing "high protein" versions of their snack. With this in mind, we decided to investigate the relationship between protein levels and recipe ratings. Specifically, **we're interested in if people rate high protein recipes differently, since they're healthier but can taste drier/flatter due to lower fat content**. To accomplish this, we analyzed two datasets from [food.com](https://www.food.com), one consisting of recipes and one consisting of ratings since 2008. 

The first dataset is called `'recipes'`, and contains 83782 rows and 12 columns, with each row being a unique recipe.

| Column             | Description |
|--------------------|-------------|
| `'name'`           | Recipe name |
| `'id'`             | Recipe ID |
| `'minutes'`        | Minutes to prepare recipe |
| `'contributor_id'` | User ID who submitted this recipe |
| `'submitted'`      | Date recipe was submitted |
| `'tags'`           | Food.com tags for recipe |
| `'nutrition'`      | Nutrition information in the form [calories (#), total fat (PDV), sugar (PDV), sodium (PDV), protein (PDV), saturated fat (PDV), carbohydrates (PDV)]; PDV stands for "percentage of daily value" |
| `'n_steps'`        | Number of steps in recipe |
| `'steps'`          | Text for recipe steps, in order |
| `'description'`    | User-provided description |
| `'ingredients'`    | Text for recipe ingredients |
| `'n_ingredients'`  | Number of ingredients in recipe |

The second dataset is called `'interactions'`, and contains 731927 rows and 5 columns, with each row being a unique review on a recipe.

| Column        | Description |
|---------------|-------------|
| `'user_id'`   | User ID |
| `'recipe_id'` | Recipe ID |
| `'date'`      | Date of interaction |
| `'rating'`    | Rating given |
| `'review'`    | Review text |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning:
In order to clean our data, we first left merged the recipes and interactions datasets together to form one large dataset. Within that dataset, ratings with a value of 0 were replaced with np.nan, since a rating of 0 isn't possible (as ratings go from 1 to 5 stars), meaning a rating of 0 means the user didn't leave a rating. Then a new column `'Rating Avgs'` containing the average rating per recipe was added in.

After performing this broad cleaning, a more specific approach was taken in order to obtain protein information. For starters, the `'nutrition'` column was turned from a string containing a list to just a list, allowing us to index it to obtain the `'Calories'` column containing the calorie count per serving of the recipe. Since some recipes might contain more protein simply because they contain more food, we introduced the `'CP Ratio'` column, where we divide the calories by the protein count to get the Calorie to Protein (CP) Ratio. Next, we classified different CP ratios into either High or Low protein tiers. For our data analysis, one gram of protein per 15 calories or less was considered high protein, as this benchmark is just slightly more lenient than the one gram of protein per 10-11 calories that most protein bars aim for.

The first 5 rows of the final cleaned dataset are now as follows, selecting for the most relevant columns since we have over 20 columns:

| name                                 |   minutes | nutrition                                    |   n_steps |   rating |   Calories |   CP ratio | CP classification   |
|:-------------------------------------|----------:|:---------------------------------------------|----------:|---------:|-----------:|-----------:|:--------------------|
| 1 brownies in the world    best ever |        40 | [138.4, 10.0, 50.0, 3.0, 3.0, 19.0, 6.0]     |        10 |        4 |      138.4 |    92.2667 | Low Protein         |
| 1 in canada chocolate chip cookies   |        45 | [595.1, 46.0, 211.0, 22.0, 13.0, 51.0, 26.0] |        12 |        5 |      595.1 |    91.5538 | Low Protein         |
| 412 broccoli casserole               |        40 | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 |        5 |      194.8 |    17.7091 | Low Protein         |
| 412 broccoli casserole               |        40 | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 |        5 |      194.8 |    17.7091 | Low Protein         |
| 412 broccoli casserole               |        40 | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 |        5 |      194.8 |    17.7091 | Low Protein         |

### Univariate analysis:
To perform univariate analysis, we looked at the distribution of ratings to get an idea of how recipes tend to get rated in the first place. 

<iframe
  src="assets/Univar.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

From the graph, we can see how the ratings are heavily left skewed, so we can expect to see high levels of 5 star ratings, regardless of protein level.

### Bivariate analysis:
To perform bivariate analysis, we looked at how the distribution of ratings differed between high and low calorie to protein recipes.

<iframe
  src="assets/Bivar.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

From this graph, we still notice the left skewed shape, and that there are much more low protein recipes than high protein recipes.

### Interesting aggregation:
To look further into the different ratings across different CP classification levels, we can group by the CP classification column and see how the rating differs between the two groups:

| CP classification   |   rating |
|:--------------------|---------:|
| High protein        |  4.66173 |
| Low Protein         |  4.68047 |

From here, we can see the the mean rating between the two classification is only 0.02, which is not a huge difference, but we can't know if this difference is random chance or significant without performing a statistical test.

## Assessment of Missingness
The rating column in our dataset contains missing values, as we were the ones who replaced ratings of 0 with np.nan. This missingness is likely not missing at random (NMAR), since the missingness in the column depends on the value itself. A missing rating could signify a user not hating or loving the recipe enough to rate it. If there was data on whether the user actually made the recipe or a way to know if a review was left without a star rating, then the rating columns could be MAR.

To further investigate the missingness of the rating column, we can check if there's columns that the missingness of rating does depend on or doesn't depend on. For example, if we run a permutation test by shuffling the minutes column and comparing the observed difference in means and the test diff in means, we get a p-value of 0.11. This means we fail to reject the null hypothesis that the missingness of the ratings column doesn't depend on the minutes column. We can also look at a graph to see how minutes differ depending on the missingness of rating:

<iframe
  src="assets/minutes_missingness.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

From this graph we don't see any obvious signal that the distribution of minutes changes with the missingness of rating.

Furthermore, if we run this same permutation test on the n_steps column, we then see a value of 0.00. This means we reject the null hypothesis that the missingness of the ratings column doesn't depend on the number of steps. To see how extreme our test statistic is, we can look at the graph of the empirical distribution of test statistics alongside the observed statistic.

<iframe
  src="assets/TestvsObsn_steps.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

We can also look at how the steps different depending on the missingness of rating:


<iframe
  src="assets/N_steps_missingness.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

From this graph we still don't see any obvious signal that the distribution of n_steps changes with the missingness of rating, but the red graph (when rating is missing) looks a little bit shifted to the right. Additionally, this small shift might look unmeaningful but with such a large dataset, even a small shift can be statistically significant.
 


## Hypothesis Testing
As we said at the beginning, we're interested in answering the question of if people rate high vs low protein dishes differently. With our classification of high vs low protein dishes created, we can now run a **permutation** test with the following hypothesis, test statistic, and significance level

**Null Hypothesis**: People rate high and low protein dishes the same

**Alternative Hypothesis**: People rate high and low protein dishes differently

**Test Statistic**: The absolute value of the difference in mean ratings between high and low protein dishes

**Significance level**: 0.05

We chose to run a permutation test since we don't know the underlying distribution and just want to test if the two distributions look like they came from the same distribution or not. We are interested in both sides of this question, since people rating dishes differently based on protein levels is interesting, regardless of if they rate it higher or lower. Because we're interested in both side, the test statistic is the absolute value of the difference in means. Lastly the significance level of 0.05 is fairly standard in hypothesis testing.

To run the test, we calculated the observed test statistic, which is around 0.0187. We then shuffled the labels of High and Low protein in the CP classification column which is allowed under the null hypothesis repeated this 10,000 times, each time obtaining a new test statistic. We could then graph the test statistics and see where our observed test statistic lies.

<iframe
  src="assets/Hypothesis_Test.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Our p-value of 0.0 means that we reject the null hypothesis, and suggests that people might rate recipes differently based on protein levels. The cause for this is not known for certain, but one suggestion could be that people feel healthier eating higher protein recipes, or that these higher protein recipes taste worse.

## Framing a Prediction Problem

We plan to predict the amount of time a recipe calls for in minutes, which would be a regression problem. To predict this, we use linear regression alongside regular and engineered features. The response variable is the time in minutes, and we chose this since it could be useful to estimate how long a recipe would take to make if the author gave an estimate that seems incorrect. The metric we're using to evaluate the model is R squared and RMSE, as these two metrics combined can evaluate the fit of the model and penalize large errors. At the time of prediction, the recipe has been written out, so steps, ingredients, nutrition, and non-time related tags can be used.

## Baseline Model
For our baseline model, we used the features `'n_steps'` (quantitative:  number of steps), `'n_ingredients'` (quantitative: number of ingredients), and `'Calories'` (quantitative: calories per serving). In total our baseline model has 3 quantitative columns, 0 ordinal, and 0 nominal, so no encoding was needed since these were all numeric. Since the `'minutes'` column that we are trying to predict is extremely right skewed, we log scale the `'minutes'` column so that the large values get compressed and our data is a little bit more symmetric and less varied. Our model was a basic linear regression model within a pipeline. The metric, R squared and RMSE, are 0.1544 and 0.9300 respectively(Recall that the RMSE is in log(minutes)). So far the model isn't great, as the R squared of 0.1544 is pretty low, signaling a very weak correlation. 

## Final Model
The final model adds in two features in addition to the existing ones, namely `'bin_steps'` which is a binarized column of `'n_steps'` and multiple one-hot encoded columns correlating to the existence of certain tags in the recipes `'tags'`. 

Adding in a binarizer to binarize the number of steps was chosen since many recipes with a small number of steps are extremely fast, such as sauces that just take mixing. This is hard to capture with just the linear model, so adding in the binarizer could help. The hyperparameter in this case is the threshold for binarization, and we chose to tune this since the threshold is not clear for what makes a recipe so fast. In this case, we tested thresholds going from 0-19, as not too many recipes have more than 19 steps in the first place. We also compared each threshold across 5 folds to minimize the random bias that the training and testing sets might contain. Doing so resulted in a threshold of 3 being chosen for the binarizer, as that had the lowest RMSE across the 5 folds. With the binarizer being added in, the R squared and RMSE increased changed to 0.1800 and 0.9158 respectively, already showing an improvement.

Adding in tags was chosen since tags contain lots of valuable information that the model can use. For example meals meant for the crock pot will likely take longer than meals that don't use the crock pot. To add in tags, we decided to one-hot encode the existence of certain tags, for example `'tag_meat'` takes on a value of 0 if the recipe doesn't have the meat tag and takes on a value of 1 if the recipe does have the meat tag. To determine which tags to include, we created a dataframe containing each tag and the number of times it appeared and the R squared value before and after the tag was included. The first 5 rows of the resulting dataframe are shown below sorted by the difference in r squared descending.

| tag                   |   num_dishes |   r2_diff |
|:----------------------|-------------:|----------:|
| 15-minutes-or-less    |        14001 |  0.259687 |
| time-to-make          |        76043 |  0.228514 |
| 4-hours-or-less       |        16320 |  0.124453 |
| crock-pot-slow-cooker |         2282 |  0.123527 |
| 1-day-or-more         |          563 |  0.100984 |

As you can see from the dataframe, the tags that describe the number of time it takes to make the dish are the best, which make sense. However, these tags are not valid to use since they aren't known until after the minute column is known, so we cannot use these. However, tags such as crock-pot-slow-cooker are fine since they are known at the time of prediction. Looking through the dataframe and selecting tags that show a large R squared difference, we ended up selecting these tags to be used `['crock-pot-slow-cooker', 'for-1-or-2', 'beverages', 'equipment', 'meat', 'number-of-servings', 'main-dish', 'yeast', 'roast-beef']`. Columns like `'for-1-or-2'` might seem unrelated, but could indicate a shorter cooking time, since the recipe is only for 1 or 2 people rather than a large group.

Adding together the one hot encoded columns of choice with the binarized column of n_steps with a threshold of 3 improved our R squared from 0.1544 up to 0.3708 and our RMSE from 0.9300 down to 0.8023. This shows a clear improvement compared to the baseline model.


## Fairness Analysis
To assess the models fairness, we'll see how well it can predict minutes depending on the CP classification, either being high protein or low protein. We'll look at if the RMSE is higher for high protein recipes

**Null Hypothesis**: Our model is fair. Its RMSE is not higher for high-protein recipes.

**Alternative Hypothesis**: Our model isn't fair. Its RMSE is higher for high-protein recipes.

**Test statistic**: RMSE of high protein - RMSE of low protein

**Observed value**: 0.016768

**Significance level**: 0.05

After performing the test, our p-value was 0.263, which means that we fail to reject the null hypothesis. We don't have significanct evidence to say that the model's RMSE is higher for high-protein recipes.