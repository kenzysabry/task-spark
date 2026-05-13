# 🔥 PySpark Practice Tasks

Hands-on PySpark exercises covering RDD operations and DataFrame manipulations using Apache Spark.

## 📋 What's Inside

### Part 1 — RDD Operations
- Create an RDD from a range of numbers (1–50) using NumPy
- Compute **sum, average, max, min, and count**
- Filter and count **even vs. odd** numbers

### Part 2 — DataFrame with People Data
- Build a DataFrame from a list of `(Name, Age)` tuples
- Find the **oldest and youngest** person
- Get **distinct names** and remove duplicates
- Filter people **above a certain age**

### Part 3 — Employee DataFrame
- Create a structured DataFrame with `id, name, age, salary`
- Select specific columns (`name`, `salary`)
- Compute **average salary**
- Filter employees **older than 28**
- Count **distinct names**
- **Group by name** and find average salary per person

### Part 4 — Handling Null Values
- Load a CSV file with missing data (`NullData.csv`)
- Compute **average sales** ignoring nulls
- Replace null names with `"Unknown"`
- Fill null sales with the **column average**

## 🛠️ Tech Stack

- Python 3
- Apache Spark (PySpark)
- NumPy
- Google Colab

## 🚀 How to Run

1. Open the notebook in **Google Colab**
2. Install PySpark if needed:
   ```bash
   pip install pyspark
   ```
3. Run cells in order from top to bottom

## 📁 Files

| File | Description |
|------|-------------|
| `Tasksolve.ipynb` | Main notebook with all solutions |
| `NullData.csv` | Sample CSV with null values (used in Part 4) |

## 💡 Key Concepts Practiced

- `sc.parallelize()` — creating RDDs
- `.filter()`, `.map()`, `.reduce()` — RDD transformations
- `SparkSession` & `DataFrame` API
- `.groupBy()`, `.agg()`, `.distinct()`
- `.fillna()` for handling missing data
