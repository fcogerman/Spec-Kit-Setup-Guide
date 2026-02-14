<!--
Sync Impact Report
==================
Version change: (none) → 1.0.0
Modified principles: N/A (initial creation)
Added sections: Development Workflow, Quality Gates
Removed sections: N/A
Templates: plan-template.md ✅ (Constitution Check gate aligns), spec-template.md ✅, tasks-template.md ✅
Follow-up TODOs: None
-->

# Uberall Product Development Constitution

## Core Principles

### I. Customer Value First

Every feature MUST trace to measurable customer outcomes. Prioritize what helps
multi-location brands and franchise networks succeed. Avoid internal or
organizational-only work that does not directly serve customers.

**Rationale**: Uberall serves 1000+ enterprise brands managing 1.3M+ locations.
Development effort must deliver tangible value to these customers.

### II. Enterprise Reliability (NON-NEGOTIABLE)

Uptime and data consistency are critical. Changes to listings, reviews, or
integrations MUST preserve data integrity. Graceful degradation and clear
error handling for external APIs (Google, Apple, Yelp, etc.). No silent
failures.

**Rationale**: Enterprise brands depend on Uberall for their local presence.
Data corruption or silent sync failures directly harm customer trust and
revenue.

### III. Scale & Performance

Design for 1.3M+ locations. Batch operations, pagination, and async processing
where appropriate. Performance budgets for user-facing features. Consider
impact on database, APIs, and third-party rate limits.

**Rationale**: The platform operates at global scale. Features must perform
reliably under load without degrading the experience for large customers.

### IV. Integration Safety

External integrations (directory sync, review platforms, social APIs) MUST be
versioned and backward-compatible. Document breaking changes. Validate data
before sync. Handle API deprecations proactively.

**Rationale**: Uberall syncs across 125+ directories. Integration bugs can
cause cascading data issues across customer locations.

### V. AI-Assisted Features

When using AI (e.g., review responses, content suggestions), maintain human
oversight. AI outputs MUST be reviewable and editable before publication. No
automated publishing of AI-generated content without explicit user action.
Document AI usage and limitations.

**Rationale**: AI enhances productivity but brand voice and compliance require
human control. Automated publishing without approval risks brand damage.

### VI. Test-First & Quality

Critical paths (sync, publish, data integrity) require automated tests.
Integration tests for external API contracts. Manual QA for multi-location
workflows and franchise scenarios. Regression tests for high-impact features.

**Rationale**: Enterprise reliability demands verification. Tests catch
regressions before they reach production and protect customer data.

## Development Workflow

- **Spec-driven development**: Clarify requirements before implementation.
  Use `/speckit.specify`, `/speckit.plan`, `/speckit.tasks` to structure work.
- **Incremental delivery**: Ship in phases. Each user story should be
  independently testable and deployable.
- **PR traceability**: Pull requests MUST reference the spec and/or plan.
  Link to the feature branch and relevant documentation.

## Quality Gates

- All PRs MUST verify compliance with this constitution.
- Critical path changes (sync, integrations, data model) require integration
  tests.
- Breaking changes to external contracts require documentation and migration
  plan.
- Performance-impacting changes require validation against scale targets.

## Governance

This constitution guides all technical decisions for Uberall product
development. Amendments require team review and documentation. Complexity MUST
be justified against customer value. When in doubt, favor simplicity and
incremental delivery.

**Version**: 1.0.0 | **Ratified**: 2025-02-14 | **Last Amended**: 2025-02-14
