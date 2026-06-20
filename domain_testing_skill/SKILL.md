---
name: domain-testing-and-bva
description: >
  Applies Domain Testing and Boundary Value Analysis (BVA) techniques to any feature of a web/mobile application.
  Given a feature specification and the source code, this skill will:
  (1) Identify all input variables and their domains,
  (2) Partition each domain into equivalence classes,
  (3) Identify boundary values,
  (4) Generate comprehensive test cases,
  (5) Analyze source code for bugs,
  (6) Produce a structured Markdown report.
  Designed for the EShop SUT but reusable on any similar system.
---

# Domain Testing & Boundary Value Analysis Skill

## Overview

This skill automates the **Domain Testing** and **Boundary Value Analysis (BVA)** techniques as taught in Software Testing courses. It guides the AI agent through every step of the methodology — not as a black box, but as a disciplined, step-by-step assistant.

## When to Use

Use this skill when you need to:
- Design test cases for a feature using Domain Testing
- Design test cases using Boundary Value Analysis
- Analyze source code to find bugs that violate the specification
- Generate a structured test report in Markdown

## Prerequisites

Before invoking this skill, ensure you have:
1. **Feature Specification** — The formal requirements document (e.g., `README.md` of eshop-sut)
2. **Source Code Access** — Backend and frontend code for the feature under test
3. **Feature ID** — The specific feature to test (e.g., `FR-01`, `FR-07`)

## Workflow

Execute the following steps **in order**. Do NOT skip any step.

---

### STEP 1: Understand the Feature Specification

1. Read the feature specification from the SRS/README document.
2. Extract the following information:
   - **Feature Name** and **Feature ID**
   - **Description** — What the feature does
   - **Input Variables** — All fields/parameters the user provides
   - **Business Rules** — Constraints, conditions, formulas
   - **Expected Outputs** — Success/error messages, state changes
   - **UI Requirements** — Labels, colors, input types, accessibility

3. Document this in a structured format:

```markdown
## 1. Feature Understanding

### Feature: [FR-XX] [Feature Name]
**Description:** [What the feature does]

### Input Variables
| # | Variable | Type | Required | Constraints |
|---|----------|------|----------|-------------|
| 1 | [name]   | [type] | [Yes/No] | [constraints from spec] |

### Business Rules
- BR-1: [rule description]
- BR-2: [rule description]

### Expected Behaviors
- On success: [what happens]
- On failure: [what happens]
```

---

### STEP 2: Analyze Source Code

1. Read the **backend** code (e.g., `server.js`) for the relevant API endpoints.
2. Read the **frontend** code (e.g., React components) for the relevant pages/forms.
3. Read the **mobile** code (e.g., `App.js`) if the feature has a mobile variant.
4. For each input variable, document:
   - How the frontend validates it (client-side)
   - How the backend validates it (server-side)
   - How it is stored in the database
5. **Identify discrepancies** between the spec and the implementation.

Document findings:

```markdown
## 2. Source Code Analysis

### API Endpoints
| Endpoint | Method | Auth Required? | Validates Input? |
|----------|--------|---------------|-----------------|
| [path]   | [verb] | [Yes/No]      | [details]       |

### Frontend Validation
| Variable | Validation Rule in Code | Matches Spec? |
|----------|------------------------|---------------|
| [name]   | [regex/check]          | [Yes/No + why] |

### Backend Validation
| Variable | Validation Rule in Code | Matches Spec? |
|----------|------------------------|---------------|
| [name]   | [check or NONE]        | [Yes/No + why] |
```

---

### STEP 3: Apply Domain Testing

For each input variable identified in Step 1:

1. **Define the Domain** — The complete set of possible values.
2. **Partition into Equivalence Classes:**
   - **Valid partitions** — Values that should be accepted
   - **Invalid partitions** — Values that should be rejected
   - Each partition should have distinct expected behavior
3. **Select Representative Values** — At least one value per partition.

Document in this format:

```markdown
## 3. Domain Testing

### Variable: [Variable Name]
**Domain:** [description of all possible values]

| Partition ID | Partition Description | Type | Representative Value | Expected Result |
|---|---|---|---|---|
| P1 | [description] | Valid | [value] | [expected] |
| P2 | [description] | Valid | [value] | [expected] |
| P3 | [description] | Invalid | [value] | [expected error] |
| P4 | [description] | Invalid | [value] | [expected error] |
```

#### Guidelines for Partitioning:
- **Strings**: empty, whitespace-only, valid short, valid long, too long, special characters, unicode, HTML/script injection
- **Numbers**: negative, zero, positive small, positive normal, very large, non-numeric string, decimal vs integer
- **Emails**: missing @, missing domain, missing TLD, valid format, duplicate existing
- **Passwords**: too short, missing uppercase, missing lowercase, missing digit, missing special char, valid minimum, valid strong
- **Enums/Selections**: valid option, invalid option, null/undefined
- **Tokens/Auth**: no token, invalid token, expired token, valid user token, valid admin token

---

### STEP 4: Apply Boundary Value Analysis (BVA)

For each input variable that has **measurable boundaries** (length, range, count):

1. **Identify Boundaries** — min, max, or threshold values from the spec.
2. **Generate BVA Test Points:**
   - `min - 1` (just below minimum — invalid)
   - `min` (minimum — valid boundary)
   - `min + 1` (just above minimum — valid)
   - `nom` (nominal/typical value — valid)
   - `max - 1` (just below maximum — valid)
   - `max` (maximum — valid boundary)
   - `max + 1` (just above maximum — invalid)

Document in this format:

```markdown
## 4. Boundary Value Analysis

### Variable: [Variable Name]
**Boundary:** [description, e.g., "Length must be 8–255 characters"]

| BVA Point | Value | Length/Count | Expected | Rationale |
|---|---|---|---|---|
| min - 1 | [value] | [n] | ❌ Invalid | Below minimum |
| min     | [value] | [n] | ✅ Valid   | At minimum boundary |
| min + 1 | [value] | [n] | ✅ Valid   | Just above minimum |
| nom     | [value] | [n] | ✅ Valid   | Typical value |
| max - 1 | [value] | [n] | ✅ Valid   | Just below maximum |
| max     | [value] | [n] | ✅ Valid   | At maximum boundary |
| max + 1 | [value] | [n] | ❌ Invalid | Above maximum |
```

#### Special BVA Cases:
- **State machines**: Test all valid transitions and all invalid transitions
- **Access control**: Test each permission level (anonymous, user, admin)
- **Boolean conditions**: Test at the exact boundary of `true`/`false`
- **Date/Time**: Test at expiry boundary (1 second before, at, 1 second after)

---

### STEP 5: Generate Combined Test Cases

Combine the Domain Testing and BVA results into a unified test case table. For **multi-variable** features, use **combinatorial testing** (at minimum: one variable at a time with others at valid nominal values).

```markdown
## 5. Test Cases

| TC-ID | Description | Input Values | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|
| TC-01 | [short description] | [var1=val1, var2=val2, ...] | [login state, data state] | [1. Do X, 2. Do Y] | [expected outcome] | High/Med/Low |
```

#### Test Case Prioritization:
- **High**: Tests that verify critical business rules, security, data integrity
- **Medium**: Tests for boundary values and edge cases
- **Low**: Tests for UI/cosmetic requirements

---

### STEP 6: Bug Analysis

Compare the specification (Step 1) against the implementation (Step 2). For each discrepancy:

```markdown
## 6. Bug Report

### BUG-[XX]: [Short Title]
| Field | Value |
|---|---|
| **Feature** | [FR-XX] |
| **Severity** | 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low |
| **Type** | Functional / Security / UI / Performance |
| **Location** | `[file:line]` |
| **Specification** | [What the spec says] |
| **Actual Behavior** | [What the code actually does] |
| **Steps to Reproduce** | 1. [step] 2. [step] |
| **Evidence** | [code snippet or screenshot reference] |

**Code snippet:**
```[language]
// The problematic code
```
```

#### Severity Guidelines:
- 🔴 **Critical**: Security vulnerabilities (auth bypass, SQL injection, XSS, privilege escalation, plaintext passwords)
- 🟠 **High**: Core functionality broken (feature doesn't work as specified)
- 🟡 **Medium**: Partial functionality issues (wrong labels, missing validation)
- 🟢 **Low**: Cosmetic/minor issues (wrong color, missing icon)

---

### STEP 7: Generate Final Report

Assemble the final Markdown report using the template in `templates/report_template.md`.

The report must include:
1. Feature Understanding (Step 1)
2. Source Code Analysis (Step 2)
3. Domain Testing Tables (Step 3)
4. BVA Tables (Step 4)
5. Combined Test Cases (Step 5)
6. Bug Reports (Step 6)
7. Test Summary Statistics

```markdown
## 7. Test Summary

| Metric | Count |
|---|---|
| Total Test Cases Designed | [N] |
| Domain Testing Test Cases | [N] |
| BVA Test Cases | [N] |
| Bugs Found | [N] |
| Critical Bugs | [N] |
| High Bugs | [N] |
| Medium Bugs | [N] |
| Low Bugs | [N] |
```

---

## Output Format

The skill produces a single Markdown file with the following structure:

```
# Domain Testing & BVA Report: [FR-XX] [Feature Name]
## 1. Feature Understanding
## 2. Source Code Analysis
## 3. Domain Testing
## 4. Boundary Value Analysis
## 5. Test Cases
## 6. Bug Report
## 7. Test Summary
```

Save the output to: `report/FR-XX_[FeatureName]_DomainTesting.md`

---

## Example Invocation

To use this skill, provide the following information:

```
Feature ID: FR-01
Feature Name: Account Registration
Spec File: eshop-sut/README.md (Section 2, FR-01)
Backend Code: eshop-sut/backend/server.js
Frontend Code: eshop-sut/frontend-web/src/pages/Register.jsx
Mobile Code: eshop-sut/frontend-mobile/App.js (renderRegister section)
```

The skill will then execute Steps 1-7 and produce the complete report.

---

## Tips for Quality

1. **Be exhaustive** — Don't just test the "happy path". Invalid inputs are where bugs hide.
2. **Cross-reference** — Always compare frontend validation vs backend validation vs spec.
3. **Security focus** — Always test for auth bypass, injection, privilege escalation.
4. **UI compliance** — Check labels, colors, input types, required field markers, error message positions.
5. **State awareness** — Consider logged-in vs logged-out, empty vs populated data states.
