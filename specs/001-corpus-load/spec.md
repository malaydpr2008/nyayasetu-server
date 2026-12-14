# Feature Specification: Corpus Load

**Feature Branch**: `001-corpus-load`

**Created**: 2026-12-14

**Status**: Draft

**Input**: Slice 001 of [docs/slice-map.md](../../docs/slice-map.md): "Repository skeleton and CI; migrations for the `corpus` schema; a loader that fetches the Supreme Court and Rajasthan High Court metadata, loads it in one swap, and reconciles counts per court and year."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Build the judgment database from the open data (Priority: P1)

The maintainer, or anyone self-hosting, runs one command against an empty database. The loader downloads the Supreme Court of India and Rajasthan High Court judgment metadata from the official open datasets, loads every record, and prints a report: records loaded and rejected per court and year, with reasons for each rejection.

**Why this priority**: Every later slice reads this data. Without a reliable load there is nothing to serve.

**Independent Test**: On an empty database, run the load and compare its report with counts computed directly from the downloaded files. Then run SQL queries for a handful of known judgments.

**Acceptance Scenarios**:

1. **Given** an empty database with the migrations applied, **When** the load runs, **Then** every source record is either stored or listed as rejected with a reason, and the stored plus rejected count equals the source count for each court and year.
2. **Given** a loaded database, **When** the judgment with neutral citation `2023 INSC 1043` is queried, **Then** one record is found with its title, parties, judges, decision date, its SCR citation and CNR as further identifiers, the source dataset and the licence `CC-BY-4.0`.
3. **Given** a Rajasthan High Court record whose title reads `ARBAP/48/2010 X Vs Y`, **When** it is loaded, **Then** its case number, case type (`ARBAP`), bench, petitioners and respondents are stored as separate fields.
4. **Given** a record with a malformed date, **When** it is loaded, **Then** it is stored with no decision date and a note that the date is unknown, not rejected and not given a made-up date.

---

### User Story 2 - Refresh without breaking readers (Priority: P1)

The datasets are republished from time to time. The loader runs on a schedule; if nothing changed it does nothing, and if something changed it loads the new snapshot and swaps it in at once, so a reader never sees a half-loaded dataset.

**Why this priority**: The service will be read while loads run. A half-loaded corpus would give wrong "not found" answers, which breaks the fail-loudly rule.

**Independent Test**: Run a load, start a loop of reads counting records, run a second load of a changed snapshot, and check that every read saw either the whole old snapshot or the whole new one.

**Acceptance Scenarios**:

1. **Given** a loaded snapshot and unchanged source files, **When** the loader runs, **Then** it downloads nothing new, changes nothing and reports "no change".
2. **Given** a loaded snapshot and a republished dataset, **When** the loader runs, **Then** the new snapshot becomes current in one step, and readers during the load see the previous snapshot in full.
3. **Given** a judgment present in both snapshots, **When** the new snapshot is current, **Then** it keeps the same public `judgment_key`.
4. **Given** a load that fails part way (network drop, bad file), **When** it stops, **Then** the previous snapshot stays current and untouched, and the loader exits with an error and a reason.

---

### User Story 3 - Know what is loaded (Priority: P2)

The maintainer can see which snapshot of each dataset is current, when it was loaded, how many records it holds and how many were rejected. Later slices show this in status and coverage.

**Why this priority**: Freshness and coverage are what tell a "not found" apart from "not loaded".

**Independent Test**: After two loads, query the dataset version records and the coverage summary and compare them with the two load reports.

**Acceptance Scenarios**:

1. **Given** two completed loads, **When** dataset versions are listed, **Then** each shows dataset, court, snapshot date, rows loaded, rows rejected and load time, and exactly one per dataset and court is current.
2. **Given** a completed load, **When** the coverage summary is read, **Then** it gives records per court, bench and year that match the load report.

---

### Edge Cases

- The same judgment under two identifiers (neutral citation and SCR, or CNR and case number): stored once, with every identifier linked to it.
- Two records for the same case on the same date (separate orders): stored as separate judgments, told apart by an order index in the source key.
- A record with no CNR and no neutral citation: stored if it has a court and title; the public key falls back to the case number and date.
- Hindi or mixed-language titles and party names: stored exactly as written.
- A source file that cannot be parsed at all: the load fails loudly; no partial snapshot becomes current.
- Disk space too low for staging a new snapshot next to the current one: the loader checks before it starts and refuses with a message.
- A second loader starts while one is running: it refuses to start.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The loader MUST fetch the Supreme Court of India and Rajasthan High Court judgment metadata only from the official open datasets, and MUST record for each dataset the snapshot date and the source file versions it used.
- **FR-002**: Every source record MUST end up either stored as one judgment or listed as rejected with a reason; for each court and year, stored plus rejected MUST equal the source count.
- **FR-003**: Each judgment MUST store: court, bench, case number, case type, title, petitioners, respondents, judges, author judge, decision date, registration date, disposal, description, language, source dataset and licence.
- **FR-004**: Every identifier of a judgment (neutral citation, SCR citation, CNR, case number) MUST be stored with its raw form and a normalised form, so one indexed lookup finds the judgment by any of them.
- **FR-005**: Every judgment MUST get a public `judgment_key` that is stable across reloads and never reused for another judgment. Internal row numbers MUST NOT be exposed as keys.
- **FR-006**: A new snapshot MUST become current in a single step; until then readers MUST see the previous snapshot in full.
- **FR-007**: A failed or interrupted load MUST leave the previous snapshot current and unchanged, and MUST exit with a non-zero status and a reason.
- **FR-008**: When the source files are unchanged since the current snapshot, the loader MUST skip the load and report so.
- **FR-009**: The loader MUST keep a version record per dataset and court: snapshot date, rows loaded, rows rejected, load time, and whether it is current. Rejected rows with reasons MUST be kept for the last two loads.
- **FR-010**: A coverage summary (records per court, bench and year) MUST be refreshed after each load.
- **FR-011**: The loader MUST write only judgment data, through its own database login, and MUST NOT serve requests. The login that later serves requests MUST be able to read judgment data and MUST NOT be able to change it.
- **FR-012**: The schema MUST be created by numbered migrations; tables for later slices (documents, pages, citation links, classifications) MAY be created empty so later slices need no rework, and no table for client or case data MAY exist.
- **FR-013**: The repository MUST have a continuous-integration run that applies the migrations to a throwaway PostgreSQL 17 and runs the tests on every pull request, without network access to the real datasets (tests use small sample files committed to the repository).

### Key Entities

- **Court and bench**: a court in the datasets (Supreme Court of India; Rajasthan High Court) and its benches (Jaipur, Jodhpur).
- **Judgment**: one decision record with the fields in FR-003, its public key and its source.
- **Judgment identifier**: one identifier of a judgment, by kind, raw and normalised.
- **Dataset version**: one loaded snapshot of one dataset for one court, with counts and load time.
- **Load rejection**: one source record that was not stored, with the reason.
- **Coverage**: records per court, bench and year.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the records in the December 2026 snapshots (about 43,600 Supreme Court and 1,111,000 Rajasthan High Court records) are stored or listed as rejected with a reason, and the reconciliation report shows zero unexplained differences per court and year.
- **SC-002**: A full load from an empty database completes in under 30 minutes on the target machine, and a no-change run in under 1 minute.
- **SC-003**: For the 200 known identifiers in the shared golden set, 100% resolve to exactly one judgment by a direct database query.
- **SC-004**: In the refresh test, 100% of reads made during a load see one complete snapshot.
- **SC-005**: Rebuilding from the open data alone on a fresh machine needs only the commands in the repository and produces the same counts.

## Assumptions

- The open datasets are the Indian Supreme Court and High Court judgment datasets on AWS Open Data, under CC-BY-4.0. Their field layout was observed in December 2026; the field mapping is recorded in this slice's research, and a changed layout fails the load loudly.
- Only metadata is loaded. Judgment PDFs and full text come in slice 014; the Rajasthan High Court description (the first few hundred characters of each judgment) is stored as metadata.
- No other High Courts are loaded in this slice. Adding one later is a data change, not a schema change.
- The database is PostgreSQL 17 with `pg_trgm`, `unaccent` and `citext`; whether it runs on the host or in a container is a deployment choice (slice 004).
- Logins: an owner role for migrations, a loader login that writes judgment data, and a serving login that only reads it (used from slice 002). Which service holds the read-only login is open decision D1; this slice only creates the logins and grants.
- The identifier golden set (200 identifiers with expected judgments) is built in this slice from the loaded data and checked by hand before it is committed.
