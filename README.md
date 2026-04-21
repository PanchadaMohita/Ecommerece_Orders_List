# E-commerce Orders List - Data Pipeline Project

## Project Overview

This project implements a comprehensive data lakehouse architecture for analyzing Brazilian e-commerce order data (Olist dataset). The pipeline follows the **Medallion Architecture** pattern with Bronze, Silver, and Gold layers, transforming raw data into business-ready analytics tables, KPIs, and data cubes.

## Architecture

```
Azure Blob Storage (Source)
         ↓
    [BRONZE LAYER]
    Raw Data Ingestion
         ↓
    [SILVER LAYER]
    Data Cleaning & Standardization
         ↓
    [GOLD LAYER]
    Business-Ready Models
    ├── Dimensional Model (Star Schema)
    ├── KPI Tables (Reporting Layer)
    └── Data Cubes (Analytical Layer)
```

## Data Source

* **Storage**: Azure Blob Storage
* **Account**: `oliststorage12345`
* **Container**: `olistcontainer123`
* **Access**: Managed via Databricks Secrets (`EcommerceScope`)

## Unity Catalog Structure

**Catalog**: `Ecommerce_Orders_List`

**Schemas**:
* `raw_Ecommerce_Orders_List` - Bronze layer (raw data)
* `staging_Ecommerce_Orders_List` - Silver layer (cleaned data)
* `curated_Ecommerce_Orders_List` - Gold layer (dimensional model)
* `reporting_Ecommerce_Orders_List` - Gold layer (KPI tables)
* `data_cube_Ecommerce_Orders_List` - Gold layer (analytical cubes)

---

## Pipeline Structure

### 1. Bronze Layer - Data Ingestion
**Notebook**: `01_bronze/01_bronze_ingestion`

**Purpose**: Ingest raw CSV files from Azure Blob Storage into Delta tables.

**Source Tables**:
* `olist_customers_dataset`
* `olist_geolocation_dataset`
* `olist_order_items_dataset`
* `olist_order_payments_dataset`
* `olist_order_reviews_dataset`
* `olist_orders_dataset`
* `olist_products_dataset`
* `olist_sellers_dataset`
* `product_category_name_translation`

**Key Operations**:
* Read CSV files with inferred schema
* Write to Delta format using `overwrite` mode
* Store in `Ecommerce_Orders_List.raw_Ecommerce_Orders_List` schema

**Function**: `ingest_to_bronze(file_name, table_name)`

---

### 2. Silver Layer - Data Cleaning
**Notebook**: `02_silver/01_nb_silver`

**Purpose**: Clean, validate, and standardize data from Bronze layer.

**Transformations**:

1. **Data Quality**:
   * Remove duplicate records across all tables
   * Drop rows with missing values (null handling)

2. **Data Validation**:
   * **Order Reviews**: Filter records where `review_answer_timestamp > review_creation_date`
   * **Orders**: Validate temporal sequence:
     - `order_purchase_timestamp < order_approved_at`
     - `order_approved_at < order_delivered_carrier_date`
     - `order_delivered_carrier_date < order_delivered_customer_date`
   * Add `is_late_delivery` flag for orders delivered after estimated date

3. **Data Aggregation**:
   * **Payments**: Group by `order_id` and `payment_type`, sum payment values

4. **Referential Integrity**:
   * Filter order items, reviews, and payments using left semi-joins to ensure valid order references

**Output Tables** (in `staging_Ecommerce_Orders_List`):
* `customers`
* `geolocation`
* `order_items`
* `order_payments`
* `order_reviews`
* `orders`
* `products`
* `sellers`

---

### 3. Gold Layer - Dimensional Model
**Notebook**: `03_gold/01_nb_gold`

**Purpose**: Transform cleaned data into a star schema for analytical queries.

#### Dimension Tables:

* **dim_customer**
  * `customer_id`, `customer_unique_id`, `customer_zip_code_prefix`, `customer_city`, `customer_state`

* **dim_product**
  * `product_id`, `product_category_name`, `product_weight_g`, `product_length_cm`, `product_height_cm`, `product_width_cm`

* **dim_seller**
  * `seller_id`, `seller_zip_code_prefix`, `seller_city`, `seller_state`

* **dim_geography**
  * `zip_code_prefix`, `city`, `state`

* **dim_date**
  * `date`, `year`, `month`, `day`, `quarter`

#### Fact Tables:

* **fact_orders**
  * `order_id`, `customer_id`, `order_status`, `order_purchase_timestamp`, `order_approved_at`, `order_delivered_carrier_date`, `order_delivered_customer_date`, `order_estimated_delivery_date`

* **fact_order_items**
  * `order_id`, `order_item_id`, `product_id`, `seller_id`, `shipping_limit_date`, `price`, `freight_value`

* **fact_payments**
  * `order_id`, `payment_type`, `total_payment_value`

* **fact_reviews**
  * `review_id`, `order_id`, `review_score`, `review_creation_date`, `review_answer_timestamp`

---

### 4. Gold Layer - KPI Tables
**Notebook**: `03_gold/02_nb_kpi`

**Purpose**: Generate key business metrics for reporting and dashboards.

#### Key Performance Indicators:

| KPI # | Name | Description | Table |
|-------|------|-------------|-------|
| 1 | Revenue by Month | Monthly total revenue trends | `kpi_revenue_by_month` |
| 2 | Average Order Value (AOV) | Total revenue / unique orders | `kpi_aov` |
| 3 | Top Products | Top 10 products by revenue | `kpi_top_products` |
| 4 | Top Sellers | Top 10 sellers by revenue | `kpi_top_sellers` |
| 5 | Orders by Geography | Orders by state and city | `kpi_orders_by_geography` |
| 6 | New vs Returning | Customer segmentation by order history | `kpi_new_vs_returning` |
| 7 | Customer Lifetime Value | Total spend per unique customer | `kpi_clv` |
| 8 | Fulfillment Rate | % of orders successfully delivered | `kpi_fulfillment_rate` |
| 9 | Late Delivery Rate | % of orders delivered late | `kpi_late_delivery` |
| 10 | Avg Delivery Time | Average days from purchase to delivery | `kpi_avg_delivery_time` |
| 11 | Payment Methods | Usage and value by payment type | `kpi_payment_methods` |
| 12 | Reviews by Category | Average review score per product category | `kpi_reviews_by_category` |
| 13 | Reviews by Seller | Average review score per seller | `kpi_reviews_by_seller` |
| 14 | Low Rated Orders | % of orders with review score < 3 | `kpi_low_rated` |

**Output Schema**: `reporting_Ecommerce_Orders_List`

---

### 5. Gold Layer - Data Cubes
**Notebook**: `03_gold/03_nb_data_cube`

**Purpose**: Create pre-aggregated analytical cubes for fast OLAP-style queries.

#### Data Cubes:

**1. Orders Cube** (`cube_orders`)
* **Dimensions**: year, month, quarter, customer_state, order_status
* **Measures**:
  * `total_orders`
  * `unique_customers`
  * `avg_delivery_days`
  * `delivered_orders`
  * `canceled_orders`

**2. Order Items Cube** (`cube_order_items`)
* **Dimensions**: year, month, quarter, product_category_name, seller_state
* **Measures**:
  * `total_items`
  * `unique_orders`
  * `total_revenue`
  * `total_freight`
  * `avg_item_price`
  * `avg_freight_value`

**3. Payments Cube** (`cube_payments`)
* **Dimensions**: year, month, quarter, payment_type, customer_state
* **Measures**:
  * `total_payments`
  * `unique_orders`
  * `total_payment_value`
  * `avg_payment_value`

**4. Reviews Cube** (`cube_reviews`)
* **Dimensions**: year, month, quarter, review_score, customer_state
* **Measures**:
  * `total_reviews`
  * `unique_orders`
  * `unique_customers`

**Output Schema**: `data_cube_Ecommerce_Orders_List`

---

## Data Flow Summary

```
RAW CSV FILES (Azure Blob)
    ↓
[BRONZE] 9 raw tables → Delta format
    ↓
[SILVER] Data cleaning & validation
    ├── Remove duplicates
    ├── Drop nulls
    ├── Validate date sequences
    └── Aggregate payments
    ↓
[GOLD] Three analytical layers:
    ├── Dimensional Model (star schema)
    │   ├── 5 Dimension Tables
    │   └── 4 Fact Tables
    ├── KPI Tables (14 metrics)
    └── Data Cubes (4 cubes)
```

---

## Technologies Used

* **Platform**: Databricks
* **Compute**: Serverless Interactive Cluster
* **Storage Format**: Delta Lake
* **Data Catalog**: Unity Catalog
* **Source Storage**: Azure Blob Storage (ADLS Gen2)
* **Language**: Python (PySpark) & SQL
* **Secret Management**: Databricks Secrets

---

## Usage Instructions

### Initial Setup

1. **Configure Secrets**:
   ```python
   dbutils.secrets.get(scope="EcommerceScope", key="Ecommercekey")
   ```

2. **Set Storage Configuration**:
   * Storage Account: `oliststorage12345`
   * Container: `olistcontainer123`
   * Access Key: Retrieved from secrets

### Running the Pipeline

Execute notebooks in order:

```bash
1. 01_bronze/01_bronze_ingestion     # Ingest raw data
2. 02_silver/01_nb_silver            # Clean and validate
3. 03_gold/01_nb_gold                # Build dimensional model
4. 03_gold/02_nb_kpi                 # Generate KPIs
5. 03_gold/03_nb_data_cube           # Create analytical cubes
```

### Querying the Data

**Example: Query Monthly Revenue**
```sql
SELECT * 
FROM ecommerce_orders_list.reporting_ecommerce_orders_list.kpi_revenue_by_month
ORDER BY year DESC, month DESC;
```

**Example: Query Orders Cube**
```sql
SELECT 
    year,
    month,
    customer_state,
    SUM(total_orders) as orders,
    AVG(avg_delivery_days) as avg_delivery
FROM ecommerce_orders_list.data_cube_ecommerce_orders_list.cube_orders
WHERE year = 2018
GROUP BY year, month, customer_state;
```

---

## Data Quality Notes

* **Temporal Validation**: Orders with invalid date sequences are filtered in the Silver layer
* **Duplicate Handling**: All tables are deduplicated before further processing
* **Null Handling**: Rows with missing critical values are removed
* **Referential Integrity**: Orphaned records in child tables are removed via semi-joins
* **Late Deliveries**: Orders are flagged when delivered after the estimated date

---

## Future Enhancements

* Implement incremental loading (CDC) instead of full overwrites
* Add data quality checks and alerting
* Create downstream dashboards for visualization
* Add data lineage tracking
* Implement SCD Type 2 for dimension tables
* Schedule pipeline runs with Databricks Workflows

---

## Project Structure

```
Ecommerece_Orders_List/
├── README.md
├── 01_bronze/
│   └── 01_bronze_ingestion.ipynb
├── 02_silver/
│   └── 01_nb_silver.ipynb
└── 03_gold/
    ├── 01_nb_gold.ipynb
    ├── 02_nb_kpi.ipynb
    └── 03_nb_data_cube.ipynb
```

---

## Contact & Maintenance

**Owner**: mohita4a4@gmail.com  
**Last Updated**: April 19, 2026  
**Pipeline Status**: Active  

---

*This documentation was generated automatically based on notebook analysis.*