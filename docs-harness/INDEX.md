# business domain

Test a business idea with a bounded market experiment.

Read `docs-harness/BALE.json` for the local execution contract. Run from the parent bale-sb-harness directory with `python -B bale.py plan "request"` before execution. Capture the target customer and testable hypothesis. For budgeted experiments pass the proposed spending shares to finance. Report assumptions and a stop criterion.

Verify with `python -B -m unittest test_bale` from the coordinator. Keep traces under its ignored .local folder.
