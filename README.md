# What I Learned: GitHub Skills Courses

![Courses](https://img.shields.io/badge/Courses_Completed-8%2F8-brightgreen?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Git_%26_GitHub_Workflows-blue?style=flat-square)

I completed 8 GitHub Skills courses to learn Git and GitHub workflows from scratch. This repo is my learning log: what I practiced, what I found tricky, and my own summaries of how each workflow works.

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
- **Dev containers:** Getting how `devcontainer.json` sets up the cloud environment automatically—telling Codespaces which base image, VS Code extensions, and setup commands to run before you even start typing.
- **Branch protection:** Locking `main` so even the repo owner has to go through a Pull Request instead of pushing directly—strict at first, but it makes sense once you see how easy it is to break a working branch by accident.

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

- **Core concepts:** A repo holds the project and its full history, a branch is a safe copy to work on without touching `main`, a commit is a saved checkpoint, and a Pull Request (PR) is how you propose and merge changes back.
- **What I did:** Created a branch, committed edits to a file, opened a PR, and merged it into `main`.
</details>

<details>
<summary><strong>2. Communicate Using Markdown</strong></summary>

- **Markdown features used:** Headings, interactive task lists (`- [ ]`), fenced code blocks in PR reviews, and embedded images.
- **What I built:** Structured a project plan and put together a formatted blog post using pure Markdown syntax.
</details>

<details>
<summary><strong>3. GitHub Pages</strong></summary>

- **Setup & theme:** Enabled GitHub Pages in repository settings and switched the site theme by editing `_config.yml`.
- **Jekyll structure:** Learned that blog posts live inside `_posts/` and must follow the `YYYY-MM-DD-title.md` naming format to build and publish properly.
</details>

<details>
<summary><strong>4. Introduction to Git</strong></summary>

- **CLI commands:** Practiced `git init`, `git status`, `git add`, `git commit`, `git log`, `git diff`, and `git branch` locally.
- **Takeaway:** Version control is basically a time machine for code—you can inspect any past change, compare diffs line by line, and test ideas on separate branches without risking working code.
</details>

<details>
<summary><strong>5. Review Pull Requests</strong></summary>

- **Review workflow:** Opened a PR, assigned reviewers, left inline code suggestions directly on specific lines in the diff, applied the suggested fixes with a click, and merged the updated PR.
</details>

<details>
<summary><strong>6. Resolve Merge Conflicts</strong></summary>

- **Conflict fix:** Simulated two branches editing the same lines, inspected the `<<<<<<<` / `=======` / `>>>>>>>` conflict markers, kept the right changes, removed the markers, and committed the clean merge.
</details>

<details>
<summary><strong>7. Code with Codespaces</strong></summary>

- **Dev container setup:** Launched a cloud Codespace, customized `devcontainer.json` with extensions and lifecycle setup scripts, and tested pushing commits straight from the browser environment.
</details>

<details>
<summary><strong>8. Introduction to Repository Management</strong></summary>

- **Repo safeguards:** Added `.gitignore` and branch protection rules, set up `CONTRIBUTING.md` and `CODEOWNERS` for review ownership, added issue templates, and enabled security scanning with a `SECURITY.md` reporting policy.
</details>

## What's Next

Finishing the **Cisco Networking Basics** course and building `sysnet`—a lightweight Linux CLI tool (companion to [`syshealth`](https://github.com/octav124/syshealth)) for diagnosing local network, DNS, and routing issues.
