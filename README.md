# Investigating the relationship between protein levels and recipe ratings, and an analysis into minutes of recipes

**Authors:** Austin Li, Yanhao Wu

## Introduction:
As health becomes increasingly popular and trendy, the food we consume has been subject to lots of change. Besides things like artifical sweetener and organic food, protein has been one of the hottest topics in health. People have been shifting towards consuming a higher level of protein, which can be seen by many snack companies introducting "high protein" versions of their snack. With this in mind, we decided to investigate the relationship between protein levels and recipe ratings. Specifically, **we're interested in if people rate high protein recipes better, since they feel healthier eating them**. To accomplish this, we analyzed two datasets from [link text](https://www.food.com), one consisting of recipes and one consisting of ratings since 2008. 

The first dataset is called `'rating'`, and contains 83782 rows and 12 columns, with each row being a unique recipe.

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

## Data Cleaning and Exploratory Data Analysis:

### Data Cleaning:
In order to clean our data, we first left merged the recipes and interactions datasets together to form one large dataset. Within that dataset, ratings with a value of 0 were replaced with np.nan, since a rating of 0 isn't possible (as ratings go from 1 to 5 stars), meaning a rating of 0 means the user didn't leave a rating. Then a new column `'Rating Avgs'` containing the average rating per recipe was added in.

After performing this broad cleaning, a more specific approach was taken in order to obtain protein information. For starters, the `'nutrition'` column was turned from a string containing a list to just a list, allowing us to index it to obtain the `'Calories'` column containing the calorie count per serving of the recipe. Since some recipes might contain more protein simply because they contain more food, we introduced the `'CP Ratio'` column, where we divide the calories by the protein count to get the Calorie to Protein (CP) Ratio. Next, we classified different CP ratios into either High or Low protein tiers. For our data analysis, one gram of protein per 15 calories or less was considered high protein, as this benchmark is just slightly more lenient than the one gram of protein per 10-11 calories that most protein bars aim for.

The first 5 rows of the final cleaned dataset are now as follows:
![Cleaned Dataset](df_clean_head.png)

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

From this graph, we still notice the left skewed shape, but also that there are similar levels of high and low protein recipes in all rating brackets, showing no obvious sign that protein level has an impact on rating.

### Interesting aggregation:
To look further into the different ratings across different CP classification levels, we can group by the CP classification column and see how the rating differs between the two groups:

| CP classification   |   rating |
|:--------------------|---------:|
| High protein        |  4.66688 |
| Low Protein         |  4.68675 |

From here, we can see the the mean rating between the two classification is only 0.02, which is not a huge difference, but we can't know if this difference is random chance or significant without performing a statistical test.

## Assessment of missingness:
The rating column in our dataset contains missing values, as we were the ones who replaced ratings of 0 with np.nan. This missingness is likely not missing at random (NMAR), since the missingness in the column depends on the value itself. A missing rating could signify a user not hating or loving the recipe enough to rate it.

To further investiage the missingness of the rating column, we can check if there's columns that the missingness of rating does depend on or doesn't depend on. For example, if we run a permutation test by shuffling the minutes column and comparing the observed TVD and the test TVD, we get a p-value of 0.11. This means we fail to reject the null hypothesis that the missingness of the ratings column doesn't depend on the minutes column. We can also look at a graph to see how minutes differ depending on the missingness of rating:

<iframe
  src="assets/minutes_missingness.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

From this graph we don't see any obvious signal that the distribution of minutes changes with the missiginess of rating.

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

From this graph we still don't see any obvious signal that the distribution of n_steps changes with the missiginess of rating, but the red graph (when rating is missing) looks a little bit shifted to the right.