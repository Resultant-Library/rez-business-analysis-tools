# SDLC Diagnostic Question Bank (v1)

This document catalogs the current in-app question bank used by `sdlc-diagnostic.html`.
Questions are intentionally diagnostic, not compliance-oriented. They are designed to surface
constraints, contradictions, and uncertainty under incomplete information.

## Design Pattern Per Question

Every question has:

- Prompt (plain language)
- Why this matters (consultant guidance)
- Structured answer options or free text
- Optional branching conditions (`requiresProfile`, `requiresAnswer`)
- Optional flag + suggested probe tied to risky answers
- Optional promotion of suggested probes into answerable follow-up questions

## Phase Inventory

The interview UI groups the detailed sections below into lifecycle phases:
Planning, Analysis, Designing, Development, Testing, Implementation, and Maintenance.
Detailed sections remain unchanged to preserve branch logic and diagnostic depth.

## 1) Company Profile

Purpose: identify company shape and activate only relevant branches.

Questions:

- Industry and product context
- Builds hardware in-house
- Software ownership (internal/external mix)
- Offshore scope and offshore function areas
- PM/PMO function coverage
- Tool access level (live/export/interview-only)
- Delivery team size
- Release cadence
- Primary engagement objective

Branch gates from this phase:

- `buildsHardware=yes|partial` -> enable hardware integration and installation paths
- `offshoreScope=limited|core` -> enable offshore handoff/latency paths
- `pmFunction=yes|mixed` -> enable PM effectiveness path
- `pmFunction=no` -> enable governance-without-PM path

## 2) Intake

Purpose: test definition quality before execution.

Questions:

- Intake channel structure
- Capture delay from meetings/chat to tracked artifact
- Definition of ready discipline
- Missing information rate at work start
- Acceptance criteria consistency
- Mid-stream change frequency
- Replanning discipline under change pressure
- End-to-end traceability quality
- Priority conflict decision ownership

Common high-risk outcomes:

- Informal intake channels
- No definition of ready
- Frequent changes without replanning
- Unclear priority ownership

## 3) Planning

Purpose: detect capacity mismatch, WIP overload, and dependency drag.

Questions:

- Capacity planning method
- WIP limit discipline
- Over-assignment frequency
- Dependency management quality
- Estimate reliability
- Unplanned work load
- Staffing sufficiency
- Program/hardware/software timeline integration

Common high-risk outcomes:

- No explicit WIP limits
- Frequent over-assignment
- Informal dependency management
- Demand consistently above staffing capacity

## 4) Development

Purpose: detect execution friction and flow instability.

Questions:

- Code review consistency
- CI feedback speed
- Blocker resolution latency
- Context switching pressure
- Technical debt management
- Knowledge concentration risk
- Definition of done consistency
- Offshore handoff quality (profile-gated)

Common high-risk outcomes:

- Minimal code review
- Slow CI feedback loops
- Week-long blocker resolution
- High key-person dependency

## 5) Testing

Purpose: evaluate whether quality is proactive or reactive.

Questions:

- Testing timing (shift-left vs late-phase)
- Automation coverage on critical workflows
- Environment stability
- Test data readiness
- Defect cycle time
- Hardware-software integration test timing (profile-gated)
- Quality ownership clarity

Common high-risk outcomes:

- Testing predominantly late in cycle
- Low critical-path automation
- Frequent environment instability
- Late or inconsistent hardware integration verification

## 6) Release

Purpose: evaluate release reliability and operational risk.

Questions:

- Readiness criteria discipline
- Deployment automation level
- Rollback readiness validation
- Approval queue latency
- Hotfix frequency
- Change window constraints

Common high-risk outcomes:

- Undefined or waived release criteria
- Mostly manual deployment process
- Untested rollback paths
- Frequent post-release hotfixes

## 7) Installation (Hardware-Gated)

Purpose: evaluate field execution and install-to-support flow.

Questions:

- Install playbook standardization
- Hardware/software version alignment
- Remote update capability
- Install feedback loop to development
- Customer site variability impact

Common high-risk outcomes:

- Ad hoc install procedures
- Frequent version mismatches
- Weak install feedback loop
- High site-variability disruption

## 8) Support

Purpose: identify reactive load and closure quality.

Questions:

- Support intake structure
- SLA definition and attainment
- Escalation path clarity/speed
- Engineering capacity consumed by support
- Repeat incident root-cause closure
- Customer/internal incident visibility quality

Common high-risk outcomes:

- Ad hoc support intake
- Untracked SLA behavior
- High engineering capacity consumed by support
- Weak root-cause closure discipline

## 9) Cross-Cutting

Purpose: synthesize systemic signals and challenge confidence.

Questions:

- RTM integrity
- Metrics usage in decisions
- Offshore handoff latency (profile-gated)
- PM effectiveness (profile-gated)
- Governance without PM (profile-gated)
- Risk register usage
- Change-failure learning loop
- Top systemic constraint (free text)
- Confidence level in current diagnostic
- Next artifact/interview requests (free text)

Common high-risk outcomes:

- Traceability gaps across lifecycle transitions
- Metrics collected but not operationally used
- Weak post-incident learning conversion
- Medium/low confidence with unresolved unknowns

## Contradiction Rules (Current)

The app currently emits contradiction warnings for:

- No definition-of-ready + highly reliable estimates
- No WIP limits + rare over-assignment claims
- Offshore marked none + offshore latency answered

## Planned Enhancements

- Add cross-phase contradiction rules tied to support load, release quality, and planning variance
- Add optional confidence-per-answer capture (source reliability)
- Add evidence-link tagging without reintroducing workbook complexity
