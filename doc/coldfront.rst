ColdFront
=========

`ColdFront <https://github.com/pgedge/coldfront>`_ is a PostgreSQL extension
that transparently stores table data in Apache Iceberg on S3-compatible object
storage (*decoupled mode*).  From the client's perspective it looks and behaves
like ordinary PostgreSQL: connections use ``psql`` with a standard connection
string, and SQL queries run unchanged.  The difference is that all TPC-DS table
data is held in Iceberg Parquet files rather than PostgreSQL heap storage.

Setting Up the ColdFront Stack
-------------------------------

See `https://github.com/pgEdge/coldfront/blob/main/docs/installation.md
<https://github.com/pgEdge/coldfront/blob/main/docs/installation.md>`_ for
instructions on setting up ColdFront.

Running DBT-7
-------------

Note that the example profile defines a number of environment variables that
the scripts need in order to use ColdFront.  They correspond to the operating
mode used to set up ColdFront in the previous section.

**Source the profile**::

    source examples/dbt7_coldfront_profile

Then run a scale factor 1 test::

    dbt7 run --tpcdstools=$DSHOME coldfront /tmp/results

Run only the Load Test::

    dbt7 run --load --tpcdstools=$DSHOME coldfront /tmp/results

Run only the Power Test::

    dbt7 run --power --tpcdstools=$DSHOME coldfront /tmp/results

Environment Variables
---------------------

ColdFront cold-tier variables:

.. list-table::
   :header-rows: 1

   * - Variable
     - Purpose
   * - ``COLDFRONT_BACKEND``
     - Storage backend: ``s3``, ``azure``, ``gcs``, or ``aws``
   * - ``COLDFRONT_S3_ENDPOINT``
     - S3 endpoint (``host:port``)
   * - ``COLDFRONT_LK_ENDPOINT``
     - Lakekeeper REST catalog URL
   * - ``COLDFRONT_WAREHOUSE``
     - Iceberg warehouse name
   * - ``COLDFRONT_NAMESPACE``
     - Iceberg namespace
   * - ``COLDFRONT_ACCESS_KEY``
     - S3 access key
   * - ``COLDFRONT_SECRET_KEY``
     - S3 secret key
   * - ``COLDFRONT_AZURE_CONN``
     - Azure connection string (azure backend only)
   * - ``COLDFRONT_AWS_REGION``
     - AWS region (aws backend only)
   * - ``COLDFRONT_COMPACTOR``
     - Command that runs ColdFront's compactor (default ``compactor``)

Implementation Notes
--------------------

**Table creation** — ``dbt7-coldfront-create-tables`` calls
``coldfront.create_iceberg_table()`` for each of the 24 primary TPC-DS tables.
This provisions a PostgreSQL view backed by an Iceberg table in the configured
warehouse.  Data maintenance tables (``s_purchase``, ``s_store_returns``, etc.)
and the internal ``time_statistics`` table are created as regular PostgreSQL
heap tables.  The data maintenance tables are ``UNLOGGED``, because each data
maintenance run truncates and reloads them, as are the
``public.dm_<table>_<stream>`` tables that the data maintenance functions
create to stage rows for each insert into Iceberg.

**Partitioning** — The seven fact tables are partitioned on the date surrogate
key that the data maintenance functions delete their rows by.
``dbt7-coldfront-create-tables`` passes each partition specification to
``coldfront.create_iceberg_table()``:

.. list-table::
   :header-rows: 1

   * - Table
     - Partition specification
   * - ``store_sales``
     - ``truncate(30, ss_sold_date_sk)``
   * - ``store_returns``
     - ``truncate(30, sr_returned_date_sk)``
   * - ``catalog_sales``
     - ``truncate(30, cs_sold_date_sk)``
   * - ``catalog_returns``
     - ``truncate(30, cr_returned_date_sk)``
   * - ``web_sales``
     - ``truncate(30, ws_sold_date_sk)``
   * - ``web_returns``
     - ``truncate(30, wr_returned_date_sk)``
   * - ``inventory``
     - ``truncate(30, inv_date_sk)``

The Iceberg ``truncate(30, ...)`` transform puts 30 consecutive key values in
each partition, and ``date_dim`` has one ``d_date_sk`` value per day, so each
partition holds 30 days of rows.  The other tables are not partitioned.  A
``DELETE`` on a ColdFront table writes a delete file for every data file that
holds a matching row, and later scans of the table read those delete files.
Partitioning keeps the rows of each date range that data maintenance deletes
in one or two partitions, so each ``DELETE`` writes fewer delete files.

The TPC-DS specification allows horizontal partitioning on date surrogate keys
into equally sized domains of a whole number of days, such as 30 days (clause
2.5.3.8.3).  It requires the directives, DDL, and other details needed to
replicate the partitioning to be disclosed (clauses 2.5.3.8.3 and 10.3.2.3).
For this backend those are the ``coldfront.create_iceberg_table()`` calls in
``dbt7-coldfront-create-tables``, summarized in the table above.

**Data loading** — ``COPY`` is not supported on ColdFront views.  The load
script uses a two-step approach:

1. Parallel ``\COPY`` of each ``*.dat`` file into a staging table
   (``public.staging_<table>``).
2. A single ``INSERT INTO public.<table> SELECT * FROM public.staging_<table>``
   which the ColdFront extension intercepts and routes to Iceberg.

``DBT7DBNAME`` must be set to the ColdFront service database name (typically
``coldfront``).  The server's ``postgresql.conf`` sets
``coldfront.local_pg_dsn`` to point to that database, so ``pglocal`` can
find the staging tables without any additional configuration.

The staging tables are created alongside the Iceberg tables by
``dbt7-coldfront-create-tables`` and dropped by ``dbt7-coldfront-drop-tables``.
They are ``UNLOGGED`` tables: their contents are transient and are truncated
once copied into Iceberg, so they are not written to WAL.  Because unlogged
tables, including the data maintenance staging tables, cannot be read on a hot
standby, ``coldfront.local_pg_dsn`` must point to the primary server.

**Index creation** — No indexes are created.  All primary table data lives in
Iceberg Parquet files.

**Compaction** — At the end of each Data Maintenance Test, after its last
refresh run, ``dbt7-coldfront-compact-tables`` runs ColdFront's compactor on
each of the seven fact tables, all at the same time.  Each ``DELETE`` that data
maintenance runs writes a delete file for every data file that holds a deleted
row, and later scans of the table read all of them.  The compactor rewrites
those data files without the deleted rows and drops the delete files that no
longer apply.  It also rewrites small data files into fewer, larger ones.  dbt7
passes it no options other than the database and the table, so it does not
expire snapshots or remove orphan files.  The output of each Data Maintenance
Test's compaction is saved in ``throughput/compact_1.txt`` and
``throughput/compact_2.txt`` in the results directory.

The compaction is supposed to be part of the Data Maintenance Test, so dbt7
records the test's end time after the compaction finishes.  The specification
requires the data maintenance functions to be implemented in SQL or procedural
SQL (clause 5.1.5), and the compactor is a separate program, so the compaction
step may need to be refactored.

The compactor reads the Lakekeeper endpoint, the warehouse, and the object
store credentials from the database server, then connects to Lakekeeper and
the object store itself, so it must run where the addresses that the server
uses resolve.  dbt7 runs ``compactor``, which pgEdge's ``pgedge-coldfront``
package installs, or the command in ``COLDFRONT_COMPACTOR``.  The compactor
connects to the ``DBT7DBNAME`` database, and takes the host, user, and password
from the same environment variables as ``psql``, such as ``PGHOST``,
``PGUSER``, and ``PGPASSWORD``.
