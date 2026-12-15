# repo-factory

Creates up to 100 separate private repositories in the `tohirovqilichbek3-pixel`
account, one repository per five-minute scheduled run. New repositories are
named `1` through `100` and appear individually in the account's repository
list. The earlier `repo-factory-001` through `repo-factory-003` repositories
remain separate and unchanged. Once numbered repositories `1` through `100`
exist, later runs do nothing.

The workflow is paused by default. To enable it:

1. In **Settings > Secrets and variables > Actions**, add the `REPO_FACTORY_TOKEN`
   secret. Its token must belong to `tohirovqilichbek3-pixel` and be allowed to
   list and create private repositories.
2. Add the Actions variable `REPO_FACTORY_ENABLED` with the value `true`.
3. In **Actions**, enable the **Create private repositories** workflow.

The workflow also supports manual dispatch, but the same enable variable and
secret are required. Never put the token directly in this repository.
