# 🛍️ Customer Segmentation Using Unsupervised Learning

## Task Objective
Cluster mall customers based on spending habits and propose marketing strategies tailored to each segment using K-Means Clustering, PCA, and t-SNE.

---

## Dataset
**Mall Customers Dataset** — 200 records with:
| Column | Description |
|--------|-------------|
| CustomerID | Unique customer identifier |
| Genre | Customer gender (Male/Female) |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Score assigned by mall (1=low, 100=high) |

---

## My Approach

### 1. Exploratory Data Analysis (EDA)
- Analyzed gender distribution (~56% Female, ~44% Male)
- Plotted histograms for Age, Income, and Spending Score
- Used boxplots to compare features across genders
- Built correlation heatmap — found weak correlation between Age and Spending Score

### 2. K-Means Clustering
- Features used: **Annual Income** and **Spending Score** (most behavior-relevant)
- Applied **StandardScaler** before clustering
- Determined optimal k using:
  - **Elbow Method** (WCSS vs k)
  - **Silhouette Score** (chose k=5)
- Final model: `KMeans(n_clusters=5, init='k-means++', n_init=20)`

### 3. Dimensionality Reduction
- **PCA** on all 3 numerical features → 2 PCs capturing ~70% variance
- **t-SNE** confirmed cluster separability in non-linear space

---

## Results & Findings

| Segment | Income | Spending | Size | Key Insight |
|---------|--------|----------|------|-------------|
| High Income High Spenders | High | High | ~22% | Most valuable; VIP treatment |
| High Income Low Spenders | High | Low | ~18% | Biggest untapped opportunity |
| Low Income High Spenders | Low | High | ~20% | Impulse buyers; flash-sale targets |
| Low Income Low Spenders | Low | Low | ~17% | Price-sensitive; coupon-driven |
| Average Customers | Mid | Mid | ~23% | Largest group; upsell potential |

### Silhouette Score: ~0.55 (well-separated clusters)

---

## Marketing Strategies

- **VIP High Spenders** → Exclusive programs, early access, personal consultants
- **High Income Low Spenders** → Premium messaging, limited editions, personalized recs
- **Low Income High Spenders** → Flash sales, BNPL options, gamification
- **Low Income Low Spenders** → Discounts, bundle deals, referral rewards
- **Average Customers** → Upselling, mid-tier loyalty, push notifications

---

## Files
| File | Description |
|------|-------------|
| `customer_segmentation_executed.ipynb` | Full executed Jupyter Notebook |
| `Mall_Customers.csv` | Dataset |
| `eda_gender.png` | Gender distribution chart |
| `eda_distributions.png` | Feature histograms |
| `eda_boxplots.png` | Boxplots by gender |
| `eda_correlation.png` | Correlation heatmap + scatter |
| `elbow_silhouette.png` | Elbow method + silhouette plot |
| `kmeans_clusters.png` | K-Means cluster visualization |
| `pca_clusters.png` | PCA projection |
| `pca_vs_tsne.png` | PCA vs t-SNE comparison |
| `radar_chart.png` | Segment profile radar chart |
| `marketing_strategies.png` | Marketing strategy summary |

---

## Skills Demonstrated
- Unsupervised Learning (K-Means)
- Dimensionality Reduction (PCA, t-SNE)
- Customer Segmentation
- Strategy Development from Data Insights
- EDA & Data Visualization

---

*Author: [Your Name] | Task 2 — AI/ML Internship*
