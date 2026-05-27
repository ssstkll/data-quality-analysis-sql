# 🧹 Data Quality Analysis — World Layoffs Dataset

> SQL-based data quality analysis: identifying duplicates, null values, anomalies and data standardization

---

## Table of Contents
- [About](#about)
- [Dataset](#dataset)
- [What was done](#what-was-done)
  - [Step 0 — Create staging table](#step-0--create-staging-table)
  - [Step 1 — Duplicate detection](#step-1--duplicate-detection)
  - [Step 2 — Data standardization](#step-2--data-standardization)
  - [Step 3 — Null and blank values](#step-3--null-and-blank-values)
  - [Step 4 — Domain rule validation](#step-4--domain-rule-validation)
- [Results](#results)
- [Screenshots](#screenshots)
- [Stack](#stack)

---

## About

This project focuses on data quality assessment and cleaning of a real-world dataset about company layoffs worldwide. The goal was to identify and eliminate data quality issues — duplicates, null values, inconsistent formatting, and anomalies — which mirrors real data analyst tasks in production environments.

---

## Dataset

| Parameter | Value |
|-----------|-------|
| Source | [World Layoffs Dataset](https://www.kaggle.com/datasets/swaptr/layoffs-2022) |
| Rows | ~2,000 |
| Period | 2020–2023 |
| Domain | Tech industry layoffs |

---

## What was done

### Step 0 — Create staging table

Before any changes, a staging copy of the raw data was created. This is a critical best practice — the original table remains untouched throughout the entire cleaning process, so results can always be verified against the source.

```sql
SELECT *
INTO layoffs_staging
FROM [dbo].[layoffs]
WHERE 1 = 0;

INSERT [dbo].[layoffs_staging]
SELECT * FROM [dbo].[layoffs];
```

<!-- Вставь скриншот: SELECT * FROM layoffs_staging — первые строки сырых данных -->
![Raw staging data](screenshots/01_raw_data.png)

---

### Step 1 — Duplicate detection

Used `ROW_NUMBER()` window function with `PARTITION BY` across all key columns. Any record where `row_num > 1` is a full duplicate. Before deleting, specific companies were manually verified to confirm the logic was correct.

```sql
-- Identify and preview duplicates
WITH duplicate_cte AS (
    SELECT *,
        ROW_NUMBER() OVER(
            PARTITION BY company, location, industry,
                         total_laid_off, percentage_laid_off,
                         [date], stage, country, funds_raised_millions
            ORDER BY company
        ) AS row_num
    FROM [dbo].[layoffs_staging]
)
SELECT * FROM duplicate_cte
WHERE row_num > 1;

-- Delete confirmed duplicates
WITH duplicate_cte AS (
    SELECT *,
        ROW_NUMBER() OVER(
            PARTITION BY company, location, industry,
                         total_laid_off, percentage_laid_off,
                         [date], stage, country, funds_raised_millions
            ORDER BY company
        ) AS row_num
    FROM [dbo].[layoffs_staging]
)
DELETE FROM duplicate_cte
WHERE row_num > 1;
```

> **Finding:** several companies had fully duplicated rows caused by repeated data entry. All confirmed duplicates were removed after manual verification.

<!-- Вставь скриншот: результат WHERE row_num > 1 — список найденных дубликатов -->
![Duplicates found](screenshots/02_duplicates.png)

---

### Step 2 — Data standardization

Multiple inconsistencies were found across different columns — extra spaces, encoding issues, variant spellings, and wrong data types.

```sql
-- 2.1 Trim whitespace from company names
UPDATE [dbo].[layoffs_staging]
SET company = TRIM(company);

-- 2.2 Unify inconsistent industry names
-- Found: 'Crypto', 'Crypto Currency', 'CryptoCurrency'
UPDATE [dbo].[layoffs_staging]
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%';

-- 2.3 Fix encoding issues in location names
-- Found: 'Düsseldorf' stored as 'D_sseldorf'
UPDATE [dbo].[layoffs_staging]
SET location = 'Dusseldorf'
WHERE location LIKE 'D_sseldorf%';

-- 2.4 Convert date from string to DATE type
UPDATE [dbo].[layoffs_staging]
SET [date] = TRY_CONVERT(DATE, [date], 101)
WHERE TRY_CONVERT(DATE, [date], 101) IS NOT NULL;

ALTER TABLE layoffs_staging
DROP COLUMN [date];
```

> **Finding:** date column was stored as a string, making date-based filtering and sorting unreliable. Industry had 3 variants for the same category. Location names had encoding artifacts from the data source.

<!-- Вставь скриншот: DISTINCT industry до и после — видно как значения объединились -->
![Standardization](screenshots/03_standardization.png)

---

### Step 3 — Null and blank values

Two types of null issues were handled separately: rows with no useful data at all, and rows where industry was missing but could be recovered from other records of the same company.

```sql
-- 3.1 Find rows with no meaningful data
SELECT *
FROM [dbo].[layoffs_staging]
WHERE total_laid_off = 'NULL'
AND percentage_laid_off = 'NULL';

-- 3.2 Fill missing industry via self-JOIN
-- Logic: if company X has industry filled in row A,
-- use that value to fill row B of the same company
UPDATE t1
SET t1.industry = t2.industry
FROM [dbo].[layoffs_staging] t1
JOIN [dbo].[layoffs_staging] t2
    ON t1.company = t2.company
WHERE (t1.industry IS NULL OR t1.industry = 'NULL' OR t1.industry = '')
  AND (t2.industry IS NOT NULL AND t2.industry != 'NULL' AND t2.industry != '');
```

> **Finding:** some companies appeared multiple times in the dataset — one record had industry filled, another didn't. Self-JOIN allowed recovering missing values without external data sources instead of simply dropping those rows.

<!-- Вставь скриншот: self-JOIN результат — t1.industry пустое vs t2.industry заполненное -->
![Null values](screenshots/04_nulls.png)

---

### Step 4 — Domain rule validation

After structural cleaning, data was checked against business rules — valid ranges, logical constraints, and anomalies.

```sql
-- Negative layoff numbers (domain violation)
SELECT * FROM [dbo].[layoffs_staging]
WHERE total_laid_off < 0;

-- Percentage outside valid range 0-1
SELECT * FROM [dbo].[layoffs_staging]
WHERE percentage_laid_off < 0 OR percentage_laid_off > 1;

-- Future dates (anomaly)
SELECT * FROM [dbo].[layoffs_staging]
WHERE TRY_CAST([date] AS DATE) > GETDATE();
```

> **Finding:** domain validation is the final quality gate — it catches values that are technically valid (not null, correct type) but logically impossible for the business context.

<!-- Вставь скриншот: финальный SELECT * FROM layoffs_staging — чистые данные -->
![Clean data](screenshots/05_clean_data.png)

---

## Results

| Issue | Found | Action |
|-------|-------|--------|
| Duplicate rows | ✅ | Removed via `ROW_NUMBER()` window function |
| Null values in `industry` | ✅ | Recovered via self-JOIN |
| Inconsistent industry names | ✅ | Standardized with `LIKE` + `UPDATE` |
| Encoding issues in locations | ✅ | Fixed manually |
| Wrong data type for date | ✅ | Converted to `DATE` via `TRY_CONVERT` |
| Rows with no meaningful data | ✅ | Identified and flagged |

---

## Screenshots

| Step | Screenshot |
|------|------------|
| Raw data | ![](screenshots/01_raw_data.png) |
| Duplicates found | ![](screenshots/02_duplicates.png) |
| Standardization | ![](screenshots/03_standardization.png) |
| Null values | ![](screenshots/04_nulls.png) |
| Clean data | ![](screenshots/05_clean_data.png) |

---

## Stack

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoft-sql-server&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-blue?style=flat)
![SSMS](https://img.shields.io/badge/SSMS-grey?style=flat)

- **SQL Server** — database engine
- **SQL Server Management Studio (SSMS)** — IDE
- **T-SQL** — window functions (`ROW_NUMBER`, `PARTITION BY`), CTEs, self-JOINs, `TRY_CONVERT`, `TRY_CAST`

---

## How to run

1. Download the dataset from Kaggle (link above)
2. Import CSV into SQL Server as table `layoffs`
3. Run `Project.sql` step by step — each section is commented

---

*Project based on a real data cleaning workflow used in production data pipelines.*
