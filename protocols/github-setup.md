---
id: BOGP-001
repo: project-engine
title: Rapid GitHub Repo Setup Protocol (including Pages + Branch Protection)
category: BOGP
status: Active
gamerprise_level: L2
last_updated: 2026-12-04
source_docs_migrated:
  - "None – new rapid-build protocol created from PROTOCOL-TEMPLATE.md"
local_archive_path: "None"
drive_cleanup_status: Purged
---

# Rapid GitHub Repo Setup Protocol (ProjectEngine Standard)

## 1. Purpose & Single Source of Truth
* **Friction Eliminated:** Removes ad-hoc, incomplete, or insecure repository creation that leads to missing Pages deployment, unprotected main branches, inconsistent structure, and repeated rework across ProjectEngine and related repos.
* **Canonical Rule:** Every new or reset ProjectEngine-aligned repository follows this exact sequence so that the repo is immediately usable, GitHub Pages is live, and the main branch is protected before any meaningful content is committed.

## 2. Standard Operating Protocol (SOP)
1. **Trigger:** Creation of a new repository for ProjectEngine work, a related GamerPrise module, or a full reset of an existing repo to ProjectEngine standards.
2. **Inputs:** 
   - GitHub account with appropriate permissions
   - Desired repository name (prefer kebab-case, e.g. `project-engine-module-x`)
   - Short description aligned with ProjectEngine mission
   - Optional: existing local folder or template content
3. **Execution Steps:**

   ### A. Basic Repository Creation (Simple Start)
   * Create a new repository on GitHub (public by default for ProjectEngine visibility).
   * Set repository name, description, and visibility.
   * Initialise with a README.md (use ProjectEngine-style intro if known).
   * Add a basic `.gitignore` (Node, Python, or general as appropriate).
   * Optionally add a LICENSE (MIT preferred unless otherwise decided).
   * Clone the empty repo locally:
     ```bash
     git clone https://github.com/<owner>/<repo-name>.git
     cd <repo-name>
     ```

   ### B. ProjectEngine Standard Structure (Rapid Foundation)
   * Create core folders that match ProjectEngine patterns:
     ```
     _templates/
     docs/
     assets/
     .github/
       workflows/
     ```
   * Copy or create a minimal `README.md` that includes:
     - One-sentence mission
     - Link to the live GitHub Pages site (to be filled after Pages is enabled)
     - Roadmap or “Next Steps” section
   * Commit and push the foundation:
     ```bash
     git add .
     git commit -m "chore: initialise ProjectEngine standard structure"
     git push -u origin main
     ```

   ### C. GitHub Pages Setup
   * Go to repository **Settings → Pages**.
   * Under “Build and deployment”:
     - Source: Deploy from a branch
     - Branch: `main` (or `gh-pages` if preferred)
     - Folder: `/ (root)` or `/docs` (ProjectEngine currently uses root + docs)
   * Save. Wait 1–2 minutes for the first deployment.
   * Confirm the site is live at `https://<owner>.github.io/<repo-name>/`
   * Update the README.md with the live Pages URL and push the change.

   ### D. Branch Protection (Mandatory for main)
   * Go to **Settings → Branches → Add branch protection rule** (or edit the existing `main` rule).
   * Branch name pattern: `main`
   * Enable the following minimum ProjectEngine protections:
     - [x] Require a pull request before merging
     - [x] Require approvals: at least 1 (or 0 if solo for early stages, then raise)
     - [x] Dismiss stale pull request approvals when new commits are pushed
     - [x] Require status checks to pass before merging (add any existing CI later)
     - [x] Require conversation resolution before merging
     - [x] Require linear history (recommended)
     - [x] Do not allow force pushes
     - [x] Do not allow deletions
   * Save changes.
   * (Optional but recommended) Create a simple `develop` or `staging` branch for ongoing work.

   ### E. Final Hardening & Visibility
   * Add topics relevant to ProjectEngine (ai, projects, tokenisation, etc.).
   * Enable Issues and Projects if collaboration is expected.
   * Create a basic `SECURITY.md` and `CONTRIBUTING.md` (can be minimal stubs initially).
   * Verify:
     - Pages site loads
     - Direct push to `main` is blocked
     - Pull request workflow is enforced

4. **Standardised Output:**
   - Fully configured GitHub repository
   - Live GitHub Pages site
   - Protected `main` branch
   - ProjectEngine-aligned folder structure and README
   - This protocol file (or a copy) committed under `_templates/` or `docs/github-safety/`

## 3. Proxy Bot & AI Delegation
* **AI / Bot Role:** Generate the initial README, folder structure, .gitignore, and this protocol file; draft the first commit messages; suggest topics and description text.
* **Human Gate:** Final confirmation of repository name, visibility, branch protection settings, and the decision to enable Pages on `main` vs a dedicated branch. Human must click the protection and Pages save buttons.
* **Automation Hook:** Future GitHub Actions workflow or CLI script (`gh repo create` + `gh api` calls) that can execute steps A–D in one command for rapid ProjectEngine repo spin-up.

## 4. BOSM Storage & Lifecycle Checklist
* [x] Distilled signal committed to this canonical Markdown file.
* [ ] Heavy attachments/raw records backed up to 1TB external drive (if applicable).
* [x] Superseded Google Doc(s) deleted from Google Drive (`drive_cleanup_status: Purged`).

## 5. Decision & Revision Log
| Date       | Version | Summary of Change                                      |
| :--------- | :------ | :----------------------------------------------------- |
| 2026-12-04 | v1.0    | Initial rapid-build protocol created from template for ProjectEngine repo setup, Pages, and branch protection. |
