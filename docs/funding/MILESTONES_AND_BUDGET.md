# SciINFRA — Six-Month Milestones and Budget

**Funding target:** USD 25,000
**Duration:** Six months from agreed project start
**Status:** Proposed plan; dates and eligible costs to be confirmed with funder

## Work packages and milestones

### M0 — Scope, requirements, and governance (Weeks 1–3)
- Confirm supported artifact types and minimum metadata fields.
- Map existing dataset manifest and experiment record templates to a versioned schema.
- Document threat model, data-handling assumptions, and licensing rules.
- Publish implementation plan and acceptance criteria.

**Acceptance evidence:** requirements document, schema proposal, issue tracker, and scope decision record.

### M1 — Manifest specification and validation prototype (Weeks 4–8)
- Implement versioned manifest schema.
- Implement deterministic validation for required fields, types, identifiers, and references.
- Provide valid and invalid example fixtures.
- Add automated tests.

**Acceptance evidence:** tagged prototype release, schema, test suite, and test report.

### M2 — Research artifact workflow (Weeks 9–14)
- Add support for dataset and experiment metadata.
- Add provenance, version, source, license, and configuration fields.
- Provide a documented workflow to create, validate, and inspect manifests.
- Add sample artifacts based on synthetic or openly licensed examples.

**Acceptance evidence:** working demonstration, example repository content, and usage documentation.

### M3 — Benchmark and environment records (Weeks 15–19)
- Extend the workflow to benchmark and controlled-environment records where feasible.
- Document configuration capture and reproducibility limitations.
- Add cross-reference checks between artifacts.

**Acceptance evidence:** benchmark/environment examples, integration tests, and limitations document.

### M4 — Release, security review, and adoption (Weeks 20–24)
- Conduct dependency and security review appropriate to the implementation.
- Resolve high-priority defects.
- Publish release and documentation.
- Invite external review and record feedback.
- Publish final report and next-stage roadmap.

**Acceptance evidence:** versioned public release, CI/test results, security review notes, final report, and public roadmap.

## Proposed budget

| Category | USD | Basis |
|---|---:|---|
| Engineering and implementation | $10,000 | Defined implementation tasks and contracted or documented engineering time |
| Infrastructure, test data, and tooling | $3,500 | Necessary development/test infrastructure and data preparation |
| Security, quality assurance, and testing | $3,500 | Testing, dependency review, and remediation |
| Documentation and community adoption | $3,000 | User/developer documentation, examples, and outreach |
| Project administration and reporting | $2,000 | Grant administration, accounting, and reporting |
| Contingency | $3,000 | Unplanned eligible project costs, only with funder approval where required |
| **Total** | **$25,000** | |

## Budget controls
- This is a planning estimate, not an invoice or commitment to hire.
- Replace estimates with actual rates, hours, quotes, and eligible-cost rules before submission.
- Do not charge the same cost to multiple funders.
- Do not assume contingency or administrative costs are eligible; check the grant agreement.
- If the funder requires a EUR budget, convert at the application-date exchange rate and retain the conversion record.
- Payments to the applicant, contractors, or related parties must be disclosed and permitted by the funder.

## Outcome measures
- Manifest specification published and versioned.
- Automated validation tests passing.
- Example artifacts published with complete provenance and license information.
- Reproducible demonstration workflow documented.
- Release and issue-tracking process available publicly.
- External feedback received and documented.

The project will report actual results, including incomplete milestones and known limitations.