# Support-Planning Quick Reference

This repository is to capture all relevant documentation, processes, and workflows related to the DCC-EX project.

The goal of this repository is to enable consistent processes and workflows to track and visualise the various activities being undertaken as part of the project, without inhibiting creativity.

Automation and integrations are the preferred options where possible, with human interaction limited to adding/updating labels and information where required to allow the team to focus on creating value and "ooh shiny".

# On This Page

This page is a quick reference on:

* How our development processes work in GitHub
* How to use issue templates
* GitHub workflows
* How to use the DCC-EX Project Kanban

Note: *The diagrams on this page are created using [Mermaid](https://mermaid-js.github.io/mermaid/#/)*

# Development Processes

We abide by Git best practises, meaning new features and bug fixes are worked on in branches rather than directly in the `master` (or `main`) branch, committing and publishing work regularly, and submitting pull requests to ensure other team members have the opportunity to review changes prior to merging them into `master` (or `main`). If you need further information on this, refer to GitHub's [Collaborating with pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) page.

## Software Development Flowchart

This is what it looks like for software development:

```mermaid
gitGraph
  commit
  commit id: "RELEASE v4.0.0" type: HIGHLIGHT tag: "v4.0.0"
  branch next-release
  commit
  commit
  commit
  branch featureA
  commit
  commit
  checkout next-release
  branch featureB
  commit
  commit
  checkout next-release
  merge featureB
  checkout featureA
  commit
  checkout next-release
  merge featureA
  commit
  commit
  commit
  checkout main
  merge next-release
  commit id: "RELEASE v5.0.0" type: HIGHLIGHT tag: "v5.0.0"
```

# GitHub Workflows

Flowchart legend:

```mermaid
graph TD
  A([Start/end])
  B[/User input/]
  C[Manual task]
  D[[Automated process]]
  E{Decision}
  F[(Stored data)]
```

## Creating GitHub Issues

```mermaid
graph LR
  A(["Brainstorming (Trello, Discord)"]) --> B[/'Feature Request' issue template completed/] --> C[['Enhancement' label added]] --> D([Triggers issue to project workflow])
  E(["Bug discovered"]) --> F[/'Bug Report' issue template completed/] --> G[['Bug' label added]] --> D
  H(["Documentation update required"]) --> I[/'Documentation Update' issue template completed/] --> JG[['Documentation' label added]] --> D
  K(["Help and support required"]) --> L[/'Support Request' issue template completed/] --> M[['Support Request' label added]] --> D
  N(["General task identified"]) --> O[/'To Do' issue template completed/] --> P[['To Do' label added]] --> D
```

## Issue or PR to Project Workflow

```mermaid
graph LR
  A([Issue to project workflow triggered]) --> B[[Add repo label]] --> C[[Add issue/PR to project backlog]] --> D{Is it a bug report or support request?}
  E[(REPO_LABEL repo secret)] --> B
  D -->|Yes| F[[Move to 'To Do']] --> G([End])
  D -->|No| H{Is it a PR or an issue needing review?} -->|Yes| I[[Move to 'Needs Review']] --> J([End])
  H -->|No| J
```

# DCC-EX Project Kanban Views

* Project Overview - Overview of all isses across all project streams
* EX-CommandStation - All items labelled `EX-CommandStation`
* EX-DCCInspector - All items labelled `EX-DCCInspector`
* EX-Installer - All items labelled `EX-Installer`
* EX-RAIL - All items labelled `EX-RAIL`
* EX-Turntable - All items labelled `EX-Turntable`
* EX-WebThrottle - All items labelled `EX-WebThrottle`
* Documenters - All items labelled `Documentation`, `Needs Documentation`, `Documented`
* My Items - All items assigned to the user viewing the Kanban
* Testers - All items labelled `Beta Testing`, `Needs Testing`, `Regression Tested`, `Unit Tested`
* Support - All items labelled `Support Request`