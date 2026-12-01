# AGENTS.md

## Project Overview
Subsystem for computation and visualization of performance metrics. Statistics library for general data-driven evaluation, judgment and assessment.

### What
- JoONAS – Judgment of Outputs: Numeric Aggregation & Statistics
    - use in benchmarking
    - display of general output data
- central concepts
    - modular composition of evaluation methods and metrics
    - data -> errors / reduction -> metrics -> summary statistics / estimates + intervals -> visualization
- glossary
    - observation: prediction (missing = invalid) + truth + item + repetition + measures
    - dataset: observations of one output type from one source; datasets compared via shared items
    - output type: shape of prediction / truth
    - measure: numeric side value of an observation
    - metric: named composition of errors and reductions
        - error: per-observation comparison between prediction & truth
        - reduction: array -> single number
    - estimate / interval: metric value + its uncertainty
    - evaluation spec: definition of data / output type to metric-mapping

### Invariants
- computation
    - metrics only on valid observations
    - share of valid observations always reported alongside
- all randomness seeded
- code speaks for itself: no references to external spec docs

### Tech Stack & Versions
- Python 3.12
- uv (project + dependency management, lockfile)
- dependencies
    - numpy, scipy
    - pydantic: boundary validation
    - plotly: static interactive visualization HTML
- dev: pytest, ruff, pyright (strict)
- setup: `uv sync` · `uv run pytest` · `uv run ruff check` · `uv run pyright`

### Architecture Map
- modules (src/jonas/)
    - model: observation, output types
    - computation
        - errors: primitives per output type
        - reductions
        - metrics
        - inference: estimates + intervals
    - visualization
    - adapters: format I/O, exports
    - simulation: seeded simulated benchmark data
    - cli: orchestration
- dependency flow:
    - cli -> adapters / visualization -> computation -> model
    - cli / tests -> simulation -> model

## Workflow Phases
- primitives are features and user stories
    - explicitly decide on names for each, to be inserted in the commit-prefixes
    - for each feature, iterate over planning until convergence to a set of atomic user stories
    - for each (split) user story from planning, iterate over testing + implementation + documentation until done
- features planned: model, simulation, errors, reductions, metrics, adapters, inference, visualization, cli

### Planning
- on feature start: planner creates `PLAN.md` at repo root
- delegate to `planner` subagent
    - in case of un- or underspecified architectural plan: invoke architecture-planning skill
- on planning complete: commit `[feature]: planning complete`

### Testing
- delegate to `tester` subagent
- when tests written: commit `[feature - user story]: testing complete`

### Implementation
- delegate to `implementer` subagent
- on first draft passing and complete: commit `[feature - user story]: code passes tests`
- on refactors complete: commit `[feature - user story]: refactor complete`

### Documentation
- delegate to `documenter` subagent
- necessary files
    - if not yet existent → create according to skill
    - otherwise → adapt
- on documentation written: commit `[feature - user story]: documentation complete`

### Finalization
- let user review code
- on completion:
    - user story
        - extract section from `PLAN.md` → `userStories/[feature - user story].md`
        - commit `[feature - user story]: story complete, archived`
    - feature
        - once all user stories archived
            - delegate to `documenter` subagent
            - extract important formalizations to README.md
            - delete feature section from `PLAN.md`
        - commit `[feature]: complete`

## Rules

### Definition of Done

#### Acceptance Criterion
- tests pass (pytest)
- type check clean (pyright)
- lint clean (ruff)

#### User Story
- tests pass (pytest)
- type check clean (pyright)
- lint clean (ruff)
- user confirmed

### Rollback Rule
- if output turns out wrong during implementation or any other phase
    - stop and flag
    - revert if uncommitted
    - amend if not yet merged

### Code Quality
- naming
    - full names, no abbreviations
    - snake_case → functions, variables, modules
    - PascalCase → classes
    - ALL_CAPS → constants
- scope
    - differentiation of private vs. public functions → _-prefix for private
    - constants as close as possible to their shared use
- explicit typing
- short functions
    - early returns
    - exactly one task each → decomposition / modularization

### Patterns
- composition over inheritance
- design with patterns
    - complex object construction → factory function
    - interchangeable algorithms → strategy
    - event-handling → observer
    - additional functionality → decorator / adapter
- errors → throwing exceptions at higher layers

### Architectural Style
- layers as horizontal slices
    - clear interfaces / boundaries
    - one-directional dependency flow / dependency inversion
- modularity
    - low coupling
    - high cohesion
- responsibilities
    - functional core → logic
    - imperative shell → orchestration and I/O
    - request driven communication
- single source of truth

## Maps

### Documentation 
- README.md → adapt on major changes of functionality / central implementation
- MANUAL.md (if applicable) → adapt on changes to user interface

### Repository
- code
    - directories for each (horizontal slice) layer
- tests 
    - mirroring code-directory
- userStories → per-story sections extracted from `PLAN.md` on archival
- root
    - documentation
    - main files
    - config for lints / tests

## Security
- sensitive values
    - credentials
    - .env config-files in gitignore
- authentication pattern
- input validation at system boundary
- dependency installation only after vulnerability check

## Boundaries / Do-Not-Touch
- history
    - migration files
    - userStories archive
- general / non-authorized access to directories
    - tests (only tester-subagent)
    - documentation (only documenter-subagent)
    - AGENTS.md Architecture Map section (only architecture-planning skill)