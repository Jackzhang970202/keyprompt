# Architecture Design: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`
**Date**: [DATE]
**Spec**: [link to requirement/01-functional.md]
**Input**: Feature specification and technical stack choices

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

**Language/Version**: [e.g., Python 3.11, Swift 5.9, Rust 1.75 or NEEDS CLARIFICATION]
**Primary Dependencies**: [e.g., FastAPI, UIKit, LLVM or NEEDS CLARIFICATION]
**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]
**Testing**: [e.g., pytest, XCTest, cargo test or NEEDS CLARIFICATION]
**Target Platform**: [e.g., Linux server, iOS 15+, WASM or NEEDS CLARIFICATION]
**Project Type**: [single/web/mobile - determines source structure]
**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]
**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]
**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

[Gates determined based on spec/constitution/01-vision.md file]

## Architecture Overview

### System Architecture

[Describe the overall system architecture, including:
- Major components and their responsibilities
- Communication patterns between components
- Data flow
- Integration points]

### Technology Stack

**Frontend**:
- [Framework/Language]: [choice with rationale]
- [UI Library]: [choice with rationale]
- [State Management]: [choice if applicable]

**Backend**:
- [Framework/Language]: [choice with rationale]
- [API Style]: [REST/GraphQL/gRPC/etc]
- [Authentication]: [method if applicable]

**Data Layer**:
- [Database]: [choice with rationale]
- [Caching]: [choice if applicable]
- [Storage]: [choice if applicable]

**Infrastructure**:
- [Hosting]: [choice with rationale]
- [CI/CD]: [choice if applicable]
- [Monitoring]: [choice if applicable]

## Component Design

### Component 1: [Name]

**Responsibility**: [What this component does]

**Key Interfaces**:
- [Interface 1]: [description]
- [Interface 2]: [description]

**Dependencies**: [What this component needs]

### Component 2: [Name]

**Responsibility**: [What this component does]

**Key Interfaces**:
- [Interface 1]: [description]
- [Interface 2]: [description]

**Dependencies**: [What this component needs]

## Data Flow

[Describe how data flows through the system:
1. User action triggers X
2. Component A processes request
3. Component B retrieves/stores data
4. Response returned to user]

## Security Architecture

[Describe security measures:
- Authentication approach
- Authorization model
- Data encryption
- Input validation
- Output encoding]

## Deployment Architecture

[Describe how the system will be deployed:
- Physical/virtual infrastructure
- Network topology
- Service composition
- Scaling strategy]

## Project Structure

### Documentation (this feature)

```text
spec/[###-feature]/
├── requirement/
│   ├── 01-functional.md       # This feature's functional requirements
│   └── 02-non-functional.md   # This feature's non-functional requirements
├── design/
│   ├── 01-architecture.md     # This file
│   ├── 02-data-model.md       # Data model design
│   ├── 03-ui-ux.md           # UI/UX design
│   ├── 04-demo-data.md       # Demo/test data
│   └── contracts/            # API contracts
├── task/
│   └── 01-development-tasks.md # Implementation tasks
└── checklist/
    └── 01-acceptance-checklist.md # Quality checklist
```

### Source Code (repository root)

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real directories captured above]

## Integration Points

### External Dependencies

- [Dependency 1]: [How integrated, version constraints]
- [Dependency 2]: [How integrated, version constraints]

### Internal Integrations

- [Integration 1]: [How this feature connects to existing systems]
- [Integration 2]: [How this feature connects to existing systems]

## Risk Analysis

| Risk | Impact | Probability | Mitigation Strategy |
|------|--------|-------------|-------------------|
| [Risk 1] | [High/Medium/Low] | [High/Medium/Low] | [Mitigation approach] |
| [Risk 2] | [High/Medium/Low] | [High/Medium/Low] | [Mitigation approach] |

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
