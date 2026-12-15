# Azure Student Records Management

Reconstruction of Practical 7 (May 6, 2026): an Azure Table Storage student academic records system using Postman and REST APIs. This repository contains a newly prepared reproducible implementation, not an original source export or proof of a current Azure deployment.

## Architecture
Postman → HTTPS REST API (SAS authentication) → Azure Table Storage → StudentRecords entities.

## Setup
1. In Azure Portal create a Standard storage account with LRS and create a table named `StudentRecords` in Storage Browser.
2. Generate a short-lived HTTPS-only SAS authorized for Table service and the required object/container resource types and Add, Query, Update and Delete permissions. Restrict access as far as possible. Never commit the SAS or storage keys.
3. Import `StudentRecords.postman_collection.json` into Postman. Set collection variable `account` to your storage account name and set `sas` locally to the token without the leading question mark. Keep the token private and do not export populated variables.
4. Run Insert, Retrieve, List and Delete in order. Change the keys if the sample already exists. Update is an additional reconstructed example.
5. Verify the records in Azure Portal → Storage Browser → Tables → StudentRecords.

## Data model
| Property | Purpose |
|---|---|
| PartitionKey | Branch (e.g. CSE) |
| RowKey | Roll number (e.g. 101) |
| Name | Student name |
| Subject | Academic subject |

## API operations
| Method | Path | Expected status |
|---|---|---|
| POST | /StudentRecords | 201 (return-content preference) |
| GET | /StudentRecords(PartitionKey='CSE',RowKey='101') | 200 |
| GET | /StudentRecords() | 200 |
| MERGE | /StudentRecords(PartitionKey='CSE',RowKey='101') | 204 |
| DELETE | /StudentRecords(PartitionKey='CSE',RowKey='101') | 204 |

Requests use `x-ms-version: 2019-02-02`, JSON content type for writes, and `Accept: application/json;odata=nometadata`. SAS is supplied in the query string. Update and delete use `If-Match: *` for this lab example.

## Demonstration
See [demo checklist](demo/README.md). Historical conversation records describe the original practical, but original screenshots were not recovered. Expected statuses above are not observed results; run the collection against your own Azure account to verify.
