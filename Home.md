# Welcome to Support Planning!

This repository is to capture all relevant documentation, processes, and workflows related to the DCC-EX project.

The goal of this repository is to enable consistent processes and workflows to track and visualise the various activities being undertaken as part of the project, without inhibiting creativity.

Automation and integrations are the preferred options where possible, with human interaction limited to adding/updating labels and information where required to allow the team to focus on creating value and "ooh shiny".

This includes:
- Development processes (including our website)
- Support processes
- GitHub Project configuration
- GitHub Workflows required for each repository
- Standard GitHub labels
- Integrations
- Required labels/metadata for issues and pull requests
- Consistent issue templates across the organisation

# Proposed Workflows

Workflow diagrams created using [Mermaid](https://mermaid-js.github.io/mermaid/#/)

```mermaid
graph LR
  A[GitHub Issue] --> B(Go)
```

Refer to [[GitHub Labels|GitHub_Labels]]

## Creating GitHub Issues

Brainstorm (Trello, Discord, etc.) -> create issue (templates) -> issue to project workflow

Bug report -> create issue (templates) -> issue to project workflow

## Issue to Project Workflow

issue created -> auto add labels -> feature request -> backlog
                                 -> bug -> to do
                                 -> support request -> to do

# Kanban Views

Project Overview
EX-CommandStation
EX-DCCInspector
EX-Installer
EX-RAIL
EX-Turntable
EX-WebThrottle
Documenters
My Items
Testers
Support