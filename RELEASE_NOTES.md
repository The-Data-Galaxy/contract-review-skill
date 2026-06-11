# Release Notes — v0.4-beta

This is the first public beta release of **Contract Review Skill Starter**, a lightweight, Chinese-friendly contract review Skill starter.

The project is designed as a public, reusable starting point for legal AI practitioners who want to build structured contract review workflows rather than rely on one-off prompts.

## What this release includes

- A profile-based contract review workflow
- Contract type routing
- Scope Check before clause-by-clause review
- Critical / High / Medium / Low risk taxonomy
- Three-part deal-breaker reasoning
- Basic playbooks for:
  - NDA / confidentiality agreements
  - services / purchase agreements
  - SaaS / data-use clauses
- Basic China contract law reference
- Public redline examples
- A fictional problematic NDA sample
- A sample review output
- A first evaluation run for the sample NDA
- MIT License
- Contribution guidelines
- Acknowledgements to upstream inspirations

## Core design idea

This project focuses on a simple but important contract review pattern:

```text
Review baseline
→ Clause trigger
→ Business consequence
→ Required action
```

For Critical / High risks, the Skill should not stop at “legal should review.” It should point to one of the following:

- preferred redline;
- fallback position;
- risk acceptance path;
- escalation / approval route.

## What this release does not do

This beta release does not provide:

- legal advice;
- a replacement for lawyer review;
- a complete contract review system;
- deep DPA or cross-border transfer analysis;
- complex AI governance review;
- real client profiles;
- private approval matrices;
- commercial redline banks;
- industry-specific playbooks.

The project is intentionally lightweight.

## Recommended use

Use this release to:

1. understand how a contract review Skill can be structured;
2. test the sample NDA workflow;
3. adapt the profile and playbooks for safe, fictional scenarios;
4. contribute additional public test cases or lightweight playbooks.

Do not upload real client contracts, personal information, trade secrets, or confidential business documents.

## Status

This release is a beta starter.

It is suitable for learning, experimentation, and open-source collaboration. It should not be used as a standalone legal decision-making tool.
