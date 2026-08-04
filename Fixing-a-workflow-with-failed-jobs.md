When jobs in a workflow fail, the entire workflow is pending.

To repair this workflow, use 
https://gist.github.com/vuillaut/854bbaa6ad9c5a63605ef849a5ead1c0

For lstmcpipe at La Palma, logs are in `/fefs/aswg/workspace/lstmcpipe/PROD_LOGS`. Use the complete log yaml file.

# repair_workflow.py
 
Resubmits the failed pieces of a broken lstmcpipe production, without re-running what already succeeded.
 
## Problem it solves
 
An lstmcpipe production is a DAG of sbatch jobs (`r0_to_dl1` → `merge_dl1` → `train_pipe` → `plot_RF_features_importance`), chained with `--dependency=afterok:...`. When one job in the chain fails — a timeout, an OOM, a preempted node — everything downstream that depended on it never runs. Manually finding the failed job, rewriting the dependency string for everything downstream, and resubmitting by hand is slow and error-prone once you're past a handful of jobs. A single production here has ~900 jobs.
 
## What it does
 
1. Reads a **command-yaml** (`job_id -> full sbatch command`, the kind that captures the actual relaunchable command — not the description-yaml that just logs `job_id -> input directory`).
2. Queries `sacct` for every job id, in parallel batches, to get real state.
3. Classifies each job:
   - **COMPLETED** — left alone.
   - **RUNNING / PENDING** — left alone. Never touched, never resubmitted.
   - **FAILED / TIMEOUT / CANCELLED / OOM / ...** — resubmitted.
   - **not found in sacct / ambiguous state** — flagged `MANUAL REVIEW`, left alone. Never guessed at.
4. For array jobs (`r0_to_dl1`, submitted as `--array=0-N%100`), resubmits **only the failed task indices**, not the whole array. If task 3 of 10 timed out, the new job is `--array=3`, not `--array=0-9`.
5. For every job downstream of something that got resubmitted, rewrites its `--dependency=afterok:OLD_ID` to point at the new job id, so the chain reconnects correctly.
6. Writes a repaired command-yaml reflecting the new job ids, so the file stays usable for the next repair pass if something fails again.
## Why partial-array resubmission is safe here
 
Each array task processes one `.sublist` file, referenced positionally inside the captured `-f ...` argument list of the sbatch command. Two things had to be confirmed before trusting this:
 
- The script never regenerates the file list — it reuses the exact command text captured at original submission time. So whatever positional order existed then is preserved, regardless of how the list was built.
- Output file naming inside `lstmcpipe_lst_core_r0_dl1` depends on the *content* of the sublist file, not on task index or glob order. (Verified against `batch_process_dl1.py` / `submit_dl1_jobs` — the sublist glob itself is unordered, but that doesn't matter downstream since naming isn't index-derived.)
Given both, resubmitting `--array=3` alone reprocesses exactly the file that task 3 processed originally, and writes it to the same place.
 
## Usage
 
```bash
python3 repair_workflow.py logs_commands_YYYYMMDD.yml --dry-run
```
 
Read the output. Every line says why a job is being touched (or not). Then drop `--dry-run` to actually resubmit.
 
```bash
python3 repair_workflow.py logs_commands_YYYYMMDD.yml
```
 
### Options
 
| Flag | Default | Purpose |
|---|---|---|
| `--dry-run` | off | Plan only, no `sbatch` calls |
| `--output PATH` | `<input>_repaired.yml` | Where to write the repaired command-yaml |
| `--start-date DATE` | `2026-01-01` | Passed to `sacct -S`. **Must predate your earliest job**, or `sacct` silently omits it and it looks identical to "job not found" |
| `--sacct-batch-size N` | 400 | Job ids per `sacct` call |
| `--sacct-workers N` | 6 | Parallel `sacct` calls. Lower if `slurmdbd` is already under load |
 
## Known limitations
 
- **`check_full_workflow` is skipped entirely.** Its keys aren't job ids (`SUMMARY_r0_dl1`, `prod_check_...`), so it doesn't fit the `job_id -> command` structure the rest of the script assumes. Rerun that verification job by hand once repair finishes.
- **Needs the command-yaml, not the description-yaml.** If only the description file (`job_id -> "r0_dl1 job from input dir: ..."`) is available, there's no command to resubmit — this script can't help without the matching command log.
- Non-array stages (`merge_dl1`, `train_pipe`, `plot_RF_features_importance`) are always resubmitted whole on failure — there's no sub-unit to slice there.
- A job flagged `MANUAL REVIEW` (missing from `sacct`, or in a state that doesn't cleanly bucket) is never auto-resubmitted. Check it by hand before assuming the production is fully repaired.
## Example output
 
```
Matched stages, in repair order: ['r0_to_dl1', 'merge_dl1', 'train_pipe', 'plot_RF_features_importance']
Checking 979 jobs via sacct
  3 sacct calls, 6 in parallel
  batch 1/3 done
  batch 2/3 done
  batch 3/3 done
job 55444362 stage r0_to_dl1: 1/10 array tasks (idx 3) failed -> resubmitting
STAGE r0_to_dl1: 1 jobs resubmitted
STAGE merge_dl1: complete (2 jobs)
...
Total resubmitted: 1
Repaired yaml: logs_commands_20260722_repaired.yml
```
