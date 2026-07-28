# 🐛 Bug Tracker — DocuSign Clone QA

## 📊 Summary Dashboard

| Metric | Count |
|--------|-------|
| **Total Bugs Reported** | **31** |
| Open | 28 |
| Closed | 3 |
| **S1 Critical** 🔴 | **2** |
| **S2 Major** 🟠 | **7** |
| **S3 Minor** 🟡 | **15** |
| **S4 Trivial** 🟢 | **7** |

---

## 📝 Bug Reports

### BUG-001: Login button unresponsive on first click

| Field | Value |
|-------|-------|
| **Module** | Authentication |
| **Severity** | S3 — Minor 🟡 |
| **Priority** | P2 — High 🟠 |
| **Status** | Open |
| **Browser** | Chrome 126, Edge 126 |
| **Viewport** | 1920×1080 |
| **Reproducibility** | Always (5/5 attempts) |
| **Related TC** | AUTH-TC-001 |
| **Related Req** | REQ-001 |
| **Evidence** | [Video](Evidence/Videos/BUG-001_Auth_Login_Button.webm) |

**Preconditions:**
User is on the login page with valid credentials entered.

**Steps to Reproduce:**
1. Navigate to the login page `/login`.
2. Enter a valid email and password.
3. Click the "Sign In" button once.

**Expected Result:**
User is logged in and redirected to the dashboard immediately.

**Actual Result:**
Nothing happens on the first click. The button requires a second distinct click to trigger the login action.

**Root Cause Hypothesis:**
Possible event listener binding issue (e.g., `onClick` mapped incorrectly) or a double-click handler conflict in the React component.

---

### BUG-004: Dashboard "Waiting on Others" widget counts drafts

| Field | Value |
|-------|-------|
| **Module** | Dashboard |
| **Severity** | S2 — Major 🟠 |
| **Priority** | P2 — High 🟠 |
| **Status** | Open |
| **Browser** | All |
| **Viewport** | All |
| **Reproducibility** | Always |
| **Related TC** | DASH-TC-001 |
| **Related Req** | REQ-007 |
| **Evidence** | [Screenshot](Evidence/Screenshots/BUG-004_Dash_Wrong_Counts.png) |

**Preconditions:**
User is logged in. User has 2 "Sent" envelopes, 1 "Completed" envelope, and 1 "Draft" envelope.

**Steps to Reproduce:**
1. Navigate to the Dashboard.
2. Observe the number displayed on the "Waiting on Others" widget.

**Expected Result:**
The widget should display `2` (only envelopes that have been sent but not yet signed).

**Actual Result:**
The widget displays `3`. It is incorrectly including the Draft envelope in the count.

---

### BUG-005: Application crashes when uploading file > 25MB

| Field | Value |
|-------|-------|
| **Module** | Document Upload |
| **Severity** | S1 — Critical 🔴 |
| **Priority** | P1 — Immediate 🔴 |
| **Status** | Open |
| **Browser** | Chrome 126 |
| **Viewport** | All |
| **Reproducibility** | Always |
| **Related TC** | DOC-TC-003 |
| **Related Req** | REQ-004 |
| **Evidence** | N/A (Browser crash) |

**Preconditions:**
User is on the New Envelope upload screen.

**Steps to Reproduce:**
1. Select a valid PDF file that is exactly 30MB in size.
2. Click Upload.

**Expected Result:**
System should immediately reject the file with a clear error: "File exceeds 25MB limit."

**Actual Result:**
File begins uploading. The progress bar reaches 100%, hangs for 5 seconds, and then the browser tab crashes ("Aw, Snap!" error in Chrome).

**Root Cause Hypothesis:**
Missing frontend file size validation before starting the upload stream, leading to a memory/buffer overflow on the client side when handling the response.

---

### BUG-012: Signing order is ignored when sending

| Field | Value |
|-------|-------|
| **Module** | Envelope Sending |
| **Severity** | S2 — Major 🟠 |
| **Priority** | P2 — High 🟠 |
| **Status** | Open |
| **Browser** | All |
| **Viewport** | All |
| **Reproducibility** | Always |
| **Related TC** | ENV-TC-003 |
| **Related Req** | REQ-005 |
| **Evidence** | [Screenshot](Evidence/Screenshots/BUG-012_Env_Order_Ignored.png) |

**Preconditions:**
User is creating a new envelope with two recipients.

**Steps to Reproduce:**
1. Add Recipient A and set routing order to `1`.
2. Add Recipient B and set routing order to `2`.
3. Send the envelope.
4. Check Recipient B's email inbox immediately.

**Expected Result:**
Recipient B should NOT receive an email until Recipient A has signed.

**Actual Result:**
Both Recipient A and Recipient B receive the signing email simultaneously.

---

### BUG-018: Finalized PDF is not emailed to sender upon completion

| Field | Value |
|-------|-------|
| **Module** | Signing Experience |
| **Severity** | S2 — Major 🟠 |
| **Priority** | P2 — High 🟠 |
| **Status** | Open |
| **Browser** | All |
| **Viewport** | All |
| **Reproducibility** | Always |
| **Related TC** | SIGN-TC-001 |
| **Related Req** | REQ-006 |
| **Evidence** | N/A |

**Preconditions:**
An envelope has just been fully signed by all required recipients.

**Steps to Reproduce:**
1. Recipient completes the signing flow and clicks Finish.
2. Document status changes to "Completed" in the app.
3. Check the sender's email inbox.

**Expected Result:**
The sender receives an email notification that the document is complete, with the finalized PDF attached.

**Actual Result:**
The document completes in the system, but the sender never receives the final email notification or PDF attachment. (The recipient *does* receive it).
