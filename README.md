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

