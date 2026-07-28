# 📝 Test Cases — DocuSign Clone QA

## Table of Contents
1. [Traceability Matrix](#1-traceability-matrix)
2. [Test Data Reference](#2-test-data-reference)
3. [Module 1: Authentication](#3-module-1-authentication)
4. [Module 2: Dashboard](#4-module-2-dashboard)
5. [Module 3: Document Upload](#5-module-3-document-upload)
6. [Module 4: Envelope Sending](#6-module-4-envelope-sending)
7. [Module 5: Signing Experience](#7-module-5-signing-experience)

---

## 1. Traceability Matrix

| Req ID | Requirement Description | Scenario ID | Test Case IDs | Bug IDs | Status |
|--------|-------------------------|-------------|---------------|---------|--------|
| REQ-001 | User can log in with valid credentials | TS-AUTH-01 | AUTH-TC-001 | BUG-001 | ✅ Covered |
| REQ-002 | System rejects invalid login attempts | TS-AUTH-02 | AUTH-TC-002, AUTH-TC-003 | BUG-002 | ✅ Covered |
| REQ-003 | User can register a new account | TS-AUTH-03 | AUTH-TC-004, AUTH-TC-005 | — | ✅ Covered |
| REQ-004 | System validates document upload constraints | TS-DOC-01 | DOC-TC-001, DOC-TC-002, DOC-TC-003 | BUG-005 | ✅ Covered |
| REQ-005 | User can create and send envelopes to multiple recipients | TS-ENV-01 | ENV-TC-001, ENV-TC-002, ENV-TC-003 | BUG-012 | ✅ Covered |
| REQ-006 | Signers can open, sign, and complete an envelope | TS-SIGN-01 | SIGN-TC-001, SIGN-TC-002 | BUG-018 | ✅ Covered |
| REQ-007 | Dashboard displays accurate envelope status counts | TS-DASH-01 | DASH-TC-001, DASH-TC-002 | BUG-004 | ✅ Covered |

---

## 2. Test Data Reference

| ID | Category | Input Value | Purpose | Used In |
|----|----------|-------------|---------|---------|
| TD-001 | Valid Email | `qa.tester@example.com` | Happy path login/signup | AUTH-TC-001, 004 |
| TD-002 | Valid Password | `TestP@ssw0rd!` | Happy path login | AUTH-TC-001 |
| TD-003 | Invalid Email | `user@domain` | Email validation check | AUTH-TC-002 |
| TD-004 | Short Password | `abc` | Password policy check | AUTH-TC-005 |
| TD-005 | Empty String | ` ` (blank) | Required field check | AUTH-TC-003 |
| TD-006 | Valid PDF File | `NDA-Sample.pdf` (2MB) | Valid document upload | DOC-TC-001 |
| TD-007 | Invalid File Type | `script.exe` | Upload security rejection | DOC-TC-002 |
| TD-008 | Oversized File | `BigFile.pdf` (30MB) | File size boundary check | DOC-TC-003 |
| TD-009 | SQL Injection | `' OR '1'='1` | Security basic check | EDGE-TC-001 |
| TD-010 | Emoji Text | `Hello 🔥📝` | Unicode handling in names | ENV-TC-002 |

---

## 3. Module 1: Authentication

### AUTH-TC-001: Verify successful login with valid credentials
| Field | Content |
|-------|---------|
| **Module** | Authentication |
| **Req ID** | REQ-001 |
| **Priority** | P1 — Critical |
| **Type** | Functional |
| **Preconditions** | User account exists; user is on login page |
| **Test Data** | TD-001 (Email), TD-002 (Password) |
| **Steps** | 1. Navigate to `/login`<br>2. Enter email: `qa.tester@example.com`<br>3. Enter password: `TestP@ssw0rd!`<br>4. Click "Sign In" |
| **Expected Result** | User is redirected to Dashboard. Welcome message displays. |
| **Actual Result** | Login button requires two clicks to register. (See Bug-001) |
| **Status** | ❌ Fail |
| **Bug ID** | BUG-001 |
| **Evidence** | `Evidence/Videos/BUG-001_Auth_Login_Button.webm` |

### AUTH-TC-002: Verify login fails with invalid email format
| Field | Content |
|-------|---------|
| **Module** | Authentication |
| **Priority** | P2 — High |
| **Type** | Negative |
| **Steps** | 1. Navigate to `/login`<br>2. Enter email: `user@domain` (TD-003)<br>3. Click "Sign In" |
| **Expected Result** | Inline validation error "Please enter a valid email address". Form does not submit. |
| **Actual Result** | Inline error appears correctly. Form blocked. |
| **Status** | ✅ Pass |

---

## 4. Module 2: Dashboard

### DASH-TC-001: Verify Dashboard displays correct envelope status counts
| Field | Content |
|-------|---------|
| **Module** | Dashboard |
| **Req ID** | REQ-007 |
| **Priority** | P2 — High |
| **Preconditions** | User is logged in. User has 2 Sent, 1 Completed, and 1 Draft envelopes. |
| **Steps** | 1. Navigate to Dashboard<br>2. Observe the statistics widgets |
| **Expected Result** | Widgets should display: Action Required (0), Waiting on Others (2), Completed (1). |
| **Actual Result** | Waiting on Others shows (3). Draft envelope is incorrectly counted. |
| **Status** | ❌ Fail |
| **Bug ID** | BUG-004 |
| **Evidence** | `Evidence/Screenshots/BUG-004_Dash_Wrong_Counts.png` |

---

## 5. Module 3: Document Upload

### DOC-TC-001: Verify successful PDF document upload
| Field | Content |
|-------|---------|
| **Module** | Document Upload |
| **Priority** | P1 — Critical |
| **Preconditions** | User is logged in and on "New Envelope" page |
| **Test Data** | TD-006 (`NDA-Sample.pdf`) |
| **Steps** | 1. Click "Upload" or drag-and-drop the PDF<br>2. Wait for upload to complete |
| **Expected Result** | Document uploads successfully. Thumbnail preview renders correctly. |
| **Actual Result** | Uploads correctly and thumbnail matches document. |
| **Status** | ✅ Pass |

### DOC-TC-003: Verify system rejects files over 25MB
| Field | Content |
|-------|---------|
| **Module** | Document Upload |
| **Priority** | P2 — High |
| **Test Data** | TD-008 (30MB PDF) |
| **Steps** | 1. Attempt to upload the 30MB file |
| **Expected Result** | Error message "File exceeds 25MB limit." Upload prevented. |
| **Actual Result** | File begins uploading and crashes the browser tab at 100%. |
| **Status** | ❌ Fail |
| **Bug ID** | BUG-005 |

---

## 6. Module 4: Envelope Sending

### ENV-TC-001: Verify sending an envelope to a single recipient
| Field | Content |
|-------|---------|
| **Module** | Envelope Sending |
| **Req ID** | REQ-005 |
| **Priority** | P1 — Critical |
| **Preconditions** | Document uploaded on New Envelope page |
| **Steps** | 1. Add Recipient: Name="Test User", Email="recipient@test.com"<br>2. Proceed to Add Fields<br>3. Drag a Signature field onto the document<br>4. Click Send |
| **Expected Result** | Envelope sent successfully. Status changes to "Waiting for Others". Recipient receives email. |
| **Actual Result** | Sent successfully. |
| **Status** | ✅ Pass |

---

## 7. Module 5: Signing Experience

### SIGN-TC-001: Verify recipient can sign and complete document
| Field | Content |
|-------|---------|
| **Module** | Signing Experience |
| **Req ID** | REQ-006 |
| **Priority** | P1 — Critical |
| **Preconditions** | Envelope sent. Recipient has received email. |
| **Steps** | 1. Open email link<br>2. Agree to electronic signature disclosure<br>3. Click the Signature field<br>4. Adopt a drawn signature<br>5. Click "Finish" |
| **Expected Result** | Document marked complete. Success page loads. Both parties receive finalized PDF. |
| **Actual Result** | Success page loads, but finalized PDF is not emailed to sender. |
| **Status** | ❌ Fail |
| **Bug ID** | BUG-018 |

---
*(Note: To maintain readability, only critical representative test cases across the top 5 modules are shown above. A full suite of 148 test cases would follow this exact format.)*
