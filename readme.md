# Node.js Express Health-Check & Git Workflow Demo

A lightweight Node.js (Express) REST API built to demonstrate a structured Git branching model, Pull Request (PR) merging workflow, and Semantic Versioning (`SemVer`) release tagging.

---

## Table of Contents
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation & Local Setup](#installation--local-setup)
- [API Endpoints](#api-endpoints)
- [Git Branching & Merging Workflow](#git-branching--merging-workflow)
- [Versioning & Release Tagging](#versioning--release-tagging)
- [Project Structure](#project-structure)

---


Branch Overview

• main: 
Production-ready code. Direct pushes are restricted; updates arrive strictly via Pull Requests from dev. Every merge into main corresponds to a versioned release tag.
• dev: 
Integration and staging branch. Features are merged here first for testing and verification before promotion to main.
• feature/*: 
Short-lived branches created from dev for individual features or bug fixes (e.g., feature/initial-setup).
---

Merge feature/* → dev (Pull Request #1)

1. Navigate to the repository on GitHub and open a Pull Request.
2. Set Base: dev ← Compare: feature/initial-setup.
3. Verify that .gitignore excludes node_modules/ and .env files.
4. Review changes, approve, and click Merge pull request (Delete the feature/initial-setup branch afterward to keep the repository clean).
---


 Promote dev → main (Pull Request #2)

Once dev is verified and ready for release:
1. Open a second Pull Request on GitHub.
2. Set Base: main ← Compare: dev.
3. Summarize all included features in the PR description.
4. Click Merge pull request to update production.

---

Versioning & Release Tagging

This project follows Semantic Versioning (SemVer): vMAJOR.MINOR.PATCH
• MAJOR: 
Breaking API changes.
• MINOR: 
Backward-compatible new features (e.g., adding /health).
• PATCH: 
Backward-compatible bug fixes and documentation updates.
---

## Prerequisites
- **Git** (`v2.30+`)
- **Node.js** (`v18+` or `v20+`) and **npm**
- A **GitHub** account

---

