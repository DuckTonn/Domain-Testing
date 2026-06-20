# Domain Testing & BVA Report: [FR-XX] [Feature Name]

> **Student:** [Name]  
> **Feature:** [FR-XX] — [Feature Name]  
> **Pool:** [A/B/C/D]  
> **Date:** [YYYY-MM-DD]  
> **AI Tools Used:** [List tools]

---

## 1. Feature Understanding

### Feature: [FR-XX] [Feature Name]

**Description:**  
[Brief description of what the feature does]

### Input Variables

| # | Variable | Type | Required | Constraints (from Spec) |
|---|----------|------|----------|------------------------|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

### Business Rules

- **BR-1:** [Rule description]
- **BR-2:** [Rule description]
- **BR-3:** [Rule description]

### Expected Behaviors

- **On Success:** [What happens when all inputs are valid]
- **On Failure:** [What happens when validation fails]

### UI Requirements (from FR-21, FR-22, FR-23, FR-24)

- [ ] Required fields marked with `*`
- [ ] Email field uses `type="email"`
- [ ] Password field uses `type="password"`
- [ ] Error messages appear **above** submit button
- [ ] Action buttons use correct colors (blue for positive, red for dangerous)
- [ ] Page has exactly one `<h1>` tag
- [ ] Currency formatted as `₫` with thousands separator

---

## 2. Source Code Analysis

### API Endpoints

| Endpoint | Method | Auth Required? (Spec) | Auth Required? (Code) | Match? |
|----------|--------|----------------------|----------------------|--------|
| | | | | |

### Frontend Validation (Web)

| Variable | Validation in Code | Matches Spec? | Details |
|----------|-------------------|---------------|---------|
| | | | |

### Frontend Validation (Mobile)

| Variable | Validation in Code | Matches Spec? | Details |
|----------|-------------------|---------------|---------|
| | | | |

### Backend Validation

| Variable | Validation in Code | Matches Spec? | Details |
|----------|-------------------|---------------|---------|
| | | | |

### Database Schema

| Column | Type | Default | Constraint |
|--------|------|---------|------------|
| | | | |

### Discrepancies Found

| # | Spec Says | Code Does | Severity | File:Line |
|---|-----------|-----------|----------|-----------|
| 1 | | | | |

---

## 3. Domain Testing

### Variable 1: [Variable Name]

**Domain:** [Description of all possible values]

| Partition ID | Partition Description | Type | Representative Value | Expected Result |
|---|---|---|---|---|
| P1.1 | | Valid | | |
| P1.2 | | Valid | | |
| P1.3 | | Invalid | | |
| P1.4 | | Invalid | | |

### Variable 2: [Variable Name]

**Domain:** [Description]

| Partition ID | Partition Description | Type | Representative Value | Expected Result |
|---|---|---|---|---|
| P2.1 | | Valid | | |
| P2.2 | | Invalid | | |

<!-- Repeat for each variable -->

---

## 4. Boundary Value Analysis

### Variable 1: [Variable Name]

**Boundary:** [e.g., "Length must be ≥ 8 characters"]

| BVA Point | Test Value | Measure | Expected | Rationale |
|---|---|---|---|---|
| min - 1 | | | ❌ Invalid | Below minimum |
| min | | | ✅ Valid | At minimum boundary |
| min + 1 | | | ✅ Valid | Just above minimum |
| nom | | | ✅ Valid | Nominal/typical value |
| max - 1 | | | ✅ Valid | Just below maximum |
| max | | | ✅ Valid | At maximum boundary |
| max + 1 | | | ❌ Invalid | Above maximum |

### Variable 2: [Variable Name]

**Boundary:** [description]

| BVA Point | Test Value | Measure | Expected | Rationale |
|---|---|---|---|---|
| min - 1 | | | | |
| min | | | | |
| min + 1 | | | | |

<!-- Repeat for each variable with measurable boundaries -->

---

## 5. Test Cases

### Domain Testing Test Cases

| TC-ID | Description | Inputs | Preconditions | Steps | Expected Result | Priority | Result |
|---|---|---|---|---|---|---|---|
| DT-01 | | | | | | High | ⬜ |
| DT-02 | | | | | | Med | ⬜ |
| DT-03 | | | | | | Low | ⬜ |

### BVA Test Cases

| TC-ID | Description | Inputs | Preconditions | Steps | Expected Result | Priority | Result |
|---|---|---|---|---|---|---|---|
| BVA-01 | | | | | | High | ⬜ |
| BVA-02 | | | | | | Med | ⬜ |

### Result Legend
- ✅ Passed
- ❌ Failed (Bug found)
- ⬜ Not yet executed

---

## 6. Bug Report

### BUG-01: [Short Title]

| Field | Value |
|---|---|
| **Feature** | FR-XX |
| **Severity** | 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low |
| **Type** | Functional / Security / UI / Performance |
| **Location** | `file.js:line` |
| **Specification** | [What the spec says] |
| **Actual Behavior** | [What actually happens] |
| **Steps to Reproduce** | 1. ... 2. ... 3. ... |
| **Evidence** | [Screenshot reference or code snippet] |
| **GitHub Issue** | [Link to GitHub Issue] |

**Problematic Code:**
```javascript
// Paste the relevant code snippet here
```

**Expected Code (Fix Suggestion):**
```javascript
// Paste the corrected code here
```

---

<!-- Repeat BUG-XX for each bug -->

---

## 7. Test Summary

### Statistics

| Metric | Count |
|---|---|
| **Total Test Cases Designed** | |
| Domain Testing Test Cases | |
| BVA Test Cases | |
| **Test Cases Executed** | |
| Passed | |
| Failed | |
| Not Yet Executed | |
| **Total Bugs Found** | |
| 🔴 Critical | |
| 🟠 High | |
| 🟡 Medium | |
| 🟢 Low | |

### Coverage Summary

| Input Variable | Domain Partitions Tested | BVA Points Tested |
|---|---|---|
| | /total | /total |

---

## 8. AI Gap Analysis

### What AI Got Right
- [List areas where AI was accurate]

### What AI Missed
| # | Missed Item | Reason AI Missed It | How You Caught It |
|---|------------|--------------------|--------------------|
| 1 | | | |

### Lessons Learned
[Brief paragraph about working with AI on this feature]

---

*Report generated using the Domain Testing & BVA Agent Skill.*  
*Date: [YYYY-MM-DD]*
