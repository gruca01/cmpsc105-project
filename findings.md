# Healthy Foods: Final Findings

**Team:** Will, Mauro, Ehsanul, Kyle

## What we studied

We used the 33,125 products labeled exactly "Snacks" in the Open Food Facts dataset. Our goal was to see whether health words and nutrition scores match the numbers, and whether choosing less sugar comes with more sodium. All nutrient amounts are per 100 g. The code is in `novel_investigations.ipynb`.

We converted nutrition values to numbers and treated sugar, fat, and sodium outside 0–100 g as missing. We left missing values blank and only used products with the values needed for each comparison. Sodium was converted to milligrams. We used permutation tests with 10,000 shuffles, a random seed of 105, and a significance cutoff of 0.05.

## Question 1: Do health words match the nutrition numbers?

We separated snacks into three groups based on their names: nutrition words, organic only, and no health words. Nutrition words included light, lite, low, free, fit, diet, zero, and no added sugar. Products with both kinds of words went into the nutrition-word group. These groups describe words in names, not verified packaging claims.

Our null hypothesis was that each word group had the same nutrient mean as the no-health-word group. Our alternative was that the means were different.

| Product-name group | Products | Mean sugar (g) | Mean fat (g) | Mean sodium (mg) |
|---|---:|---:|---:|---:|
| Nutrition word | 379 | 13.06 | 18.22 | 552.98 |
| Organic only | 1,731 | 23.05 | 20.30 | 250.93 |
| No health word | 31,015 | 18.24 | 25.63 | 455.72 |

Group sizes include all products in each name group; products missing a nutrient were excluded from that nutrient's calculation.

![Mean sugar, fat, and sodium by product-name group](figures/q1_health_words.png)

Snacks with nutrition words had less sugar and fat on average, but more sodium. Organic-only snacks had more sugar and less fat and sodium than snacks without health words. The sodium comparison for nutrition words had p = 0.0218. The other five comparisons had p values of about 0.0001. We rejected the null hypotheses at 0.05, but these were several exploratory tests without a correction for multiple comparisons.

A healthy-sounding name does not tell the whole story. Also, a word like "free" could mean gluten-free rather than sugar-free. Differences in snack types could help explain these results.

## Question 2: Do lower-sugar snacks have more sodium?

We compared snacks with 3.57 g of sugar or less against snacks with 31.11 g or more. These were the 25th and 75th percentile cutoffs from Investigation 1.

Our null hypothesis was that the groups had the same mean sodium. Our alternative was that the lower-sugar group had more sodium on average.

| Group | Products with sodium data | Mean sodium (mg) | Median sodium (mg) |
|---|---:|---:|---:|
| Lower sugar | 12,019 | 614.23 | 536 |
| Higher sugar | 8,306 | 189.96 | 107 |

![Sodium in lower-sugar and higher-sugar snacks](figures/q2_sodium_by_sugar_group.png)

The lower-sugar group averaged 424.28 mg more sodium per 100 g. The p-value was about 0.0001, so we rejected the null hypothesis. The graph hides extreme outlier points to make the boxes easier to see, but those values were included in the calculations. Diamonds show means and white lines show medians.

Shoppers should compare both sugar and sodium. This does not prove manufacturers added salt to replace sugar. The groups may include different types of snacks, such as savory and sweet products.

## Question 3: Do better Nutri-Scores go with fewer additives?

We used the 31,470 snacks with both a numeric Nutri-Score and an additive count. Lower numeric scores indicate a better nutrition rating. We divided the scores into five groups using these cutoffs: A ≤ −1, B 0–2, C 3–10, D 11–18, and E ≥ 19. These are the fixed cutoffs used in our analysis; we did not verify that they match the scoring version for every product.

Our null hypothesis was that A/B and D/E had the same mean additive count. Our alternative was that A/B had fewer additives on average.

| Score group | Products | Mean additive count |
|---|---:|---:|
| A | 3,189 | 0.38 |
| B | 2,636 | 0.63 |
| C | 8,559 | 1.36 |
| D | 11,437 | 2.29 |
| E | 5,649 | 2.96 |

![Mean additive count by score group](figures/q3_additives_by_nutriscore.png)

A/B averaged 0.49 additives, compared with 2.51 for D/E. The p-value was about 0.0001, so we rejected the null hypothesis. Better score groups had fewer additives on average in our dataset. This does not mean every better-scoring snack has fewer additives, or that additive count alone tells us whether a food is healthy or safe.

## Reflection

One issue was that most health-word matches in the original analysis were "organic." Grouping these with words like "low" could hide different patterns, so we separated them. Our groups still have limits because the keywords are in English and words like "free" can mean different things.

The sugar cutoff also had many ties. Although 3.57 g was the 25th percentile, 36.3% of snacks with sugar data were at or below it. This explains why the lower-sugar group was larger than the higher-sugar group. We used the cutoff consistently instead of forcing the groups to be the same size.

Our earlier EDA also showed extremely large calorie values that were not realistic. We left calories out of these questions. In the guided Eco-score investigation, we had to switch from the exact Snacks label to sweet snacks because the original group had no usable Eco-scores. That taught us to check whether the data could answer a question before running the test.

Missing data limited our comparisons, especially the additive analysis, which excluded 1,655 snacks without both required values. Those excluded products could differ from the ones we analyzed. The dataset also is not a random sample of everything shoppers buy, and we did not account for serving sizes or how often products are purchased. Our results show relationships between products, not cause and effect.

## Main takeaway

Shoppers should check more than one number. A health word, a lower sugar value, or a better nutrition score can provide useful information, but none gives a complete picture of a snack.
