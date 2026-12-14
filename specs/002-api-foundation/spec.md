# Feature Specification: API Foundation

**Feature Branch**: `002-api-foundation`

**Created**: 2026-12-14

**Status**: Draft

**Input**: Slice 002 of [docs/slice-map.md](../../docs/slice-map.md): "The `api` schema; personal API keys with scopes; an admin command line for people and keys; structured errors; per-person limits; the audit log without contents; `GET /v1/health` and `GET /v1/status`."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Only allowed people get in (Priority: P1)

The maintainer adds a person and issues them a personal API key from the server's command line. The person's program sends the key with each call. A call with no key, a wrong key, a revoked or expired key, a key without the needed scope, or a key of a suspended person is refused with "not authorised", and nothing else is returned.

**Why this priority**: The API will face the internet. Every data route added later must be born behind this check.

**Independent Test**: Call `GET /v1/status` with each kind of credential (none, malformed, unknown, revoked, expired, wrong scope, suspended person, valid) and compare each response with the contract.

**Acceptance Scenarios**:

1. **Given** no credential, **When** `GET /v1/status` is called, **Then** the response is `401` with code `NOT_AUTHORIZED` and no data.
2. **Given** a valid key with scope `corpus:read`, **When** `GET /v1/status` is called, **Then** the response names the person, their limits and what the corpus holds (snapshot dates, record counts, attribution).
3. **Given** a key that the maintainer has just revoked, **When** it is used, **Then** the next call is refused.
4. **Given** a person who has been suspended, **When** any of their keys is used, **Then** the call is refused, and it works again only after they are reinstated.
5. **Given** a newly issued key, **When** the maintainer issues it, **Then** the whole key is shown once; afterwards only its prefix can be seen, in lists and logs.

---

### User Story 2 - Every call is recorded, but never its contents (Priority: P1)

Every call to the API, refused or not, leaves one audit row: when, who, which key prefix, which channel, which route, a keyed digest of the input, result count, status, error code and duration. No query text, identifier or result is written anywhere.

**Why this priority**: The maintainer must be able to see who used the service and how, and lawyers must be able to trust that their searches are not kept.

**Independent Test**: Make calls with known marker words in their inputs, then scan the audit table, the server's logs and its output for those words.

**Acceptance Scenarios**:

1. **Given** any call, successful or refused, **When** it finishes, **Then** exactly one audit row exists for it, with the same request id the caller received in `X-Request-Id`.
2. **Given** calls whose inputs contain marker words, **When** the audit table and all service logs are searched, **Then** none of the marker words appear.
3. **Given** audit rows older than the retention period, **When** the daily clean-up runs, **Then** they are gone, and newer rows are untouched.
4. **Given** the serving login, **When** it tries to change or delete an audit row, **Then** the database refuses.

---

### User Story 3 - Limits stop one runaway client (Priority: P2)

Each person has limits per minute and per day (and later per-day exports). Over a limit, calls are refused with "rate limited" and when to retry. The maintainer can raise a person's limits.

**Why this priority**: AI agents can loop. One agent must not take the service from everyone else.

**Independent Test**: With a low limit set for a test person, make calls past it and check the refusals, the retry time, and that another person is unaffected.

**Acceptance Scenarios**:

1. **Given** a person at their per-minute limit, **When** they call again, **Then** the response is `429` with code `RATE_LIMITED`, `retry_after_s` and a matching `Retry-After` header.
2. **Given** one person over their limit, **When** another person calls, **Then** the other person's call succeeds.
3. **Given** a per-person override set by the maintainer, **When** that person calls, **Then** the override applies instead of the default.

---

### User Story 4 - Health and loud failure (Priority: P2)

A monitor calls `GET /v1/health` without a key and gets "ok" or `503`, nothing more. When the database is unreachable, every route answers with `DATA_UNAVAILABLE`, never with empty data.

**Independent Test**: Stop the database and call health and status; start it and call them again.

**Acceptance Scenarios**:

1. **Given** the database is reachable, **When** `GET /v1/health` is called with no credential, **Then** it returns `200` and `{"status":"ok"}` and nothing about the data.
2. **Given** the database is unreachable, **When** `GET /v1/health` or `GET /v1/status` is called, **Then** it returns `503` with code `DATA_UNAVAILABLE` and a `Retry-After` header.

---

### Edge Cases

- A key sent in a query string instead of the header: refused, and the key is not written to any log.
- The acting-person header from a key that lacks the `act_as` scope: refused with `NOT_AUTHORIZED`.
- The acting-person header naming a suspended or unknown person: refused; limits and audit use the acting person when it is accepted.
- Clock changes or several API workers: limits still count correctly, because counters live in the database.
- The audit write itself fails: the call fails with `DATA_UNAVAILABLE` rather than going unrecorded.
- A very large request body: refused with `INVALID_INPUT` before any work is done.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Every route except `GET /v1/health` MUST require a valid personal API key sent as `Authorization: Bearer`.
- **FR-002**: Keys MUST carry scopes (`corpus:read`, `corpus:export`, `act_as`), an expiry (default one year) and a label; MUST be stored only as a prefix and a hash; and MUST be shown in full only once, at creation.
- **FR-003**: The maintainer MUST be able to add, suspend and reinstate a person, and issue, list and revoke keys, from the server's command line. There MUST be no admin web page and no admin route.
- **FR-004**: Revocation, expiry and suspension MUST take effect on the next call.
- **FR-005**: The acting-person header MUST be honoured only for keys with the `act_as` scope and an active acting person; limits and audit MUST then apply to the acting person.
- **FR-006**: Errors MUST be `application/problem+json` with a `code` from the shared list in [auth-and-errors.md](../../docs/contracts/auth-and-errors.md), and MUST never appear inside a data field.
- **FR-007**: Limits MUST apply per person, per minute and per day, with defaults and per-person overrides; refusals MUST state when to retry.
- **FR-008**: Every call MUST produce one audit row with: time, request id, person, acting person, key prefix, channel, route, a keyed digest of the input, result count, HTTP status, error code and duration. The audit log MUST NOT contain query text, identifiers searched for, filter values or results, and no other log MAY contain them either.
- **FR-009**: The serving login MUST be able only to add audit rows, not read back, change or delete them; old rows MUST be removed after the retention period by a scheduled job running under another role.
- **FR-010**: Every response MUST carry `X-Request-Id`; data responses MUST also carry `X-Corpus-Snapshot`.
- **FR-011**: `GET /v1/health` MUST reveal nothing but up or down. `GET /v1/status` MUST return the caller's identity and limits, the API contract version, and per dataset the snapshot date, record count, load time and attribution text, as in the [OpenAPI contract](../../docs/contracts/api.openapi.yaml). (The contract version is not yet in the `Status` schema; adding it is an additive, non-breaking change made in this slice, so clients such as the local app can report a version mismatch.)
- **FR-012**: An unreachable database MUST produce `DATA_UNAVAILABLE` with `Retry-After`, never an empty or default answer.
- **FR-013**: Contract tests MUST check every implemented route against the OpenAPI file, and an access test MUST call every implemented route with every credential case in User Story 1.

### Key Entities

- **Person**: someone allowed to use the service: email, name, role (owner, developer, lawyer, service), status (active, suspended), optional limit overrides.
- **API key**: a person's credential: prefix, hash, scopes, label, created, expires, last used, revoked.
- **Rate counter**: calls per person per window.
- **Audit entry**: one call, with the fields in FR-008 and nothing else.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of calls with a missing, invalid, revoked, expired, out-of-scope or suspended credential are refused, across a test that tries every implemented route.
- **SC-002**: 100% of calls appear in the audit log exactly once, and a scan of the audit table and all service logs finds none of the test inputs' marker words.
- **SC-003**: Key checks, limits and the audit write together add under 20 ms to a call, measured at the server.
- **SC-004**: A revoked key is refused on the very next call in 100% of tests.

## Assumptions

- Builds on slice 001's database and logins. Where the read-only serving login lives follows ADR-0001 unless open decision D1 changes it.
- Default limits: 60 requests a minute and 2,000 a day per person; exports per day arrive with slice 007. These are starting values to be tuned after the first private deployment.
- Audit retention is 90 days.
- The keyed digest uses a server secret kept outside the repository, so a short input cannot be recovered by hashing guesses from a copy of the log.
- How MCP clients and website visitors sign in is decided later (ADR-0002). This slice covers personal keys and the `act_as` scope that the MCP server and website will use.
- The two contract files disagree on where `fields` and `retry_after_s` sit in an API error: top level in the OpenAPI `Problem` schema, under `details` in auth-and-errors.md (which matches the MCP error shape). Planning picks one for the API and corrects the other file.
- An edge rate limit in front of the API is a deployment backstop (slice 004), not a replacement for per-person limits.
