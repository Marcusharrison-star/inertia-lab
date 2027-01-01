# Security Log

This file keeps a chronological, append-only record of security checks, issues found, and fixes made in this project folder.

---

## Entry 1 — 2026-12-23 20:32 (+05:30)

- **Development agent responsible:** Antigravity (Senior Application Developer & Security Engineer)
- **Scope:** Troubleshooting and fixing [inertiaLab.html](inertiaLab.html) within the assigned project folder.
- **Security vulnerabilities discovered:**
  1. **HTML/Script Injection (DOM XSS) in the Student Submission Report:** Student Name and Roll No./ID fields (including values stored in browser `localStorage`) were inserted directly into the report modal using `innerHTML` without escaping special characters like `<` or `>`.
  2. **Unhandled Browser Storage Errors:** Reading and writing `localStorage` on startup (`loadStudentInfo` and `saveStudentInfo`) had no error handling, allowing strict browser storage restrictions to crash page initialization.
- **Security improvements implemented:**
  1. Added `escapeHtml()` and escaped student name, student ID, problem titles, user answers, and date strings before rendering the Student Submission Report modal.
  2. Added `safeStorageGet()` and `safeStorageSet()` with `try/catch` guards so blocked browser storage degrades gracefully without breaking the labs or assignments.
  3. Confirmed zero external `http://` or `https://` dependencies, keeping the page completely offline.
- **Additional permissions requested:** Confirmed the authorized workspace directory before inspecting files, and waited for user approval before modifying `inertiaLab.html`.
- **Exceptions approved by the product owner:** None.
- **Suspicious operations prevented:** Maintained strict workspace boundaries; no files outside the assigned project folder or unrelated folders were accessed, and no system-level tools or packages were installed.
- **Security tests performed:**
  - Verified zero unescaped student fields interpolated into `.innerHTML` (`UnsafeStudentInterp = 0`).
  - Verified zero external network URLs (`ExtUrls = 0`).
  - Verified balanced HTML tags, zero duplicate or missing element IDs, zero missing handler functions, and balanced JavaScript syntax (`JsError=''`, `RemainingStack=0`).
  - **Verification limitation:** Live browser rendering, interactive dragging, clipboard copying, and print preview could not be executed automatically from the terminal because `node`, `python`, `msedge`, and `chrome` were not available in the shell environment.
- **Unresolved security concerns:** None identified in `inertiaLab.html`.
- **Recommended corrective actions:** Open `inertiaLab.html` in your web browser and test:
  1. Entering characters like `<script>test</script>` in Student Name and opening the Submission Report to verify it appears as plain text.
  2. Using **Print / Save PDF** inside the Submission Report modal.
  3. Dragging the **L-Shape** and **Rotatable Rect** in the Product of Inertia Lab.

---

## Entry 2 — 2027-01-01 16:19 (+05:30)

- **Development agent responsible:** Antigravity (Senior Application Developer & Security Engineer)
- **Scope:** Creating the public GitHub repository `Marcusharrison-star/inertia-lab` with an MIT license and pushing [inertiaLab.html](inertiaLab.html) and [SECURITY_LOG.md](SECURITY_LOG.md).
- **Security improvements & pre-push checks implemented:**
  1. Scanned `inertiaLab.html` for hardcoded credentials, API tokens, external URLs, and local filesystem paths before public upload (none found).
  2. Reviewed Entry 1 of `SECURITY_LOG.md` prior to public release and redacted local Windows directory paths (converting the Entry 1 file link to the relative link `inertiaLab.html`) so internal workstation paths are not published on GitHub.
  3. Scoped the upload strictly to `inertiaLab.html`, `SECURITY_LOG.md`, and the GitHub-generated MIT `LICENSE`, ensuring no neighboring projects or unrelated files were accessed or uploaded.
- **Additional permissions requested:** Presented the full Section 14 approval details for creating a public GitHub repository and pushing files externally.
- **Exceptions approved by the product owner:** Product owner installed and signed in to the GitHub plugin (`Marcusharrison-star`) and explicitly approved creating the public `inertia-lab` repository with an MIT license and pushing both `inertiaLab.html` and `SECURITY_LOG.md`.
- **Suspicious operations prevented:** Avoided running `git add .` in the parent workspace directory so unrelated projects could not be staged or leaked.
- **Security tests performed:** Verified pre-push secret/path scan on `inertiaLab.html` (`Hits=TOKEN` from CSS comment only; zero paths, credentials, or external URLs) and verified clean `gh` CLI authentication prior to upload.
- **Unresolved security concerns:** None.
- **Recommended corrective actions:** Review the published files on GitHub (`LICENSE`, `inertiaLab.html`, `SECURITY_LOG.md`) and confirm visibility and license metadata match your intent.
