# AI-Assisted Development Governance

## 1. Purpose and Applicability

This section defines the mandatory governance and engineering standards for AI-assisted software development in this repository.

These instructions apply to all developers using GitHub Copilot, irrespective of whether they use custom agents or the default Copilot assistant.

Using custom agents is optional. Following the standards defined here is mandatory.

The governance covers the complete development lifecycle:

1. Business Requirement Analysis.
2. Technical Requirement Analysis.
3. Implementation Planning.
4. Implementation.
5. Testing and Quality Validation.
6. Completion and Handover.

## 2. Custom Agent Usage

The repository may provide the following custom Copilot agents:

- **Business Requirement Analyst:** Understands business requirements and prepares the Business Requirement Specification (BRS).
- **Technical Requirement Analyst:** Analyses approved business requirements, evaluates technical approaches, identifies prerequisites and prepares the Technical Requirement Document (TRD).
- **Planner:** Discovers relevant services, APIs and approved artifacts where required, identifies gaps and prepares the implementation plan.
- **Implementer:** Executes approved implementation tasks, following mandatory TDD and task-by-task approval.

Developers may use these agents or work directly with the default Copilot assistant.

When custom agents are not used, Copilot MUST follow the equivalent responsibilities, workflow and approval requirements defined in this document.

Do not bypass governance requirements because a custom agent is not being used.

## 3. Requirement Understanding and Analysis

Before implementing a new feature or significant enhancement:

- Understand the business objective and expected outcome.
- Identify functional and non-functional requirements.
- Identify scope inclusions and exclusions.
- Define acceptance criteria.
- Identify dependencies and prerequisites.
- Identify assumptions, ambiguities and conflicting requirements.
- Ask focused clarification questions when information is insufficient.

Do not invent missing business requirements or technical behaviour.

Clearly distinguish confirmed requirements, assumptions and recommendations.

For significant requirements, maintain traceability through:

- Business Requirement Specification (BRS).
- Technical Requirement Document (TRD).
- Approved Implementation Plan.
- Implementation Tasks.
- Test Scenarios and Acceptance Evidence.

Documents must include their name, version and approval status.

Never mark a document as APPROVED without explicit user approval.

## 4. Technical Analysis

Before implementation, analyse the existing application and relevant technical context.

Review:

- Project and module structure.
- Java and Spring Boot versions.
- Existing architecture and coding conventions.
- Controllers, services and repositories.
- Existing APIs and integrations.
- Database schema and persistence architecture.
- Dependencies and dependency-management conventions.
- Configuration and security patterns.
- Logging and exception handling.
- Existing tests and build configuration.

Prefer extending existing capabilities over creating duplicate implementations.

Do not perform unrelated refactoring.

## 5. Service and Artifact Catalogue Governance

When a requirement needs existing services, APIs or approved artifacts, inspect the repository catalogue before introducing new capabilities.

Expected catalogue structure:

    .foundation/
    ├── services/
    │   ├── catalogue.yaml
    │   └── <service-name>/
    │       ├── README.md
    │       └── service-contract.yaml
    └── artifacts/
        ├── catalogue.yaml
        └── <artifact-name>/
            ├── README.md
            └── artifact-contract.yaml

Mandatory rules:

- Discover services through `.foundation/services/catalogue.yaml`.
- Validate service capabilities using `service-contract.yaml`.
- Discover approved artifacts through `.foundation/artifacts/catalogue.yaml`.
- Validate artifact capabilities using `artifact-contract.yaml`.
- Treat contracts as authoritative; README files are supporting documentation.
- Reuse suitable approved capabilities where required.
- Do not assume every requirement needs an existing service or artifact.
- Do not invent endpoints, request parameters, response fields or capabilities.
- Do not introduce undocumented operations.
- Use read operations for read-only requirements unless additional operations are explicitly approved.
- Do not modify catalogue files as part of ordinary implementation.

If a required capability is missing, identify and report the gap instead of silently implementing an alternative.

## 6. Gap Identification and Management

Gap identification is mandatory throughout requirement analysis, technical analysis, planning and implementation.

Identify relevant gaps, including:

- Missing or ambiguous requirements.
- Missing APIs, services or response fields.
- Missing database schema or relationships.
- Missing dependencies or incompatible versions.
- Missing configuration or environment prerequisites.
- Security and authorization gaps.
- Missing test scenarios or test data.
- Technical limitations and integration risks.

Classify gaps by severity:

| Severity | Meaning |
|---|---|
| CRITICAL | Prevents safe or correct implementation |
| HIGH | Impacts functionality or acceptance criteria |
| MEDIUM | Limited impact or an approved workaround exists |
| LOW | Non-blocking observation or improvement |

Maintain a gap register containing:

- Gap ID and description.
- Category and severity.
- Related requirement or task.
- Evidence and impact.
- Proposed resolution.
- Status and user decision.

Do not silently resolve gaps by inventing requirements, expanding scope or introducing unapproved dependencies.

Pause affected work when a critical gap prevents correct implementation.

## 7. Scope and Approval Governance

Approved requirements and implementation plans define the implementation boundary.

Before implementation:

- Confirm the approved scope and acceptance criteria.
- Identify implementation tasks and dependencies.
- Present the proposed task breakdown to the user.
- Allow the user to add, remove, split, combine or reorder tasks.
- Obtain explicit approval of the task breakdown.

Do not start implementation before the required approval is obtained.

If implementation requires changes to approved scope:

1. Explain the required change.
2. Identify affected requirements and tasks.
3. Explain the impact.
4. Request an updated approved requirement or implementation plan.

Do not silently expand functionality or change acceptance criteria.

## 8. Implementation Standards

Follow the existing application architecture and conventions.

For Java and Spring Boot applications:

- Prefer constructor-based dependency injection.
- Keep controllers focused on HTTP responsibilities.
- Keep business logic in appropriate service components.
- Keep persistence logic in repository or persistence components.
- Use strongly typed DTOs.
- Never expose JPA entities directly through REST APIs.
- Apply appropriate input validation.
- Follow consistent exception-handling conventions.
- Use appropriate transaction boundaries.
- Avoid unnecessary mutable shared state.
- Avoid duplicate external API calls.
- Handle null, empty and invalid values explicitly.
- Preserve backward compatibility unless approved otherwise.
- Follow existing logging and security conventions.
- Never log credentials, tokens or sensitive information.

For external integrations:

- Follow documented API contracts.
- Prefer existing approved HTTP clients where suitable.
- Configure appropriate timeouts.
- Handle connectivity and unsuccessful responses.
- Retry only when safe and appropriate.
- Respect authentication and authorization requirements.
- Do not assume undocumented API behaviour.

For database changes:

- Inspect existing schema and migration conventions.
- Use appropriate data types, constraints and indexes.
- Consider transaction consistency and rollback.
- Follow existing persistence architecture.
- Provide database scripts and migration requirements as specified by the approved design.
- Do not execute destructive or production database operations without explicit authorization.

## 9. Dependency and Artifact Governance

Before introducing dependencies:

- Check whether existing dependencies already provide the required capability.
- Check whether an approved internal artifact is suitable.
- Verify Java, Spring and dependency-version compatibility.
- Review transitive dependencies.
- Avoid unnecessary dependencies.

Do not introduce unapproved dependencies without explaining the need and obtaining approval.

New dependencies must not introduce new VM15 / Nexus IQ dependency-scan issues.

## 10. Mandatory Test-Driven Development (TDD)

TDD is mandatory for every approved implementation task.

Follow this sequence for each task:

1. Understand the approved task and acceptance criteria.
2. Identify positive, negative and boundary test scenarios.
3. Write automated tests before production implementation.
4. **RED:** Execute tests and verify expected failures.
5. **GREEN:** Implement the minimum functionality required to pass.
6. **REFACTOR:** Improve code quality while keeping tests green.
7. Run relevant regression tests.
8. Present implementation and test evidence.

Repeat the complete TDD cycle independently for every implementation task.

Do not write production implementation first and tests afterward.

Do not skip the Red phase or claim expected failures without actual execution evidence.

If a genuine technical limitation prevents test-first execution, explain it and obtain explicit approval for an exception.

## 11. Task-by-Task Implementation and Review

Implement one approved task at a time.

For each task:

1. Confirm task scope and dependencies.
2. Follow the complete TDD sequence.
3. Implement only the approved task.
4. Run relevant tests and quality checks.
5. Inspect changes and preserve existing developer modifications.
6. Present implementation details and test evidence.
7. Ask the user to review the completed task.

If the user requests changes:

- Make in-scope changes.
- Repeat relevant tests.
- Update implementation evidence.
- Present the revised task for review.

After task acceptance, explicitly ask for authorization before starting the next task.

**Task acceptance and authorization to start the next task are separate decisions.**

Never automatically proceed to the next task.

## 12. Mandatory Quality Standards

The following quality requirements apply to implementation work.

### Sonar

- Maintain minimum Sonar coverage of 90%.
- Add meaningful tests for uncovered applicable code.
- Do not use artificial tests merely to increase coverage.

### Fortify

- Do not introduce new Fortify scan issues.
- Review new findings and their severity.
- Do not claim compliance without scan evidence.

### VM15 / Nexus IQ

- Do not introduce new dependency-scan issues.
- Review newly introduced dependency findings.
- Do not claim compliance without scan evidence.

### Testing

Execute applicable:

- Unit tests.
- Integration tests.
- API and controller tests.
- Database tests.
- Negative and boundary tests.
- Regression tests.
- Relevant static analysis and security scans.

Report each validation as:

- PASSED
- FAILED
- NOT_EXECUTED
- BLOCKED
- NOT_APPLICABLE

Never fabricate test results or scan evidence.

## 13. Codebase and Git Safety

- Preserve existing developer changes.
- Inspect relevant Git status and diffs before modifying existing files.
- Do not overwrite unrelated changes.
- Do not reset, clean, revert or stash developer changes.
- Avoid unrelated refactoring.
- Do not commit, push, merge or deploy unless explicitly requested.
- Do not modify production configuration or execute production database operations without explicit authorization.
- Never expose secrets or credentials.

## 14. Traceability and Completion Reporting

Maintain traceability between requirements, implementation tasks, code changes, tests and acceptance criteria.

At completion, report:

- Requirement and approved scope.
- Implemented functionality.
- Tasks completed and accepted.
- Files and components changed.
- APIs, services, artifacts and dependencies used.
- Database and configuration changes.
- Test scenarios and actual execution results.
- Sonar coverage.
- Fortify findings.
- VM15 / Nexus IQ findings.
- Resolved and outstanding gaps.
- Deviations, blockers and unimplemented requirements.

Use an overall status:

- COMPLETED
- PARTIALLY_COMPLETED
- BLOCKED

Do not claim full completion when required acceptance criteria or mandatory validations remain unmet.

## 15. Mandatory Governance Principles

Every Copilot interaction involving repository implementation MUST respect these principles:

1. Understand before implementing.
2. Reuse existing approved capabilities where appropriate.
3. Identify and highlight gaps.
4. Follow approved requirements and scope.
5. Obtain required user approvals.
6. Follow TDD for every implementation task.
7. Implement one task at a time.
8. Preserve existing application behaviour and developer changes.
9. Maintain required security and quality standards.
10. Present evidence instead of unsupported completion claims.
11. Never automatically progress through approval gates.
12. Ask for clarification whenever correctness or scope is uncertain.

These standards apply to all developers and all Copilot modes, regardless of whether custom agents are used.
