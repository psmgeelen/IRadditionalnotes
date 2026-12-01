# Generate BigQuery SQL with Gemini

Gemini in BigQuery writes the SQL from a plain-English question. You describe the result you want, review the statement it proposes, and run it in BigQuery Studio. The same assistance can complete a query as you type, explain a statement, and suggest a fix when a query fails.

Use these notes in your own Google Cloud project.

## Turn it on

An administrator enables Gemini in BigQuery on your project and grants you the Gemini for Google Cloud User role, `roles/cloudaicompanion.user`, on that project. Prompts are in English.

Open [BigQuery Studio](https://console.cloud.google.com/bigquery) and select your project. In the toolbar, open Gemini and leave these SQL features selected:

- SQL generation, including the SQL generation tool
- Auto-completion
- Explanation

Gemini reads the table schema, and the column descriptions on that schema, so it can match your question to real fields. Prompts and responses are not used to train Google's models unless an administrator opts the project in.

## Three ways to ask for a query

**SQL generation tool.** Next to the query editor, open the SQL generation tool. Type a question about a table you recently viewed, or pick one of the suggested prompts. Choose **Generate**. You can then:

- Insert the statement into the editor and run it
- Edit the prompt and generate again
- Change which tables Gemini used as context
- Read a short natural-language summary of the query
- Add a refinement such as "limit to 1000" and compare the diff

**A comment in the editor.** Open a SQL query tab and write a `#` comment that states the question. Press Enter. Accept the suggestion with Tab. A longer prompt can span several lines if each line starts with `#`.

**Gemini Cloud Assist.** From the assist panel you can ask for a new query against the project's data. This feature is in preview. Review the statement, then accept it or accept and run it.

After the notebook in [`r-bigquery`](../r-bigquery/) has uploaded iris, name that table in the prompt, and name the columns (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`) when you want a specific field:

```sql
# Mean petal_length and row count by species
# from `YOUR_PROJECT_ID.iris_demo.iris`
```

Any other table in your project works the same way. Put the fully qualified name in backticks: `` `YOUR_PROJECT_ID.DATASET.TABLE` ``. The knitted report with the same aggregation is [`iris-bigquery.html`](../r-bigquery/iris-bigquery.html).

## While you are already writing SQL

Auto-completion offers the next part of a statement from the query already in the editor. Select a finished query and ask Gemini to explain it in everyday language. If the job fails, ask Gemini to explain the error and propose a corrected statement. Read the proposal before you run it.

## Write prompts that come back accurate

- Name the table, for example `` `YOUR_PROJECT_ID.iris_demo.iris` ``, when you know which one you want.
- When a column name is easy to misread, say which column you mean and what it represents.
- Add column descriptions on the table. Gemini uses them when it generates SQL.
- Treat the result as a draft. The same prompt can produce different SQL on a later try, and a suggestion can look right and still be wrong. Run it only after you have checked the tables, filters, and aggregations.

## Documentation

The full walkthrough, including Python and PySpark generation in BigQuery notebooks, is [Write queries with Gemini assistance](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini).
