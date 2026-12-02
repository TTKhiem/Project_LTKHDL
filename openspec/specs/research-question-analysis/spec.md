# research-question-analysis Specification

## Purpose

Define evidence-backed notebook analyses that answer PhishGuardVN's five non-ML research questions using the documented data and the course's depth criteria.

## Requirements

### Requirement: Answer Q1 through Q4 with the planned analysis criteria
The project SHALL implement Q1 with derived URL-structure features, length-group control, and quantified uncertainty; Q2 with HTTPS comparisons accounting for TLD and URL length, quantified uncertainty, and a robustness check; Q3 with documented rare-TLD grouping, URL-length control, and threshold robustness; and Q4 with repeated-versus-singleton hostname comparisons stratified by TLD and uncertainty appropriate to hostname-level analysis. Q2 SHALL describe association rather than causation and SHALL address the source's `is_https` collection-artifact caveat.

#### Scenario: Q1 through Q4 analysis is run
- **WHEN** the analysis notebooks process the verified main dataset
- **THEN** each question reports its defined variables, comparison groups, method, uncertainty or robustness evidence, and limitations in accordance with its planned criteria

### Requirement: Audit the auxiliary-data comparison before joining
Before combining `abuse_type.csv` with the main dataset, the project SHALL establish both files' observation units, supported keys, key normalization, and join cardinality. It SHALL report matched and unmatched records and row counts before and after the comparison, SHALL prevent unintended row multiplication, and SHALL not overwrite main-dataset labels. It SHALL preserve `unknown` as an explicit abuse-type value rather than treating it as a known category or silently dropping it as missing. If a hostname join is unsupported or ambiguous, the analysis SHALL document that limitation and use only a comparison supported by the source data.

#### Scenario: The proposed auxiliary join is valid
- **WHEN** the auxiliary and main data have a documented compatible key and cardinality
- **THEN** the analysis reports the join rule, matched and unmatched counts, any conflicts, and the effect of the join on row counts

#### Scenario: The proposed hostname join is not supported
- **WHEN** the auxiliary file is URL-level, has ambiguous hostname mappings, or otherwise cannot support the proposed join
- **THEN** the analysis does not force the join or alter labels and records the limitation and any valid alternative comparison

### Requirement: Provide complete, auditable evidence for Q1 through Q5
Each question SHALL include a plain-language preprocessing and methods explanation, row counts for row-changing operations, at least two clearly labelled visualizations, a direct answer supported by quantitative results, and relevant uncertainty, robustness, practical interpretation, and limitations. Across Q1–Q5, the analyses SHALL cover at least four of the course's D1–D6 depth criteria, and each question SHALL satisfy at least two criteria.

#### Scenario: A reader reviews a completed research question
- **WHEN** the reader opens a Q1–Q5 analysis section
- **THEN** the evidence needed to understand the data transformation, method, result, uncertainty or robustness, and conclusion is present without relying on code output alone

#### Scenario: A row-changing operation occurs during analysis
- **WHEN** a question filters, merges, drops, or aggregates records
- **THEN** the analysis states the affected unit and reports relevant counts before and after the operation
