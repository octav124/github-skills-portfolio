# What I Learned: GitHub Skills Courses

![Courses](https://img.shields.io/badge/Courses_Completed-8%2F8-brightgreen?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Git_%26_GitHub_Workflows-blue?style=flat-square)

I completed 8 GitHub Skills courses to learn Git and GitHub workflows from scratch. This repo is my learning log: what I practiced, what I found tricky, and my own summaries of how each workflow works.

**My own projects:** [`syshealth`](https://github.com/octav124/syshealth), a Linux CLI tool for checking system health.

<img width="929" height="276" alt="congrats" src="https://github.com/user-attachments/assets/c9947d7b-6293-4093-b97e-56e6ac18e32e" />

> The diagrams below are my own summaries of the workflows, not project work.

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

## Courses

| # | Course | What I practiced |
| :- | :--- | :--- |
| 1 | Introduction to GitHub | Branches, commits, pull requests, merging |
| 2 | Communicate Using Markdown | Headings, task lists, code snippets, images |
| 3 | GitHub Pages | Jekyll, `_config.yml`, publishing a blog post |
| 4 | Introduction to Git | Staging, commits, history, diffs, branches |
| 5 | Review Pull Requests | Inline suggestions, applying feedback |
| 6 | Resolve Merge Conflicts | Reading conflict markers, resolving by hand |
| 7 | Code with Codespaces | Dev containers, extensions, setup scripts |
| 8 | Repository Management | Branch protection, `CODEOWNERS`, `SECURITY.md` |

## Things I Found Tricky

- **Merge conflicts:** Seeing `<<<<<<< HEAD` and `>>>>>>>` mixed right into the file looked messy at first, until I realized they are just markers showing both versions side by side so you can pick what stays and delete the markers.
- **Dev containers:** I found it tricky that `devcontainer.json` sets up the whole cloud environment for you: the base image, the VS Code extensions, and the setup commands, all before you start typing.
- **Branch protection:** Branch protection can be set up so that even the repo owner has to go through a Pull Request instead of pushing straight to `main`. It felt strict at first, but it makes sense once you see how easy it is to break a working branch by accident.

## Workflow Summaries

### Merge conflicts

A conflict looks like this. You keep the lines that are right and delete the markers:

```diff
<<<<<<< HEAD
Status: Draft
=======
Status: Ready
>>>>>>> feature-update
```

### Codespaces

```mermaid
flowchart LR
    A["GitHub Repository"] --> B["Launch Codespace"]
    B --> C["Load devcontainer.json<br/>(Image, Features, Extensions)"]
    C --> D["Run Setup / Post-Create Script"]
    D --> E["Edit & Test in Cloud VS Code"]
    E --> F["Stage, Commit & Push to GitHub"]
```

### GitHub Pages

```mermaid
flowchart LR
    A["_config.yml + _posts/*.md"] --> B["Push to GitHub Branch"]
    B --> C["Jekyll Static Build"]
    C --> D["Live GitHub Pages Site"]
```

## Details by Course

<details>
<summary><strong>1. Introduction to GitHub</strong></summary>

- A repo holds the project and its history, a branch is a safe copy to work on, a commit is a saved checkpoint, and a Pull Request is how you propose changes.
- I created a branch, committed an edit, opened a PR, and merged it into `main`.
</details>

<details>
<summary><strong>2. Communicate Using Markdown</strong></summary>

- Used headings, task lists (`- [ ]`), code blocks, and images.
- Wrote a project plan and a blog post in Markdown.
</details>

<details>
<summary><strong>3. GitHub Pages</strong></summary>

- Turned on GitHub Pages and changed the theme in `_config.yml`.
- Blog posts go in `_posts/` and must be named `YYYY-MM-DD-title.md`, or they won't show up.
</details>

<details>
<summary><strong>4. Introduction to Git</strong></summary>

- Used `git init`, `status`, `add`, `commit`, `log`, `diff`, and `branch` locally.
- Version control is like a time machine for code: you can look at any past change and try ideas on a branch without risking the working version.
</details>

<details>
<summary><strong>5. Review Pull Requests</strong></summary>

- Left inline suggestions on specific lines, applied them with a click, and merged the PR.
</details>

<details>
<summary><strong>6. Resolve Merge Conflicts</strong></summary>

- Two branches edited the same lines. I read the conflict markers, kept the right changes, removed the markers, and committed.
</details>

<details>
<summary><strong>7. Code with Codespaces</strong></summary>

- Launched a Codespace, added extensions and a setup script to `devcontainer.json`, and pushed a commit from the browser.
</details>

<details>
<summary><strong>8. Introduction to Repository Management</strong></summary>

- Added a `.gitignore`, branch protection, `CONTRIBUTING.md`, `CODEOWNERS`, issue templates, and a `SECURITY.md`.

<img width="934" height="385" alt="repomanag" src="https://github.com/user-attachments/assets/00b33ce9-a998-462c-b41f-e24207bdf480" />

</details>

## What's Next

Finishing the **Cisco Networking Basics** course and building `sysnet`, a lightweight Linux CLI tool (companion to [`syshealth`](https://github.com/octav124/syshealth)) for diagnosing local network, DNS, and routing issues.
