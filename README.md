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

- **Merge conflicts:** [one or two sentences: what confused you at first, and what made it click]
- **Dev containers:** [what you had to look up or figure out]
- **Branch protection:** [anything that surprised you]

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

> Rewrite these bullets in your own words before publishing.

<details>
<summary><strong>1. Introduction to GitHub</strong></summary>

- [what a repo, branch, commit and PR are, in your words]
- [what you did in the course]
</details>

<details>
<summary><strong>2. Communicate Using Markdown</strong></summary>

- [what Markdown features you used]
- [the blog post you published]
</details>

<details>
<summary><strong>3. GitHub Pages</strong></summary>

- [how you enabled Pages and picked a theme]
- [what you learned about Jekyll folders and file names]
</details>

<details>
<summary><strong>4. Introduction to Git</strong></summary>

- [commands you used: init, add, commit, log, diff, branch]
- [what version control means to you now]
</details>

<details>
<summary><strong>5. Review Pull Requests</strong></summary>

- [how you left and applied inline suggestions]
</details>

<details>
<summary><strong>6. Resolve Merge Conflicts</strong></summary>

- [how you spotted and fixed the conflict]
</details>

<details>
<summary><strong>7. Code with Codespaces</strong></summary>

- [what you changed in the dev container]
</details>

<details>
<summary><strong>8. Introduction to Repository Management</strong></summary>

- [which protections and files you set up: `.gitignore`, `CODEOWNERS`, `SECURITY.md`]
</details>

## What's Next

[One line on what you're building or learning next.]
ng README.md…]()
