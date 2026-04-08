# USPTO Patent Intelligence
### Bibliographic Data, Assignments, Citations & Inventor Networks — by The Data Developers

[![Snowflake Marketplace](https://img.shields.io/badge/Available%20on-Snowflake%20Marketplace-29B5E8?style=flat&logo=snowflake)](https://app.snowflake.com/marketplace)
[![Data Source](https://img.shields.io/badge/Source-USPTO%20PatentsView%20%26%20Google%20Patents-blue)](https://patentsview.org)
[![License](https://img.shields.io/badge/License-Commercial-green)](https://www.thedatadevelopers.com)
[![Patents](https://img.shields.io/badge/Patents-21.6M%2B%20US%20Grants-orange)](https://patentsview.org)
[![Citations](https://img.shields.io/badge/Citations-121M%2B%20Records-red)](https://patentsview.org)

---

## Overview

The **USPTO Patent Intelligence** dataset by **The Data Developers** delivers the complete US patent universe — 16 fully structured, cross-linked tables covering 21.6 million patent grants, 121 million citation records, 7.2 million assignment transactions, and 45 million CPC classification records — query-ready directly in your Snowflake environment.

---

## Scale & Coverage

| Metric | Value |
|--------|-------|
| US Patent Grant Records | 21.6M+ |
| US Patent Citation Records | 121M+ |
| Foreign Patent Citation Records | 33M+ |
| Patent Assignment Transactions | 7.2M+ (since 1970) |
| Patent-Inventor Relationships | 19.3M+ |
| Patent-Assignee Relationships | 7.3M+ |
| Raw Assignee Records | 7.2M+ |
| CPC Classification Records | 45M+ |
| IPC Classification Records | 19.1M+ |
| Inventor/Assignee Locations | 242,926 |
| Government Interest Statements | 159,086 |
| Tables | 16 |
| Geographic Coverage | US Patents — inventors and assignees from 50+ countries |
| Data Coverage | Patents through 2017 (PatentsView) + broader via Google Patents |
| Update Frequency | Annual |

---

## Database Structure

**Schema:** `PATENTS`

---

## Table Reference

### PATENT_PUBLICATIONS
**Google Patents Public Data — Full Bibliographic Records**

| Column | Type | Description |
|--------|------|-------------|
| `PUBLICATION_NUMBER` | VARCHAR | Unique patent publication number — primary key |
| `COUNTRY_CODE` | VARCHAR | Country of publication |
| `FILING_DATE` | INTEGER | Application filing date (YYYYMMDD) |
| `GRANT_DATE` | INTEGER | Patent grant date (YYYYMMDD) |
| `PRIORITY_DATE` | INTEGER | Earliest priority date |
| `TITLE_LOCALIZED` | VARIANT | Patent title array |
| `ABSTRACT_LOCALIZED` | VARIANT | Patent abstract array |
| `ASSIGNEE_HARMONIZED` | VARIANT | Harmonized assignee name and country array |
| `INVENTOR_HARMONIZED` | VARIANT | Harmonized inventor name and country array |
| `IPC` | VARIANT | IPC classification codes array |
| `CPC` | VARIANT | CPC classification codes array |
| `CLAIMS_LOCALIZED` | VARIANT | Patent claims text array |
| `CITATION` | VARIANT | Citation records array |
| `FAMILY_ID` | INTEGER | Patent family identifier |

---

### PATENTSVIEW_PATENT
**PatentsView Core Patent Table**

| Column | Type | Description |
|--------|------|-------------|
| `ID` | VARCHAR | PatentsView patent ID — primary join key |
| `TYPE` | VARCHAR | Patent type (utility, design, plant, reissue) |
| `NUMBER` | VARCHAR | Patent number |
| `COUNTRY` | VARCHAR | Country code |
| `PATENT_DATE` | DATE | Grant date |
| `ABSTRACT` | VARCHAR | Full abstract text |
| `TITLE` | VARCHAR | Patent title |
| `KIND` | VARCHAR | Kind code (B1, B2, etc.) |
| `NUM_CLAIMS` | VARCHAR | Number of claims |
| `FILENAME` | VARCHAR | Source XML filename |
| `WITHDRAWN` | VARCHAR | Withdrawn indicator |

---

### PATENTSVIEW_ASSIGNEE
**Harmonized Assignee Entities**

| Column | Type | Description |
|--------|------|-------------|
| `ID` | VARCHAR | Assignee entity ID |
| `TYPE` | VARCHAR | Entity type (2=US company, 3=foreign company, 4=US individual, 6=US government) |
| `NAME_FIRST` | VARCHAR | First name (individuals) |
| `NAME_LAST` | VARCHAR | Last name (individuals) |
| `ORGANIZATION` | VARCHAR | Organization name (companies) |

---

### PATENTSVIEW_PATENT_ASSIGNEE
**Patent to Assignee Mapping**

| Column | Type | Description |
|--------|------|-------------|
| `PATENT_ID` | VARCHAR | Patent ID — join to PATENTSVIEW_PATENT.ID |
| `ASSIGNEE_ID` | VARCHAR | Assignee ID — join to PATENTSVIEW_ASSIGNEE.ID |
| `LOCATION_ID` | VARCHAR | Location ID — join to PATENTSVIEW_LOCATION.ID |
| `SEQUENCE` | VARCHAR | Assignee sequence number |

---

### PATENTSVIEW_RAWASSIGNEE
**Raw Unharmonized Assignee Records As Filed**

| Column | Type | Description |
|--------|------|-------------|
| `UUID` | VARCHAR | Unique record identifier |
| `PATENT_ID` | VARCHAR | Patent ID |
| `ASSIGNEE_ID` | VARCHAR | Harmonized assignee ID |
| `RAWLOCATION_ID` | VARCHAR | Raw location ID |
| `TYPE` | VARCHAR | Entity type code |
| `NAME_FIRST` | VARCHAR | Raw first name as filed |
| `NAME_LAST` | VARCHAR | Raw last name as filed |
| `ORGANIZATION` | VARCHAR | Raw organization name as filed |
| `SEQUENCE` | VARCHAR | Sequence number |

---

### PATENTSVIEW_INVENTOR
**Harmonized Inventor Entities**

| Column | Type | Description |
|--------|------|-------------|
| `ID` | VARCHAR | Inventor entity ID |
| `NAME_FIRST` | VARCHAR | Inventor first name |
| `NAME_LAST` | VARCHAR | Inventor last name |

---

### PATENTSVIEW_PATENT_INVENTOR
**Patent to Inventor Mapping**

| Column | Type | Description |
|--------|------|-------------|
| `PATENT_ID` | VARCHAR | Patent ID — join to PATENTSVIEW_PATENT.ID |
| `INVENTOR_ID` | VARCHAR | Inventor ID — join to PATENTSVIEW_INVENTOR.ID |
| `LOCATION_ID` | VARCHAR | Location ID — join to PATENTSVIEW_LOCATION.ID |
| `SEQUENCE` | VARCHAR | Inventor sequence number |

---

### PATENTSVIEW_CPC_CURRENT
**Cooperative Patent Classification Codes — 45M+ Records**

| Column | Type | Description |
|--------|------|-------------|
| `UUID` | VARCHAR | Unique record identifier |
| `PATENT_ID` | VARCHAR | Patent ID — join to PATENTSVIEW_PATENT.ID |
| `SECTION_ID` | VARCHAR | CPC section (A–H, Y) |
| `SUBSECTION_ID` | VARCHAR | CPC subsection (e.g. A61 = Medical/Pharma) |
| `GROUP_ID` | VARCHAR | CPC group |
| `SUBGROUP_ID` | VARCHAR | CPC subgroup — most granular level |
| `CATEGORY` | VARCHAR | Inventive or additional |
| `SEQUENCE` | VARCHAR | Sequence number |

**Key Life Sciences CPC Subsections:**

| Code | Coverage |
|------|----------|
| `A61K` | Drug preparations |
| `A61P` | Specific therapeutic activity |
| `A61B` | Diagnosis and surgery |
| `C07` | Organic chemistry |
| `C12` | Biochemistry and genetics |

---

### PATENTSVIEW_IPCR
**International Patent Classification Codes — 19M+ Records**

| Column | Type | Description |
|--------|------|-------------|
| `UUID` | VARCHAR | Unique record identifier |
| `PATENT_ID` | VARCHAR | Patent ID |
| `CLASSIFICATION_LEVEL` | VARCHAR | Classification level |
| `SECTION` | VARCHAR | IPC section |
| `IPC_CLASS` | VARCHAR | IPC class |
| `SUBCLASS` | VARCHAR | IPC subclass |
| `MAIN_GROUP` | VARCHAR | IPC main group |
| `SUBGROUP` | VARCHAR | IPC subgroup |
| `SYMBOL_POSITION` | VARCHAR | First or later |
| `CLASSIFICATION_VALUE` | VARCHAR | Inventive or additional |
| `CLASSIFICATION_STATUS` | VARCHAR | Status |
| `CLASSIFICATION_DATA_SOURCE` | VARCHAR | Data source |
| `ACTION_DATE` | VARCHAR | Action date |
| `IPC_VERSION_INDICATOR` | VARCHAR | IPC version |
| `SEQUENCE` | VARCHAR | Sequence number |

---

### PATENTSVIEW_USPATENTCITATION
**US Patent Citation Network — 121M+ Records**

| Column | Type | Description |
|--------|------|-------------|
| `UUID` | VARCHAR | Unique record identifier |
| `PATENT_ID` | VARCHAR | Citing patent ID |
| `CITATION_ID` | VARCHAR | Cited patent ID |
| `DATE` | VARCHAR | Citation date |
| `NAME` | VARCHAR | Cited patent name |
| `KIND` | VARCHAR | Kind code of cited patent |
| `COUNTRY` | VARCHAR | Country of cited patent |
| `CATEGORY` | VARCHAR | Citation category |
| `SEQUENCE` | VARCHAR | Sequence number |

---

### PATENTSVIEW_FOREIGNCITATION
**Foreign Patent Citations — 33M+ Records**

| Column | Type | Description |
|--------|------|-------------|
| `UUID` | VARCHAR | Unique record identifier |
| `PATENT_ID` | VARCHAR | Citing US patent ID |
| `DATE` | VARCHAR | Citation date |
| `NUMBER` | VARCHAR | Foreign patent number |
| `COUNTRY` | VARCHAR | Country of cited patent |
| `CATEGORY` | VARCHAR | Citation category |
| `SEQUENCE` | VARCHAR | Sequence number |

---

### PATENT_ASSIGNMENTS
**Patent Ownership Transfer History — Since 1970**

| Column | Type | Description |
|--------|------|-------------|
| `RF_ID` | VARCHAR | Reel/frame ID — unique assignment identifier |
| `FILE_ID` | VARCHAR | Assignment file identifier |
| `CNAME` | VARCHAR | Assignee name receiving ownership |
| `CADDRESS_1` | VARCHAR | Address line 1 |
| `CADDRESS_2` | VARCHAR | Address line 2 |
| `CADDRESS_3` | VARCHAR | Address line 3 |
| `CADDRESS_4` | VARCHAR | Address line 4 |
| `REEL_NO` | VARCHAR | Reel number |
| `FRAME_NO` | VARCHAR | Frame number |
| `CONVEY_TEXT` | VARCHAR | Conveyance type (ASSIGNMENT, LICENSE, MERGER, SECURITY AGREEMENT, etc.) |
| `RECORD_DT` | VARCHAR | Date recorded at USPTO |
| `LAST_UPDATE_DT` | VARCHAR | Last update date |
| `PAGE_COUNT` | VARCHAR | Pages in document |
| `PURGE_IN` | VARCHAR | Purge indicator |

---

### PATENT_ASSIGNMENT_MATCH
**Assignment to Publication Number Bridge**

| Column | Type | Description |
|--------|------|-------------|
| `PUBLICATION_NUMBER` | VARCHAR | Join to PATENT_PUBLICATIONS |
| `GRANT_DOC_NUM` | VARCHAR | Grant document number |
| `PGPUB_DOC_NUM` | VARCHAR | Pre-grant publication number |

---

### PATENTSVIEW_LOCATION
**Inventor and Assignee Locations**

| Column | Type | Description |
|--------|------|-------------|
| `ID` | VARCHAR | Location ID |
| `CITY` | VARCHAR | City |
| `STATE` | VARCHAR | US state code |
| `COUNTRY` | VARCHAR | Country code |
| `LATITUDE` | VARCHAR | Latitude |
| `LONGITUDE` | VARCHAR | Longitude |
| `COUNTY` | VARCHAR | County |
| `STATE_FIPS` | VARCHAR | State FIPS code |
| `COUNTY_FIPS` | VARCHAR | County FIPS code |

---

### PATENTSVIEW_GOVERNMENT_INTEREST
**Government-Funded Patents — 159K Records**

| Column | Type | Description |
|--------|------|-------------|
| `PATENT_ID` | VARCHAR | Patent ID |
| `GI_STATEMENT` | VARCHAR | Full government interest statement text |

---

### PATENTSVIEW_MATCH
**PatentsView to Google Patents Bridge**

| Column | Type | Description |
|--------|------|-------------|
| `PATENT_ID` | VARCHAR | PatentsView patent ID |
| `PUBLICATION_NUMBER` | VARCHAR | Google Patents publication number |

---

## Data Model

```
PATENT_PUBLICATIONS (Google Patents — 21.6M)
  PUBLICATION_NUMBER ──► PATENT_ASSIGNMENT_MATCH
                                │
                         PATENT_ASSIGNMENTS (7.2M)
                         CONVEY_TEXT: ASSIGNMENT/LICENSE/MERGER

PATENTSVIEW_PATENT (PatentsView — 7.9M)
  ID ──┬──► PATENTSVIEW_PATENT_ASSIGNEE ──► PATENTSVIEW_ASSIGNEE
       │    PATENTSVIEW_RAWASSIGNEE          (harmonized + raw)
       │         └──► PATENTSVIEW_LOCATION
       │
       ├──► PATENTSVIEW_PATENT_INVENTOR ──► PATENTSVIEW_INVENTOR
       │         └──► PATENTSVIEW_LOCATION
       │
       ├──► PATENTSVIEW_CPC_CURRENT     (45M records — A61 = pharma)
       ├──► PATENTSVIEW_IPCR            (19M records)
       ├──► PATENTSVIEW_USPATENTCITATION (121M records)
       ├──► PATENTSVIEW_FOREIGNCITATION  (33M records)
       └──► PATENTSVIEW_GOVERNMENT_INTEREST (159K records)

PATENTSVIEW_MATCH
  PATENT_ID ◄──────────────────────► PUBLICATION_NUMBER
  (bridges PatentsView ↔ Google Patents)
```

---

## Key Concepts

**CPC A61 Filter for Life Sciences**
`WHERE SUBSECTION_ID = 'A61'` isolates all pharmaceutical and medical patents — the primary filter for life sciences patent landscape analysis.

**MFTR_NAME = 'Overall' equivalent**
In PATENT_ASSIGNMENTS filter `CONVEY_TEXT = 'ASSIGNMENT'` for true ownership transfers. MERGER, LICENSE, and SECURITY AGREEMENT records represent different transaction types.

**Assignee Harmonization**
Use `PATENT_PUBLICATIONS.ASSIGNEE_HARMONIZED` for consistent company names across variations. Use `PATENTSVIEW_RAWASSIGNEE.ORGANIZATION` for exact filing names.

**Citation Direction**
In PATENTSVIEW_USPATENTCITATION — `PATENT_ID` is the citing patent, `CITATION_ID` is the cited patent. Query `CITATION_ID = 'X'` to find all patents that cite patent X (forward citations = impact signal).

**Government Interest**
PATENTSVIEW_GOVERNMENT_INTEREST identifies Bayh-Dole Act patents from federally funded research — critical for technology transfer, licensing, and march-in rights analysis.

---

## Geographic Coverage

**Patent Jurisdiction:** United States — USPTO-issued patents only

**Inventor & Assignee Origins:** Global — 50+ countries including US, Japan, Germany, South Korea, China, UK, France, Switzerland, Netherlands, Taiwan, Canada, Israel, Sweden, Denmark and more

**Geographic Granularity:** City, state, country, latitude/longitude via PATENTSVIEW_LOCATION

---

## Update Frequency

| Source | Frequency | Current Coverage |
|--------|-----------|-----------------|
| PatentsView | Annual | Through 2017 |
| Google Patents Public Data | Annual | Broader coverage |
| Patent Assignments | Annual | Since 1970 |

New year releases added annually as USPTO and Google Patents publish updates.

---

## Use Cases

**Pharmaceutical Patent Cliff Analysis** — Map drug patents by CPC A61K/A61P, identify expiry timelines, assess generic entry risk

**IP Due Diligence & M&A** — Complete portfolio mapping, ownership transfer history, citation strength assessment

**Technology Landscape Mapping** — CPC-based technology concentration, white space identification, competitive positioning

**Inventor Network Analysis** — Inventor mobility tracking, prolific inventor identification, co-invention mapping

**Patent Litigation Support** — Prior art citation networks, foundational patent identification, validity analysis

**Government-Funded Innovation** — NIH, DOD, DOE-funded patent identification for technology transfer analysis


---

**Website:** [thedatadevelopers.com](https://www.thedatadevelopers.com)
**Contact:** spport.marketplace@thedatadevelopers.com

---
