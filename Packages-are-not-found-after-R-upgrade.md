For example if you see 

```
Error in loadNamespace(x) : there is no package called ‘docopt’
Calls: loadNamespace -> withRestarts -> withOneRestart -> doWithOneRestart
Execution halted

```

After an R minor or major upgrade, pre-commit may wants to use old and incompatible binaries. You need to destroy the invalid links and let pre-commit link these again with the correct version.

- remove offending package with version from {renv} cache. E.g. for the above, run `renv::purge('docopt')` and confirm the prompt. You may later have to do that again if other packages are not found.
- run `pre-commit clean` to delete the pre-commit cache.
- run pre-commit install --install-hooks
- try to commit again.
- if it fails, install the package manually with renv (so it's added to the cache) with `renv::install('docopt')`.
- try to commit again.