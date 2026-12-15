# repo-factory

Creates up to 100 private repositories in the `tohirovqilichbek3-pixel` account,
one repository per five-minute scheduled run. Names are `repo-factory-001`
through `repo-factory-100`; once all exist, later runs do nothing.

The workflow is paused by default. To enable it:

1. In **Settings > Secrets and variables > Actions**, add the `REPO_FACTORY_TOKEN`
   secret. Its token must belong to `tohirovqilichbek3-pixel` and be allowed to
   list and create private repositories.
2. Add the Actions variable `REPO_FACTORY_ENABLED` with the value `true`.
3. In **Actions**, enable the **Create private repositories** workflow.

The workflow also supports manual dispatch, but the same enable variable and
secret are required. Never put the token directly in this repository.
