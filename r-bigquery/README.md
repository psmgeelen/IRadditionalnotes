# Iris in BigQuery from R

This folder is a small R Markdown notebook that loads the built-in `iris` data, uploads it to BigQuery, reads it back, and plots it with ggplot2.

Uploads and queries bill the project in `.env` and store the table in the dataset `iris_demo`, location `US`.

After a knit, open `YOUR_PROJECT_ID.iris_demo.iris` in [BigQuery Studio](https://console.cloud.google.com/bigquery).

## Rendered report

[`iris-bigquery.html`](iris-bigquery.html) is the knit of [`iris-bigquery.Rmd`](iris-bigquery.Rmd). The plots are embedded in that file.

The report shows the 150 iris rows. The grouped query, run in BigQuery, returns:

| species | mean petal length | rows |
| --- | ---: | ---: |
| setosa | 1.46 | 50 |
| versicolor | 4.26 | 50 |
| virginica | 5.55 | 50 |

Each knit uses `WRITE_TRUNCATE`, so the table is replaced with these same 150 rows.

## Setup

1. Install the packages the notebook loads: `tidyverse`, `bigrquery`, `dbplyr`, `DBI`, and `rmarkdown`. Knitting also needs [Pandoc](https://pandoc.org/) on `PATH` (`pandoc -v`).
2. Copy the template and set `GCP_PROJECT` to your project ID:

   ```bash
   cp .env.template .env
   ```

   `.env` is gitignored. Keep credentials out of the repo. If `GCP_PROJECT` is already set in the environment, `readRenviron()` keeps that value, so unset it first when you want the file to win.
3. Authenticate as a user who can create the `iris_demo` dataset and run BigQuery jobs in your project (`bigquery.jobs.create`):

   ```bash
   gcloud auth application-default login
   gcloud config set project YOUR_PROJECT_ID
   ```

   To use a service-account key instead, set `GOOGLE_APPLICATION_CREDENTIALS` in `.env` to the JSON file path. `readRenviron()` leaves a value that is already set in the environment.
4. From this directory, knit the notebook. The working directory must be this folder so `readRenviron(".env")` finds `.env`.

   ```bash
   Rscript -e 'rmarkdown::render("iris-bigquery.Rmd")'
   ```

The notebook stops with a clear message if `.env` is missing or `GCP_PROJECT` is empty.

## Columns

The notebook renames `Sepal.Length` to `sepal_length` before the upload, because BigQuery treats a dot as a nested-field separator. Species is stored as text. The table columns are `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, and `species`.
