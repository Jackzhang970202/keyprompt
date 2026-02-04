# Demo Data: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`
**Date**: [DATE]
**Related Documents**:
- Requirements: [link to requirement/01-functional.md]
- Data Model: [link to design/02-data-model.md]

## Overview

This document provides sample and test data for [FEATURE NAME], covering various scenarios, edge cases, and performance testing.

## Test Data Scenarios

### Scenario 1: [Scenario Name]

**Description**: [What this scenario tests]

**Purpose**: [Why this data is needed]

**Data**:

```json
[
  {
    "id": "001",
    "field1": "value1",
    "field2": "value2",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  },
  {
    "id": "002",
    "field1": "value3",
    "field2": "value4",
    "created_at": "2024-01-02T00:00:00Z",
    "updated_at": "2024-01-02T00:00:00Z"
  }
]
```

**Expected Behavior**:
- [Expected result 1]
- [Expected result 2]

### Scenario 2: [Scenario Name]

**Description**: [What this scenario tests]

**Purpose**: [Why this data is needed]

**Data**:

```json
[
  {
    "id": "003",
    "field1": "value5",
    "field2": "value6",
    "created_at": "2024-01-03T00:00:00Z",
    "updated_at": "2024-01-03T00:00:00Z"
  }
]
```

**Expected Behavior**:
- [Expected result 1]

## Edge Cases

### Edge Case 1: [Case Name]

**Description**: [What edge case this covers]

**Data**:

```json
{
  "id": "edge-001",
  "field1": null,
  "field2": "",
  "field3": "MAXIMUM_VALUE",
  "field4": "SPECIAL_CHARACTERS_@#$%"
}
```

**Expected Behavior**:
- [How system should handle this]
- [Validation that should occur]
- [Error messages (if any)]

### Edge Case 2: [Case Name]

**Description**: [What edge case this covers]

**Data**:

```json
{
  "id": "edge-002",
  "array_field": ["item1", "item2", "item3", "item4", "item5"],
  "nested_object": {
    "level1": {
      "level2": {
        "level3": "deeply nested value"
      }
    }
  }
}
```

**Expected Behavior**:
- [How system should handle this]

## Performance Test Data

### Large Dataset

**Description**: [Dataset size and purpose]

**Data Count**: [Number of records]

**Sample**:

```json
{
  "count": 10000,
  "sample": [
    {
      "id": "perf-0001",
      "field1": "value1",
      "field2": 12345,
      "created_at": "2024-01-01T00:00:00Z"
    },
    {
      "id": "perf-0002",
      "field1": "value2",
      "field2": 67890,
      "created_at": "2024-01-02T00:00:00Z"
    }
  ]
}
```

**Performance Targets**:
- **Load time**: [Target]
- **Query response**: [Target]
- **Memory usage**: [Target]

### Concurrent Users

**Description**: [Simulated concurrent user load]

**Configuration**:
- **Number of users**: [Count]
- **Requests per user**: [Count]
- **Duration**: [Time]

**Sample User Data**:

```json
[
  {
    "user_id": "user-001",
    "actions": [
      {"action": "view", "resource": "resource-001", "timestamp": "2024-01-01T00:00:00Z"},
      {"action": "edit", "resource": "resource-002", "timestamp": "2024-01-01T00:01:00Z"}
    ]
  }
]
```

## User Journey Data

### Journey 1: [Journey Name]

**User Profile**:
```json
{
  "user_id": "journey-user-001",
  "name": "Test User",
  "email": "test@example.com",
  "role": "admin"
}
```

**Actions**:
1. **[Action 1]**: [Timestamp] - [Details]
2. **[Action 2]**: [Timestamp] - [Details]
3. **[Action 3]**: [Timestamp] - [Details]

**Data Changes**:
- **Before**: [State before journey]
- **After**: [State after journey]

### Journey 2: [Journey Name]

**User Profile**:
```json
{
  "user_id": "journey-user-002",
  "name": "Another User",
  "email": "another@example.com",
  "role": "user"
}
```

**Actions**:
1. **[Action 1]**: [Timestamp] - [Details]

**Data Changes**:
- **Before**: [State before journey]
- **After**: [State after journey]

## Internationalization Test Data

### Character Sets

**Latin**:
```json
{"text": "Hello World"}
```

**Cyrillic**:
```json
{"text": "Привет мир"}
```

**Chinese**:
```json
{"text": "你好世界"}
```

**Arabic**:
```json
{"text": "مرحبا بالعالم"}
```

**Emoji**:
```json
{"text": "Hello 👋 World 🌍"}
```

### Number & Date Formats

**Numbers**:
```json
[
  {"locale": "en-US", "number": 1234567.89, "formatted": "1,234,567.89"},
  {"locale": "de-DE", "number": 1234567.89, "formatted": "1.234.567,89"},
  {"locale": "ja-JP", "number": 1234567.89, "formatted": "1,234,567.89"}
]
```

**Dates**:
```json
[
  {"locale": "en-US", "date": "2024-01-15", "formatted": "January 15, 2024"},
  {"locale": "en-GB", "date": "2024-01-15", "formatted": "15 January 2024"},
  {"locale": "ja-JP", "date": "2024-01-15", "formatted": "2024年1月15日"}
]
```

## Security Test Data

### SQL Injection Attempts

```json
[
  {"input": "'; DROP TABLE users; --"},
  {"input": "1' OR '1'='1"},
  {"input": "admin'--"},
  {"input": "' UNION SELECT * FROM users--"}
]
```

**Expected Behavior**: [All should be sanitized/rejected]

### XSS Attempts

```json
[
  {"input": "<script>alert('XSS')</script>"},
  {"input": "<img src=x onerror=alert('XSS')>"},
  {"input": "javascript:alert('XSS')"},
  {"input": "<svg onload=alert('XSS')>"}
]
```

**Expected Behavior**: [All should be escaped/sanitized]

## Data Generation Scripts

### Generate Test Users

```sql
-- SQL script to generate test users
INSERT INTO users (id, name, email, role, created_at)
SELECT
  'user-' || generate_series(1, 100),
  'Test User ' || generate_series(1, 100),
  'user' || generate_series(1, 100) || '@example.com',
  CASE WHEN generate_series(1, 100) % 10 = 0 THEN 'admin' ELSE 'user' END,
  NOW();
```

### Generate Sample Data

```python
# Python script to generate sample data
import random
import uuid
from datetime import datetime, timedelta

def generate_sample_records(count=100):
    records = []
    for i in range(count):
        record = {
            "id": str(uuid.uuid4()),
            "name": f"Sample {i}",
            "value": random.randint(1, 1000),
            "created_at": (datetime.now() - timedelta(days=random.randint(0, 365))).isoformat()
        }
        records.append(record)
    return records
```

## Cleanup Scripts

### Remove Test Data

```sql
-- SQL cleanup script
DELETE FROM test_data
WHERE created_by = 'test-script';
```

```python
# Python cleanup script
def cleanup_test_data():
    # Connect to database
    # Delete test records
    # Verify cleanup
    pass
```

## Data Validation

### Validation Rules

| Field | Rule | Test Data | Expected Result |
|-------|------|-----------|----------------|
| [field1] | [rule] | [test value] | [pass/fail] |
| [field2] | [rule] | [test value] | [pass/fail] |
| [field3] | [rule] | [test value] | [pass/fail] |

### Automated Tests

```python
# Automated test examples
def test_edge_case_1():
    """Test that null values are handled correctly"""
    result = process_record({"field1": None})
    assert result["status"] == "error"
    assert result["message"] == "field1 cannot be null"

def test_performance():
    """Test that 1000 records can be processed in under 1 second"""
    import time
    records = generate_sample_records(1000)
    start = time.time()
    process_records(records)
    duration = time.time() - start
    assert duration < 1.0
```
