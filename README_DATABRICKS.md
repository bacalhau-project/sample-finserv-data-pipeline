# Databricks Credit Assessment Pipeline

## The 5 Most Common Data Sources for Financial Credit Checking

This pipeline demonstrates the **5 most common data ingestion patterns** used by financial institutions for credit assessment, implemented with **Databricks** as the backend processing engine.

### 1. **Real-time Credit Bureau APIs** ⚡ (Most Common for Instant Decisions)
- **Providers**: Experian, Equifax, TransUnion 
- **Usage**: Instant credit card approvals, loan applications
- **Pattern**: RESTful APIs with real-time responses
- **Implementation**: Python functions with circuit breakers, rate limiting
- **Data**: Credit scores, payment history, debt-to-income ratios

### 2. **SFTP Batch Files** 📁 (Most Common for Bulk Processing)
- **Providers**: Credit bureaus, financial institutions, regulatory bodies
- **Usage**: Daily/weekly bulk data updates, regulatory reporting
- **Pattern**: Encrypted GPG files transferred via SFTP
- **Implementation**: Airflow SFTP operators with decryption
- **Data**: Comprehensive credit reports, transaction histories

### 3. **ODBC Database Connections** 🗄️ (Most Common for Internal Data)
- **Sources**: Core banking systems (Oracle, DB2, SQL Server)
- **Usage**: Customer relationship data, account balances, transaction history
- **Pattern**: Direct database queries with incremental extraction
- **Implementation**: JDBC/ODBC connections with CDC where possible
- **Data**: Account balances, customer demographics, internal risk scores

### 4. **File Upload Processing** 📤 (Most Common for Manual/Ad-hoc Data)
- **Sources**: Excel/CSV files from business users, external partners
- **Usage**: Manual credit assessments, one-off analyses, vendor data
- **Pattern**: Web upload interface with validation and security scanning
- **Implementation**: File sensors with comprehensive validation scripts
- **Data**: Specialized risk data, manual overrides, third-party assessments

### 5. **Open Banking APIs** 🏦 (Trending for Account Verification)
- **Providers**: Plaid, Yodlee, TrueLayer, Yapily
- **Usage**: Income verification, spending pattern analysis, account validation
- **Pattern**: OAuth-based APIs with customer consent
- **Implementation**: REST APIs with token management
- **Data**: Bank account balances, transaction categorization, income streams

## Geographic & GDPR Compliance Features 🌍

### Geographic Location Processing
- **IP Geolocation**: Risk assessment based on transaction locations
- **Country Risk Scoring**: Adjust credit decisions by geographic risk
- **Regulatory Compliance**: Different rules by jurisdiction (US, EU, UK, APAC)
- **Currency Handling**: Multi-currency transaction processing

### GDPR Implementation (EU Customers)
- **Consent Management**: Track data processing consent with timestamps
- **Data Retention**: Automatic expiry of personal data after retention period
- **Right to be Forgotten**: Automated customer data erasure
- **Data Anonymization**: Hash-based anonymization for expired data
- **Data Residency**: Ensure EU customer data stays in EU regions
- **Audit Trails**: Complete lineage for regulatory compliance

## Databricks Architecture

### Why Databricks for Financial Services?
- **Unified Analytics**: Single platform for data engineering, ML, and analytics
- **Delta Lake**: ACID transactions, time travel, schema evolution
- **Security**: Enterprise-grade security with data governance
- **Scalability**: Auto-scaling clusters for variable workloads
- **Compliance**: SOC 2, ISO 27001, GDPR compliant

### Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     AIRFLOW ORCHESTRATION                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │Credit Bureau│  │ SFTP Batch  │  │ODBC Database│  │File Uploads │ │
│  │    APIs     │  │   Files     │  │Connections  │  │   (CSV)     │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │
│         │               │               │               │        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │              Open Banking APIs (Plaid, etc.)              │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                 DATABRICKS PROCESSING                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │  Raw Data   │  │   Data      │  │   Feature   │  │   Model     │ │
│  │ Validation  │  │Standardizat.│  │Engineering  │  │  Training   │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │
│         │               │               │               │        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │              GDPR & Geographic Processing                  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│         │               │               │               │        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                 DELTA LAKE STORAGE                         │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                     OUTPUT SYSTEMS                             │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │  Credit     │  │Regulatory   │  │  Business   │  │   Risk      │ │
│  │ Decisions   │  │ Reports     │  │Intelligence │  │Monitoring   │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Key Files

### Airflow DAG
- [`databricks_credit_pipeline.py`](file:///Users/daaronch/code/sample-pipeline/airflow/dags/databricks_credit_pipeline.py) - Main orchestration with all 5 data patterns

### Databricks Notebooks  
- [`process_credit_api_data.py`](file:///Users/daaronch/code/sample-pipeline/databricks/notebooks/credit_risk/process_credit_api_data.py) - Credit bureau API processing
- [`gdpr_compliance.py`](file:///Users/daaronch/code/sample-pipeline/databricks/notebooks/credit_risk/gdpr_compliance.py) - GDPR compliance automation

### Validation Scripts
- [`validate_uploaded_files.py`](file:///Users/daaronch/code/sample-pipeline/scripts/validate_uploaded_files.py) - File upload validation with security scanning

## Most Common Tools by Data Source

| Data Source | Most Popular Tools | Why |
|-------------|-------------------|-----|
| Credit Bureau APIs | REST clients, Circuit breakers | Real-time decisions need reliability |
| SFTP Batch | Airflow SFTP operators, GPG | Legacy systems, security requirements |
| ODBC Databases | Spark JDBC, CDC tools | Direct access to core systems |
| File Uploads | pandas, Great Expectations | Business user flexibility |
| Open Banking | OAuth libraries, Plaid SDK | Standardized banking APIs |

## GDPR Compliance Patterns

### 1. **Consent Tracking** (Required)
```python
consent_df = spark.table("gdpr.customer_consent")
gdpr_customers = df.join(consent_df, "customer_id").filter("consent_given = true")
```

### 2. **Data Retention** (Required)
```python
retention_cutoff = F.date_sub(F.current_date(), 365)  # 1 year retention
expired_data = df.filter(F.col("created_date") < retention_cutoff)
```

### 3. **Data Anonymization** (Common)
```python
anonymized_df = df.withColumn("customer_id", sha256_udf(F.col("customer_id")))
```

### 4. **Geographic Residency** (Required for EU)
```python
eu_customers = df.filter(F.col("region") == "EU")
# Ensure processing in EU regions only
```

## Common Business Rules

### Credit Score Standardization
Different bureaus use different scales - normalize to 0-1:
```python
def standardize_score(bureau, score):
    if bureau in ["experian", "equifax", "transunion"]:
        return (score - 300) / 550  # US scale 300-850
    elif "uk" in bureau:
        return score / 700  # UK scale 0-700
    elif bureau == "schufa":
        return (850 - score) / 550  # German scale (inverted)
```

### Geographic Risk Adjustment
```python
risk_multipliers = {"US": 1.0, "EU": 1.1, "UK": 1.05, "APAC": 1.2}
adjusted_score = base_score * risk_multipliers[region]
```

### Real-World Usage Patterns

1. **Morning Batch Processing** (2-6 AM): SFTP files, database extracts
2. **Real-time APIs** (24/7): Credit bureau calls for instant decisions  
3. **Business Hours** (9-5): File uploads, manual reviews
4. **Weekly/Monthly**: Regulatory reporting, model retraining

This pipeline represents the actual patterns used by major financial institutions for credit assessment, implemented with the most popular tools in each category.
