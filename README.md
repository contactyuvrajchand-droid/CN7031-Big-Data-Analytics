# CN7031 — Big Data Analytics

University of East London | 2026–27

AI-assisted lab study solutions for Weeks 2–9, including the optional Week 5 lab, and the unchanged submitted coursework. Week 1 was intentionally omitted.

## Labs

| Week | Notebook topic | Description |
|---|---|---|
| 02 | [Hadoop HDFS](week-02-hdfs/) | Manage HDFS directories, upload, archive and retrieve files, inspect storage metadata and policies. |
| 03 | [Apache Sqoop](week-03-sqoop/) | Import MySQL retail data into HDFS, query with SQL, export and verify the database round trip. |
| 04 | [Apache Hive and Pig](week-04-pig-hive/) | HiveQL tables, joins, window functions, ORC, partitioning, bucketing and Pig word counts. |
| 05 | [Spark DataFrames and SQL](week-05-spark-sql/) | FIFA player analysis, DataFrame transformations, SQL aggregations and plots. |
| 05 | [Optional unstructured Hadoop](week-05-extra-hadoop/) | Parse generated web logs with Hive RegexSerDe, compare CSV and Parquet, calculate traffic and error summaries. |
| 06 | [Data Source API and RDD](week-06-data-source-rdd/) | Analyse KDD network records, compare file formats, inspect partition pruning and apply RDD operations. |
| 07 | [Hugging Face and Parquet](week-07-parquet/) | Load IMDb with the datasets library, write/read Parquet and use the Hugging Face Spark connector. |
| 08 | [Advanced Spark RDD](week-08-advanced-rdd/) | Compare RDD and DataFrame operations on full KDDCup data. |
| 09 | [Unstructured Spark](week-09-unstructured-spark/) | Analyse GHTorrent logs with RDDs, DataFrames, regular expressions and log-level counts. |

## Coursework

[Original submission](coursework/113_CN7031.html) (unchanged).

## Run

Open each notebook in Google Colab, upload the indicated datasets, then run all cells in a fresh CPU runtime. The repository contains nine notebooks with exercise code filled in. See [validation](VALIDATION.md) for the actual checks and limitations. The oversized GHTorrent log is not included.

## Attribution and sharing

The university teaching material retains its original attribution. The added solutions are AI-assisted study code, not evidence of independently completed or executed labs. Keep this repository private unless you have permission to share course materials, datasets and assessment files.
