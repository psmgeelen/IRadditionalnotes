# IR additional notes

Short notes for BigQuery, Dataproc, and Gemini. Use your own Google Cloud project. Each folder stands on its own.

## R and BigQuery

[`r-bigquery`](r-bigquery/) is an R Markdown notebook. It loads the built-in iris data with the tidyverse, uploads it to `YOUR_PROJECT_ID.iris_demo.iris`, queries it back with `dbplyr` pipes, and plots the result with ggplot2.

The knitted report is [`r-bigquery/iris-bigquery.html`](r-bigquery/iris-bigquery.html). A knit writes 150 rows, with columns `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, and `species`. Re-knitting replaces those rows in your project.

Copy [`r-bigquery/.env.template`](r-bigquery/.env.template) to `r-bigquery/.env` and set `GCP_PROJECT` to your project ID before you knit. `.env` is gitignored. Keep credentials out of this repo.

## BigQuery and Dataproc

[`bigquery-dataproc`](bigquery-dataproc/) explains how a PySpark job on Dataproc reads and writes BigQuery through the Spark BigQuery connector, and points at the [PySpark BigQuery codelab](https://codelabs.developers.google.com/codelabs/pyspark-bigquery#0). Set `PROJECT_ID` to your project before the `gcloud` commands.

## BigQuery and Gemini

[`bigquery-gemini`](bigquery-gemini/) is a rundown of generating SQL in BigQuery Studio with Gemini: the SQL generation tool, comment prompts, and checking the statement before you run it. The product walkthrough is [Write queries with Gemini assistance](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini). After a knit, prompts can target `` `YOUR_PROJECT_ID.iris_demo.iris` ``.

## Training

These Google Skills labs each open a temporary project of their own. They do not write into the project you use for the notes above.

- [Create and execute a SQL workflow in Dataform](https://www.skills.google/focuses/77087?parent=catalog) (OCBL431). Create a Dataform repository and run a SQLX workflow that loads a BigQuery table.
- [Use Data Canvas to Visualize and Design Queries](https://www.skills.google/focuses/104669?parent=catalog) (GSP1259). Join tables in BigQuery Data Canvas, prompt Gemini for the next query, and chart the result.
- [Getting Started with Cloud Data Fusion](https://www.skills.google/focuses/12358?parent=catalog) (OCBL161). Create a Data Fusion instance and run the sample pipeline into BigQuery.
- [Exploring the Lineage of Data with Cloud Data Fusion](https://www.skills.google/focuses/12374?parent=catalog) (OCBL168). Run two pipelines and inspect dataset and field lineage. Lineage in this lab requires the Enterprise edition.
- [Redacting Confidential Data within your Pipelines in Cloud Data Fusion](https://www.skills.google/focuses/12373?parent=catalog) (OCBL167). Mask phone numbers and email addresses in a pipeline with the Sensitive Data Protection plugin.
- [Creating a Data Warehouse Through Joins and Unions](https://www.skills.google/focuses/3640?parent=catalog) (GSP413). Build reporting tables in BigQuery with joins, unions, and table wildcards.

The learning path [Gemini in BigQuery](https://www.skills.google/paths/1803) continues from the Gemini notes in this repo. It covers Gemini assistance in BigQuery, calling Gemini models from BigQuery, and embeddings, vector search, and retrieval-augmented generation.
