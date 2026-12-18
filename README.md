# FMCG Sales Data Engineering Pipeline

This repository contains Databricks/PySpark notebooks and sample data for consolidating sales records from a child FMCG company into a parent company's analytical tables.

## Data flow

1. **Reference data:** The `0_data/` directory contains parent-company dimensions and orders, plus child-company customer, product, pricing and order CSV data for full and incremental processing.
2. **Setup:** Notebooks under `1_codes/1_setup/` create the `fmcg` catalog, Bronze/Silver/Gold schemas and a monthly date dimension.
3. **Dimension processing:** Notebooks under `1_codes/2_dimension_data_processing/` read child-company data, clean and standardize customer/product/pricing fields, and use Delta Lake `MERGE` to integrate them with parent-company dimensions.
4. **Fact processing:** The full-load notebook reads daily order CSV files, cleans and joins them with products, and aggregates quantities to a monthly **customer-product** grain for consolidation with the parent order fact table. The incremental notebook stages newly arrived orders, identifies affected months, and recalculates those monthly aggregates.
5. **Reporting:** `2_dashboarding/denormalise_table_query_fmcg.txt` contains a SQL query joining sales with customer, product, date and pricing tables. The directory also contains a dashboard PDF artifact.

## Key folders

| Path | Contents |
| --- | --- |
| `0_data/1_parent_company/` | Parent-company full and incremental sample data |
| `0_data/2_child_company/` | Child-company dimensions and daily order files |
| `1_codes/1_setup/` | Databricks catalog/schema setup, date dimension and utilities |
| `1_codes/2_dimension_data_processing/` | Customer, product and pricing transformations |
| `1_codes/3_fact_data_processing/` | Full-load and incremental-order transformations |
| `2_dashboarding/` | Reporting SQL and dashboard PDF |
| `resources/` | Architecture image and Excalidraw source |

## Running the notebooks

These notebooks are intended for a Databricks environment with PySpark, Delta Lake and access to the project source data. Review the hard-coded S3 paths and the workspace `%run` path in the notebooks and update them for your own environment. The parent-company Gold tables must be available before running child-company merge operations. Follow the setup, dimension and fact notebook order.

The archive does not include executable job scheduling or deployment configuration. A dashboard PDF is included as an artifact, not proof of a deployed dashboard. Review pricing merge keys if historical product/year prices must be retained.

**Commit history note:** This Git history was reconstructed from a single final ZIP archive. See `COMMIT_HISTORY_NOTE.md`; the commit dates do not establish the dates on which the original work was performed.
