# 0002 Type-tagged canonical encoding and a pinned corpus root

## Context

Each record is hashed together with its output, and the hashes are combined into one corpus hash. If the byte encoding is loose, two different values can hash the same, and a quiet change to the pipeline can go unseen.

## Choice

`_canon` writes a type-tagged canonical encoding, so an int is never a str, a tuple is never a list, and NaN and Infinity are refused. `hash_record` covers the input as well as the output. The expected corpus hash is pinned in `replay.py`, in `REFERENCE` and in the tests. `check_reference.py` fails a pull request that moves the pin unless a commit message carries a `REFERENCE-CHANGE:` line. Tests: `tests/test_hostile.py::test_r4_int_key_and_str_key_differ`, `test_r5_non_finite_float_refused`, `test_r1_record_hash_binds_input_to_output` and `test_r2_repin_without_reference_change_line_fails`.

## Option turned down

Hashing `repr` or JSON text of each output. It is shorter, but `1` and `"1"` or a tuple and a list can collapse, and float text can differ by platform. The pipeline is also integer-only for the same reason.

## Cost

Any intended change to the pipeline moves the pinned hash and needs a visible re-pin. The check is a speed bump, not a lock: an author can add the `REFERENCE-CHANGE:` line, and anyone with write access to the base branch can move `REFERENCE` (README Limitations).
