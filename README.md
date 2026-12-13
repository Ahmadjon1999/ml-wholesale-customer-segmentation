# Wholesale Customer Segmentation (K-Means Clustering)

Grouping the clients of a wholesale distributor by their annual spending habits, so the marketing team can design offers that fit each customer segment.

**Data:** [Wholesale Customers dataset](https://archive.ics.uci.edu/dataset/292/wholesale+customers) (UCI Machine Learning Repository): annual spending on six product categories (Fresh, Milk, Grocery, Frozen, Detergents_Paper, Delicassen), plus each client's **channel** (HoReCa: hotels, restaurants and cafés, or Retail) and **region** (Lisbon, Oporto, Other).

## Approach

1. **Preparation**: used the six spending columns as features (channel and region kept aside for analysis) and normalized them with `StandardScaler`
2. **Clustering**: K-Means with **k = 3** (k = 2 was also tested, but it split customers too coarsely between very large and very small buyers)
3. **Segment analysis**: compared cluster spending (max, min, mean, total) for every **region × channel** combination
4. **Visualization**: bar charts of average spending per cluster, Grocery vs Milk scatter plot and a pairplot of all spending categories

## Key Insights

- **Lisbon, HoReCa**: both large and small clients spend most on **Fresh** products
- **Lisbon, Retail**: purchases are driven by **Grocery** and **Milk**
- **Oporto, HoReCa**: **Fresh** and **Frozen** dominate, especially among large clients
- **Oporto, Retail**: three distinct client sizes. Large clients focus on **Grocery, Detergents_Paper and Milk**, mid-size clients on **Fresh and Frozen**

These segments show which product categories to prioritize in each region and channel.

## Tech Stack

Python · pandas · NumPy · scikit-learn (KMeans, StandardScaler) · Matplotlib · Seaborn · Google Colab

## How to run

Open `wholesale_customer_segmentation.ipynb` in Google Colab or Jupyter and run all cells. The dataset is loaded directly from a URL.
