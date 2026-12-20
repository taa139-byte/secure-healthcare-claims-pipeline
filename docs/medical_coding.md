
# Medical Coding Integration

## Overview

This project incorporates medical coding into a healthcare claims ETL pipeline. The goal is to identify, organize, and validate diagnosis and procedure codes found in Medicare Fee-For-Service claims data.

## Coding Systems

### 1. ICD-10-CM Diagnosis Codes

ICD-10-CM codes identify medical conditions and diagnoses associated with healthcare claims.

Relevant source fields:
- PRNCPAL_DGNS_CD
- ICD_DGNS_CD1 through ICD_DGNS_CD25
- ICD_DGNS_VRSN_CD fields

The pipeline will identify the applicable diagnosis code version and validate codes against the appropriate reference data.

### 2. CPT and HCPCS Procedure Codes

CPT and HCPCS codes identify medical procedures, services, supplies, and equipment billed on healthcare claims.

Relevant source field:
- HCPCS_CD

The pipeline will distinguish CPT/HCPCS code categories using authoritative code-set references rather than assuming every code belongs to the same category.

### 3. ICD Procedure Codes

Institutional claims can contain ICD procedure codes.

Relevant source fields:
- ICD_PRCDR_CD1 through ICD_PRCDR_CD25
- PRCDR_DT1 through PRCDR_DT25

These codes will be handled separately from CPT/HCPCS codes.

## Data Quality Checks

The pipeline will include the following checks:

- Identify missing diagnosis codes where required.
- Identify missing or invalid code-version indicators.
- Validate diagnosis codes against the correct ICD code set.
- Validate HCPCS/CPT codes against the appropriate reference data.
- Check whether a code was effective on the claim's service date.
- Preserve the original code values for traceability.
- Quarantine records that fail defined validation rules.

## Database Design

Medical codes will be stored in structured database tables.

Potential tables:
- diagnosis_codes
- procedure_codes
- claim_diagnoses
- claim_procedures

The design will preserve relationships between claims and their associated diagnosis and procedure codes.

## Reporting Opportunities

Power BI dashboards may include:
- Most frequently reported diagnoses.
- Most frequently billed procedures.
- Claims by diagnosis category.
- Procedure utilization by service category.
- Medical coding validation failures.

## Limitations

This project is an educational data engineering and analytics project. Code validation does not establish medical necessity, guarantee reimbursement, or certify coding compliance.

ICD-11 is not included in the current source dataset. It may be considered as a future extension.
