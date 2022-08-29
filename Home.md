# Support-Planning Quick Reference

This repository is to capture all relevant documentation, processes, and workflows related to the DCC-EX project.

The goal of this repository is to enable consistent processes and workflows to track and visualise the various activities being undertaken as part of the project, without inhibiting creativity.

Automation and integrations are the preferred options where possible, with human interaction limited to adding/updating labels and information where required to allow the team to focus on creating value and "ooh shiny".

# On This Page

This page is a quick reference on:

* [How our development processes work](#development-processes)
* [How to use issue templates](#github-issue-templates)
* [How to use the DCC-EX Project Kanban](#using-the-dcc-ex-project-kanban-board)
* [Automated GitHub workflows](#automated-github-workflows)

Note: *The diagrams on this page are created using [Mermaid](https://mermaid-js.github.io/mermaid/#/)*

## Flowchart Legend

The below shapes are used in the various flowcharts on this page:

```mermaid
graph TD
  A([Start/end])
  B[/User input/]
  C[Manual task]
  D[[Automated process]]
  E{Decision}
  F[(Stored data)]
```

# Development Processes

We abide by Git best practises, meaning new features and bug fixes are worked on in branches rather than directly in the `master` (or `main`) branch, committing and publishing work regularly, and submitting pull requests to ensure other team members have the opportunity to review changes prior to merging them into `master` (or `main`). If you need further information on this, refer to GitHub's [Collaborating with pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) page.

## Use GitHub Issues

Ideally, each new feature or bug fix branch should be associated with a GitHub issue (see [GitHub Issue Templates](#github-issue-templates)). These issues should be used to capture any related information that needs to be documented to ensure our documentation maintains pace with development.

For visibility, all GitHub issues will automatically be added to the DCC-EX Project Kanban board (see [Using the DCC-EX Project Kanban Board](#using-the-dcc-ex-project-kanban-board)).

If a GitHub issue requires documentation updates (every new feature probably should, bug fixes possibly not), then attaching the `Needs Documentation` label will bring it to the immediate attention of the Documenters via the DCC-EX Kanban board.

## Software Development Process

As an example, preparing for the next major release might look like this:

```mermaid
%%{init: { 'gitGraph': {'mainBranchName': 'master'}} }%%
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
  merge featureB tag: "v5.0.0, Unit Tested"
  checkout featureA
  commit
  checkout next-release
  merge featureA tag: "v5.0.0, Unit Tested"
  commit
  commit
  commit
  branch bugfixA
  commit
  commit
  checkout next-release
  merge bugfixA tag: "v5.0.0, Unit Tested"
  checkout master
  merge next-release tag: "v5.0.0, Regression Tested"
  commit id: "RELEASE v5.0.0" type: HIGHLIGHT tag: "v5.0.0"
```

When preparing for the next release, we create a new feature branch `next-release` from the existing `master` branch. Going forwards, all new features or bug fixes are branched from this `next-release` branch, leaving `master` as is.

After each new feature or bug fix has passed unit testing, it is merged into the `next-release` branch.

Once all new features and bugs are completed and regression testing has been performed, the `next-release` is merged into `master` (or `main`), and a new release can then be performed.

## Website Update Process

Given our website is also managed in GitHub, we use branches and pull requests to manage updates in the same manner as our software development process does.

The website is hosted using GitHub pages, and therefore all updates need to be merged into the `sphinx` branch in order for the automated deployment workflow to be triggered to publish the updated version of the website.

```mermaid
%%{init: { 'gitGraph': {'mainBranchName': 'sphinx'}} }%%
gitGraph
  commit
  branch add-new-pages
  commit
  commit
  commit
  branch page1
  commit
  commit
  checkout add-new-pages
  merge page1
  branch fix-typo
  commit
  checkout add-new-pages
  merge fix-typo
  branch page2
  commit
  commit
  commit
  checkout add-new-pages
  merge page2
  checkout sphinx
  merge add-new-pages
```

When adding new pages to our website, we create a new branch `add-new-pages` as the basis for these updates. Each new page or update has a branch created and then merged back into this branch.

Once the updates are completed and local reviews validate the content is correct (Refer to our [website contribution](https://dcc-ex.com/about/contributing/website/index.html) pages for more information), the `add-new-pages` branch is merged into `sphinx`, which triggers the automated website deployment workflow.

# GitHub Issue Templates

```mermaid
graph LR
  A(["Brainstorming (Trello, Discord)"]) --> B[/'Feature Request' issue template completed/] --> C[['Enhancement' label added]] --> D([New issue created])
  E(["Bug discovered"]) --> F[/'Bug Report' issue template completed/] --> G[['Bug' label added]] --> D
  H(["Documentation update required"]) --> I[/'Documentation Update' issue template completed/] --> JG[['Documentation' label added]] --> D
  K(["Help and support required"]) --> L[/'Support Request' issue template completed/] --> M[['Support Request' label added]] --> D
  N(["General task identified"]) --> O[/'To Do' issue template completed/] --> P[['To Do' label added]] --> D
```

# Using the DCC-EX Project Kanban Board

## Project Kanban Views

* Project Overview - Overview of all issues across all project streams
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

# Automated GitHub Workflows

## Issue or PR to Project Workflow

```mermaid
graph LR
  A([New issue or PR created]) --> B[[GitHub workflow triggered]] --> C[[Add repo label]] --> D[[Add issue/PR to project backlog]] --> E{Is it a bug report or support request?}
  F[(REPO_LABEL repo secret)] --> C
  E -->|Yes| G[[Move to 'To Do']] --> H([End])
  E -->|No| I{Is it a PR or an issue needing review?} -->|Yes| J[[Move to 'Needs Review']] --> H
  I -->|No| H
```

## Website Deployment Workflow

```mermaid
graph LR

```