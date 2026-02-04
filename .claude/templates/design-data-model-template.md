# Data Model: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`
**Date**: [DATE]
**Related Documents**:
- Architecture: [link to design/01-architecture.md]
- Requirements: [link to requirement/01-functional.md]

## Entity Overview

This document describes the data model for [FEATURE NAME], including entities, their attributes, relationships, and validation rules.

## Entities

### Entity 1: [Name]

**Description**: [What this entity represents]

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| id | UUID/Integer | Yes | Unique identifier | Auto-generated |
| [attr1] | [type] | [yes/no] | [description] | [rules] |
| [attr2] | [type] | [yes/no] | [description] | [rules] |
| created_at | Timestamp | Yes | Creation timestamp | Auto-generated |
| updated_at | Timestamp | Yes | Last update timestamp | Auto-updated |

**Indexes**:
- [index1]: [fields] - [purpose]
- [index2]: [fields] - [purpose]

**Constraints**:
- [constraint1]: [description]
- [constraint2]: [description]

### Entity 2: [Name]

**Description**: [What this entity represents]

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| id | UUID/Integer | Yes | Unique identifier | Auto-generated |
| [attr1] | [type] | [yes/no] | [description] | [rules] |
| [attr2] | [type] | [yes/no] | [description] | [rules] |
| created_at | Timestamp | Yes | Creation timestamp | Auto-generated |
| updated_at | Timestamp | Yes | Last update timestamp | Auto-updated |

**Indexes**:
- [index1]: [fields] - [purpose]

**Constraints**:
- [constraint1]: [description]

## Relationships

### One-to-Many

- **[Entity1]** to **[Entity2]**: [Description of relationship]
  - Example: One [Entity1] can have many [Entity2]
  - Foreign key: [Entity2].[entity1_id]

- **[Entity3]** to **[Entity4]**: [Description of relationship]
  - Example: One [Entity3] can have many [Entity4]
  - Foreign key: [Entity4].[entity3_id]

### Many-to-Many

- **[Entity1]** ↔ **[Entity2]**: [Description of relationship]
  - Junction table: [junction_table_name]
  - Attributes on relationship: [list any additional attributes]

### Self-Referential

- **[Entity]**: [Description of self-referential relationship]
  - Example: [Entity] can reference itself (e.g., parent-child)
  - Foreign key: [field] references [Entity].id

## State Transitions

### [Entity Name] Lifecycle

```mermaid
stateDiagram-v2
    [*] --> [State1]
    [State1] --> [State2]: [Event/Action]
    [State2] --> [State3]: [Event/Action]
    [State3] --> [*]
```

**State Descriptions**:
- **[State1]**: [Description]
- **[State2]**: [Description]
- **[State3]**: [Description]

**Transition Rules**:
- [State1] → [State2]: [Conditions and validations]
- [State2] → [State3]: [Conditions and validations]

## Data Validation

### Business Rules

1. **[Rule 1]**: [Description]
   - Validation: [How to validate]
   - Error message: [User-facing error]

2. **[Rule 2]**: [Description]
   - Validation: [How to validate]
   - Error message: [User-facing error]

### Data Integrity

- **Uniqueness**: [Fields that must be unique]
- **Referential Integrity**: [Foreign key constraints]
- **Cascading Rules**: [Delete/update cascade behavior]

## Performance Considerations

### Query Patterns

- **Common Query 1**: [Description and optimization]
- **Common Query 2**: [Description and optimization]
- **Reporting Queries**: [Description and optimization]

### Scaling Strategy

- **Horizontal Scaling**: [How the data model supports scaling]
- **Partitioning**: [Any partitioning strategy]
- **Caching**: [What data should be cached]

## Security Considerations

### Data Classification

- **Public**: [Fields that are publicly accessible]
- **Internal**: [Fields accessible to authenticated users]
- **Sensitive**: [Fields requiring special protection]
- **PII**: [Personally Identifiable Information]

### Encryption

- **At Rest**: [What data is encrypted]
- **In Transit**: [Encryption for data transmission]
- **Field-Level**: [Specific field encryption if needed]

## Migration Strategy

### Versioning

- **Current Version**: [Version number]
- **Previous Versions**: [List and describe]
- **Breaking Changes**: [List any breaking changes from previous version]

### Rollback Plan

- **Can Rollback**: [Yes/No]
- **Rollback Procedure**: [How to rollback if needed]
- **Data Migration**: [How to handle data during rollback]
