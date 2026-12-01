# PERFORMANCE INSTRUCTIONS

- always keep maximizing the inference performance and maximally utilize the local computing resources
  - continuously measure the inference performance
  - keep increasing parallelism UNTIL REACHING THE INFERENCE PERFORMANCE PEAK OR RESOURCE LIMIT
  - priotize GPU resources over CPU resources if the former is available.
    - maximize the usage of GPU by increasing the batch size
  - in case of using docker container as runtime isolation method of BM, instantiate more docker containers
  - otherwise, use multi-processing library and spawn more processes
- stop and remove the created docker containers after their assigned jobs finish.

# COMPATIBILITY INSTRUCTIONS

## Special Note for Docker Runtime

- Run all Docker commands on the host, outside the agent’s sandbox. Request permission first if the environment requires it.

# BM Runtime Mode

## Definitions

For detailed usages (tutorials), refer to [code report](toolkit-inventory.md#code-report).

### INSTALLATION MODE

- run the complete installation of BM with the chosen RUNTIME ISOLATION METHOD
- maximally leverage the functionalities supported by BM to boost the efficiency and quality of the work.
  - utilize the Basic Memory-supported GPU-accelerated semantic search to boost the scan/retrieval

### SKILL MODE

- run the skill version
- spawn subagents to accelerate if considered necessary in terms of efficiency

## Switching/Routing Strategy

- try RUNTIME MODEs in the priority list (from the highest to the lowest)
  - go through the priority list 
    - for each RUNTIME MODE, make a trial run of BM runtime
  - choose the first one whose trial run of BM runtime succeeds.
- priority list:
  - INSTALLATION MODE
  - SKILL MODE
