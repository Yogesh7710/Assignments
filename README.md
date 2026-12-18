# MovieLens Analytics — Big Data Management with Spark SQL

An end-to-end ELT pipeline for the **MovieLens** dataset (62,423 movies,
1,093,360 user-applied tags and the 1,128-tag "tag genome" vocabulary),
built and run **entirely with SQL on Databricks** — ingest, cleaning,
integration and analysis. No Python anywhere in the pipeline.

## What this project does

| Stage | Notebook | Description |
|-------|----------|-------------|
| Ingest + clean | `databricks_sql/1_SETUP_INGEST_SQL.py` | Fresh-start cleanup, CSV → bronze Delta tables via `read_files`, silver cleaning (year parsing, genre splitting, tag normalisation, year partitioning) |
| Analysis | `databricks_sql/2_QUESTIONS_SQL.py` | The 8 analysis questions, one SQL query each |
| Charts | Databricks UI | Built-in visualisation editor on the query results — no code |

## Architecture

```
upload/*.csv  →  bronze.raw_data   →  bronze.*            →  silver.*                    →  query results
(browser        (Unity Catalog      (raw Delta tables,      (clean + integrated,           (8 SQL queries,
 upload, once)    volume)             via read_files)         tags partitioned by year)      charts in UI)
```





Step-by-step with screenshots-level detail:
**[docs/DATABRICKS_GUIDE.md](docs/DATABRICKS_GUIDE.md)**.
For the video-call defence: **[docs/VIVA_CHEATSHEET.md](docs/VIVA_CHEATSHEET.md)**.

## Key results

- **Drama** is the largest genre: 25,606 movies (41% of the catalogue)
- 45,251 movies (72.5%) carry tags, averaging **24.2 tags** each (max 6,180)
- **Star Wars: Episode IV (1977)** is the most-tagged film (6,180 tags, 2,177 users)
- 2018 shows a spike of **319,688 tags from just 1,633 users** — a bulk import,
  not organic activity
- Only **1.7%** of the 65,393 distinct user tags match the genome vocabulary

Full details in `report/MovieLens_Spark_Project_Report.pdf`.

## Repository layout

```
├── README.md
├── LICENSE              
├── databricks_sql/      
            
├── charts/              
                
├── data/README.md       
└── docs/                
```


## Data source

MovieLens (ml-25m subset: movies, tags, genome-tags) — GroupLens Research,
University of Minnesota. https://grouplens.org/datasets/movielens/


