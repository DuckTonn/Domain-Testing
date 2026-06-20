# Domain Testing & BVA Skill — Examples

This document contains a worked example showing how the skill produces a complete report for a feature.

---

## Example: FR-01 Account Registration (Partial)

### Step 1 Output — Feature Understanding

#### Feature: [FR-01] Account Registration
**Description:** Users can register a new account by providing Name, Email, and Password. The system validates all inputs and creates the account.

#### Input Variables
| # | Variable | Type | Required | Constraints |
|---|----------|------|----------|-------------|
| 1 | Name | String | Yes | Not empty |
| 2 | Email | String (email) | Yes | Valid format `user@domain.com`, unique in system |
| 3 | Password | String | Yes | ≥8 chars, 1 uppercase, 1 lowercase, 1 digit, 1 special char (`@$!%*?&`) |
| 4 | Confirm Password | String | Yes | Must match Password |

#### Business Rules
- BR-1: Email must be unique — reject if already registered
- BR-2: Password must meet strength requirements
- BR-3: Confirm Password must exactly match Password
- BR-4: On success, redirect to Login page

---

### Step 3 Output — Domain Testing

#### Variable: Password

| Partition ID | Partition Description | Type | Representative Value | Expected Result |
|---|---|---|---|---|
| P3.1 | Valid strong password | Valid | `Abc123!@` | Accepted |
| P3.2 | Meets all requirements, minimum length | Valid | `Aa1!xxxx` (8 chars) | Accepted |
| P3.3 | Too short (7 chars) | Invalid | `Aa1!xxx` | Rejected: "Mật khẩu quá yếu" |
| P3.4 | Missing uppercase | Invalid | `abc123!@` | Rejected |
| P3.5 | Missing lowercase | Invalid | `ABC123!@` | Rejected |
| P3.6 | Missing digit | Invalid | `Abcdefg!` | Rejected |
| P3.7 | Missing special char | Invalid | `Abcdefg1` | Rejected |
| P3.8 | Empty string | Invalid | `""` | Rejected |
| P3.9 | Only spaces | Invalid | `"        "` (8 spaces) | Rejected |
| P3.10 | Very long password | Valid | `Aa1!` + 252 chars | Accepted (no max in spec) |

---

### Step 4 Output — BVA for Password Length

**Boundary:** Length ≥ 8 characters (all character types present)

| BVA Point | Test Value | Length | Expected | Rationale |
|---|---|---|---|---|
| min - 1 | `Aa1!xxx` | 7 | ❌ Invalid | 1 below minimum |
| min | `Aa1!xxxx` | 8 | ✅ Valid | At minimum boundary |
| min + 1 | `Aa1!xxxxx` | 9 | ✅ Valid | Just above minimum |
| nom | `MyP@ssw0rd123` | 13 | ✅ Valid | Typical password |

> Note: No maximum length is specified in the SRS, so we only test the lower boundary.

---

### Step 5 Output — Sample Test Cases

| TC-ID | Description | Inputs | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|
| DT-01 | Register with all valid inputs | name=`Nguyễn Văn A`, email=`newuser@test.com`, pass=`Strong1!`, confirm=`Strong1!` | Email not in DB | 1. Go to /register 2. Fill form 3. Click Đăng Ký | Redirect to /login | High |
| DT-02 | Register with duplicate email | name=`Test`, email=`test@eshop.com`, pass=`Strong1!`, confirm=`Strong1!` | Email exists in DB | 1. Go to /register 2. Fill form 3. Click Đăng Ký | Error: email exists | High |
| DT-03 | Register with weak password (no special char) | name=`Test`, email=`new@test.com`, pass=`Abcdefg1`, confirm=`Abcdefg1` | — | 1. Go to /register 2. Fill form 3. Click Đăng Ký | Error: password too weak | High |
| BVA-01 | Password exactly 7 chars | name=`Test`, email=`new@test.com`, pass=`Aa1!xxx`, confirm=`Aa1!xxx` | — | 1. Go to /register 2. Fill form 3. Click Đăng Ký | Error: password too weak | High |
| BVA-02 | Password exactly 8 chars | name=`Test`, email=`new@test.com`, pass=`Aa1!xxxx`, confirm=`Aa1!xxxx` | — | 1. Go to /register 2. Fill form 3. Click Đăng Ký | Success, redirect to /login | High |

---

### Step 6 Output — Sample Bug Report

#### BUG-01: Password Regex Requires Space Instead of Special Character

| Field | Value |
|---|---|
| **Feature** | FR-01 |
| **Severity** | 🔴 Critical |
| **Type** | Functional |
| **Location** | `Register.jsx:15` |
| **Specification** | Password must contain at least 1 special character (`@`, `$`, `!`, `%`, `*`, `?`, `&`) |
| **Actual Behavior** | Regex requires a whitespace character (`\s`) instead of a special character. Passwords with `!@$` are REJECTED; passwords with spaces are ACCEPTED. |
| **Steps to Reproduce** | 1. Go to `/register` 2. Enter password `Abc12345!` 3. Click Đăng Ký → Error shows even though password is valid |
| **Evidence** | See code below |

**Problematic Code:**
```javascript
// Register.jsx:15
const flawedStrongPasswordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*\s)[A-Za-z\d\s]{8,}$/;
//                                                                    ^^^ should be special chars, not \s
```

**Expected Code:**
```javascript
const strongPasswordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
```

---

This example demonstrates the level of detail expected in each section of the report.
