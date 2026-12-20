# Public Clinical Trial Registry Change Monitoring

> **Case study type:** Illustrative scenario. This is a simulated solution design, not a description of a completed customer project, a real deployment, or measured customer outcomes.

## Summary

A healthcare intelligence platform wants to track changes to publicly available clinical trial registry records across several countries. Trial records may be updated by sponsors or registry administrators, but the information is distributed across different interfaces, schemas, update conventions, and languages.

This case study describes a compliant data pipeline that discovers public registry records, captures version changes, normalizes selected fields, and delivers traceable updates to an analyst-facing system. It is designed for research operations and market intelligence—not for making clinical decisions or providing medical advice.

## Business context

Consider a hypothetical life-sciences intelligence provider that monitors clinical development activity for research teams, business analysts, and strategic planning groups.

Its analysts need to answer questions such as:

- Which studies have been newly registered in a selected therapeutic area?
- Has a study's recruitment status, planned enrollment, or study location changed?
- Has a sponsor added or removed a site?
- When was a record last updated, and what changed compared with the previous version?
- Can the same study be recognized across registry sources without incorrectly merging unrelated records?

Manual review is slow and makes historical comparison difficult. A normalized collection layer can help analysts find relevant changes while preserving the original registry context.

## Data requirements and constraints

The source inventory should begin with registries that provide public records and documented access methods. The exact source list, available fields, reuse conditions, and update behavior must be reviewed individually before implementation.

A proposed normalized data model may include:

| Field | Purpose |
|---|---|
| Registry name | Identifies the originating registry |
| Registry record ID | Preserves the source's identifier |
| Canonical source URL | Allows reviewers to inspect the original record |
| Study title | Supports search and discovery |
| Sponsor and collaborators | Identifies organizations associated with the record |
| Study phase | Supports development-stage filtering when supplied |
| Recruitment status | Captures the registry's stated status |
| Conditions and interventions | Supports topic classification |
| Study type and design | Describes the registry's structured study attributes |
| Planned enrollment | Stores the reported value and unit |
| Countries and study locations | Supports geographic analysis |
| First posted and last updated dates | Supports timeline analysis |
| Primary and secondary completion dates | Stores registry-provided milestone dates |
| Source language | Preserves the language context |
| Retrieval timestamp | Records when the pipeline observed the record |

Not every registry exposes every field. The pipeline should distinguish between a missing value, a field not supported by a source, and a value explicitly reported as unknown. It should not infer clinical facts from incomplete records.

## Collection architecture and workflow

### 1. Registry and access-method inventory

Create a source registry containing:

- Registry name and jurisdiction
- Official public search, API, or download endpoint
- Applicable terms, rate limits, and attribution requirements
- Supported query and pagination patterns
- Available record identifiers and update timestamps
- Known language and schema characteristics
- Last successful collection and parser version

Prefer documented public APIs, bulk downloads, or official feeds where they are available and suitable. Use public web-page extraction only when the information is lawfully accessible and a structured method is unavailable.

### 2. Incremental record discovery

The discovery service should query each source using its supported search and pagination model.

Where a source exposes reliable update timestamps, use them to narrow incremental collection. Where it does not, maintain a controlled recheck strategy based on source capabilities and agreed freshness requirements.

A discovery run should emit candidate record identifiers and source references rather than immediately overwriting the stored record. This allows later stages to validate and compare the candidate.

### 3. Source-specific extraction

Each registry connector maps its own response into a source-neutral intermediate representation.

A connector may need to handle:

- JSON or XML responses from documented interfaces
- Paginated result sets
- Public HTML record pages
- Different date formats and timezone conventions
- Optional fields and registry-specific enumerations
- Record withdrawals, corrections, and status updates

Keep connectors isolated so that a source schema change can be handled without destabilizing the other registries.

### 4. Normalization and identity resolution

Normalize dates, country codes, controlled vocabularies, and organization names while preserving their original source values.

Cross-registry matching requires particular care. Use exact registry identifiers within each source as the primary key. For possible cross-registry matches, combine explicit cross-references with conservative matching signals such as title similarity, sponsor, intervention, and study dates.

Do not automatically merge records solely because their titles look similar. Ambiguous matches should be presented as candidates for human review.

### 5. Version comparison and change classification

Store each observed version or a sufficiently complete snapshot to support an auditable change history.

A comparison process can classify changes such as:

- New record discovered
- Recruitment status changed
- Enrollment value changed
- Study location added or removed
- Sponsor or collaborator field changed
- Study dates revised
- Record withdrawn or no longer available
- Non-material formatting or metadata change

Change notifications should include the source URL, observation time, previous value, new value, and the connector version that produced the comparison.

## Data normalization, storage, and delivery

A practical design separates current state from historical observations.

- **Current-record table:** latest normalized view of each registry record.
- **Observation history:** timestamped source snapshots or extracted versions.
- **Change-event table:** field-level changes and classification.
- **Source metadata:** connector status, source timestamps, and retrieval diagnostics.
- **Review queue:** uncertain identity matches, parsing anomalies, and potentially material changes requiring analyst attention.

A sample event could look like this:

```json
{
  "event_id": "example-event-0001",
  "registry": "Example Public Trial Registry",
  "record_id": "EXAMPLE-TRIAL-001",
  "event_type": "field_changed",
  "field": "recruitment_status",
  "previous_value": "Not yet recruiting",
  "new_value": "Recruiting",
  "observed_at": "2026-12-21T07:30:00Z",
  "source_url": "https://example.org/registry/EXAMPLE-TRIAL-001",
  "review_status": "pending"
}
```

All identifiers, values, timestamps, and URLs in this example are placeholders.

Possible delivery options include:

- REST API endpoints for current records and change events
- Scheduled JSON or CSV exports
- Webhooks for newly detected changes, where supported by the customer's receiving system
- Customer-controlled database delivery
- Analyst-ready feeds with source links and review status

The output contract should document field definitions, null handling, update semantics, pagination, and the difference between a source update time and the pipeline's observation time.

## Reliability, monitoring, and scaling

A registry monitoring system should report quality and freshness by source, not just as one combined success rate.

Recommended controls include:

- **Connector health:** monitor request failures, response changes, and authentication or access errors without attempting to bypass restrictions.
- **Pagination completeness:** record page counts, cursor state, and whether a run completed.
- **Schema validation:** detect missing identifiers, unexpected data types, and sudden changes in field availability.
- **Freshness checks:** compare observed update timestamps with the agreed polling and delivery objectives.
- **Idempotency:** make repeated collection of the same source version safe.
- **Change noise control:** suppress formatting-only changes where appropriate while retaining raw observations for audit.
- **Dead-letter handling:** isolate malformed records for investigation rather than silently dropping them.
- **Replay capability:** allow a corrected parser to reprocess retained, lawfully stored source observations.
- **Operational dashboards:** show source-level coverage, latency, parsing completeness, and unresolved review items.

Scaling should follow the registry inventory. Add new sources only after validating their access method, data model, update behavior, language coverage, and reuse conditions.

## Compliance and responsible data handling

The project should collect only public, licensed, customer-authorized, or otherwise lawfully accessible registry information. Each source requires a review of its terms, API conditions, rate limits, attribution rules, and permitted reuse.

Public trial records can contain information about investigators, facilities, or other individuals. The implementation should avoid collecting personal contact details unless they are essential, permitted, and explicitly within scope. Apply data minimization, access controls, retention rules, and appropriate security measures.

The pipeline must not access private accounts, circumvent authentication, evade access controls, or imply that a registry entry proves a treatment is effective or appropriate. Registry data can be incomplete, delayed, or revised; downstream users should always be able to inspect the source record and its update history.

Any use involving regulated decisions, clinical interpretation, or sensitive personal information requires separate domain and legal review.

## Example success criteria

The following are **illustrative pilot targets only**. They are not actual results, benchmarks, or guarantees. Final thresholds should be agreed after source feasibility testing.

| Measure | Illustrative target |
|---|---:|
| Required-field completeness on supported fields | At least 97% |
| Records with a traceable source URL | 100% |
| Duplicate events after idempotent processing | Below 1% |
| Change events containing previous and new values when available | At least 98% |
| Completed scheduled runs for supported sources | At least 99% |
| Uncertain cross-registry matches | Sent to human review |
| Material parser failures | Detected and reported within the agreed monitoring window |

Results should be broken down by registry and connector. A high aggregate score should not conceal a source that is incomplete or consistently delayed.

## Deliverables

A scoped project could include:

1. Registry source inventory and access feasibility assessment
2. Source-specific connectors and extraction parsers
3. A normalized clinical-trial record schema
4. Historical observation storage and field-level change detection
5. Conservative cross-registry matching with a review queue
6. REST API, scheduled exports, or customer-controlled database delivery
7. Source-level monitoring and operational documentation
8. A pilot report covering data completeness, freshness, and known limitations

## How BODAPI can help

BODAPI works on custom web scraping, authorized API integration, and structured data pipelines. For a registry-monitoring project, the first step is to review the target sources, required fields, intended use, update frequency, and preferred delivery format.

- [BODAPI website](https://bodapi.com)
- [Custom web scraping](../services/custom-web-scraping.md)
- [API reverse engineering and integration](../services/api-reverse-engineering.md)
- [Data pipeline development](../services/data-pipeline-development.md)
- [Real-time data API solutions](../solutions/real-time-data-api.md)
- [Project brief and contact guidance](../contact.md)

If your team needs to consolidate public registry data or track record changes across multiple sources, share the source list and sample output requirements with BODAPI to discuss feasibility and a carefully scoped pilot.
