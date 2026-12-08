# 01 - PySpark Foundations & Core Execution Model

This notebook covers the foundational mechanics of Apache Spark using healthcare claim examples, focusing on how Spark builds, optimizes, and executes distributed data transformations[cite: 2].

## Key Concepts Covered

* **SparkSession Setup (Windows & Local Mode):** Configuring `HADOOP_HOME`, driver host bindings, and inspecting the local Spark UI (`http://127.0.0.1:4040`)[cite: 2].
* **DataFrame Creation & Schema Inspection:** Building DataFrames from Python collections and inspecting inferred data types with `.printSchema()`[cite: 2].
* **Data Type Casting:** Parsing string dates into native Spark `DateType` columns using `F.to_date()`[cite: 2].
* **Lazy Evaluation & Immutability:** Demonstrating how transformations like `.filter()` build a logical plan without executing until an action (`.count()`, `.show()`) is triggered[cite: 2].
* **Null Handling & Conditional Aggregation:** Detecting missing values with `.isNull()` and counting nulls across columns using boolean-to-integer casting[cite: 2].
* **Driver vs. Executor Actions:** Understanding the difference between safe single-row retrieval (`.first()`) and memory-intensive driver collection (`.collect()`)[cite: 2].
* **Deduplication & Execution Plans:** Checking key uniqueness with `.dropDuplicates()` and reading physical execution plans (shuffles, `Exchange`, `HashAggregate`) via `.explain("formatted")`[cite: 2].

## How to Run

1. Ensure PySpark and Java (JDK 11/17) are installed in your Python environment[cite: 1, 2].
2. Open `pyspark_foundations_practice.ipynb` in Jupyter Lab or VS Code and run all cells sequentially[cite: 2].
