**Follow the Order — Companion Code**

Runnable SQL for the article "Follow the Order: A Data Engineer's Guide to Database Design and Warehousing."

One order — Alice's laptop purchase — travels through every layer described in the article: OLTP → incremental staging → transformation → core → a full star schema → an SCD Type 1 update. Each section in pipeline.sql maps directly to an Act in the article

**What's in here**

<img width="585" height="335" alt="Screenshot 2026-07-12 at 17 28 14" src="https://github.com/user-attachments/assets/83beb711-95ba-48db-979e-cfee879c60bb" />

**Run it**

Built and tested in Databricks SQL. Paste pipeline.sql into a Databricks SQL editor (or notebook) and run top to bottom — each section only depends on the one before it.
