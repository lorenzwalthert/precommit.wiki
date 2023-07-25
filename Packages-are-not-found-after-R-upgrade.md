## What happens if you install hooks

`pre-commit install --install-hooks` does (also triggered by `git commit` if hooks are not yet installed):
* clone lorenzwalthert/precommit into its cache and give it a name starting with `repo...`. On macOS, that `repo...` lives in `~/.cache/pre-commit/`. 
* Then, it places an [installation script](https://github.com/pre-commit/pre-commit/blob/f5a98eb152947c71b98b5e6062ebd3b0c2db00b6/pre_commit/languages/r.py#L103) in that repo.
* Then, it runs that script with the working directory being where the script is located, roughly it runs `renv::restore()`.
* As part of running the installation script, it also writes an [activation script](), that will be executed from your project's working directly, which roughly is 1) change working directory to `repo...`, 2) `renv::load()` (which is similar to `renv::activate()`) and 3) change back to your projects working directory.

When you then run a hook, it [sets that activate script as your](https://github.com/pre-commit/pre-commit/blob/f5a98eb152947c71b98b5e6062ebd3b0c2db00b6/pre_commit/languages/r.py#L26) `.Rprofile` through an environment variable and executes the hook scripts.


## Here is what you may see

For example if you see 

```
Error in loadNamespace(x) : there is no package called ‘docopt’
Calls: loadNamespace -> withRestarts -> withOneRestart -> doWithOneRestart
Execution halted

```

After an R minor or major upgrade, pre-commit may wants to use old and incompatible binaries / installed packages. 


## What you need to do 

You need to destroy the invalid links and let pre-commit link these again with the correct version.

- remove offending package with version from {renv} cache. E.g. for the above, run `renv::purge('docopt')` (does not matter from which working directory and if a renv is activated) and confirm the prompt. You may later have to do that again if other packages are not found. If this fails, continue with the next bullet.
- run `pre-commit clean` to delete the pre-commit cache.
- run pre-commit install --install-hooks
- try to commit again.
- if it fails, install the package manually with renv (so it's added to the cache) with `renv::install('docopt')`.
- try to commit again.