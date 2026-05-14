---
name: ropensci
description: Use when writing R pipelines with the targets package, calling tar_* functions, managing pipeline configuration, reading/loading targets, pruning stale targets, or debugging why a target is outdated or not running.
---

# ropensci/targets Skill

Reference for the `targets` R package — a Make-like pipeline toolkit for R that tracks dependencies, caches results, and only re-runs outdated work.

## When to Use This Skill

Use when you need to:
- Define, run, or inspect a `targets` pipeline (`tar_make`, `tar_read`, `tar_load`, `tar_meta`)
- Configure pipeline settings (`tar_config_set`, `tar_config_get`, `tar_config_unset`)
- Clean up stale targets (`tar_prune`, `tar_delete`, `tar_destroy`, `tar_invalidate`)
- Set pipeline-wide options (`tar_option_set`, `tar_option_get`)
- Understand the data store layout (`_targets/`, `tar_path_store`)
- Work with multi-project YAML configuration (`_targets.yaml`)
- Use cloud storage (AWS S3, GCP) with versioned targets

**Do NOT use for:** general R programming, tidyverse, ggplot2, or other ropensci packages unrelated to pipeline management.

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Target** | Named unit of work — an R expression whose result is cached |
| **Data store** | Where cached results live, default `_targets/` (`tar_config_get("store")`) |
| **Pipeline script** | `_targets.R` by default — must return a `list()` of targets |
| **Configuration file** | `_targets.yaml` — optional YAML with per-project settings |
| **Project** | Named configuration set inside the YAML (default: `"main"`) |
| **Outdated target** | A target whose code, data, or upstream dependencies changed |
| **callr** | By default, `tar_make()` runs in a fresh R process via `callr::r` |

## Quick Reference

### Define and Run a Pipeline

```r
# _targets.R — pipeline definition
library(targets)

list(
  tar_target(raw_data, read.csv("data/input.csv")),
  tar_target(clean_data, dplyr::filter(raw_data, !is.na(value))),
  tar_target(model, lm(outcome ~ predictor, data = clean_data))
)
```

```r
# Run in console
tar_make()                    # run all outdated targets
tar_make(names = "model")     # run only "model" and its deps
```

### Read and Load Results

```r
tar_read(model)               # return value of target "model"
tar_load(model)               # load target into global env as `model`
tar_load(c(raw_data, model))  # load multiple targets at once
```

### Check Pipeline Status

```r
tar_progress()   # data frame: which targets ran, which are queued/failed
tar_meta()       # full metadata: hash, time, size, error messages
tar_outdated()   # character vector of targets that need to re-run
tar_visnetwork() # interactive dependency graph (requires visNetwork pkg)
```

### Configuration Management

```r
# Read a setting (respects _targets.yaml and TAR_CONFIG env var)
tar_config_get("store")    # e.g. "_targets"

# Temporarily override for one session
tar_config_set(store = "my_store", workers = 4)

# Remove a custom setting so the default takes effect again
tar_config_unset("store")
tar_config_unset(c("store", "workers"))

# Full signature with explicit file/project:
tar_config_unset(
  names   = "store",
  config  = Sys.getenv("TAR_CONFIG", "_targets.yaml"),
  project = Sys.getenv("TAR_PROJECT", "main")
)
```

### Identify the Current Store Path

```r
tar_path_store()        # returns config value, e.g. "_targets"
# Inside a running pipeline target, returns the live store path
```

### Prune / Clean Up Targets

```r
# Remove targets that are no longer defined in the pipeline
tar_prune()

# Delete specific targets by name (local + cloud)
tar_delete(names = c("raw_data", "clean_data"))

# Wipe the entire data store
tar_destroy()

# Mark targets as outdated without deleting results
tar_invalidate(names = "model")

# List what tar_prune() WOULD remove (dry run)
tar_prune_list()
```

### Pipeline-Wide Options

```r
# Set inside _targets.R, before the target list
tar_option_set(
  packages  = c("dplyr", "ggplot2"),
  memory    = "transient",   # free each target's memory after use
  error     = "continue"     # keep running even if a target fails
)

tar_option_get("memory")   # query current value
tar_option_reset()         # reset all options to defaults
```

## Reference Files

This skill includes `references/targets.md` — 165 pages of official ropensci/targets API documentation.

| File | Contents | Confidence |
|------|----------|------------|
| `references/targets.md` | Full API reference scraped from docs.ropensci.org/targets | medium |
| `references/index.md` | Category index pointing to targets.md | medium |

**Source:** Official ropensci documentation (https://docs.ropensci.org/targets)

Read `references/targets.md` when you need:
- Full argument lists for any `tar_*` function
- Detailed explanations of cloud storage versioning
- Complete examples for complex patterns (parallel computing, literate programming)
- Cross-references between related functions

## Working with This Skill

### Starting a new pipeline
1. Create `_targets.R` with `library(targets)` and a `list()` of `tar_target()` calls
2. Call `tar_make()` from the console (never from inside a target)
3. Use `tar_read()` / `tar_load()` to inspect results

### Debugging a broken pipeline
1. `tar_progress()` — find which target failed
2. `tar_meta(fields = "error")` — read the error message
3. `tar_make(callr_function = NULL)` — run in current session for interactive debugging
4. `tar_option_set(debug = "target_name")` — enter browser at that target

### Reconfiguring the data store
```r
tar_config_set(store = "output/my_pipeline")
tar_config_get("store")   # verify
tar_path_store()          # confirm live path
```

### Multi-project YAML setup
```yaml
# _targets.yaml
main:
  store: _targets
  workers: 1
staging:
  store: _targets_staging
  workers: 4
```
```r
# Use a specific project
Sys.setenv(TAR_PROJECT = "staging")
tar_make()
```

### Important constraint
Never call `tar_make()`, `tar_read()`, `tar_load()`, `tar_meta()`, or `tar_progress()` from **inside** a running target. The store is in flux during a pipeline run. The only exception is literate programming factories from `tarchetypes` (e.g., `tar_render()`, `tar_quarto()`).

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Calling `tar_read()` inside a target | Only read targets from the console or a separate script |
| Expecting `tar_config_set()` to persist globally | Settings apply per-call unless written to `_targets.yaml` |
| Using `tar_prune()` when you want `tar_delete()` | `tar_prune` removes targets no longer in the pipeline; `tar_delete` removes named targets |
| Running `tar_make()` in an interactive R session without resetting global env | Use `callr_function = callr::r` (default) to get a clean process |
| Cloud versioned targets not using expected version | Run `tar_unversion()` to strip version IDs, then `tar_read()` uses latest |
