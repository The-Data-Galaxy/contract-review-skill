# Changelog

All notable changes to this project will be documented in this file.

## [0.4-beta] - 2026-06-09

### Added

- Initial open-source beta structure.
- `SKILL.md` with the default contract review workflow.
- `profiles/sample-company-profile.md` as a fictional sample profile.
- Core modules:
  - `contract-router.md`
  - `scope-check.md`
  - `deal-breaker-reasoner.md`
  - `qa-checker.md`
- Basic playbooks:
  - `nda.md`
  - `services-purchase.md`
  - `saas-data-basic.md`
- Basic references:
  - `china-contract-law-basic.md`
  - `risk-taxonomy.md`
  - `redline-examples.md`
- Public examples:
  - `examples/sample-nda.md`
  - `examples/sample-output.md`
- Initial evaluation files:
  - `evals/simple-test-cases.md`
  - `evals/runs/os-nda-02-run-001.md`
  - `evals/runs/os-nda-02-evaluation-001.md`
- `ACKNOWLEDGEMENTS.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `.gitignore`

### Design

- Adopted a lightweight open-source starter approach.
- Used a profile-driven review workflow.
- Added Scope Check before detailed clause review.
- Added four-level risk taxonomy: Critical / High / Medium / Low.
- Added three-part deal-breaker reasoning:
  - Review Baseline
  - Clause Trigger
  - Business Consequence
  - Required Action
- Required Critical / High issues to lead to redline, fallback, risk acceptance, or escalation.

### Boundaries

- Kept the project limited to basic NDA, services/purchase, and SaaS/data-use issue spotting.
- Excluded real client data, private profiles, commercial playbooks, and mature redline banks.
- Excluded deep DPA, complex AI governance, industry-specific, employment, leasing, litigation, and financing playbooks.

### Notes

This is a beta starter, not a complete contract review product and not legal advice.
