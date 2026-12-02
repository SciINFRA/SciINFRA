# NLnet Application Preparation — SciINFRA

**Status:** Draft for eligibility confirmation; NOT SUBMITTED
**Prepared:** December 1, 2026
**Potential call:** NLnet Restack / Open Internet Stack, only if the selected technical work package is confirmed in scope
**Potential request:** Up to €25,000, subject to eligible costs and a justified work plan

## 1. Eligibility assessment — read before submitting

The current SciINFRA repository describes AI research infrastructure, datasets, evaluation, sandboxes, and governed agentic systems. NLnet's current Restack call explicitly says GenAI development, application, or integration is outside scope except for a narrow exception involving technology already widely used by more than one million active human users and directly relevant to the stack.

Therefore, SciINFRA's broad AI research mission is NOT automatically eligible for Restack. Do not submit the broad AI platform vision as a Restack proposal.

A potentially more relevant, narrower work package is a deterministic, non-GenAI open research-artifact metadata and reproducibility toolchain. It would need to demonstrate a concrete contribution to open infrastructure, reproducible software/data supply chains, interoperability, or another stated Restack objective. NLnet should be asked to confirm fit before a full application is submitted.

NLnet's general open-application criteria state that individuals and organizations can apply, results must be available at no cost under an adequate open license, and the request must not exceed €30,000. The specific active fund's guide and eligibility rules take precedence.

Current Restack call deadline shown by NLnet: January 3, 2027 at 12:00 CET. Check the official page immediately before submission for changes and exact requirements.

Official references:
- General application and eligibility: https://nlnet.nl/foundation/request/application.html
- Restack call and scope: https://nlnet.nl/restack/
- Current call announcement: https://nlnet.nl/news/2026/20261103-call.html

## 2. Working project title

**Open Research Artifact Metadata and Reproducibility Tooling**

## 3. Short description

SciINFRA proposes to develop a small, deterministic, open-source toolchain for describing, validating, and exchanging structured metadata for research datasets, experiments, benchmarks, and controlled environments. The work builds on existing public specifications and templates in the SciINFRA repository. It aims to improve provenance, versioning, licensing clarity, configuration capture, and reproducibility across research artifacts.

The proposed work does not develop or integrate generative AI. Its deliverables are metadata specifications, validation tooling, test fixtures, documentation, and reproducible workflows.

## 4. Problem

Research artifacts are often difficult to reuse because metadata is inconsistent or incomplete. Dataset source, version, license, provenance, experiment configuration, benchmark conditions, and validation evidence may be recorded in different formats or omitted.

This creates avoidable friction for researchers and developers trying to inspect, reproduce, compare, or build upon existing work.

## 5. Proposed solution

Develop an open specification and deterministic validator for research artifact manifests.

The first implementation will:
- Define a versioned schema for dataset and experiment manifests.
- Validate required fields, identifiers, versions, source references, and license metadata.
- Provide deterministic command-line or equivalent validation.
- Include example fixtures and automated tests.
- Document how artifacts can be created, validated, versioned, and exchanged.
- Extend to benchmark and environment records where feasible.

The implementation will be scoped to concrete, testable deliverables rather than a general AI platform.

## 6. Relation to open infrastructure

The proposal's intended contribution is reproducible, interoperable metadata and tooling that can be reused across open research and software/data workflows. The project must substantiate this relationship with a clear use case, working prototype, and explanation of how it contributes to the specific Restack objectives. This relationship is a hypothesis for NLnet to assess, not a confirmed eligibility determination.

## 7. Work plan

Use the six-month milestone plan in MILESTONES_AND_BUDGET.md:
1. Requirements and schema.
2. Deterministic validator and tests.
3. Dataset and experiment workflow.
4. Benchmark/environment extensions.
5. Release, review, and adoption.

## 8. Budget

Planning ceiling: USD 25,000, to be converted into EUR at the application-date exchange rate.

| Work category | USD planning amount |
|---|---:|
| Engineering and implementation | $10,000 |
| Infrastructure, test data, and tooling | $3,500 |
| Security, QA, and testing | $3,500 |
| Documentation and outreach | $3,000 |
| Administration and reporting | $2,000 |
| Contingency | $3,000 |
| **Total** | **$25,000** |

Before submission, replace this allocation with the exact budget format NLnet requires, actual rates/hours, and eligible-cost explanations. Confirm whether contingency and administration are accepted.

## 9. Public results and licensing

The planned software and documentation will be published under a recognized open-source license compatible with the repository and NLnet's requirements. All scientific outcomes will be made openly accessible, subject to third-party rights, privacy, and dataset restrictions.

The applicant must verify contribution ownership, third-party assets, dependencies, and license compatibility before committing to a license for new work.

## 10. Existing evidence and current limitations

Existing public evidence:
- Repository: https://github.com/SciINFRA/SciINFRA
- Project overview: docs/PROJECT_OVERVIEW.md
- Research architecture: docs/architecture/RESEARCH_ARCHITECTURE.md
- Dataset engineering architecture: datasets/specifications/DATA_ENGINEERING_ARCHITECTURE.md
- Dataset manifest template: datasets/manifests/DATASET_MANIFEST_TEMPLATE.md
- Experiment record template: research/experiments/EXPERIMENT_RECORD_TEMPLATE.md
- Benchmark architecture: environments/benchmarks/BENCHMARK_ARCHITECTURE.md
- Evaluation protocol: evaluation/protocols/MODEL_EVALUATION_PROTOCOL.md

The repository index explicitly characterizes the repository as a foundational documentation and architecture layer. The existence of a specification does not prove that a tool is implemented, operational, or independently validated. The application must not claim otherwise.

Before submission, add:
- A small working prototype or technical proof of concept.
- A public issue tracker with scoped tasks.
- Test cases and initial results.
- A short explanation of who needs the tool and evidence of that need.
- An implementation and maintenance plan.
- Applicant identity and legal/financial recipient details.

## 11. Questions to send NLnet before investing in a full application

1. Would a deterministic, non-GenAI research artifact metadata and reproducibility toolchain be considered within the current Restack scope?
2. Does the proposed work need a direct core-internet-stack use case, or can interoperable research/software-supply-chain tooling qualify?
3. Can an individual based in the United States apply to the current call, and are there any geographic or European-dimension requirements relevant to this proposal?
4. Which cost categories, including contractor time, infrastructure, and administration, are eligible?
5. Does the current Generative AI policy impose any restrictions on proposal preparation or development workflows relevant to this project?

## 12. Submission decision

**Current recommendation: HOLD full submission pending eligibility clarification and prototype evidence.**

The January 3, 2027 Restack deadline is close. Send the concise eligibility inquiry first. Submit only if NLnet confirms a credible fit and the applicant can provide a technically substantive, independently authored proposal and a realistic prototype.