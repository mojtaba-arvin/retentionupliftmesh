# Product Positioning and Readiness

## Product identity

- **Proposed name:** RetentionUpliftMesh
- **Repository:** `mojtaba-arvin/retentionupliftmesh`
- **Name status:** Provisional; not legally or commercially cleared.
- **Product status:** Candidate; product implementation is deferred.

## Product concept

A customer-retention decisioning capability that estimates the incremental effect of individual interventions, helps compare incentive and channel choices, and measures retention uplift rather than relying only on churn prediction.

The product boundary is uplift measurement and decision support. Consumer products retain ownership of intervention policies, eligibility, incentive issuance, channel execution, and customer contact. The repository must not become an autonomous customer-contact or reward-issuance system.

## Current implementation state

This repository is an engineering foundation and documentation record only. It has no connected customer event data, experiment registry, intervention catalogue, representative benchmark, or production integration.

It currently does not:
- estimate causal uplift or heterogeneous treatment effects;
- assign or operate experiments;
- recommend or issue customer incentives;
- contact customers or execute lifecycle campaigns;
- modify consumer-owned retention policies;
- demonstrate causal validity, revenue impact, or retention improvement.

## Intended users and environment

Potential users include teams responsible for customer retention, lifecycle decisioning, experimentation, and customer analytics. The primary buyer, user, validated workflow, and independent maintenance owner remain unconfirmed; these are readiness gates, not established market facts.

## Relationship to shared capabilities

The candidate is intended to consume shared analytics, entity, experimentation, event, and evaluation primitives rather than duplicate them. Its independent boundary must be demonstrated through owned retention-domain data/contracts, a distinct workflow, and a separate versioning/deployment lifecycle. The precise integration contracts remain undecided.

## Readiness gates

Product implementation remains DEFER until all material prerequisites are evidenced:

1. **Ownership:** name an accountable owner/maintainer and record an explicit maintenance commitment.
2. **Buyer and workflow:** validate a distinct primary buyer/user and a real retention workflow with direct evidence.
3. **Domain and non-overlap:** define owned domain data and policy boundaries, exclusions, and non-overlap against shared capabilities and adjacent customer analytics/experimentation/lifecycle systems.
4. **Policy authority:** document that consumer products own intervention eligibility, incentive/channel choice, customer contact, and execution; this repository cannot autonomously perform those actions.
5. **Data rights and privacy:** establish lawful source-data rights, sensitivity, purpose limitation, consent/preferences, identity resolution, tenant isolation, access, retention/deletion, and audit.
6. **Experiment validity:** specify randomization, holdouts, interference, eligibility, exposure, contamination, attribution windows, and sample-ratio-mismatch handling.
7. **Causal evaluation:** define estimands, baselines, confidence intervals, calibration, heterogeneous-treatment-effect metrics, and limits on observational inference.
8. **Verification:** obtain permissioned representative data; define leakage checks, offline/online consistency, reproducible fixtures, bias analysis, security tests, and measurable acceptance thresholds.
9. **Independent lifecycle and distribution:** demonstrate why a standalone repository is necessary and approve its distribution, compatibility, support, and naming strategy.

## Deferred decisions

The following remain open and must not be silently decided by scaffolding:
- accountable owner, primary buyer/user, and validated first workflow;
- owned retention-domain entities, event contracts, and integration boundaries;
- causal estimands, experiment protocol, attribution windows, and acceptable interference assumptions;
- representative data rights, privacy controls, and tenant/data lifecycle rules;
- baselines, evaluation metrics, acceptance thresholds, and model/rule approach;
- policy boundaries between estimation, recommendation, and consumer-owned execution;
- deployment/distribution model, support commitments, and final product name.

## GitHub About metadata proposal

**Description:** Customer-retention decisioning that estimates the incremental effect of individual interventions, optimizes incentive and channel choices, and measures retention uplift rather than relying only on churn prediction.

**Suggested topics:** `customer-retention`, `uplift-modeling`, `causal-inference`, `incrementality`, `retention-strategy`, `incentive-optimization`, `customer-lifecycle`.

These are proposed discovery metadata, not evidence that corresponding capabilities are implemented or validated.

## Decision boundary

The 133-repository authorization covers repository creation and documentation only. It does not supersede this product's DEFER disposition or authorize product implementation, customer-data processing, experimentation, customer contact, incentive issuance, deployment, or release. A separate evidence-backed decision is required before those activities begin.
