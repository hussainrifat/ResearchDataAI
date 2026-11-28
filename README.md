# QDArchive — Automated Data Acquisition & AI-Powered Classification

## Overview

QDArchive is a data engineering and artificial intelligence project exploring automated research data acquisition, metadata extraction, intelligent classification, and structured knowledge management at scale.

Driven by my interest in data engineering, artificial intelligence, and open research infrastructure, this project investigates how heterogeneous research datasets can be automatically discovered, collected, standardized, classified, and organized into a searchable data ecosystem.

The system integrates multiple research repositories, combines REST API integration with automated web scraping, manages large-scale file acquisition, and leverages Large Language Models (LLMs) for semantic classification using the internationally standardized ISIC Rev. 5 taxonomy.

## Project at a Glance

| Metric | Result |
|--------|--------|
| Research repositories integrated | 2 |
| Research projects processed | 1,256 |
| File records indexed | 4,879 |
| Successfully downloaded files | 1,549 |
| Downloaded data volume | 28.64 GB |
| Keywords indexed | 6,884 |
| Researcher and contributor records | 4,926 |
| License records | 1,256 |
| AI-classified projects | 1,256 |
| Classification standard | ISIC Rev. 5 |
| AI classification engine | Anthropic Claude API |
| Database engine | SQLite |

## Motivation

Research data is distributed across numerous repositories, each with different metadata standards, access policies, data formats, and technical interfaces.

Discovering, collecting, and organizing these datasets manually is inefficient, particularly when working with thousands of research projects.

This project explores how automated data pipelines and artificial intelligence can address these challenges through:

- Large-scale automated data acquisition.
- Multi-source repository integration.
- Structured metadata extraction.
- Intelligent document and project classification.
- Standardized research data organization.
- Automated reporting and analytical insights.
- Transparent and reproducible data processing.

## Technology Stack

| Category | Technology |
|----------|------------|
| Programming language | Python |
| Database | SQLite |
| Data acquisition | REST APIs, Web Scraping |
| Metadata processing | XML, JSON, CSV |
| Metadata standard | DDI-C 2.5 |
| Artificial intelligence | Anthropic Claude API |
| Classification taxonomy | ISIC Rev. 5 |
| Data export | CSV, XLSX, PDF |
| Visualization | Matplotlib |
| Spreadsheet processing | OpenPyXL |
| Authentication | OAuth 2.0 |
| Configuration management | Environment Variables |
| Version control | Git |

## System Architecture

```text
Research Repositories
        |
        v
+-----------------------------+
| Data Acquisition Layer      |
| REST API + Web Scraping     |
+-----------------------------+
        |
        v
+-----------------------------+
| Metadata Extraction         |
| JSON + XML Processing       |
+-----------------------------+
        |
        v
+-----------------------------+
| File Acquisition Pipeline   |
| Rate Limiting + Retry Logic |
| Download Status Tracking    |
+-----------------------------+
        |
        v
+-----------------------------+
| Structured SQLite Database  |
| Projects, Files, Metadata   |
+-----------------------------+
        |
        v
+-----------------------------+
| Project Type Classification |
| File Extension Analysis     |
+-----------------------------+
        |
        v
+-----------------------------+
| AI Classification Engine    |
| Claude API + ISIC Rev. 5     |
+-----------------------------+
        |
        v
+-----------------------------+
| Analytics & Reporting       |
| CSV + XLSX + PDF            |
+-----------------------------+
```

---

## Phase 1 — Automated Data Acquisition

### Integrated Data Sources

The system integrates two research data repositories with fundamentally different acquisition mechanisms.

| Repository | Integration Method |
|------------|--------------------|
| Dryad | REST API v2 |
| Finnish Social Science Data Archive (FSD) | Automated Catalogue Scraping |

The acquisition pipeline handles repository-specific metadata formats, authentication requirements, pagination, rate limits, and file access restrictions.

### Acquisition Results

| Source | Projects | Successful Downloads | Failed Downloads | Method |
|--------|----------|----------------------|------------------|--------|
| Dryad | 853 | 1,141 | 3,342 | REST API |
| FSD Finland | 403 | 408 | 396 | Web Scraping |
| **Total** | **1,256** | **1,549** | **3,738** | |

**Total downloaded data volume: 28.64 GB**

Failed downloads primarily resulted from repository rate limits and access restrictions. These records remain indexed within the database for future processing and analysis.

### Qualitative Data Analysis Files

| Extension | Software | Count |
|-----------|----------|-------|
| `.nvp` | NVivo | 1 |

Only one recognizable qualitative data analysis project file was identified across the collected dataset.

This observation highlights a potential gap in the public availability of reusable qualitative analysis artifacts, although repository coverage and access restrictions limit broader conclusions.

### Primary Data Files

| File Type | Count | Potential Content |
|-----------|-------|-------------------|
| `.txt` | 140 | Transcripts and coded text |
| `.csv` | 107 | Survey responses and structured data |
| `.xlsx` | 79 | Responses and coding sheets |
| `.docx` | 62 | Transcripts and field notes |
| `.pdf` | 26 | Research protocols and reports |
| `.doc` | 3 | Research documents |
| `.xml` | 403 | Structured DDI-C metadata |

File categories are based on extensions and available metadata. Extensions alone do not establish the semantic nature of the underlying content.

### Search and Discovery Strategy

The Dryad acquisition pipeline uses 15 targeted search queries to discover potentially relevant qualitative research projects:

- Qualitative research
- Qualitative data
- Interview study
- Qualitative research data
- QDPX
- Interview transcripts
- Focus group qualitative
- Thematic analysis
- Grounded theory
- Semi-structured interview
- Case study qualitative
- Phenomenology
- Content analysis qualitative
- Discourse analysis
- Interview transcript

### Automated Catalogue Processing

The FSD acquisition pipeline processes the qualitative research catalogue through parameter-based pagination.

A total of 403 research studies were indexed across nine catalogue pages.

Publicly available DDI-C 2.5 XML metadata was extracted and processed into the standardized database structure.

Restricted research files were recorded with their corresponding access status rather than attempting to bypass repository authentication requirements.

### Database Architecture

The relational database organizes heterogeneous research metadata into a consistent structure.

| Table | Records | Description |
|-------|---------|-------------|
| REPOSITORIES | 2 | Integrated data sources |
| PROJECTS | 1,256 | Research project metadata |
| FILES | 4,879 | File metadata and acquisition status |
| KEYWORDS | 6,884 | Project-level keywords |
| PERSON_ROLE | 4,926 | Researcher and contributor relationships |
| LICENSES | 1,256 | Licensing and access information |

The database preserves source metadata while supporting downstream classification, analytics, and reporting.

### Data Engineering Challenges

#### Repository Access Restrictions

Some research files require authenticated access or additional permissions.

The acquisition pipeline records restricted resources using explicit status codes such as:

- `FAILED_LOGIN_REQUIRED`
- `FAILED_SERVER_UNRESPONSIVE`

This approach preserves dataset visibility without bypassing repository access controls.

#### API Rate Limiting

Large-scale file acquisition encountered HTTP 429 responses from the Dryad API.

The pipeline incorporates:

- Request throttling.
- Configurable request delays.
- Dedicated retry processing.
- Persistent download status tracking.
- Separation of file discovery from file acquisition.

#### Semantic Search Ambiguity

Search terms such as "qualitative research" can retrieve datasets from unrelated scientific disciplines.

For example, qualitative analysis in chemistry or biology does not necessarily represent qualitative social science research.

The acquisition pipeline preserves discovered project metadata and delegates further categorization to the classification layer.

#### Incomplete Metadata

A total of 149 Dryad projects contained no keyword metadata.

Missing values were preserved rather than replaced with artificially generated information during acquisition.

#### Heterogeneous Licensing Standards

Different repositories represent licensing and access permissions differently.

The system preserves original licensing descriptions and access categories to maintain transparency and support future data governance decisions.

#### API Authentication and Download Endpoints

Bulk download endpoints returned authorization errors during acquisition.

The pipeline therefore uses individual file download endpoints where access is available.

#### Dynamic Catalogue Pagination

JavaScript-rendered catalogue navigation presented challenges for traditional HTML link traversal.

The scraper resolves pagination through URL query parameters, enabling systematic catalogue processing.

---

## Phase 2 — Intelligent Data Classification

The classification pipeline combines deterministic file-based categorization with LLM-powered semantic classification.

### Project Type Classification

Each research project is categorized based on its indexed file records.

| Classification | Description |
|----------------|-------------|
| `QDA_PROJECT` | Contains recognizable qualitative data analysis project files |
| `QD_PROJECT` | Contains potential primary qualitative research documents |
| `OTHER_PROJECT` | Contains other identifiable data files |
| `NOT_A_PROJECT` | Insufficient file information for classification |

The classification process evaluates all available file metadata, including records associated with unsuccessful downloads.

This prevents temporary acquisition failures from being incorrectly interpreted as missing research data.

### Project Classification Results

| Classification | Dryad | FSD | Total |
|----------------|-------|-----|-------|
| QDA_PROJECT | 1 | 0 | 1 |
| QD_PROJECT | 340 | 4 | 344 |
| OTHER_PROJECT | 498 | 399 | 897 |
| NOT_A_PROJECT | 14 | 0 | 14 |
| **Total** | **853** | **403** | **1,256** |

### Data Quality Improvement

An initial classification approach based exclusively on successfully downloaded files would have incorrectly categorized 729 Dryad projects as `NOT_A_PROJECT`.

The improved implementation separates file availability from file identification.

By evaluating all indexed file records, the classification pipeline produces a more representative categorization of the available repository metadata.

---

## Phase 3 — AI-Powered Semantic Classification

### ISIC Rev. 5 Classification

All 1,256 research projects were processed through an LLM-powered classification pipeline using the Anthropic Claude API.

The classification engine evaluates available project metadata, including:

- Project titles.
- Research descriptions.
- Keywords.
- Available contextual information.

Each project receives a predicted ISIC Rev. 5 section and division classification.

ISIC stands for the International Standard Industrial Classification of All Economic Activities.

In this project, ISIC is used experimentally to organize research projects according to their associated economic and activity domains.

### Structured Classification Output

| Field | Example |
|-------|---------|
| `isic_section_code` | R |
| `isic_section_name` | Human health and social work activities |
| `isic_division_code` | 86 |
| `isic_division_name` | Human health activities |
| `isic_confidence` | high / medium / low |

Classification results are stored directly in the relational database, enabling structured queries, analytical comparisons, and automated reporting.

Confidence labels represent model-generated estimates rather than independently calibrated probabilities.

### Overall Classification Distribution

| Section | Activity Domain | Projects |
|---------|-----------------|----------|
| N | Professional, scientific and technical activities | 649 |
| R | Human health and social work activities | 384 |
| A | Agriculture, forestry and fishing | 84 |
| Q | Education | 77 |
| S | Arts, entertainment and recreation | 43 |
| P | Public administration and defence | 18 |
| L | Financial and insurance activities | 1 |
| **Total** | | **1,256** |

### Classification Coverage

```text
Professional & Scientific     649  (51.7%)
Health & Social Work          384  (30.6%)
Agriculture                    84  ( 6.7%)
Education                      77  ( 6.1%)
Arts & Recreation              43  ( 3.4%)
Public Administration          18  ( 1.4%)
Financial Activities            1  ( 0.1%)
```

### Repository-Specific Classification

#### Dryad — QDA Projects

| ISIC Code | Division | Projects |
|-----------|----------|----------|
| N-72 | Scientific research and development | 1 |

#### Dryad — QD Projects

| ISIC Code | Division | Projects |
|-----------|----------|----------|
| N-72 | Scientific research and development | 205 |
| R-86 | Human health activities | 92 |
| A-01 | Crop and animal production | 30 |
| Q-85 | Education | 6 |
| P-84 | Public administration and defence | 2 |
| R-88 | Social work activities without accommodation | 2 |
| A-03 | Fishing and aquaculture | 1 |
| S-91 | Libraries, archives, museums and cultural activities | 1 |
| S-90 | Creative, arts and entertainment activities | 1 |
| **Total** | | **340** |

#### FSD — QDA Projects

No identifiable QDA project files were found within the accessible repository records.

Restricted file access limits the conclusions that can be drawn about the underlying research projects.

#### FSD — QD Projects

| ISIC Code | Division | Projects |
|-----------|----------|----------|
| S-91 | Libraries, archives, museums and cultural activities | 2 |
| N-72 | Scientific research and development | 1 |
| Q-85 | Education | 1 |
| **Total** | | **4** |

### File-Level Classification

In addition to project-level classification, the pipeline supports individual file classification using filenames and parent project context.

This enables more granular analysis of research artifacts within the broader dataset.

---

## Classification Challenges and Limitations

### Limited Access to Research Files

Repository access restrictions reduce the amount of information available for semantic classification.

Projects with limited metadata may receive less precise classifications than projects with richer descriptions and contextual information.

### Metadata-Driven Classification

The classification engine primarily relies on available metadata.

While this approach enables large-scale processing, it does not replace comprehensive content-level analysis or expert review.

### Cross-Domain Research

Research projects may span multiple scientific disciplines and economic activity domains.

Assigning a single ISIC classification can simplify complex interdisciplinary research topics.

### LLM Classification Reliability

LLM-generated classifications may contain incorrect assignments, inconsistencies, or overly broad fallback categories.

Further evaluation through manually annotated datasets and independent validation is necessary to establish classification accuracy.

### Repository Coverage

The current results reflect two integrated repositories and their accessible metadata.

They should not be interpreted as representative of all publicly available qualitative research data.

---

## Key Engineering Features

- Multi-repository data acquisition.
- REST API integration.
- Automated HTML catalogue scraping.
- OAuth 2.0 authentication.
- XML and JSON metadata processing.
- Relational database architecture.
- Large-scale file acquisition.
- API rate-limit management.
- Dedicated retry mechanisms.
- Persistent acquisition status tracking.
- Deterministic project categorization.
- LLM-powered semantic classification.
- International taxonomy integration.
- Structured classification outputs.
- Confidence-based classification records.
- Automated spreadsheet generation.
- Automated PDF reporting.
- Reproducible data processing workflows.

---

## Project Structure

```text
QDArchive/
├── main.py
├── requirements.txt
├── .env
│
├── scrapers/
│   ├── dryad_scraper.py
│   └── fsd_scraper.py
│
├── db/
│   ├── schema.sql
│   └── database.py
│
├── pipeline/
│   └── downloader.py
│
├── scripts/
│   ├── retry_429.py
│   ├── isic_classifier.py
│   ├── classify_files.py
│   ├── export_classification_xlsx.py
│   └── generate_report_pdf.py
│
├── export/
│   └── metadata.csv
│
└── data/
    ├── dryad/
    └── fsd/
```

Generated database files and analytical reports are maintained separately.

Large research data files are excluded from version control due to their size, licensing considerations, and repository access restrictions.

---

## Getting Started

### Environment Setup

```bash
cd QDArchive

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

### Classification Environment

```bash
python3 -m venv .venv-1
source .venv-1/bin/activate

pip install -r requirements.txt anthropic openpyxl matplotlib
```

### Environment Variables

Create a `.env` file in the project root:

```env
DRYAD_CLIENT_ID=your_client_id
DRYAD_CLIENT_SECRET=your_client_secret
ANTHROPIC_API_KEY=your_api_key
```

API credentials must never be committed to version control.

Dryad API credentials can be obtained through the official Dryad platform:

https://datadryad.org

---

## Usage

### Data Acquisition

```bash
# Run all repository integrations
python3 main.py

# Process Dryad only
python3 main.py --source dryad

# Process FSD only
python3 main.py --source fsd

# Export metadata to CSV
python3 main.py --export

# Display acquisition statistics
python3 main.py --stats

# Retry rate-limited downloads
python3 scripts/retry_429.py
```

### AI-Powered Classification

```bash
# Activate classification environment
source .venv-1/bin/activate

# Classify research projects using ISIC Rev. 5
python3 scripts/isic_classifier.py

# Perform file-level classification
python3 scripts/classify_files.py

# Generate structured spreadsheet reports
python3 scripts/export_classification_xlsx.py

# Generate analytical PDF reports
python3 scripts/generate_report_pdf.py
```

---

## Development Roadmap

- [x] Multi-repository integration
- [x] Automated research project discovery
- [x] REST API-based data acquisition
- [x] Automated catalogue scraping
- [x] Structured metadata extraction
- [x] Relational database implementation
- [x] Large-scale file acquisition
- [x] Rate-limit handling and retry processing
- [x] Deterministic project classification
- [x] LLM-powered semantic classification
- [x] ISIC Rev. 5 taxonomy integration
- [x] File-level classification
- [x] Automated analytical reporting
- [ ] Additional research repository integrations
- [ ] Semantic search using vector embeddings
- [ ] Automated metadata enrichment
- [ ] Duplicate detection across repositories
- [ ] Classification accuracy benchmarking
- [ ] Human-in-the-loop classification validation
- [ ] Local LLM classification experiments
- [ ] Comparative evaluation of classification models
- [ ] Interactive analytics dashboard
- [ ] Knowledge graph integration
- [ ] Scalable distributed data acquisition

---

## Areas of Interest

This project sits at the intersection of:

- Artificial Intelligence
- Data Engineering
- Large Language Models
- Natural Language Processing
- Intelligent Automation
- Web Scraping
- Semantic Classification
- Knowledge Management
- Information Retrieval
- Research Data Infrastructure
- Data Governance
- Knowledge Graphs
- Open Science
- Data Analytics

## Project Status

The initial data acquisition and AI-powered classification pipelines have been implemented.

The system has processed 1,256 research projects, indexed thousands of associated metadata records, and acquired approximately 28.64 GB of research data.

Future exploration will focus on classification reliability, semantic search, metadata enrichment, and scalable research data infrastructure.

## Data Privacy and Responsible Acquisition

The project respects repository access controls, authentication requirements, and applicable data licensing conditions.

Restricted research files are not accessed through unauthorized mechanisms.

Downloaded research data is not publicly redistributed through this repository.

Users are responsible for reviewing the original repository terms, dataset licenses, privacy requirements, and applicable data protection regulations before accessing or reusing research data.

## References

- Dryad Digital Repository — https://datadryad.org
- Finnish Social Science Data Archive — https://www.fsd.tuni.fi/en/
- DDI Alliance — https://ddialliance.org
- United Nations International Standard Industrial Classification (ISIC Rev. 5)
- Anthropic Claude API

## Disclaimer

This project explores automated data engineering and AI-powered research data classification.

AI-generated classifications are experimental and should not be considered independently validated or authoritative without appropriate review.
