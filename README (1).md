# Customer Segmentation with RFM Analysis (Python / pandas)

Segmenting 4,338 customers of a UK online retailer by **Recency, Frequency and Monetary value (RFM)** to find out who drives revenue, who is slipping away, and where marketing budget should go.

> Portfolio project on a public dataset, built in Google Colab with pandas and matplotlib.

![Share of customers vs share of revenue by RFM segment](rfm_segments.png)

## Key findings

| Segment | Customers | % of customers | Revenue (£) | % of revenue |
|---|---:|---:|---:|---:|
| Champions | 1,139 | 26.3 | 5,927,724 | **66.5** |
| Loyal | 821 | 18.9 | 1,355,745 | 15.2 |
| At risk | 643 | 14.8 | 800,532 | 9.0 |
| Lost | 1,065 | 24.6 | 519,409 | 5.8 |
| Need attention | 351 | 8.1 | 161,833 | 1.8 |
| New / Promising | 319 | 7.4 | 146,167 | 1.6 |
| **Total** | **4,338** | 100 | **8,911,408** | 100 |

1. **Champions:** 26.3% of customers bring in 66.5% of revenue (£5.93M of £8.91M), so roughly a quarter of customers drive two-thirds of sales. Protect this group first with loyalty rewards, early access to new products and a dedicated contact for the largest wholesale buyers.
2. **At risk:** 643 customers (14.8%) who used to order often but have gone quiet represent £800K (9.0% of revenue). A targeted win-back campaign, such as a personal email with a time-limited discount, is the highest-value retention action.
3. **Lost:** 24.6% of customers but only 5.8% of revenue (£519K), mostly one or two orders long ago. They don't justify expensive reactivation; a low-cost automated email is enough, and budget is better spent on At-risk and New customers.
4. **New / Promising:** 7.4% of customers, 1.6% of revenue. They bought recently but only once or twice. Since **34.4% of all customers never placed a second order**, the goal is to win that second purchase with an offer or reward that expires within 30 days of the first order.
5. **Loyal:** 18.9% of customers and 15.2% of revenue, but they order less often than Champions. A frequency reward (e.g. £20 off after 3 orders in a quarter) would move them up into Champions.

## Data

- **Source:** [UCI Machine Learning Repository: Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (Chen, 2015), CC BY 4.0.
- **Scope:** all transactions of a UK-based online gift retailer (many customers are wholesalers), 1 Dec 2010 – 9 Dec 2011.
- One row = one product line on an invoice: 541,909 rows, 8 columns.

### Cleaning log

| Step | Rows removed | Rows left |
|---|---:|---:|
| Raw data | — | 541,909 |
| No CustomerID (can't be assigned to a customer) | 135,080 (24.9%) | 406,829 |
| Cancelled invoices (InvoiceNo starts with "C") | 8,905 | 397,924 |
| Quantity ≤ 0 | 0 | 397,924 |
| UnitPrice ≤ 0 | 40 | **397,884** |

Note: the dataset page states there are no missing values, but 135,080 rows have no CustomerID (and 1,454 no Description). Checking the data, not the documentation, mattered here.

## Method

1. Converted `InvoiceDate` to datetime and created `Revenue = Quantity × UnitPrice`.
2. Set a snapshot date of the last transaction + 1 day (10 Dec 2011).
3. Aggregated per customer:
   - **Recency** = days since last purchase
   - **Frequency** = number of distinct invoices
   - **Monetary** = total revenue
4. Scored each metric 1–5 with quintiles (`pd.qcut`). Recency is reversed, so recent = 5. Frequency was ranked first (`rank(method='first')`) because many customers share the same order count.
5. Assigned segments with rules on R and F scores:

| Segment | Rule |
|---|---|
| Champions | R ≥ 4 and F ≥ 4 |
| Loyal | R ≥ 3 and F ≥ 3 |
| New / Promising | R ≥ 4 and F ≤ 2 |
| At risk | R ≤ 2 and F ≥ 3 |
| Lost | R ≤ 2 and F ≤ 2 |
| Need attention | everything else |

6. Compared each segment's share of customers with its share of revenue.

### Supporting numbers

- Average revenue per customer is about £2,054, high because of wholesale buyers.
- Recency: median 51 days vs mean 92.5. The distribution is skewed, so the median is the better "typical" value. A quarter of customers had been inactive for 142+ days.
- Frequency: 34.4% of customers ordered once and 19.2% twice, so **53.6% placed at most two orders**. The most active customer placed 209.

## Limitations

- 24.9% of rows had no CustomerID and were excluded, so guest or unidentified purchases aren't segmented.
- Wholesale customers inflate Monetary values. A B2B/B2C split would sharpen the segments.
- Because over a third of customers have exactly one order, the Frequency tie-break (`rank(method='first')`) places tied customers into different scores by row order.
- Segment rules use R and F only; M is scored but not used in the rules. Thresholds are a common convention, not fitted to this business.
- One year of data; no cost or margin data, so the revenue share isn't profit share.

## Files

| File | What it is |
|---|---|
| `rfm_segmentation.ipynb` | Full Colab notebook: loading, cleaning, RFM scoring, segments, chart |
| `rfm_segments.png` | Chart: share of customers vs share of revenue by segment |

## Tools

Python · pandas · matplotlib · Google Colab
