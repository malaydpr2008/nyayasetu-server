# Feature Specification: Judgment Lookup

**Feature Branch**: `003-judgment-lookup`

**Created**: 2026-12-14

**Status**: Draft

**Input**: Slice 003 of [docs/slice-map.md](../../docs/slice-map.md): "Identifier normaliser; `GET /v1/judgments/lookup`, `POST /v1/judgments/lookup-batch`, `GET /v1/judgments/{judgment_key}`, `GET /v1/corpus/coverage`; the 200-identifier golden set in CI."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Find a judgment by its citation or number (Priority: P1)

A lawyer's program has a citation from a draft: `2023 INSC 1043`, `[2023] 16 S.C.R. 872`, a CNR, or a case number such as `ARBAP/48/2010`. It asks the API and gets the matching judgment, or a clear "not found". It never gets a nearest guess.

**Why this priority**: Exact lookup is the base of citation checking, the MCP `lookup_judgment` tool and the website's lookup page.

**Independent Test**: Run the 200-identifier golden set, written in the forms lawyers actually use, through `GET /v1/judgments/lookup` and compare each answer with the expected judgment.

**Acceptance Scenarios**:

1. **Given** the loaded corpus, **When** `2023 INSC 1043` is looked up, **Then** the response holds one judgment, *Eldeco Housing and Industries Limited v. Ashok Vidyarthi*, with its identifiers, source and licence.
2. **Given** the same judgment's SCR citation written as `[2023] 16 S.C.R. 872`, `(2023) 16 SCR 872` or `2023 16 SCR 872`, **When** each is looked up, **Then** each finds the same judgment.
3. **Given** an identifier that is well-formed but not in the corpus, **When** it is looked up, **Then** the response is `404` with code `NOT_FOUND`, and no other judgment is offered.
4. **Given** text that is not a recognisable identifier, **When** it is looked up, **Then** the response is `422` with code `INVALID_INPUT` naming the problem.
5. **Given** a case number shared by several decisions (separate orders in one case), **When** it is looked up, **Then** all of them are returned, newest first, each with its own key.

---

### User Story 2 - Check many identifiers at once (Priority: P1)

A citation check has up to 100 identifiers from one document. The program sends them in one call and gets an answer for each, in the same order: found with the judgment, not found, or not recognised.

**Why this priority**: Citation verification (slice 005) and the MCP verify tool are built on this.

**Independent Test**: Send the golden set in batches of 100, mixed with not-found and malformed entries, and check each answer and its position.

**Acceptance Scenarios**:

1. **Given** 100 identifiers, **When** `POST /v1/judgments/lookup-batch` is called, **Then** 100 answers come back in input order, each with its normalised form and kind and either the matching judgments or `found: false`; an entry that is not a recognisable identifier has no kind.
2. **Given** 101 identifiers, **When** the batch is sent, **Then** it is refused with `INVALID_INPUT` and nothing is looked up.
3. **Given** the same identifier twice in one batch, **When** answered, **Then** both positions get the same answer.

---

### User Story 3 - Open the full record (Priority: P2)

From a lookup or a later search result, the program opens one judgment by its `judgment_key` and gets the full record: court, bench, case number and type, parties, judges, dates, disposal, every known identifier, source and licence.

**Independent Test**: For each judgment in the golden set, fetch its record by key and compare every field with the loaded data.

**Acceptance Scenarios**:

1. **Given** a key from a lookup, **When** `GET /v1/judgments/{judgment_key}` is called, **Then** the full record is returned.
2. **Given** a key from before a reload, **When** it is used after the reload, **Then** it still returns the same judgment.
3. **Given** an unknown key, **When** it is used, **Then** the response is `404` with `NOT_FOUND`.

---

### User Story 4 - See what the corpus covers (Priority: P3)

Anyone with a key can ask how many judgments are held per court, bench and year, and from which snapshot. This is what tells "not found" apart from "not loaded", and later feeds the coverage page.

**Independent Test**: Compare `GET /v1/corpus/coverage` with slice 001's load report.

**Acceptance Scenarios**:

1. **Given** a completed load, **When** coverage is requested, **Then** records per court, bench and year match the load report, with the snapshot date and attribution.

---

### Edge Cases

- Neutral citations written without spaces (`2023INSC1043`) or in lower case: normalised and found.
- A CNR with spaces or hyphens added: normalised; one with the wrong length is `unrecognised`.
- Case numbers written in long form (`S.B. Civil Arbitration Application No. 48/2010`): mapped through a case-type alias list kept as data in the repository; an unknown long form is `unrecognised`, not guessed.
- Identifiers in Devanagari digits or mixed scripts: treated as unrecognised in this slice, and listed as a known gap.
- The corpus is mid-refresh: answers come from one complete snapshot, named in `X-Corpus-Snapshot`.
- The database is unreachable: `DATA_UNAVAILABLE`, never `NOT_FOUND`.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The API MUST look up a judgment by neutral citation, SCR citation, CNR or case number, after normalising the input with one shared normaliser.
- **FR-002**: A lookup MUST return only exact matches after normalisation; it MUST NOT return a nearest or similar judgment.
- **FR-003**: A well-formed identifier with no match MUST return `NOT_FOUND`; input that is not a recognisable identifier MUST return `INVALID_INPUT` (single lookup) or `found: false` with no kind (batch).
- **FR-004**: Batch lookup MUST accept up to 100 identifiers and answer each in input order.
- **FR-005**: The full record MUST be fetched by `judgment_key` and MUST include every field stored in slice 001, every known identifier, the source dataset and the licence. (A ready-to-copy citation line is formatted by the website and the tools, not stored.)
- **FR-006**: Coverage MUST return records per court, bench and year, with snapshot dates and attribution.
- **FR-007**: The normaliser MUST be one module with its own tests, shared with the client package (slice 008) so the local tools and the server agree; its rules and the case-type alias list MUST be kept as data in the repository. It MUST work without a network or a database, because the NyayaSetu local app also uses it against its offline judgment index.
- **FR-008**: All four routes MUST require `corpus:read`, count against limits and write audit rows as in slice 002, and MUST match the [OpenAPI contract](../../docs/contracts/api.openapi.yaml).
- **FR-009**: The 200-identifier golden set MUST run in CI through the API.

### Key Entities

- **Identifier query**: the raw text, its recognised kind and its normalised form.
- **Lookup answer**: found (with the judgments and the identifier kind), not found, or not recognisable.
- **Judgment record**: as stored in slice 001, addressed by `judgment_key`.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the 200 golden-set identifiers resolve to the correct judgment through the API, in every written form listed in the golden set.
- **SC-002**: 0 lookups in the test sets return a judgment that is not an exact identifier match.
- **SC-003**: Measured at the server, 95% of single lookups answer in under 300 ms, and 95% of 100-item batches in under 1 second.
- **SC-004**: Coverage figures match the load report for 100% of court, bench and year rows.

## Assumptions

- Builds on slices 001 (data, keys and golden set) and 002 (access, limits, audit, errors).
- Only the Supreme Court and Rajasthan High Court are covered; other reporters (for example AIR or SCC citations) are not in the open data and come back as `unrecognised` with a reason that says so. Supporting them needs a source and a separate decision.
- Single lookup takes the identifier in the query string, as the contract has it. Identifiers here are of reported judgments, but any access log that records query strings must stay off (slice 002, FR-008); planning decides whether to move lookup to a request body before the contract is frozen.
- The response shapes in the OpenAPI contract are taken as they stand; any change found necessary while planning is noted there with whether it is breaking.
