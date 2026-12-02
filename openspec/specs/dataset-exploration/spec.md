# dataset-exploration Specification

## Purpose

Define reproducible, source-backed exploration of the PhishVN main and auxiliary datasets before the project uses them to answer research questions.

## Requirements

### Requirement: Verify dataset provenance and release
The project SHALL identify the source, release version, contributor, license, file names, row grain, and label/schema meanings for each dataset from the Mendeley release documentation. It SHALL compare available local files with the release documentation and manifest when present, and record any missing file or discrepancy rather than silently treating the dataset as verified.

#### Scenario: Both expected files match the documented release
- **WHEN** the main and auxiliary CSV files are loaded for exploration
- **THEN** the notebook records their source and version, license and attribution, schema and row grain, and the observed counts alongside the release documentation

#### Scenario: A file or documented field is missing or differs
- **WHEN** a requested CSV, manifest entry, label definition, or expected field cannot be verified
- **THEN** the notebook records the discrepancy and its impact before downstream analysis proceeds

### Requirement: Explore both datasets and preserve raw inputs
The project SHALL report dimensions, data types, missingness, duplicates, value validity, and relevant distributions for both datasets. The main dataset exploration SHALL include label, split, tier, and research-question fields; the auxiliary exploration SHALL include its observation unit, key fields, repeated keys, and abuse-type values. Raw source files SHALL remain unchanged, and local dataset archives and raw files SHALL be excluded from Git.

#### Scenario: Main and auxiliary datasets are available
- **WHEN** the EDA is run on the declared release
- **THEN** it produces separate, interpretable quality summaries for each dataset and does not overwrite either source file

#### Scenario: Local dataset archives and raw files are present
- **WHEN** a team member checks the repository status after placing source archives and CSVs locally
- **THEN** those files remain on disk but are ignored and cannot be included in a normal project commit

### Requirement: Record preprocessing decisions and row counts
The project SHALL document every operation that filters, joins, drops, deduplicates, or otherwise changes the analyzed rows, including its rationale and row counts before and after. It SHALL distinguish URL-level counts from hostname/domain-level counts and SHALL not use auxiliary metadata to rewrite the main dataset's labels.

#### Scenario: A preprocessing operation changes the working data
- **WHEN** an analysis applies a row-changing transformation
- **THEN** the notebook records the operation, reason, analysis unit, and row counts before and after it

### Requirement: Document a reproducible setup
The project SHALL document the declared environment, how local source data is obtained and placed, the repository-root working directory, and the order in which notebooks are run. Any dependency change SHALL be justified by a demonstrated need.

#### Scenario: A team member starts from a clean checkout
- **WHEN** the team follows the documented setup procedure and supplies the local datasets
- **THEN** the setup identifies required files and environment, and the notebooks can be run in the documented order without relying on untracked helper state
