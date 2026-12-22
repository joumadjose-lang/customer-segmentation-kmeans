# Customer Segmentation with K-Means

Unsupervised clustering that splits the customers of a food and wine retailer into groups with similar income and buying behaviour, so that each group receives its own marketing.

| | |
|---|---|
| **Objective** | Segment the customers of a retailer by their income and purchases, to target marketing campaigns. |
| **Result** | 4 segments turned into personas, each with its own marketing, pricing, product and retention actions. |
| **Tool** | Altair AI Studio (RapidMiner) 12.1 |
| **Method** | K-Means clustering, elbow method, Davies-Bouldin index, PCA |

---

## 1. Business problem

The retailer sells wine, meat, fish, fruit, sweets and gold products in its stores, on its website and through a paper catalogue. It sends the same campaign to every customer, and only about 15 % of customers accepted the last one. No column says which groups of customers exist, so the groups have to be discovered from the data: this is unsupervised learning.

## 2. Data

**Customer Personality Analysis** ([Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)): 2,240 customers, 29 columns.

| Group | Columns |
|---|---|
| People | Year_Birth, Education, Marital_Status, Income, Kidhome, Teenhome |
| Products | amounts spent over 2 years on wine, fruit, meat, fish, sweets and gold (`Mnt…`) |
| Place | purchases on the website, in the catalogue and in store; web visits per month |
| Promotion | purchases with a discount; answers to the last 6 campaigns (`AcceptedCmp1–5`, `Response`) |

The dataset is not stored in this repository: the import process downloads it.

## 3. Data preparation

| Step | Customers left | Why |
|---|---|---|
| Remove 182 duplicate customers (same data, different ID) | 2,058 | A duplicate counts the same customer twice and pulls the cluster centres. |
| Create Age, TotalSpend, Children and TotalPurchases | 2,058 | Four summary columns that describe each customer simply. |
| Remove 3 impossible ages (114 to 121) and 1 income of 666,666 | 2,054 | K-Means uses averages, so one extreme value moves a centre a lot. |
| Fill 24 missing incomes with the average income | 2,054 | K-Means cannot measure a distance with an empty value. |

**Clustering columns (6):** Income, TotalSpend, Children, TotalPurchases, NumWebVisitsMonth, NumDealsPurchases. They describe the customer's value, family, activity, interest in the website and sensitivity to price. All six are Z-normalised so that Income does not dominate the distance.

The campaign answers were left out on purpose, to check afterwards whether the segments respond differently.

![AI Studio process](images/process.jpg)

## 4. Choosing the number of segments

K-Means needs the number of groups (k) in advance. A loop runs K-Means for k = 2 to 10 (30 starts each, seed 42) and records two scores:

- **Elbow method**: the average distance between customers and their centre (lower = tighter groups). It always falls as k grows; the point where it stops falling fast is the "elbow".
- **Davies-Bouldin index**: compares how tight each group is with how far apart the groups are (lower = better).

![Elbow and Davies-Bouldin](images/elbow_davies_bouldin.jpg)

*Blue: average distance to the centre (elbow). Green: Davies-Bouldin index.*

| k | 2 | 3 | **4** | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| Average distance | 3.430 | 2.667 | **2.302** | 1.989 | 1.823 | 1.702 | 1.608 | 1.527 | 1.453 |
| Davies-Bouldin | 1.031 | 1.164 | **1.170** | 1.200 | 1.198 | 1.194 | 1.273 | 1.393 | 1.313 |

**Choice: k = 4.** It sits in the bend of the elbow, is almost as good as k = 3 on Davies-Bouldin and better than k = 5. k = 2 scores best on Davies-Bouldin but only separates rich customers from poor ones, which is too simple to market to.

## 5. The 4 segments

The PCA chart reduces the 6 columns to 2 axes so the customers can be drawn; each colour is a segment.

![PCA of the clusters](images/pca_clusters.jpg)

| Average per customer | Affluent Connoisseurs | Deal-Hunting Families | Established Family Shoppers | Budget-Conscious Households |
|---|---|---|---|---|
| Customers | 440 (21 %) | 210 (10 %) | 491 (24 %) | 913 (44 %) |
| Income | 78,432 | 50,968 | 62,224 | 34,099 |
| Spent over 2 years | 1,405 | 585 | 851 | 95 |
| Children at home | 0.06 | 1.62 | 0.98 | 1.22 |
| Purchases | 19.1 | 14.8 | 18.2 | 5.8 |
| Purchases with a discount | 1.0 | 6.6 | 2.5 | 1.9 |
| Web visits per month | 2.4 | 7.1 | 5.0 | 6.5 |
| Catalogue purchases | 6.0 | 2.8 | 3.6 | 0.5 |
| **Accepted the last campaign** | **30.5 %** | 19.0 % | 11.0 % | 9.3 % |

The campaign answer was not used to build the segments, yet it ranges from 30.5 % to 9.3 %: the segments matter for marketing.

## 6. Actions for each segment

| Segment | Marketing | Pricing | Products | Retention |
|---|---|---|---|---|
| Affluent Connoisseurs | Catalogue and personal invitations first: they accept campaigns the most (30.5 %) | Full price, premium bundles (only 1 discount purchase) | Premium wine and meat, where they spend the most | VIP club with early access to new wines |
| Deal-Hunting Families | Email and web offers: 7 web visits a month | Coupons and multi-buy offers (6.6 discount purchases) | Family packs of everyday products | Points programme that rewards every purchase |
| Established Family Shoppers | Personal recommendations on the website and in store, instead of the generic campaign (11 % accepted) | Normal prices; wine bundled with other products | Wine and food for the family | Reorder reminders based on past purchases |
| Budget-Conscious Households | Low-cost digital channels only; no paper catalogue | Entry-price range and small first-order discounts | Basic, low-price products | Turn web visits into purchases (6.5 visits, few purchases); simpler checkout |

**To deploy:** assign every customer to a segment, launch the actions, compare the results with a control group that receives the usual campaign, and re-run the clustering every quarter.

## 7. Repository contents

```
processes/
  01_import_data.rmp          downloads the CSV and stores it in the AI Studio repository
  02_customer_clusters.rmp    cleaning, K-Means for k = 2 to 10, final model, PCA, profiles
images/                       screenshots of the AI Studio results
```

## 8. How to run it

1. Install [Altair AI Studio](https://altair.com/altair-ai-studio) (version 12.1 or later).
2. In the Repository panel, import both `.rmp` files into `Local Repository`.
3. Run `01_import_data` once: it saves the dataset as `Local Repository/data/Marketing Campaign`.
4. Run `02_customer_clusters` (a few seconds). The result tabs show the elbow and Davies-Bouldin table, the final model, the PCA chart and the segment profiles.
