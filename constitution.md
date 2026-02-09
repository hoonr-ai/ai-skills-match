<!--
SYNC IMPACT REPORT: Constitution v1.0.0 (Initial)
Generated: 2026-02-09

VERSION CHANGE: N/A → 1.0.0 (Initial instantiation - MAJOR 1.0.0)
Rationale: First comprehensive governance document for AI Skills Match Engine; establishes baseline for all future amendments.

PRINCIPLES ADDED (5):
  1. I. Determinism & Reproducibility (NON-NEGOTIABLE) – Core for AI/ML explainability
  2. II. Type Safety & Schema Validation – Production quality & data integrity
  3. III. Test-First Development – Confidence in matching logic
  4. IV. Explainability & Auditability – Compliance & transparency
  5. V. Data Integrity & Backwards Compatibility – User trust & system stability

MAJOR SECTIONS ADDED:
  ✓ Coding Standards & Best Practices (language, QA, dependencies)
  ✓ Development Workflow & Branching Strategy (Git Flow variant)
  ✓ Pull Request Requirements (enforcement checklist)
  ✓ Testing & Quality Standards (4-tier model: unit/integration/regression/manual)
  ✓ Documentation Requirements (code, user, operational, CHANGELOG)
  ✓ Review & Approval Process (standards, rules, escalation)
  ✓ Community Conduct & Collaboration (CoC, contribution workflow)
  ✓ Production-Level AI/ML Standards (algorithm governance, monitoring, security)
  ✓ Governance (amendment process, compliance, runtime guidance)

TEMPLATES REQUIRING REVIEW:
  ⚠ .specify/templates/plan-template.md – Verify "Constitution Check" gate aligns with new principles (REVIEW)
  ⚠ .specify/templates/spec-template.md – Ensure feature specs validate against testing & documentation requirements (REVIEW)
  ⚠ .specify/templates/tasks-template.md – Confirm task categorization follows Type Safety + Test-First principles (REVIEW)
  ℹ .specify/templates/checklist-template.md – Check if constitution checklists should be added (OPTIONAL)

DEPENDENT ARTIFACTS STATUS:
  ✅ Constitution complete with no placeholder tokens remaining
  ✅ All 10 user requirements mapped to sections
  ✅ Version tracking configured
  ❌ CONTRIBUTING.md not yet created (backend, frontend) – RECOMMENDED (non-blocking)
  ❌ PRIVACY.md not yet created – RECOMMENDED for compliance (non-blocking)
  ❌ Algorithm Card template not yet created – RECOMMENDED for AI/ML governance (non-blocking)

RECOMMENDED FOLLOW-UP ACTIONS (Non-blocking):
  1. Create backend/CONTRIBUTING.md with environment setup, test running, PR submission checklist
  2. Create frontend/CONTRIBUTING.md with TypeScript/React-specific local dev guide
  3. Create PRIVACY.md documenting GDPR/CCPA compliance, PII retention, data deletion policy
  4. Create Algorithm Card template for documenting matching algorithm changes
  5. Set up GitHub branch protection rules enforcing PR reviews + CI checks
  6. Create GitHub issue templates for bug reports, feature requests, design discussions

COMPLIANCE NOTES:
  ✓ Determinism principle enables audit trail compliance for career decisions
  ✓ Type Safety + Test-First supports production-grade AI/ML operations
  ✓ Explainability + Auditability ensures fairness & transparency
  ✓ Versioning strategy enables safe data migration & rolling deployments
-->

# AI Skills Match Engine – Project Constitution

**Vision**: Build a deterministic, explainable, and production-grade Resume↔JD matching engine that leverages type-safe Python, AI-driven extraction, and rigorous algorithmic matching to create transparent, auditable career-to-opportunity alignment decisions.

---

## Core Principles

### I. Determinism & Reproducibility (NON-NEGOTIABLE)

- **Commitment**: All matching results MUST be deterministic. Identical inputs (resume + JD) produce identical match scores and explanations across runs, environments, and versions.
- **Requirements**:
  - No random seed initialization without explicit control; all RNG seeded or removed.
  - Matching logic MUST NOT depend on external state, file system order, or timing.
  - All algorithmic changes MUST include regression tests verifying determinism is maintained.
- **Rationale**: Explainability and trust in AI-driven career decisions depend on reproducible results. Users must be able to audit and verify outcomes consistently.

### II. Type Safety & Schema Validation

- **Commitment**: Strict typing and schema validation at all boundaries (API inputs, database records, LLM outputs, internal state).
- **Requirements**:
  - All Python code MUST use type hints (`from typing import ...`); mypy strict mode enforced in CI.
  - Pydantic models MUST validate Resume, JD, Skill, and Match entities; no untyped dicts at API layer.
  - Database schema MUST be versioned; migrations tracked in `schema/*.sql` with version comments.
  - LLM extraction outputs MUST pass schema validation before use; rejection logged and surfaced to user.
- **Rationale**: Type safety prevents silent data corruption, catches bugs early, and enables confident refactoring in production AI systems.

### III. Test-First Development

- **Commitment**: Red-Green-Refactor cycle strictly enforced. Tests written and approved BEFORE implementation; failing tests drive development.
- **Requirements**:
  - Unit tests (>80% coverage) and integration tests for all extraction, matching, and analytics modules.
  - Test files named `test_*.py` co-located with source or in `tests/` directory.
  - Each test MUST be deterministic, isolated, and runnable in any order.
  - PR cannot merge without all tests passing; coverage regressions MUST be justified and approved.
- **Rationale**: TDD catches design flaws early, ensures confidence in the matching logic, and creates a living spec for team onboarding.

### IV. Explainability & Auditability

- **Commitment**: Every match decision MUST be explainable: why skills were matched, which rules fired, what score contributions came from which factors.
- **Requirements**:
  - Match objects MUST include `explanation` field detailing score composition and reasoning.
  - Extraction outputs MUST include confidence scores and source references (resume section, page, line).
  - All rule changes, weighting adjustments, and taxonomy updates logged to audit trail (e.g., `audit.log` with timestamp, actor, change).
  - Debugging logs MUST be structured (JSON format preferred) for programmatic analysis.
- **Rationale**: Career decisions affect lives; transparency is non-negotiable. Compliance with fairness and non-discrimination standards depends on auditability.

### V. Data Integrity & Backwards Compatibility

- **Commitment**: No silent data loss. Breaking changes to schemas, APIs, or matching logic MUST be versioned and documented with migration paths.
- **Requirements**:
  - Database migrations MUST support rollback; schema versions tracked in `version` table.
  - API MUST support version header (e.g., `X-API-Version: 1.0`); deprecated endpoints supported for ≥1 minor release.
  - Matching algorithm changes (e.g., skill weighting) MUST increment MAJOR or MINOR version; rationale documented in `CHANGELOG.md`.
  - Data exports (resume, JD) MUST include schema version metadata for future reprocessing.
- **Rationale**: Users depend on consistent data; unannounced changes erode trust and break downstream systems. Versioning enables gradual migration.

---

## Coding Standards & Best Practices

### Language & Framework Standards

- **Backend**: Python 3.10+, FastAPI for APIs, Pydantic for validation, SQLAlchemy for ORM (or raw SQL for complex queries).
- **Frontend**: TypeScript + React, strict mode enforced, ESLint configuration applied.
- **Database**: PostgreSQL primary store; Supabase for hosted deployments. All queries logged for audit.

### Code Quality Requirements

- **Formatting**: Black (Python), Prettier (JS/TS). CI enforces; commits auto-formatted on merge if needed.
- **Linting**: Ruff + mypy (Python), ESLint (TS), all warnings treated as errors in `main` branch.
- **Naming**: Clear, snake_case (Python), camelCase (JS); no single-letter variables outside math formulas.
- **Complexity**: Cyclomatic complexity ≤10; complex logic extracted to testable helper functions.
- **Comments**: Self-documenting code preferred; comments used for _why_, not _what_. Docstrings mandatory for all public functions.

### Library & Dependency Management

- **Pinned Versions**: `pyproject.toml` specifies exact or tightly bounded versions; no `*` wildcards.
- **Minimal Dependencies**: External packages must justify value vs. maintenance burden. Avoid single-function libraries.
- **Vendor Transparency**: All key third-party libraries (LLM SDKs, extraction tools) must have clear license and maintenance status documented.

---

## Development Workflow & Branching Strategy

### Branching Model (Git Flow Variant)

- **`main`**: Production-ready, tagged releases. All commits merge via PR with ≥1 approval.
- **`develop`**: Integration branch, pre-release testing. Daily CI runs, nightly deployments to staging.
- **Feature branches**: `feature/<description>` off `develop`. Named clearly; deleted post-merge.
- **Hotfix branches**: `hotfix/<issue>` off `main` for critical bugs. Tests & docs updated before merge.

### Pull Request Workflow

1. **Branch Creation**: Feature work starts on `develop` (or `hotfix` for critical issues).
2. **Local Development**: Author runs full test suite locally before pushing; no failing tests on remote.
3. **PR Submission**: PR title format: `<type>: <description>` (e.g., `feat: add skill inference engine`). Description includes:
   - Problem statement / motivation
   - Solution overview
   - Testing approach (tests updated / added)
   - Breaking changes (if any)
4. **Automated Checks**: CI runs tests, linting, type checking, coverage analysis. All must pass.
5. **Code Review**: ≥1 reviewer (not author) approves; review focuses on:
   - Algorithm correctness & matching logic
   - Test coverage & determinism
   - Type safety & schema compliance
   - Documentation completeness
   - Backwards compatibility
6. **Approval & Merge**: Once approved + CI green, author merges (or reviewers if critical). Squash commits for cleaner history.

### Commit Message Standards

- Format: `<type>(<scope>): <subject>` + optional body
- Types: `feat`, `fix`, `test`, `docs`, `refactor`, `chore`
- Examples:
  - `feat(extraction): add regex fallback for malformed JD dates`
  - `fix(matching): correct skill weighting in tier-mismatch scoring`
  - `test(determinism): verify match results stable across 100 runs`

---

## Pull Request Requirements

- **Title & Description**: Clear, actionable; links related issues.
- **Test Coverage**: New/modified code ≥80% coverage; regressions explained & justified.
- **Type Safety**: mypy --strict passes; no `# type: ignore` without documented rationale.
- **Backwards Compatibility**: Breaking changes flagged, versioned, and documented in migration guide.
- **Documentation**: README / docstrings updated if user-facing; API changes include examples.
- **Performance**: Matching queries complete <500ms for typical resume/JD pair; regressions require perf justification.
- **Security**: No credentials hardcoded; environment variables used; dependency vulnerabilities checked (e.g., `safety check`).
- **Reviewer Sign-Off**: Minimum 1 approval from maintainers or designated reviewers. For core algorithm changes, ≥2 approvals required.

---

## Testing & Quality Standards

### Testing Tiers

**Unit Tests** (50% target)

- Test isolated functions, validators, extractors.
- Mock external services (LLM APIs, database).
- Run <1 second per test; fast feedback loop.

**Integration Tests** (25% target)

- Test end-to-end flows: resume upload → extraction → matching → results.
- Use test database; clean up after each run.
- Run <30 seconds; executed on each commit.

**Regression Tests** (15% target)

- Determinism tests: identical inputs verify identical outputs over multiple runs.
- Historical match results: verify known resumes/JDs score consistently.
- Schema evolution tests: old data processed correctly with new schema.

**Manual / QA Tests** (10% target)

- User workflows: realistic resume/JD pairs from candidates & employers.
- Edge cases: empty resumes, malformed JDs, ambiguous skills.
- Accessibility & UI: frontend interaction tested by humans.

### Coverage Targets

- **Minimum**: 75% code coverage; PRs reducing coverage rejected.
- **Target**: 85% coverage; core matching logic 95%+.
- **Excluded**: Migrations, dead code, CLI formatting utilities (negotiable per review).

### Determinism Verification

- All randomness explicitly seeded or removed; tests fail if RNG called unseeded.
- Matching regression suite: 100 known resume/JD pairs, verified deterministic weekly and on release.

---

## Documentation Requirements

### Code Documentation

- **Public APIs**: Docstrings (Google style) for all classes, functions, and modules. Include parameter types, return types, raises (exceptions).
- **Complex Logic**: Inline comments explaining _why_, not _what_. Algorithm references (papers, RFCs) linked.
- **Type Hints**: All function signatures fully typed; no implicit `Any`.

### User-Facing Documentation

- **README**: Setup, quickstart, architecture overview, feature list.
- **API Docs**: OpenAPI spec auto-generated from FastAPI; hosted at `/docs`.
- **Matching Algorithm**: Explainer document describing skill matching rules, weighting, and scoring.
- **Troubleshooting**: Common issues, debugging steps, contact information.

### Operational Documentation

- **Deployment Guide**: Environment setup, database migration steps, monitoring alerts.
- **Schema Documentation**: ER diagram, table/field descriptions, versioning strategy.
- **Audit Trail**: Log format spec, retention policy, query examples.

### CHANGELOG & Release Notes

- **CHANGELOG.md**: Entries for each release (Major.Minor.Patch); breaking changes highlighted.
- **Release Notes**: User-facing summary; new features, bug fixes, security updates, deprecations.

---

## Review & Approval Process

### Code Review Standards

1. **Timeliness**: PRs reviewed within 24 hours; blocking issues resolved within 48 hours.
2. **Scope**: Reviewers check correctness, tests, types, documentation, backwards compatibility.
3. **Checklist**:
   - [ ] Tests pass locally and in CI
   - [ ] Type safety verified (mypy strict mode)
   - [ ] New/changed logic is deterministic
   - [ ] Backwards compatible or versioned
   - [ ] Documentation updated
   - [ ] Matching algorithm changes justified
   - [ ] Code follows style guide (Black, Ruff, ESLint)

### Approval Rules

- **Standard PRs**: ≥1 approval from reviewer (any maintainer).
- **Core Algorithm Changes**: ≥2 approvals; architectural review required.
- **Dependencies**: Security analysis + maintainer lock-in verification.
- **Hotfixes**: Approved by on-call engineer + one other maintainer (expedited; full review post-merge).

### Escalation & Disputes

- Reviewer and author disagree → Discussion in PR thread; CC project lead if unresolved after 48 hours.
- Author pushes without approval → Revert + discussion; future violations may restrict merge privileges.
- Critical security issues → Fast-track review; on-call engineer decides merge timing.

---

## Community Conduct & Collaboration

### Code of Conduct

- **Respect**: All contributors treated with professionalism and dignity regardless of background, identity, or experience.
- **Inclusive Language**: No discriminatory, offensive, or exclusionary language in code, comments, or discussions.
- **Constructive Feedback**: Code reviews focus on logic and quality, not personal criticism. Example: "This logic needs a null check" vs. "You forgot a null check."
- **Dispute Resolution**: Conflicts escalated to project maintainers; decisions documented in issue thread.

### Contribution Workflow

- **Issues**: Reproducible bug reports or feature requests. Template provided; incomplete reports may be closed + reopened once details added.
- **Discussions**: Architecture questions, design debates use GitHub Discussions (not Issues).
- **Labels**: Issues tagged with `good-first-issue`, `help-wanted`, `blocked`, etc. for discoverability.

### Onboarding & Mentorship

- **New Contributors**: Assigned a mentor; guided through first PR (non-blocking review, clear feedback).
- **Local Development**: CONTRIBUTING.md details environment setup, test running, submission checklist.
- **Office Hours**: Weekly async check-in on discussions; recorded for asynchronous timezone access.

---

## Production-Level AI/ML Standards

### Model & Algorithm Governance

- **Algorithm Card**: Every matching algorithm change documented: input data, decision tree, trade-offs, failure modes.
- **Bias & Fairness**: Matching results audited quarterly for disparity (e.g., skill bias by gender, geographic bias). Issues escalated to maintainers.
- **Data Provenance**: Skill taxonomy versioned; changes logged with rationale and impact analysis.

### Monitoring & Observability

- **Match Quality Metrics**: Mean match precision, recall, user feedback (thumbs up/down) tracked daily.
- **Extraction Quality**: Extraction accuracy (where labeled) monitored; anomalies alert on-call engineer.
- **Performance**: API latency <500ms (p99); database query times logged; slow queries investigated.
- **Error Tracking**: All exceptions logged with context (user ID, resume/JD snippet, stack trace); sentry integration recommended.

### Security & Compliance

- **Data Privacy**: No PII retained longer than necessary; compliance with GDPR, CCPA documented in `PRIVACY.md`.
- **Access Control**: API requests authenticated (OAuth2 or API key); audit log tracks all data access.
- **Dependency Security**: Automated scanning (e.g., Dependabot); vulnerable packages remediated within 1 week.

---

## Governance

### Constitution Authority

This Constitution supersedes all other development practices, guidelines, or informal agreements. In case of conflict, this document prevails. Exceptions MUST be documented and approved by ≥2 maintainers.

### Amendment Process

1. **Proposal**: Any contributor may propose amendments via issue or PR against `.specify/memory/constitution.md`.
2. **Discussion**: Open discussion for ≥7 days; concerns gathered.
3. **Ratification**: Maintainers vote; supermajority (≥2/3) approval required.
4. **Migration**: Breaking governance changes include migration plan; grace period communicated.
5. **Documentation**: All amendments logged in Constitution version history with effective date.

### Compliance & Enforcement

- **PR Reviews**: Reviewers verify compliance with this Constitution; violations block merge.
- **Periodic Audit**: Quarterly audit of random merged PRs; non-compliance surfaced to team.
- **Corrective Action**: Repeated violations may restrict commit/merge privileges; escalated to project lead.

### Runtime Guidance

For day-to-day development decisions not covered here, consult:

- `.specify/templates/plan-template.md` – Planning & scope decisions
- `.specify/templates/spec-template.md` – Specification & requirement documentation
- `backend/CONTRIBUTING.md` – Backend-specific setup & workflows
- `frontend/CONTRIBUTING.md` – Frontend-specific setup & workflows

---

**Version**: 1.0.0 | **Ratified**: 2026-02-09 | **Last Amended**: 2026-02-09
