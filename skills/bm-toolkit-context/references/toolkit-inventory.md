# BM Toolkit Inventory

An inventory for registering the utility assets generated for the BM toolkit.

# Code Report

A code report of BM is located at `${BM_TOOLKIT_ROOT}/basic-memory-code/code-report/` (referred to as `${BM_CODE_REPORT}`).

Refer to it for:

- a comprehensive scan and analysis of BM's implementation
- the inventory of the BM's functionalities and their entry points

For user tutorials for different runtime modes, refer to:

- SKILL MODE: `${BM_CODE_REPORT}/19-user-tutorial-skill-version.md`.
- INSTALLATION MODE: `${BM_CODE_REPORT}/17-user-tutorial.md`.

# Installation Database

A database for the installation of Basic Memory installation is located at `${BM_TOOLKIT_ROOT}/basic-memory-installation/` (referred to as `${BM_INSTALL_DB}`).

- the entry point: `${BM_INSTALL_DB}/ENTRY-POINTS.md`
- a quick start: `${BM_INSTALL_DB}/QUICK-START.md`
- a typical installation plan: `${BM_INSTALL_DB}/installation-plan.md`

# Workspace

A workspace for BM is located: `${BM_TOOLKIT_ROOT}/basic-memory-database-workspace/` (referred to as `${BM_DB_WS}`).

Consider this workspace volatile and cache-like: a new run of this BM toolkit on a new machine may not have the access to the workspace on the previous machine.

Maintain a workspace inventory in `${BM_DB_WS}/README.md`.

Use this workspace to host assets such as:

- cloned GitHub repositories like Basic-Memory
- locally installed BM runtime environment's information
- store volatile utility assets (e.g. scripts/skills/templates/etc.)
- etc.

# Essential Assets

The workspace essential assets are located at: `${BM_TOOLKIT_ROOT}/basic-memory-database-workspace-essential-assets/` (referred to as `${BM_DB_WS_ESSENS_ASSETS}`).

- continuously store reusable utility assets to facilitate furture works.
  - periodically immigrate utility assets from the `${BM_DB_WS}` to this `${BM_DB_WS_ESSENS_ASSETS}`. 
  - transform them into a more generic version during the immigration.
- keep the storage size of `${BM_DB_WS_ESSENS_ASSETS}` under 10MB
  - periodically update and clea up this directory based on runtime feedback.
- elements to be excluded:
  - temporary configurations/assets/etc. that have low probability to be reused
  - elements that are too large
  - sensitive information
    - absolute path on the host machine.
    - usernames, user-related names, etc.
    - user data/notes, etc.
    - etc.
