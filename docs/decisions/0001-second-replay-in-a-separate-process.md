# 0001 Run the second replay in a separate process with a different hash seed and time zone

## Context

Two runs in one process can agree because they share hidden state: a module-level cache, set ordering under one `PYTHONHASHSEED`, or the local time zone. Agreement then proves little.

## Choice

Replay A runs in-process. Replay B runs through `run_once_isolated` in a fresh interpreter with a different `PYTHONHASHSEED` and `TZ`. `count_divergences` compares the two position by position and the run fails on any difference. `tests/test_hostile.py::test_r3_process_dependent_pipeline_fails_determinism` plants pipelines that depend on process state and requires them to fail, and `test_r3_isolated_replay_matches_in_process_replay` checks the clean case.

## Option turned down

Two in-process runs. They are faster, but state that lives in the process repeats in both and hides.

## Cost

The harness hashes 47,312 records twice and spawns an interpreter, about 2 s here (`time python3 replay.py`), and `tests/test_hostile.py::test_cli_wall_time_under_60s` keeps it under 60 s. The isolated run is still on the same machine and the same Python build, so differences in operating system or interpreter are not exercised (see Limitations).
