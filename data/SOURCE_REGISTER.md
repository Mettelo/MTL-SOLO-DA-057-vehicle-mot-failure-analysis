# Data and resource register

**S1:** DVSA Anonymised MOT test results and failure item extracts (2025)

**Publisher landing page:** https://open.data.dvsa.gov.uk/mot-anonymised/index.html

**Verified resource locator / file instructions:** https://open.data.dvsa.gov.uk/mot-anonymised/index.html — results and failure item extracts 2025 ZIPs, published June 2026; OGL licence register https://ckan.publishing.service.gov.uk/dataset/anonymised_mot_test. Confirm field definitions from downloaded archive.

**Published rights/attribution:** UK Open Government Licence; DVSA attribution and OGL link https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/; do not attempt re-identification.

**Required input / bounded scope:** 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

Download testing data results extracts (2025) and testing data failure item extracts (2025) ZIPs from the DVSA page. Read documentation/data definitions. Use chunked CSV reading / DuckDB to select a fixed manageable cohort, e.g. one month if dates permit or deterministic subset of up to 50,000 test IDs; filter failure items to those IDs. If a documented shared identifier cannot be confirmed, use failure items alone and report item counts, not test-level rates.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. Raw files should remain local or sourced directly; do not bundle without file-specific licence review.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.