This document covers steps to be followed for testing migration of Nessie catalog to MinIO AIStor tables

**Step-1**: Make sure all the dependencies are installed using `pip install "pyiceberg[s3fs,pyarrow,nessie]"`

**Step-2**: Create a local application.properties for Nessie with below content

```text
# Version store
nessie.version.store.type=IN_MEMORY

# Auth
nessie.server.authentication.enabled=false

# Catalog
nessie.catalog.default-warehouse=warehouse
nessie.catalog.warehouses.warehouse.location=s3://iceberg-warehouse/

# S3 default options
nessie.catalog.service.s3.default-options.endpoint=http://minio:9000
nessie.catalog.service.s3.default-options.path-style-access=true
nessie.catalog.service.s3.default-options.region=us-east-1

# Credentials using Quarkus secret reference
nessie.catalog.service.s3.default-options.access-key=urn:nessie-secret:quarkus:minio-creds

# Define the secret values
minio-creds.name=minioadmin
minio-creds.secret=minioadmin
```

**Step-3**: Create below docker compose file for deploying Nessie and MinIO

```yaml
version: '3.8'
services:
  nessie:
    image: ghcr.io/projectnessie/nessie:latest
    container_name: nessie
    ports:
      - "19120:19120"
    volumes:
      - ./application.properties:/deployments/config/application.properties:ro
    depends_on:
      minio:
        condition: service_healthy
    networks:
      - iceberg-net

  minio:
    image: LATEST-BUILT-MINIO-IMAGE
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      - MINIO_ROOT_USER=minioadmin
      - MINIO_ROOT_PASSWORD=minioadmin
      - MINIO_LICENSE=VALID-MINIO-LICENSE
    command: server /data --console-address ":9001"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - iceberg-net

  minio-init:
    image: minio/mc
    depends_on:
      minio:
        condition: service_healthy
    entrypoint: >
      /bin/sh -c "
      mc alias set myminio http://minio:9000 minioadmin minioadmin;
      mc mb myminio/iceberg-warehouse --ignore-existing;
      exit 0;
      "
    networks:
      - iceberg-net

networks:
  iceberg-net:
    driver: bridge
```

**Step-4**: Start the dockewr compose using `docker compose up`

**Step-5**: Create below python source to user Nessie catalog to create table and load some data to it

```python
from pyiceberg.catalog import load_catalog
from pyiceberg.schema import Schema
from pyiceberg.types import (
    NestedField,
    StringType,
    LongType,
    DoubleType,
    BooleanType,
)
from pyiceberg.io.pyarrow import schema_to_pyarrow
import pyarrow as pa
import pandas as pd

# ============================================
# 1. Using REST catalog for Nessie
# ============================================
catalog = load_catalog(
    name="nessie",
    **{
        "type": "rest",
        "uri": "http://localhost:19120/iceberg/main",
        "warehouse": "warehouse",
    }
)

print("Connected to Nessie catalog")

# ============================================
# 2. Create Namespace
# ============================================
try:
    catalog.create_namespace("analytics")
    print("Namespace created")
except Exception as e:
    print(f"Namespace exists or error: {e}")

print("Namespaces:", catalog.list_namespaces())

# ============================================
# 3. Create Table
# ============================================
iceberg_schema = Schema(
    NestedField(1, "id", LongType(), required=False),  # Changed to required=False
    NestedField(2, "customer_name", StringType(), required=False),
    NestedField(3, "amount", DoubleType(), required=False),
    NestedField(4, "is_paid", BooleanType(), required=False),
)

try:
    catalog.drop_table("analytics.orders")
    print("Dropped existing table")
except:
    pass

table = catalog.create_table(
    identifier="analytics.orders",
    schema=iceberg_schema,
)
print(f"Table created: {table.name()}")
print(f"Location: {table.location()}")
print(f"Iceberg Schema: {table.schema()}")

# ============================================
# 4. Convert Iceberg schema to PyArrow schema
# ============================================
arrow_schema = schema_to_pyarrow(iceberg_schema)
print(f"Arrow Schema: {arrow_schema}")

# ============================================
# 5. Load Data - Create Arrow table with correct schema
# ============================================
# Method 1: Create PyArrow table directly
arrow_table = pa.table(
    {
        "id": [1, 2, 3, 4, 5],
        "customer_name": ["Alice", "Bob", "Charlie", "Diana", "Eve"],
        "amount": [150.50, 220.75, 180.25, 340.00, 290.50],
        "is_paid": [True, False, True, True, False],
    },
    schema=arrow_schema,
)

print(f"Arrow table schema: {arrow_table.schema}")

# Append data
table.append(arrow_table)
print("Data appended!")

# ============================================
# 6. Read Data
# ============================================
table = catalog.load_table("analytics.orders")

# Full scan
result = table.scan().to_arrow()
print("\nAll data:")
print(result.to_pandas())

# With filter
filtered = table.scan(row_filter="amount > 200").to_arrow()
print("\nFiltered (amount > 200):")
print(filtered.to_pandas())

# Select columns
selected = table.scan(selected_fields=("id", "customer_name", "amount")).to_arrow()
print("\nSelected columns:")
print(selected.to_pandas())

# ============================================
# 7. Append More Data
# ============================================
more_data = pa.table(
    {
        "id": [6, 7],
        "customer_name": ["Frank", "Grace"],
        "amount": [500.00, 450.25],
        "is_paid": [True, True],
    },
    schema=arrow_schema,
)

table.append(more_data)
print("\nMore data appended!")

# Verify
result = table.scan().to_arrow()
print("\nAll data after second append:")
print(result.to_pandas())

# ============================================
# 8. Schema Evolution
# ============================================
with table.update_schema() as update:
    update.add_column("email", StringType())
    update.add_column("phone", StringType())

print("\nSchema after evolution:")
print(table.schema())

# Get new Arrow schema after evolution
evolved_arrow_schema = schema_to_pyarrow(table.schema())

# ============================================
# 9. Append data with new columns
# ============================================
new_data = pa.table(
    {
        "id": [8, 9],
        "customer_name": ["Henry", "Iris"],
        "amount": [600.00, 700.00],
        "is_paid": [True, False],
        "email": ["henry@test.com", "iris@test.com"],
        "phone": ["111-1111", "222-2222"],
    },
    schema=evolved_arrow_schema,
)

table.append(new_data)
print("Data with new columns appended!")

# ============================================
# 10. View Snapshots / History
# ============================================
print("\nTable snapshots:")
for snapshot in table.history():
    print(f"  Snapshot ID: {snapshot.snapshot_id}, Timestamp: {snapshot.timestamp_ms}")

# ============================================
# 11. Time Travel
# ============================================
snapshots = list(table.history())
if len(snapshots) > 1:
    old_snapshot_id = snapshots[-1].snapshot_id  # First snapshot
    historical = table.scan(snapshot_id=old_snapshot_id).to_arrow()
    print(f"\nData at first snapshot {old_snapshot_id}:")
    print(historical.to_pandas())

# ============================================
# 12. List Tables
# ============================================
print("\nTables in 'analytics' namespace:")
for tbl in catalog.list_tables("analytics"):
    print(f"  {tbl}")

# ============================================
# 13. Table Properties
# ============================================
print("\nTable properties:")
print(table.properties)

# ============================================
# 14. Final Data
# ============================================
print("\nFinal table data:")
print(table.scan().to_arrow().to_pandas())

# ============================================
# 15. Delete Table (optional)
# ============================================
# catalog.drop_table("analytics.orders")
```

**Step-6**: Run Step-5 python code to load data to tabel

**Step-7**: You can verify the tables and their data in MinIO using CLI tool `mc`. Use enterprise version of `mc` for the same

```sh
mc alias set m1 http://localhost:9000 minioadmin minioadmin
mc ls m1
mc ls m1/iceberg-warehouse/
mc ls m1/iceberg-warehouse/analytics/
```

**Step-8**: Now we are sure that using Nessie catalog we have created table and loaded data to the tables

**Step-9**: Use `mc` to create warehouse with option `--upgrade-existing` so that we can migrate catalog to MinIO

```sh
$ mc table warehouse create --upgrade-existing m1 iceberg-warehouse
Warehouse `iceberg-warehouse` created successfully.
```
This has created the warehouse in MinIO for tables migration.

**Step-10**: Clone the iceberg-migrator tool repo https://github.com/twuebi/iceberg-catalog-migrator and build the executable JAR from this using command `./gradlew build -x test`

**Step-11**: Use below dry-run command to make sure its able to migrate tables

```sh
AWS_REGION=us-east-1 java -jar cli/build/libs/iceberg-catalog-migrator-cli-0.3.1-SNAPSHOT.jar migrate     --source-catalog-type REST     --source-catalog-properties uri=http://localhost:19120/iceberg/main,warehouse=warehouse     --target-catalog-type REST     --target-catalog-properties uri=http://localhost:9000/_iceberg/,warehouse=iceberg-warehouse,rest.sigv4-enabled=true,rest.signing-name=s3tables,rest.signing-region=us-east-1,rest.access-key-id=minioadmin,rest.secret-access-key=minioadmin,s3.endpoint=http://localhost:9000,s3.access-key-id=minioadmin,s3.secret-access-key=minioadmin,s3.region=us-east-1,s3.path-style-access=true     --dry-run --stacktrace
```

This should show output something like

```sh
WARN  - User has not specified the table identifiers. Will be selecting all the tables from all the namespaces from the source catalog.
INFO  - Configured source catalog: SOURCE_CATALOG_REST
INFO  - Configured target catalog: TARGET_CATALOG_REST
INFO  - Identifying tables for migration ...
INFO  - Dry run is completed.
INFO  - Summary: 
INFO  - Identified 1 tables for migration by dry-run. These identifiers are also written into dry_run_identifiers.txt. This file can be used with `--identifiers-from-file` option for an actual run.
INFO  - Details: 
Identified these tables for migration by dry-run:
[analytics.orders]
```

**Step-12**: Now you are sure that migrator tool is able to find tables for migration. Lets run below command for actual migration (basically remove --dry-run flag)

```sh
AWS_REGION=us-east-1 java -jar cli/build/libs/iceberg-catalog-migrator-cli-0.3.1-SNAPSHOT.jar migrate     --source-catalog-type REST     --source-catalog-properties uri=http://localhost:19120/iceberg/main,warehouse=warehouse     --target-catalog-type REST     --target-catalog-properties uri=http://localhost:9000/_iceberg/,warehouse=iceberg-warehouse,rest.sigv4-enabled=true,rest.signing-name=s3tables,rest.signing-region=us-east-1,rest.access-key-id=minioadmin,rest.secret-access-key=minioadmin,s3.endpoint=http://localhost:9000,s3.access-key-id=minioadmin,s3.secret-access-key=minioadmin,s3.region=us-east-1,s3.path-style-access=true     --stacktrace
```
This should show output like

```sh
WARN  - User has not specified the table identifiers. Will be selecting all the tables from all the namespaces from the source catalog.
INFO  - Configured source catalog: SOURCE_CATALOG_REST
INFO  - Configured target catalog: TARGET_CATALOG_REST
WARN  - 
	a) Executing catalog migration when the source catalog has some in-progress commits 
	can lead to a data loss as the in-progress commits will not be considered for migration. 
	So, while using this tool please make sure there are no in-progress commits for the source catalog.

	b) After the migration, successfully migrated tables will be deleted from the source catalog 
	and can only be accessed from the target catalog.
INFO  - Are you certain that you wish to proceed, after reading the above warnings? (yes/no):
yes
INFO  - Continuing...
INFO  - Identifying tables for migration ...
INFO  - Identified 1 tables for migration.
INFO  - Started migration ...
INFO  - Attempted migration for 1 tables out of 1 tables.
INFO  - Finished migration ...
INFO  - Summary: 
INFO  - Successfully migrated 1 tables from REST catalog to REST catalog.
INFO  - Details: 
INFO  - Successfully migrated these tables:
[analytics.orders]
```

**Step-13**: Now migration has happened. You can verify warehouse, namespave, tables etc listing using `mc`

```sh
$ mc table warehouse list m1                                                                                           1 
iceberg-warehouse
$ mc table namespace list m1 iceberg-warehouse
analytics
$ mc table list m1 iceberg-warehouse analytics
orders
```

**Step-14**: Create below python client to load the table from MinIO catalog and show the content

```python
#!/usr/bin/env python3
"""Verify migrated Iceberg table in MinIO catalog."""

import os
from pyiceberg.catalog import load_catalog

# Set environment variables for authentication
os.environ["AWS_REGION"] = "us-east-1"
os.environ["AWS_ACCESS_KEY_ID"] = "minioadmin"
os.environ["AWS_SECRET_ACCESS_KEY"] = "minioadmin"

# Load the MinIO Iceberg catalog
catalog = load_catalog(
    "minio_iceberg",
    **{
        "type": "rest",
        "uri": "http://localhost:9000/_iceberg/",
        "warehouse": "iceberg-warehouse",
        "rest.sigv4-enabled": "true",
        "rest.signing-name": "s3tables",
        "rest.signing-region": "us-east-1",
        "s3.endpoint": "http://localhost:9000",
        "s3.access-key-id": "minioadmin",
        "s3.secret-access-key": "minioadmin",
        "s3.region": "us-east-1",
        "s3.path-style-access": "true",
    }
)

# List namespaces
print("=== Namespaces ===")
namespaces = catalog.list_namespaces()
print(namespaces)

# List tables in analytics namespace
print("\n=== Tables in 'analytics' namespace ===")
tables = catalog.list_tables("analytics")
print(tables)

# Load and inspect the orders table
print("\n=== Table: analytics.orders ===")
table = catalog.load_table("analytics.orders")

# Show schema
print("\nSchema:")
print(table.schema())

# Show table metadata
print("\nMetadata location:")
print(table.metadata_location)

# Read and display data
print("\nTable contents:")
df = table.scan().to_pandas()
print(f"Row count: {len(df)}")
print(df.head(20))
```

**Step-15**: Run the Step-14 python code and you should see below output

```sh
=== Namespaces ===
[('analytics',)]

=== Tables in 'analytics' namespace ===
[('analytics', 'orders')]

=== Table: analytics.orders ===

Schema:
table {
  1: id: optional long
  2: customer_name: optional string
  3: amount: optional double
  4: is_paid: optional boolean
  5: email: optional string
  6: phone: optional string
}

Metadata location:
s3://iceberg-warehouse/analytics/orders_579fb4fa-b00d-4f67-ab80-bbeda1d07701/metadata/00000-f7aa7a30-49cd-4c97-b9fa-4ee6a3bb608e.metadata.json

Table contents:
/home/shubhendu/.local/lib/python3.14/site-packages/pyiceberg/avro/decoder.py:185: UserWarning: Falling back to pure Python Avro decoder, missing Cython implementation
  warnings.warn("Falling back to pure Python Avro decoder, missing Cython implementation")
Row count: 9
   id customer_name  amount  is_paid           email     phone
0   8         Henry  600.00     True  henry@test.com  111-1111
1   9          Iris  700.00    False   iris@test.com  222-2222
2   6         Frank  500.00     True            None      None
3   7         Grace  450.25     True            None      None
4   1         Alice  150.50     True            None      None
5   2           Bob  220.75    False            None      None
6   3       Charlie  180.25     True            None      None
7   4         Diana  340.00     True            None      None
8   5           Eve  290.50    False            None      None
```

See that this data matches exactly the one from Step-6 output while loading data