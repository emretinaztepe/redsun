# Validation Summary

## Result

- `redsun_defender_system32_exec_write.yml` — **PASS**
  - Sigma validation: 0 errors, 0 issues
  - SPL conversion: **OK**
  - KQL conversion: **OK**
  - JSONL logic test: 1 expected match out of 5 synthetic events
- `redsun_defender_userprofile_exec_restore.yml` — **PASS**
  - Sigma validation: 0 errors, 0 issues
  - SPL conversion: **OK**
  - KQL conversion: **OK**
  - JSONL logic test: 1 expected match out of 5 synthetic events
- `redsun_sysmon_config.xml` — **PASS**
  - XML parsing completed successfully

## Notes

- The SPL and KQL files in this package were kept identical to the `sigma_validate.py` conversion output so the packaged query text matches the syntax-validated conversions.
- The synthetic JSONL dataset contains both positive and negative cases to confirm the rules do not fire on simple benign lookalikes such as non-executable extensions or non-Defender writers.

## Validation Artifacts

- `sigma_validate_20260417_163702_s8w7sc.txt`
- `sigma_validate_20260417_163702_b7ps3k.txt`
