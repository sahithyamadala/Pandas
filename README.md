# Pandas Advanced Functions Cheat Sheet

This README covers commonly used advanced Pandas functions with simple explanations and examples.

---

# 1. rank()

### Purpose
Assigns a rank based on values.

### Example

| Name | Revenue |
|------|--------:|
| Rahul | 1000 |
| Priya | 3000 |
| Amit | 2000 |

```python
merged_df["Rank"] = merged_df["Revenue"].rank(ascending=False)
```

### Output

| Name | Revenue | Rank |
|------|--------:|-----:|
| Priya | 3000 | 1 |
| Amit | 2000 | 2 |
| Rahul | 1000 | 3 |

### Use Cases
- Customer Ranking
- Student Ranking
- Employee Salary Ranking

---

# 2. cut()

### Purpose
Divides continuous numerical values into fixed intervals.

```python
merged_df["RevenueGroup"] = pd.cut(
    merged_df["Revenue"],
    bins=3,
    labels=["Low","Medium","High"]
)
```

### Example

Revenue

```
100
250
500
800
1200
```

Output

```
Low
Low
Medium
High
High
```

### Use Cases

- Salary Category
- Revenue Category
- Marks Classification

---

# 3. qcut()

### Purpose
Splits data into equal-sized groups (quantiles).

```python
merged_df["RevenueQuartile"] = pd.qcut(
    merged_df["Revenue"],
    q=4,
    labels=["Q1","Q2","Q3","Q4"]
)
```

### Difference

| cut() | qcut() |
|--------|---------|
| Equal value ranges | Equal number of observations |

### Use Cases

- Customer Segmentation
- Income Quartiles
- Risk Classification

---

# 4. shift()

### Purpose
Moves data up or down.

```python
merged_df["PreviousRevenue"] = merged_df["Revenue"].shift(1)
```

### Example

| Revenue | PreviousRevenue |
|--------:|----------------:|
|100|NaN|
|200|100|
|300|200|
|400|300|

### Use Cases

- Previous Day Sales
- Previous Stock Price
- Previous Month Revenue

---

# 5. diff()

### Purpose
Calculates difference with previous row.

```python
merged_df["Difference"] = merged_df["Revenue"].diff()
```

### Example

| Revenue | Difference |
|--------:|-----------:|
|100|NaN|
|200|100|
|350|150|
|300|-50|

### Use Cases

- Sales Increase
- Profit Difference
- Temperature Change

---

# 6. pct_change()

### Purpose
Calculates percentage change between consecutive rows.

```python
merged_df["Growth"] = merged_df["Revenue"].pct_change()*100
```

### Example

| Revenue | Growth |
|--------:|-------:|
|100|NaN|
|200|100%|
|300|50%|
|150|-50%|

### Use Cases

- Revenue Growth
- Stock Returns
- Monthly Growth

---

# 7. rolling()

### Purpose
Applies calculations over a moving window.

```python
merged_df["RollingAvg"] = merged_df["Revenue"].rolling(3).mean()
```

### Example

Revenue

```
100
200
300
400
500
```

Rolling Mean

```
NaN
NaN
200
300
400
```

### Use Cases

- Moving Average
- Sales Trend
- Stock Analysis

---

# 8. expanding()

### Purpose
Calculates cumulative statistics from the beginning.

```python
merged_df["RunningAvg"] = merged_df["Revenue"].expanding().mean()
```

### Example

| Revenue | RunningAvg |
|--------:|-----------:|
|100|100|
|200|150|
|300|200|
|400|250|

### Use Cases

- Running Average
- Cumulative Mean
- Running Statistics

---

# 9. sample()

### Purpose
Returns random rows.

```python
merged_df.sample(5)
```

### Use Cases

- Testing
- Data Inspection
- Random Sampling

---

# 10. unique()

### Purpose
Returns unique values.

```python
merged_df["City"].unique()
```

### Output

```
Hyderabad
Delhi
Mumbai
Chennai
```

### Use Cases

- Unique Cities
- Unique Products
- Unique Categories

---

# 11. nunique()

### Purpose
Counts unique values.

```python
merged_df["City"].nunique()
```

### Output

```
4
```

### Use Cases

- Count Unique Customers
- Count Unique Products
- Count Unique Categories

---

# 12. where()

### Purpose
Keeps values satisfying a condition and replaces the rest.

```python
merged_df["Revenue"] = merged_df["Revenue"].where(
    merged_df["Revenue"] > 500,
    0
)
```

### Example

| Revenue | Result |
|--------:|-------:|
|200|0|
|700|700|
|450|0|

### Use Cases

- Conditional Replacement
- Data Cleaning
- Business Rules

---

# 13. mask()

### Purpose
Opposite of where().

```python
merged_df["Revenue"] = merged_df["Revenue"].mask(
    merged_df["Revenue"] > 500,
    0
)
```

### Example

| Revenue | Result |
|--------:|-------:|
|200|200|
|700|0|
|450|450|

### Use Cases

- Hide High Values
- Threshold Filtering
- Data Transformation

---

# 14. clip()

### Purpose
Limits values to a specified range.

```python
merged_df["Price"] = merged_df["Price"].clip(
    lower=100,
    upper=1000
)
```

### Example

| Price | Clipped |
|------:|--------:|
|50|100|
|600|600|
|1500|1000|

### Use Cases

- Remove Outliers
- Limit Prices
- Normalize Values

---

# Interview Priority

## Must Know ⭐⭐⭐⭐⭐

- rank()
- cut()
- qcut()
- shift()
- diff()
- pct_change()
- rolling()

---

## Good to Know ⭐⭐⭐⭐

- expanding()
- sample()
- unique()
- nunique()

---

## Nice to Know ⭐⭐⭐

- where()
- mask()
- clip()

---

# Learning Outcome

After completing this project, you will have practiced:

- Data Cleaning
- Data Transformation
- GroupBy & Aggregation
- Merge & Join
- String Operations
- Datetime Handling
- Pivot Tables
- Crosstab
- Apply & Lambda
- Ranking
- Window Functions
- Data Binning
- Random Sampling
- Advanced Data Analysis

These functions cover the majority of Pandas features used in Data Analysis, Machine Learning preprocessing, and technical interviews.
