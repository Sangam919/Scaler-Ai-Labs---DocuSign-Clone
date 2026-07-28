# 📁 Evidence Index

This directory contains the multimedia evidence supporting the bug reports and visual comparisons for the DocuSign Clone QA Audit.

---

## 📂 Directory Structure

*   `Screenshots/` - PNG/JPEG files showing static visual bugs and comparisons.
*   `Videos/` - WebM/MP4 files showing complex interactive bugs (e.g., crashes, animations).
*   `Comparison/` - Side-by-side visual comparisons between DocuSign and the Clone.

---

## 🏷️ Naming Convention

All files strictly follow this naming convention for easy cross-referencing:

`[ID-Type]_[Module]_[Short-Description].[ext]`

**Examples:**
*   `BUG-001_Auth_Login_Button_Unresponsive.png`
*   `BUG-005_DocUpload_Crash_25MB.webm`
*   `CMP-001_Dash_Widget_Mismatch.png`

---

## 📋 File Catalog

*(Note: These files are referenced in the Bug Tracker and Comparison Matrix)*

### Screenshots
*   `BUG-004_Dash_Wrong_Counts.png` - Shows the dashboard incorrectly counting drafts.
*   `BUG-012_Env_Order_Ignored.png` - Shows both recipients receiving emails simultaneously.
*   `CMP-001_Auth_Login_Screen.png` - Side-by-side comparison of the login screen.

### Videos
*   `BUG-001_Auth_Login_Button.webm` - Video demonstrating the need to click the login button twice.
*   `BUG-005_DocUpload_Crash.webm` - Video of the browser crashing when uploading a 30MB file.

---
> **Tip for Reviewers:** When viewing a bug in the `Bug-Tracker.md`, you can click the evidence link to jump directly to the relevant file in this directory.
