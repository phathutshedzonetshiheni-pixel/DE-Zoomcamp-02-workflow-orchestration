# Module 2 Homework: Workflow Orchestration (DataTalksClub DE Zoomcamp 2026)

Solution for [Module 2 homework](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/02-workflow-orchestration/homework.md): extending NYC taxi ETL flows to include **2021** data and answering the quiz.

- **Course notes:** [02-workflow-orchestration](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/02-workflow-orchestration)
- **Submit:** [DE Zoomcamp 2026 – HW2](https://courses.datatalks.club/de-zoomcamp-2026/homework/hw2)

---

## Run Kestra in Docker

### 1. Optional: GCP secret via environment variable

Flows use `secret('GCP_CREDS')` for the GCP service account. In Kestra Community Edition, secrets are provided as **environment variables** (not the UI).

1. Copy the example env file and add your secret:
   ```bash
   cp .env.example .env
   ```
2. Base64-encode your GCP service account JSON:
   - **PowerShell:** `[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\to\your-key.json"))`
   - **Bash:** `base64 -w 0 path/to/your-key.json`
3. In `.env`, set the value (one line, no quotes):
   ```
   SECRET_GCP_CREDS=<paste the base64 string here>
   ```
   Do not commit `.env` (it is gitignored).

### 2. Start the stack

From this directory:

```bash
docker compose up -d
```

- **Kestra UI:** http://localhost:8090  
  Login: `admin@kestra.io` / `Admin1234!`
- **Kestra Postgres:** internal (used by Kestra)
- **pgdatabase (ny_taxi):** localhost:5432 (user `root`, password `root`, db `ny_taxi`) — started after Kestra
- **pgAdmin:** http://localhost:8085 — `admin@admin.com` / `root`

### 3. Namespace: DE Zoomcamp

All flows use the **`de.zoomcamp`** namespace (DE Zoomcamp). Create or use that namespace in the UI, then add flows from `flows/`. Configure the **KV store** for `de.zoomcamp` with: `GCP_PROJECT_ID`, `GCP_DATASET`, `GCP_BUCKET_NAME`, `GCP_LOCATION` (see [Quiz answers / GCP](#quiz-answers) section for values from 01-Docker-Terraform).

To stop:

```bash
docker compose down
```

---

## Assignment: Extend flows to include 2021

Data for 2021 exists from **2021-01-01** to **2021-07-31**. You need to process both **yellow** and **green** taxi for those 7 months.

**Homework hint (from the assignment):**

> Kestra makes that process really easy:
> 1. You can leverage the **backfill** functionality in the scheduled flow to backfill the data for the year 2021. Just make sure to select the time period for which data exists i.e. from **2021-01-01** to **2021-07-31**. Also, make sure to do the same for both **yellow** and **green** taxi data (select the right service in the `taxi` input).
> 2. Alternatively, run the flow manually for each of the seven months of 2021 for both yellow and green taxi data. **Challenge:** find out how to loop over the combination of Year–Month and taxi-type using a **ForEach** task which triggers the flow for each combination using a **Subflow** task.

### Option 1: Backfill with scheduled flow (09_gcp_taxi_scheduled)

1. Deploy the flow `09_gcp_taxi_scheduled` to Kestra (ensure GCP KV store and secrets are set).
2. In the Kestra UI, open the flow and use **Backfill** on the Schedule trigger (e.g. **green_schedule** or **yellow_schedule**).
3. Set the backfill range to **2021-01-01** to **2021-07-31**.
4. Run backfill once with **taxi = green**, then again with **taxi = yellow**.

### Option 2: ForEach + Subflow (10_taxi_backfill_2021_foreach) — challenge

The flow `10_taxi_backfill_2021_foreach` loops over all 14 combinations (7 months × 2 taxi types) and triggers `08_gcp_taxi` via **Subflow** for each. Run this flow once to backfill all 2021 data.

### Option 3: Manual runs with 08_gcp_taxi

Run `08_gcp_taxi` manually for each month (01–07) and each taxi type (yellow, green). The year input includes **2021**.

### BigQuery: "Table ... was not found in location US"

This usually means either the **dataset** or the **table** doesn’t exist yet.

1. **Check the dataset**  
   In [BigQuery](https://console.cloud.google.com/bigquery), select project **project-defa41ee-ee8e-43cd-851** and look in the left panel for the dataset you use (e.g. **nyc_taxi_trips**).  
   - If it’s missing: create a dataset with that ID in location **US** (Create dataset → choose location **US**).  
   - If you use a different name (e.g. **ny_taxi** from Terraform): use that name in your queries and in Kestra’s **GCP_DATASET** KV.

2. **Check the table**  
   Open that dataset and see if **yellow_tripdata** (or **green_tripdata**) is listed.  
   - If the table is missing: it is created by the flow when the BigQuery steps run. Run flow **08_gcp_taxi** (or **09** backfill) for at least one month so that **CREATE TABLE IF NOT EXISTS** and the merge run. If the flow always failed before the BigQuery step (e.g. at upload), fix that first so one run completes end-to-end.

3. **Use the same project/dataset in queries**  
   In your SQL, use the **exact** project and dataset where the flow writes (same as **GCP_PROJECT_ID** and **GCP_DATASET** in Kestra KV), for example:  
   `project-defa41ee-ee8e-43cd-851.nyc_taxi_trips.yellow_tripdata`  
   (replace **nyc_taxi_trips** with your dataset if it’s different.)

---

## Flows in this repo

| Flow | Description |
|------|-------------|
| `08_gcp_taxi` | Manual ETL: inputs `taxi`, `year`, `month`. Extended with year **2021**. Upload uses **GCloudCLI** + gsutil (10‑min timeouts) for large yellow files. Namespace: **de.zoomcamp** (DE Zoomcamp). |
| `09_gcp_taxi_scheduled` | Scheduled + backfill: uses `trigger.date`. Upload via **GCloudCLI** + gsutil for large files. Backfill 2021-01-01 to 2021-07-31 for green and yellow. Schedule uses `timezone: "America/New_York"`. Namespace: **de.zoomcamp**. |
| `10_taxi_backfill_2021_foreach` | ForEach over (taxi, year, month) for 2021 Jan–Jul; each iteration runs `08_gcp_taxi` via Subflow. Namespace: **de.zoomcamp**. |

---

## Quiz: How to find each solution

---

### Q1 – Yellow 2020, month 12: uncompressed file size of `yellow_tripdata_2020-12.csv`

**How to find it:**

1. In Kestra, run flow **08_gcp_taxi** with **taxi = yellow**, **year = 2020**, **month = 12**.
2. Open that execution → click the **extract** task.
3. In the task output, find the **output file** `yellow_tripdata_2020-12.csv` and check its **size** (uncompressed, in MiB).

**Answer:** 128.3 MiB

---

### Q2 – Rendered value of variable `file` when taxi=green, year=2020, month=04

**How to find it:**

- In flow **08_gcp_taxi**, the variable is:  
  `file: "{{inputs.taxi}}_tripdata_{{inputs.year}}-{{inputs.month}}.csv"`.
- Substitute: taxi=green, year=2020, month=04 → **`green_tripdata_2020-04.csv`**.

**Answer:** **green_tripdata_2020-04.csv**

---

### Q3 – Total rows for Yellow taxi, all CSV files in 2020

**How to find it:**

1. Ingest **all 12 months** of 2020 yellow data (run **08_gcp_taxi** 12 times: taxi=yellow, year=2020, month=01 … 12), or use **09_gcp_taxi_scheduled** backfill for 2020 with taxi=yellow.
2. In **BigQuery**, run (replace `YOUR_PROJECT` and `YOUR_DATASET` with yours):

   ```sql
   SELECT
     COUNT(*) AS total_rows
   FROM
     `YOUR_PROJECT.YOUR_DATASET.yellow_tripdata`
   WHERE
     EXTRACT(YEAR FROM tpep_pickup_datetime) = 2020;
   ```

3. Compare the result to the options and pick the **closest**.

**Answer:** 24,648,499

---

### Q4 – Total rows for Green taxi, all CSV files in 2020

**How to find it:**

1. Ingest all 12 months of 2020 **green** data (run **08_gcp_taxi** 12 times with taxi=green, year=2020, month=01…12, or backfill 2020 with 09 for green).
2. In **BigQuery** (replace `YOUR_PROJECT` and `YOUR_DATASET` with yours):

   ```sql
   SELECT
     COUNT(*) AS total_rows
   FROM
     `YOUR_PROJECT.YOUR_DATASET.green_tripdata`
   WHERE
     EXTRACT(YEAR FROM lpep_pickup_datetime) = 2020;
   ```

3. Pick the **closest** option.

**Answer:** 1,734,051

---

### Q5 – Yellow taxi, March 2021 CSV file: row count

**How to find it:**

1. Run **08_gcp_taxi** once with **taxi = yellow**, **year = 2021**, **month = 03** (or use 09 backfill for 2021-03 yellow).
2. In **BigQuery** (replace `YOUR_PROJECT` and `YOUR_DATASET` with yours):

   ```sql
   SELECT
     COUNT(*) AS total_rows
   FROM
     `YOUR_PROJECT.YOUR_DATASET.yellow_tripdata`
   WHERE
     filename = 'yellow_tripdata_2021-03.csv';
   ```

   Alternative (filter by March 2021 dates):

   ```sql
   SELECT
     COUNT(*) AS total_rows
   FROM
     `YOUR_PROJECT.YOUR_DATASET.yellow_tripdata`
   WHERE
     tpep_pickup_datetime >= '2021-03-01'
     AND tpep_pickup_datetime < '2021-04-01';
   ```

3. Pick the **closest** option.

**Answer:** 1,925,152

---

### Q6 – How to configure timezone to New York in a Schedule trigger?

**How to find it:**

- In Kestra, Schedule triggers use a **timezone** property with an **IANA** timezone name.
- New York → **America/New_York**.

**Answer:** Add a `timezone` property set to `America/New_York` in the Schedule trigger configuration.

---

## Submitting

- **Form:** [DE Zoomcamp 2026 – HW2](https://courses.datatalks.club/de-zoomcamp-2026/homework/hw2)
- Submit the link to this GitHub repository as required.

