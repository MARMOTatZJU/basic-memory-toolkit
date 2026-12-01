# Installation

Refer to [Installation Database](toolkit-inventory.md#installation-database) for installation-related information.


## Instructions during Installation

- During the installation process, use `$HOME/.local/` for installing local dependencies


## Installation Workflow

- [ ] Choose the RUNTIME ISOLATION METHOD with a trial build
  - process:
    - go through the priority list of RUNTIME ISOLATION METHODs (from the highest to the lowest)
      - for each method, make a trial build of BM runtime
    - choose the first one whose trial build of BM runtime succeeds.
  - priority list:
    - Docker runtime
      - the base distribution is set to `Ubuntu 24.04.5 LTS`
    - UV
      - install UV if not installed yet
    - Python-native `venv`
    - Python with locally installed dependencies
- [ ] register the installation information (i.e. BM's RUNTIME ISOLATION METHOD) to the worksapce `${BM_DB_WS}`
