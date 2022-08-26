# Welcome to Support Planning!

This repository is to capture all relevant documentation, processes, and workflows related to the DCC-EX project.

The goal of this repository is to enable consistent processes and workflows to track and visualise the various activities being undertaken as part of the project, without inhibiting creativity.

Automation and integrations are the preferred options where possible, with human interaction limited to adding/updating labels and information where required to allow the team to focus on creating value and "ooh shiny".

This includes:
- Development processes (including our website)
- Support processes
- GitHub Project configuration
- GitHub Workflows required for each repository
- Required labels/metadata for issues and pull requests
- Consistent issue templates across the organisation

# Proposed Workflows

Workflow diagrams created using [Mermaid](https://mermaid-js.github.io/mermaid/#/)

Flowchart legend:

```mermaid
graph TD
  A([Start/end])
  B[/User input/]
  C[Task]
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

# Kanban Views

* Project Overview
* EX-CommandStation
* EX-DCCInspector
* EX-Installer
* EX-RAIL
* EX-Turntable
* EX-WebThrottle
* Documenters
* My Items
* Testers
* Support