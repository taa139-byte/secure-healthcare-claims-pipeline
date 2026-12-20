
# Healthcare Claims Data

## Overview

This folder stores the source data used in the Secure Healthcare Claims Pipeline project.

The project uses Medicare Fee-For-Service (FFS) claims data to demonstrate healthcare data extraction, transformation, validation, and secure database loading.

## Folder Structure

- `raw/` - Original source data files.
- `raw/extracted/` - CSV files extracted from the original ZIP archive.

## Source Files

The dataset contains seven types of Medicare claims:

- `carrier.csv` - Physician and professional service claims.
- `dme.csv` - Durable medical equipment claims.
- `hha.csv` - Home health agency claims.
- `hospice.csv` - Hospice claims.
- `inpatient.csv` - Hospital inpatient claims.
- `outpatient.csv` - Hospital outpatient claims.
- `snf.csv` - Skilled nursing facility claims.

## Data Security

Original claims data should remain on the local computer and should not be uploaded to the public GitHub repository.

Sensitive information must be protected throughout the ETL process.
