# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary users are academic AI/ML researchers who need to organize projects, datasets, experiments, and findings. Administrators oversee accounts, project access, and platform resources. This audience is inferred from the user's slide brief and the repository README.

## Product Purpose

MSAR AI is intended to give academic research teams one workspace for managing AI/ML research activity. Success means researchers can move from a project and its dataset to a reproducible experiment and understandable results without losing context across separate tools. The repository currently implements parts of this workflow; full model execution and result analysis are not yet verified.

## Positioning

The intended product is a research-workflow workspace spanning project organization, data, model experiments, and collaboration. This is a product goal, not a proven competitive distinction.

## Operating Context

The platform is an academic web application. Researchers create projects, associate datasets and experiments, record findings, and review outcomes. Administrators manage users and resources. The current repository uses a React/Vite frontend and a Java Servlet backend with MySQL persistence.

## Capabilities and Constraints

- The product name in the repository is MSAR AI / AI Research and Development Workspace.
- Existing frontend routes cover dashboard, projects, datasets, models, experiments, and research notes.
- The Java backend contains servlet/DAO foundations for users, projects, datasets, model-training records, experiments, project membership, collaboration, resources, usage logs, and dashboards.
- CSV file upload, server-side storage, validation, profiling, preview, download, and two-dataset comparison are implemented for signed-in backend users. Supported files are UTF-8 CSV only and capped at 50 MB, 500 columns, and 1,000,000 rows.
- Model execution, experiment scheduling, metric visualization, full administrator workflows, and production-grade tenant isolation remain unimplemented and must not be presented as complete.
- Database configuration is supplied through environment variables; baseline schema and dataset migrations plus a local MySQL/backend Compose stack are now included.
- No confirmed logo, brand palette, or external identity assets are present in the repository.

## Evidence on Hand

- Source code and setup notes in this repository.
- A user-provided seven-slide product outline describing the target audience, roles, workflow, modules, and future ideas.
- No verified customer data, performance benchmarks, or production usage evidence; any demonstration records must be labeled as sample data.

## Product Principles

- Keep research work connected to its project, dataset, and experiment context.
- Make experiment inputs and outcomes understandable and repeatable.
- Distinguish implemented capabilities from planned research tooling.
- Keep collaboration and administrative control scoped to appropriate access.

## Accessibility & Inclusion

The web workspace should support keyboard navigation, readable contrast, responsive layouts, and accessible form labels and status feedback.
