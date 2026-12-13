# GitHub Skills Portfolio

![Status](https://img.shields.io/badge/Courses_Completed-8%2F8-brightgreen?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Git_%26_GitHub_Workflows-blue?style=flat-square)
![Environment](https://img.shields.io/badge/Dev_Env-Codespaces_%26_CLI-orange?style=flat-square)

Hands-on summary of the Git, GitHub collaboration, cloud development, and repository security workflows I completed across the **First Day** and **First Week on GitHub** tracks.

## Overview

| # | Module | Core Focus | Key Artifact / Outcome |
| :- | :--- | :--- | :--- |
| **1** | **Introduction to GitHub** | GitHub Flow | Branching, commits, PRs, and merging |
| **2** | **Communicate Using Markdown** | Technical Docs | Structured formatting, task lists, code snippets |
| **3** | **GitHub Pages** | Static Publishing | Jekyll site structure, `_config.yml`, live deployment |
| **4** | **Introduction to Git** | Local Version Control | Staging, commit history, diffs, local branching |
| **5** | **Review Pull Requests** | Code Review | PR assignments, inline suggestions, feedback loops |
| **6** | **Resolve Merge Conflicts** | Conflict Resolution | Resolving diverging branch edits cleanly |
| **7** | **Code with Codespaces** | Cloud Dev Environments | Custom dev containers, extensions, lifecycle scripts |
| **8** | **Repository Management** | Governance & Security | Branch protection, `CODEOWNERS`, `SECURITY.md`, scanning |

---

## Visual Workflow & Code Highlights

### 1. GitHub Flow, Pull Requests & Conflict Resolution
Practiced the end-to-end branching, PR review, and merge conflict resolution lifecycle across local Git and GitHub.

```mermaid
gitGraph
    commit id: "Initial commit"
    branch feature-update
    checkout feature-update
    commit id: "Add feature changes"
    commit id: "Apply PR review suggestion"
    checkout main
    commit id: "Parallel update on main"
    merge feature-update id: "Resolve conflict & merge PR"
```

```diff
<<<<<<< HEAD
- Status: Draft — awaiting review
=======
+ Status: Ready — reviewed and approved via PR
>>>>>>> feature-update
```

### 2. Cloud Development with Codespaces
Configured a custom dev container with extensions and startup scripts, then tested and pushed changes directly from the browser environment.

```mermaid
flowchart LR
    A["GitHub Repository"] --> B["Launch Codespace"]
    B --> C["Load devcontainer.json<br/>(Image, Features, Extensions)"]
    C --> D["Run Setup / Post-Create Script"]
    D --> E["Edit & Test in Cloud VS Code"]
    E --> F["Stage, Commit & Push to GitHub"]
```

### 3. Static Publishing with GitHub Pages & Jekyll
Structured content directories and configured `_config.yml` to build and deploy a live static blog directly from a repository branch.

```mermaid
flowchart LR
    A["_config.yml + _posts/*.md"] --> B["Push to GitHub Branch"]
    B --> C["Jekyll Static Build"]
    C --> D["Live GitHub Pages Site"]
```

### 4. Structured Technical Communication in Markdown
Used GitHub-flavored Markdown syntax—task lists, fenced code blocks, tables, and collapsible sections—to keep documentation readable and actionable:

- [x] Organize docs with semantic headings and tables
- [x] Share reusable code snippets in PR reviews
- [x] Keep long changelogs clean with `<details>` toggles

---

## Detailed Accomplishments by Course

<details>
<summary><strong>1. Introduction to GitHub</strong> — Click to expand</summary>

- Learned about GitHub, repositories, branches, commits, and pull requests.
- Created a branch, a commit, and a pull request.
- Merged a pull request and made my first contribution.
</details>

<details>
<summary><strong>2. Communicate Using Markdown</strong> — Click to expand</summary>

- Added headings to organize content.
- Added a task list to a project plan.
- Saved a code snippet in a review for future use.
- Added an image to enhance documentation.
- Created and published a complete blog post using Markdown syntax.
</details>

<details>
<summary><strong>3. GitHub Pages</strong> — Click to expand</summary>

- Enabled GitHub Pages on a repository.
- Selected a site theme using `_config.yml`.
- Learned proper directory structure and file naming conventions in Jekyll.
- Created and deployed a blog post with Jekyll and GitHub Pages.
</details>

<details>
<summary><strong>4. Introduction to Git</strong> — Click to expand</summary>

- Configured Git and understood version control principles.
- Created repositories, staged changes, and made commits.
- Explored project history and compared file changes.
- Worked with branches for safe experimentation.
- Learned collaboration concepts and Git hosting services.
</details>

<details>
<summary><strong>5. Review Pull Requests</strong> — Click to expand</summary>

- Opened a pull request for proposed changes.
- Learned how to assign pull requests for review.
- Left a review and suggested inline changes on a pull request.
- Applied suggested changes to a pull request.
- Merged a pull request after incorporating feedback.
</details>

<details>
<summary><strong>6. Resolve Merge Conflicts</strong> — Click to expand</summary>

- Identified overlapping changes between branches preventing automatic merges.
- Inspected conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) to compare diverging edits.
- Resolved conflicts cleanly and committed the merged result.
</details>

<details>
<summary><strong>7. Code with Codespaces</strong> — Click to expand</summary>

- Created a codespace and pushed code to the repository from the cloud environment.
- Used custom images, features, extensions, and scripts inside the dev container.
- Test-ran the environment from the perspective of an onboarding developer.
</details>

<details>
<summary><strong>8. Introduction to Repository Management</strong> — Click to expand</summary>

- Protected the codebase from accidental mistakes with `.gitignore` and branch protections.
- Set clear contribution guidelines with `CONTRIBUTING.md` and `CODEOWNERS`.
- Established community standards with a Code of Conduct and structured issue templates.
- Prepared for security challenges by enabling automated scanning and providing safe vulnerability reporting procedures.
</details>
