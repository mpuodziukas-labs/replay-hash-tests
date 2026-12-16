# Controls

This is a control template, not an operating control. Each row names a NIST control this repo supports and the command that shows it. "Supports" means the repo is evidence toward the control. It does not mean that any system has put the control in place or that the control works there.

<!-- controls:begin sha=b7a54f59 -->
| framework | control | control title | what this repo does | proving command |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | SI-7 | Software, Firmware, and Information Integrity | Replays a synthetic record corpus twice and compares hashes position by position. | `python3 replay.py` |
| NIST AI RMF 1.0 | MEASURE 2.5 | AI systems evaluated for trustworthy characteristics | Shows a pure pipeline reproduces its output across independent runs. | `python3 replay.py` |
| NIST SP 800-53 Rev 5 | SA-11 | Developer Testing and Evaluation | Runs the replay tests. | `make test` |
| NIST SSDF (SP 800-218) | PW.8 | Test Executable Code to Identify Vulnerabilities | Plants single-line bugs in the replay and requires each to fail a test. | `make mutants` |
<!-- controls:end -->

The OSCAL file [controls/assessment-results.json](controls/assessment-results.json) also holds the 3 SP 800-53 and AI RMF rows. The receipts-to-oscal tool wrote it in OSCAL 1.1.x from one run of each command. It leaves out the CSF 2.0, SSDF and AI 600-1 rows, because the tool reads only SP 800-53 and AI RMF ids. A script writes this page. To change it, edit the row source and rebuild.
