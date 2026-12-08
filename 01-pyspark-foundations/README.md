# 01 - PySpark Foundations & Core Execution Model

This notebook covers the foundational mechanics of Apache Spark using healthcare claim examples, focusing on how Spark builds, optimizes, and executes distributed data transformations.

## Key Concepts Covered

* **SparkSession Setup (Windows & Local Mode):** Configuring `HADOOP_HOME`, driver host bindings, and inspecting the local Spark UI (`http://127.0.0.1:4040`).
* **DataFrame Creation & Schema Inspection:** Building DataFrames from Python collections and inspecting inferred data types with `.printSchema()`.
* **Data Type Casting:** Parsing string dates into native Spark `DateType` columns using `F.to_date()`.
* **Lazy Evaluation & Immutability:** Demonstrating how transformations like `.filter()` build a logical plan without executing until an action (`.count()`, `.show()`) is triggered.
* **Null Handling & Conditional Aggregation:** Detecting missing values with `.isNull()` and counting nulls across columns using boolean-to-integer casting.
* **Driver vs. Executor Actions:** Understanding the difference between safe single-row retrieval (`.first()`) and memory-intensive driver collection (`.collect()`).
* **Deduplication & Execution Plans:** Checking key uniqueness with `.dropDuplicates()` and reading physical execution plans (shuffles, `Exchange`, `HashAggregate`) via `.explain("formatted")`.

## How to Run

1. Ensure PySpark and Java (JDK 11/17) are installed in your Python environment.
2. Open `pyspark_foundations_practice.ipynb` in Jupyter Lab or VS Code and run all cells sequentially.
