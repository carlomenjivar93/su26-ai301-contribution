# Contribution 1: Improve error message when creating tables or adding columns using row type without field names in Delta

**Contribution Number:** 1
**Student:** Jean Carlo Menjivar
**Issue:** https://github.com/trinodb/trino/issues/17549
**Status:** Phase I In Progress

---

## Why I Chose This Issue

I chose this issue because it is labeled as a good first issue and focuses on improving an error message in Trino’s Delta Lake connector. Since I am new to open source contribution, I wanted an issue that is specific enough to understand but still gives me a chance to learn how a large real-world Java project handles errors, validation, and connector behavior.

This issue also matches my learning goals because I want to get better at reading unfamiliar codebases, understanding bug reports, and making small but meaningful improvements. Improving error messages is important because clear errors help users understand what went wrong and how to fix their SQL instead of seeing confusing internal Java exceptions.

---

## Understanding the Issue

### Problem Description

The issue happens when a user creates a Delta Lake table or adds a column using a `row` type without field names. Instead of showing a clear user-friendly error message, Trino currently throws an internal Java `NullPointerException` saying `null value in entry: name=null`. This makes the problem harder to understand because the user sees an implementation error instead of an explanation that row fields need valid names.

### Expected Behavior

Trino should reject the query with a clear error message that explains the real problem. The message should tell the user that unnamed fields in a row type are not valid for this Delta Lake operation.

Possible expected message:

```text
ROW type fields must have names when used in Delta Lake table columns
```

### Current Behavior

The current behavior is that Trino throws a confusing `NullPointerException` when running a query like:

```sql
create table test as select row(123) as c1;
```

The issue also shows a similar problem when adding a column with:

```sql
alter table test add column c3 row(int);
```

In both cases, the error comes from the Delta Lake connector code while it is trying to serialize the schema. The GitHub issue shows the exception happening in `DeltaLakeSchemaSupport.serializeStructField` and related schema serialization methods.

### Affected Components

The affected area appears to be the Delta Lake connector, especially the code responsible for converting or serializing Trino row/struct types into Delta Lake schema information.

Likely affected files or areas:

* Delta Lake connector
* `DeltaLakeSchemaSupport`
* Schema serialization logic
* Tests for creating Delta Lake tables or adding Delta Lake columns
* Error handling for row types without field names

---

## Reproduction Process

### Environment Setup

To be completed in Phase II.

For Phase I, I have selected the issue, reviewed the bug report, and started identifying the likely affected component in the Trino codebase.

### Steps to Reproduce

Based on the GitHub issue, the reproduction steps are:

1. Use Trino with the Delta Lake connector.
2. Run:

```sql
create table test as select row(123) as c1;
```

3. Observe that Trino returns a confusing `NullPointerException` instead of a clear validation error.

A second reproduction case from the issue is:

```sql
alter table test add column c3 row(int);
```

### Reproduction Evidence

* **Commit showing reproduction:** To be completed in Phase II.
* **Screenshots/logs:** To be completed in Phase II.
* **My findings:** The issue appears to happen because the row type contains a field without a name, and the Delta Lake schema serialization code eventually tries to use that missing name when building schema metadata.

---

## Solution Approach

### Analysis

My current understanding is that the root cause is missing validation for unnamed row fields before the Delta Lake connector attempts to serialize the row type into a Delta Lake schema. When a row field has no name, the serializer eventually reaches code that expects a non-null field name, which leads to a `NullPointerException`.

### Proposed Solution

The high-level solution is to add validation before or during Delta Lake schema serialization so that unnamed row fields are rejected with a clear Trino error message. Instead of allowing the code to reach a low-level `NullPointerException`, the connector should detect the invalid row type and throw a user-facing exception.

### Implementation Plan

Using UMPIRE framework adapted:

**Understand:**
The issue is asking for a better error message when users create tables or add columns with row types that do not have field names in the Delta Lake connector.

**Match:**
In Phase II, I will search the Trino codebase for similar validation patterns where connectors reject unsupported or invalid column types with clear error messages.

**Plan:**

1. Locate the Delta Lake schema serialization code mentioned in the issue.
2. Find where row/struct fields are serialized.
3. Add validation that checks whether each row field has a valid name.
4. Throw a clear Trino exception if a field name is missing.
5. Add or update tests for creating a table with `row(123)` and adding a column with `row(int)`.
6. Run the relevant tests.

**Implement:**
To be completed in Phase III.

**Review:**

Before submitting a PR, I will check:

* The change is small and focused.
* The error message is clear.
* The code follows Trino’s existing style.
* Tests are included or updated.
* The PR references the GitHub issue.

**Evaluate:**

I will verify the fix by confirming that the same SQL no longer produces a `NullPointerException` and instead returns a clear error message.

---

## Testing Strategy

### Unit Tests

* [ ] Test creating a Delta Lake table using a row type without field names.
* [ ] Test adding a Delta Lake column using a row type without field names.
* [ ] Test that valid row types with field names still work.

### Integration Tests

* [ ] Verify the error message through the Delta Lake connector test suite.
* [ ] Verify that schema serialization still works for valid Delta Lake table definitions.

### Manual Testing

To be completed in a later phase after local setup is complete.

---

## Implementation Notes

### Week 1 Progress

I selected Trino issue #17549 for my first open source contribution. I reviewed the issue description, identified that it is related to the Delta Lake connector, and wrote my initial understanding of the problem and possible solution approach.

### Week 2 Progress

To be completed later.

### Code Changes

* **Files modified:** To be completed later.
* **Key commits:** To be completed later.
* **Approach decisions:** To be completed later.

---

## Pull Request

**PR Link:** To be completed when submitted.

**PR Description:** To be drafted after implementation.

**Maintainer Feedback:**

* To be completed after receiving feedback.

**Status:** Not submitted yet.

---

## Learnings & Reflections

### Technical Skills Gained

So far, I have learned how to read an open source issue, identify the affected project component, and start translating a bug report into a possible implementation plan.

### Challenges Overcome

The main challenge so far is understanding how to approach a large unfamiliar codebase. I am handling this by focusing on the specific files and stack trace mentioned in the issue instead of trying to understand the entire project at once.

### What I'd Do Differently Next Time

To be completed after finishing the contribution.

---

## Resources Used

* GitHub issue: https://github.com/trinodb/trino/issues/17549
* Trino repository: https://github.com/trinodb/trino
* CodePath open source contribution course materials
