What `pre-commit install --install-hooks` does:
* clone lorenzwalthert/precommit into its cache and give it a name starting with `repo...`. On macOS, that `repo...` lives in `~/.cache/pre-commit/`. 
* Then, it places an [installation script](https://github.com/pre-commit/pre-commit/blob/f5a98eb152947c71b98b5e6062ebd3b0c2db00b6/pre_commit/languages/r.py#L103) in that repo.
* Then, it runs that script with the working directory being where the script is located, roughly it runs `renv::restore()`.
* As part of running the installation script, it also writes an [activation script](), that will be executed from your project's working directly, which roughly is 1) change working directory to `repo...`, 2) `renv::load()` (which is similar to `renv::activate()`) and 3) change back to your projects working directory.

When you then run a hook, it [sets that activate script as your](https://github.com/pre-commit/pre-commit/blob/f5a98eb152947c71b98b5e6062ebd3b0c2db00b6/pre_commit/languages/r.py#L26) `.Rprofile` through an environment variable and executes the hook scripts.