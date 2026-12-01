# BigQuery and Dataproc

BigQuery stores the tables and runs SQL. Dataproc runs Spark and Hadoop jobs on a managed cluster. They meet when a PySpark job needs rows that already live in BigQuery, or when a Spark result should land back in a BigQuery table.

Use one Google Cloud project for both sides. Set it before the `gcloud` commands in the lab:

```bash
export PROJECT_ID=YOUR_PROJECT_ID
gcloud config set project "${PROJECT_ID}"
```

Tables the job reads or writes belong in that project. After the R notebook has run, a small one is `YOUR_PROJECT_ID.iris_demo.iris` (150 rows; see [`r-bigquery`](../r-bigquery/)). Open clusters and jobs in the [Dataproc console](https://console.cloud.google.com/dataproc) for that project.

## The Spark BigQuery connector

The [spark-bigquery-connector](https://github.com/GoogleCloudDataproc/spark-bigquery-connector) is the bridge. A Spark DataFrame reads and writes with the standard data-source API:

```python
df = spark.read.format("bigquery").load("dataset.table")

df.write.format("bigquery").option(
    "temporaryGcsBucket", "your-temp-bucket"
).save("dataset.table")
```

On Dataproc image version 2.1 and later, the connector is already installed on the cluster. On older images, pass the connector jar when you submit the job:

```bash
gcloud dataproc jobs submit pyspark \
  --cluster "${CLUSTER_NAME}" \
  --jars gs://spark-lib/bigquery/spark-bigquery-latest_2.12.jar \
  your_job.py
```

## How a read works

Reads go through the BigQuery Storage Read API. BigQuery streams the columns you asked for, in parallel, as Apache Arrow or Avro. The connector pushes column selection and filter predicates down to BigQuery, so Spark receives the slice the job needs. The read path does not stage a copy of the table in Cloud Storage.

## How a write works

The connector offers two write methods.

**Indirect write** is the default. Spark writes the DataFrame to a temporary location in a Cloud Storage bucket, then the connector starts a BigQuery load job from those files. Set `temporaryGcsBucket` (or the Spark config `temporaryGcsBucket`) to a bucket your cluster can write. After the load finishes, the connector deletes the temporary files.

**Direct write** sends rows with the BigQuery Storage Write API and skips the Cloud Storage stage. Turn it on with `writeMethod` set to `direct`. Large direct writes can need a higher quota for concurrent write streams.

## When to use which service

Keep filters, joins, and aggregations in BigQuery when SQL expresses them cleanly. Move the work to Dataproc when you want Spark: custom Python transforms, large shuffles that you already have as PySpark, or a pipeline that also reads files from Cloud Storage. A typical job reads a BigQuery table, transforms the DataFrame, and writes a new table in the same project.

## Hands-on lab

Follow [Preprocessing BigQuery data with PySpark on Dataproc](https://codelabs.developers.google.com/codelabs/pyspark-bigquery#0) with `PROJECT_ID` set to your project. The lab creates a Dataproc cluster, submits a PySpark job with the connector, and reads BigQuery through the Storage API. Later steps count posts by subreddit and write a backfill extract out to Cloud Storage.

## Course

[Use Managed Spark to Load BigQuery](https://www.skills.google/focuses/102966?parent=catalog) (CBL531) is the serverless version of the same idea. You submit a Managed Spark batch job that reads an Avro file from Cloud Storage and loads it into BigQuery with the Spark BigQuery connector. The write goes through a temporary Cloud Storage bucket, then a BigQuery load job, which is the indirect write described above. The course runs in its own temporary project.
