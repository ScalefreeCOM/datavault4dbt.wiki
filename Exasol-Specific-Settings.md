For configuring your dbt project with Exasol adapter you are going to need dbt-core installed in a Docker container with dbt-exasol. I would recommend setting up a Docker Compose container, with one container holding the connection to Exasol database and the other with your development environment setup.

In your dbt project profiles.yml follow the instructions on this dbt page to set up your connection to Exasol database:
"Exasol setup":https://docs.getdbt.com/docs/core/connect-data-platform/exasol-setup

# Usage Notes
* When using ORDER BY clause in your SQL query, the columns used to order neeed to also be in the Select clause.
* Avoid small data inserts, Exasol performs better multi-row inserts or Bulk Inserts than single row inserts. 
* Exasol doesnt support UNIQUE constraint
* Primary key, foreign key and not-null constraints are ENFORCED.
* In Exasol empty strings are treated as NULL
* Hashes have a special datatype: HASHTYPE(16 BYTE)
* IMPORT vs. INSERT
: We recommend you use the [IMPORT](https://docs.exasol.com/db/latest/sql/import.htm) statement over [INSERT](https://docs.exasol.com/db/latest/sql/insert.htm) as it performs better than the INSERT statement. If you are loading smaller data (say about 100 rows), using INSERT statement might be faster. However, for larger amounts of data (10,000 plus rows), IMPORT is the fastest and the best way to load data from external sources.