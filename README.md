# 🐼 Pandas-notes-and-exercises
-Pandas is a Python library used for working with data sets
```python
import pandas as pd
import numpy as np
```
🔹 Basics
```python
# Create Series
s = pd.Series([1, 2, 3, np.nan], name="numbers")

# Create DataFrame
df = pd.DataFrame({
    "A": [1, 2, np.nan],
    "B": ["x", "y", "z"],
    "C": pd.date_range("20230101", periods=3)
})

# From CSV/Excel
df = pd.read_csv("file.csv")
df = pd.read_excel("file.xlsx")

# Save
df.to_csv("out.csv", index=False)
df.to_excel("out.xlsx", index=False)
```
🔹 Inspect Data
```python
df.head()        # first 5 rows
df.tail(3)       # last 3 rows
df.shape         # (rows, cols)
df.info()        # summary
df.describe()    # statistics
df.dtypes        # column types
df.columns       # column names
df.index         # row index
```
🔹 Selection & Indexing
```python
df["A"]            # single column (Series)
df[["A","B"]]      # multiple columns (DataFrame)
df.loc[0, "A"]     # label-based
df.iloc[0, 0]      # position-based
df.loc[0:2, "A":"B"]   # slice by labels
df.iloc[0:2, 0:2]      # slice by positions
df.query("A > 1")      # SQL-like query
```
🔹 Filtering
```python
df[df["A"] > 1]                # boolean indexing
df[(df["A"] > 1) & (df["B"]=="y")]
df["A"].between(1,2)           # range filter
df["B"].isin(["x","z"])        # membership
```
🔹 Adding & Modifying
```python
df["D"] = df["A"] * 2          # new column
df["E"] = df["B"].map(str.upper)
df["F"] = df.apply(lambda x: x["A"] + len(x["B"]), axis=1)

df.rename(columns={"A":"Alpha"}, inplace=True)
df.drop("B", axis=1, inplace=True)   # drop column
df.drop(0, axis=0, inplace=True)     # drop row
```
🔹 Handling Missing Data
```python
df.dropna()                     # drop rows with NaN
df.fillna(0)                    # replace NaN with value
df["A"].fillna(df["A"].mean())  # fill with mean
df.isna().sum()                 # count NaN per column
```
🔹 Grouping & Aggregation
```python
df.groupby("B")["A"].mean()          # group by column
df.groupby("B").agg({"A":["mean","sum"]})
df["A"].value_counts()               # frequency counts
```
🔹 Sorting
```python
df.sort_values("A")                  # sort ascending
df.sort_values("A", ascending=False) # descending
df.sort_index()                      # sort by row index
```
🔹 Merging & Joining
```python
# Concat
pd.concat([df1, df2], axis=0)   # stack rows
pd.concat([df1, df2], axis=1)   # stack columns

# Merge (SQL-style)
pd.merge(df1, df2, on="key")
pd.merge(df1, df2, on="key", how="left")   # left join
```
🔹 Useful Methods
```python
df["A"].unique()          # unique values
df["A"].nunique()         # number of unique
df["A"].mode()            # most frequent value
df.sample(5)              # random sample
df.corr()                 # correlation matrix
df.nlargest(3, "A")       # top 3 rows by column A
```
🔹 Date Handling
```python
df["C"] = pd.to_datetime(df["C"])
df["year"] = df["C"].dt.year
df["month"] = df["C"].dt.month
df["weekday"] = df["C"].dt.day_name()
```
🔹 Tricks & Tips
```python
# Convert datatypes
df = df.astype({"A":"int"})

# Apply function to all columns
df.applymap(lambda x: str(x).upper())

# Pivot tables
df.pivot_table(index="B", values="A", aggfunc="mean")

# Cumulative operations
df["A"].cumsum()
df["A"].cummax()
```
✅ Pandas is all about tabular data manipulation.

#Exercises
```python
# Assign dataframe named `df` out of the following list of dictionaries
items = [
    {"item name": "USB cable", "price": "$10.99", "type": "USB C to USB C"},
    {"item name": "USB cable", "price": "$10.99", "type": "USB A to USB C"},
    {"item name": "Batteries", "price": "$9.99", "type": "AA"},
    {"item name": "Batteries", "price": "$8.99", "type": "AAA"},
    {"item name": "Mouse", "price": "$12.99", "type": "Wireless USB"},
]

df = pd.DataFrame(items)
pd.DataFrame(items)
```
```python
# Rename the item name column to item_name
df=df.rename(columns= {"item name" : "item_name"})
```
```python
# Add a column named units_sold to this dataframe and assign the values [41, 113, 54, 35, 22]
df["units_sold"] = [41, 113, 54, 35, 22]
print(df)
```
```python
# Convert the price column into a float data type. First replace $ and then convert to folat.
price = df.price.str.replace("$","")
df["price"] = price.astype(float)
print(df)
```
```python
# Create a new column named "total_revenue" that holds the `price` column times the `units_sold` column
df["total_revenue"] = df["price"] * df["units_sold"]
print(df)
```
```python
# Use `pd.read_csv` to read `"penguins.csv"` into a dataframe variable named `penguins`
df = pd.read_csv("penguins.csv")
```
```python
# Use .isna to count the number of missing values by column
df.isna().value_counts()
```
```python
# Write the pandas necessary to get the proportion of missing values by row.
# Store this to a variable named `percent_missing_by_row`
df["percent_missing_by_row"] = (df.isna().mean(axis=1))*100
df.head()
```
```python
# Sort the `percent_missing_by_row` series in descending order
# How many of the rows are mostly empty
df.loc[df["percent_missing_by_row"] > 0].sort_values(by="percent_missing_by_row", ascending=False)
```
