# Raw Data to Gold — Code Vipassana Season 15 Implementation

This repository contains my hands-on implementation of the Code Vipassana Season 15 Google Cloud codelab based on converting unstructured PDF data into structured BigQuery tables.

## What I worked on

The lab focused on transforming unstructured “dark data” such as recipe PDFs and supplier specification PDFs into queryable structured data.

The workflow included:

- Uploading recipe and supplier PDFs to Google Cloud Storage
- Creating a BigQuery Cloud Resource Connection
- Granting IAM permissions for BigQuery and Dataplex
- Running Dataplex / Knowledge Catalog discovery scans
- Enabling semantic inference for unstructured files
- Creating structured BigQuery tables
- Validating the extracted data using SQL

## Final test query

The main business question was:

> “I’m interested in Midnight Swirl froyo. Are there any allergens in it?”

Using SQL over the structured tables, the result showed:

- Product: Midnight Swirl
- Ingredient: Midnight Base 204
- Allergen: Soy
- Category: Frozen Beverage Base
- Stability: Shelf-stable 18 Months

## Key learning

The biggest takeaway was understanding how unstructured files can be converted into clean, connected, and queryable data before being used by an AI agent.

Instead of asking an AI model to search raw PDFs at runtime, the data can first be structured and validated through BigQuery.

That makes the final answers faster, more reliable, and grounded in actual data.

## Credits
