## API Test Report

You can view the latest API test report [here](https://ZhuangZhu-74.github.io/ci_test/apitest/apitest_report.html).

## maintain CI code
* pre-commit
  * use `pre-commit autoupdate` for config file rev update.
  * avoid use same way hook.
  * repo for hook should apply for pre-commit format(`.pre-commit-hooks.yaml` as manifest)
  * add permission in CI.
  * git auth step.
  * use `ruff` replace some hooks.
* api and unittest
  * split into `tests/api` and `test/unit`, also update related CI workflow.