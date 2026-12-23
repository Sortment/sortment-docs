---
hidden: true
---

# Athena IAM permissions

Use this guide with your AWS administrator to scope the Athena connection. Separate access to existing source data from the tables and files Sortment manages. The examples are starting points for the named operations; encryption, bucket policies and workgroup settings can require additional configuration.

### Buckets and resources <a href="#buckets-and-resources" id="buckets-and-resources"></a>

| Variable       | Purpose                              | Used by                                                                    |
| -------------- | ------------------------------------ | -------------------------------------------------------------------------- |
| `s3StagingDir` | Athena query results                 | Configured query-result location; workgroup settings can override it                                             |
| `s3DataDir`    | Iceberg table data                   | `createTable`, other DDL operations. Falls back to `s3StagingDir` if empty |
| Blob bucket    | Import/export data (blobs/CSV files) | `syncBlobToWarehouse` (read), `syncWarehouseToBlob` (write)                |

***

### 1. Athena service permissions <a href="#id-1-athena-service-permissions" id="id-1-athena-service-permissions"></a>

Athena workgroups and data catalogs are separate resources. Scope query execution to your workgroup and table metadata access to your catalog. Granting metadata actions on a workgroup ARN does not grant access to the catalog. See the [AWS Athena permissions reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_athena.html).

Replace the placeholders with the AWS region, account, workgroup and catalog used by your Sortment connection. For the default catalog, use `AwsDataCatalog` as the catalog name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "athena:StartQueryExecution",
        "athena:GetQueryExecution",
        "athena:GetQueryResults",
        "athena:GetWorkGroup"
      ],
      "Resource": "arn:aws:athena:<region>:<account>:workgroup/<workGroupName>"
    },
    {
      "Effect": "Allow",
      "Action": [
        "athena:GetTableMetadata",
        "athena:ListTableMetadata"
      ],
      "Resource": "arn:aws:athena:<region>:<account>:datacatalog/<catalog-name>"
    }
  ]
}
```

`GetTableMetadata` and `ListTableMetadata` read table information from the configured catalog. `GetWorkGroup` permits reading the workgroup configuration. Athena permissions do not replace the Glue and S3 permissions below.

The remaining JSON examples are statements or arrays of statements. Add the applicable statements to your policy’s `Statement` array after replacing the placeholders. Use a dedicated writable database and prefixes for Sortment-managed tables; do not grant source tables the same write permissions.

***

### 2. Glue catalog permissions <a href="#id-2-glue-catalog-permissions" id="id-2-glue-catalog-permissions"></a>

Glue is Athena’s metadata store. The following example covers **writable schemas**, where Sortment can create, alter or drop tables. Select the actions needed for the table types and operations you use; partition actions are not a requirement for every table.

```json
{
  "Effect": "Allow",
  "Action": [
    "glue:GetDatabase",
    "glue:GetDatabases",
    "glue:GetTable",
    "glue:GetTables",
    "glue:CreateTable",
    "glue:UpdateTable",
    "glue:DeleteTable",
    "glue:GetPartitions"
  ],
  "Resource": [
    "arn:aws:glue:<region>:<account>:catalog",
    "arn:aws:glue:<region>:<account>:database/<schema>",
    "arn:aws:glue:<region>:<account>:table/<schema>/*"
  ]
}
```

* Create the configured database before connecting. The table-creation and connection-check paths use that database; they do not create it. Grant `CreateDatabase` separately only if another workflow needs to create databases.
* `UpdateTable` → changes to managed table metadata, including adding or dropping columns.
* `DeleteTable` → `DROP TABLE` plus cleanup when S3 metadata is missing.
* `GetPartitions` reads partitions recorded in Glue. Partition creation or deletion permissions are additional actions to consider only when a workflow actually manages Hive-style partitions.

Iceberg manages partition information differently from Hive-style tables. Athena does not support explicit `ADD PARTITION`, `DROP PARTITION` or `MSCK REPAIR TABLE` operations for Iceberg. Do not treat Glue partition actions as universally required by Iceberg. See [AWS guidance for Iceberg partition operations](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-additional-operations.html).

For a Glue table operation, scope the applicable action to the table and its database and catalog ancestors. If a workflow needs `GetPartitions`, granting it on the table alone is insufficient. See [AWS Glue resource scope](https://docs.aws.amazon.com/athena/latest/ug/fine-grained-access-to-glue-resources.html).

For **read‑only schemas** (query‑only data):

```json
{
  "Effect": "Allow",
  "Action": [
    "glue:GetDatabase",
    "glue:GetDatabases",
    "glue:GetTable",
    "glue:GetTables",
    "glue:GetPartitions"
  ],
  "Resource": [
    "arn:aws:glue:<region>:<account>:catalog",
    "arn:aws:glue:<region>:<account>:database/<read-only-schema>",
    "arn:aws:glue:<region>:<account>:table/<read-only-schema>/*"
  ]
}
```

***

### 3. S3 permissions <a href="#id-3-s3-permissions" id="id-3-s3-permissions"></a>

### Query results bucket (`s3StagingDir`) <a href="#query-results-bucket-s3stagingdir" id="query-results-bucket-s3stagingdir"></a>

Athena needs to write and read query results in the **effective** result location. Check your workgroup override as well as `s3StagingDir`. The example separates bucket operations from object operations; it does not grant deletion of query results.

```json
[
  {
    "Effect": "Allow",
    "Action": ["s3:GetBucketLocation", "s3:ListBucket"],
    "Resource": "arn:aws:s3:::<staging-bucket>"
  },
  {
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:GetObject"],
    "Resource": "arn:aws:s3:::<staging-bucket>/<staging-prefix>/*"
  }
]
```

Bucket listing in these examples covers the named bucket. Have your administrator restrict listing to the required prefixes where appropriate and verify the resulting requests. See [S3 access from Athena](https://docs.aws.amazon.com/athena/latest/ug/s3-permissions.html).

### Table data bucket (`s3DataDir`) <a href="#table-data-bucket-s3datadir" id="table-data-bucket-s3datadir"></a>

Sortment-created Iceberg tables use this location. Scope the object prefix to the managed database and tables. If `s3DataDir` is empty, the table-data base falls back to `s3StagingDir`; include the managed table subpaths in your permissions.

```json
[
  {
    "Effect": "Allow",
    "Action": ["s3:GetBucketLocation", "s3:ListBucket"],
    "Resource": "arn:aws:s3:::<data-bucket>"
  },
  {
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject", "s3:AbortMultipartUpload"],
    "Resource": "arn:aws:s3:::<data-bucket>/<managed-data-prefix>/*"
  }
]
```

Deleting a managed Iceberg table can delete its underlying data. Keep delete access within Sortment-managed locations. Multipart upload completion uses `PutObject`; stopping an incomplete upload uses `AbortMultipartUpload`. `ListMultipartUploadParts` is a separate permission for listing parts, not a requirement solely because an upload is multipart. Review the [S3 multipart permissions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html#mpuAndPermissions) for the operations you use.

### Blob bucket (import/export) <a href="#blob-bucket-importexport" id="blob-bucket-importexport"></a>

An import reads files from the input prefix and writes the destination table. An export reads query results and writes a CSV to the output prefix using the Athena connection credentials. Give the two prefixes different access when they serve different purposes.

```json
[
  {
    "Effect": "Allow",
    "Action": ["s3:GetBucketLocation", "s3:ListBucket"],
    "Resource": "arn:aws:s3:::<blob-bucket>"
  },
  {
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::<blob-bucket>/<input-prefix>/*"
  },
  {
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:AbortMultipartUpload"],
    "Resource": "arn:aws:s3:::<blob-bucket>/<output-prefix>/*"
  }
]
```

Remove the import or export statement if that operation is not needed. Queries over existing source tables also need read access to **their** S3 locations; access to the managed table or query-results bucket does not grant access to a separate source bucket.

***

### 4. Scenario summary <a href="#id-4-scenario-summary" id="id-4-scenario-summary"></a>

Use this matrix to identify which services and storage locations a flow uses. It is a summary, not a complete least-privilege policy: the applicable actions depend on the table type and operation. Use the resource scopes above and verify access for your connection.

| Operation | Catalog and storage access to check |
| --- | --- |
| Query existing data | Athena workgroup; source Glue tables and their ancestors; source S3 read access; effective query-result write/read access. |
| Test the connection | The query access above plus create/delete access for `_sortment_write_access_test` in the configured database and its managed S3 location. A successful check does not prove every later workflow or cleanup succeeded. |
| Create or alter managed tables | Glue table creation/update in the managed database and appropriate managed S3 object writes. |
| Drop a managed table | Glue table deletion and managed S3 deletion. Removing only catalog metadata is not confirmation that all data files were removed. |
| Import CSV or Parquet | Input-prefix reads, temporary external-table creation/deletion, and writes to the managed destination table. |
| Export query rows to CSV | Query access plus output-prefix writes and multipart-abort access. The export uses the Athena connection credentials. |

***

### 5. Notes <a href="#id-5-notes" id="id-5-notes"></a>

1. **If `s3DataDir` is empty**\
   The data and staging directories share the same bucket; add data permissions to the staging bucket/prefix.
2. **Credentials in the Sortment connection form**\
   The standard Athena form asks for **AWS Access Key ID** and **AWS Secret Access Key**. An IAM role in your AWS account does not by itself configure authentication for Sortment. If your deployment uses role-based authentication, confirm the supported configuration with Sortment support before omitting either field.
3. **Glue resource scope**\
   Table actions need the permitted table plus its database and catalog ancestors. Creating a database, if required by another workflow, needs its own database and catalog scope.
4. **`s3:ListBucket` scope**\
   `s3:ListBucket` must be granted on `arn:aws:s3:::<bucket>`, not on an object-prefix ARN. Keep bucket and object operations in separate statements.




5. **Encryption and Lake Formation**\
   If a location uses SSE-KMS, check the key policy and the applicable KMS permissions as well as S3 access. Athena does not support DDL on Iceberg tables registered with Lake Formation; broader IAM access does not remove that limitation. See [Athena Iceberg considerations](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html).
6. **Validate each workflow**\
   Check discovery, a query over an intended source table, and the managed-table/import/export operations you actually need in a disposable AWS setup. If a connection check leaves `_sortment_write_access_test` behind, ask your administrator to inspect it before removing anything. Do not use a successful connection check as proof that source reads, exports or cleanup all worked.
