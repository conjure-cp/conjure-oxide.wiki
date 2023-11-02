This page documents the CI used in this project.


TODO 

## Code Coverage

Code coverage runs on every commit to this repo, and on pull requests.
It places coverage reports at `conjure-cp.github.io/conjure-oxide/coverage/<commit_hash>/<crate>`, where `<crate> = minion,chuffed,conjure-oxide`.

The coverage details for the latest commit on the main branch can be found by replacing `<commit_hash>` with `latest`.

| Crate | URL | 
| --- | ---| 
| Conjure Oxide | https://conjure-cp.github.io/conjure-oxide/coverage/latest/conjure-oxide |
| Minion | https://conjure-cp.github.io/conjure-oxide/coverage/latest/minion |
| Chuffed | https://conjure-cp.github.io/conjure-oxide/coverage/latest/chuffed |


For information on how to run coverage locally, see [Code Coverage](https://github.com/conjure-cp/conjure-oxide/wiki/Code-Coverage).

## Code formatting

At present, the format check checks if code is formatted, but does not fix this automatically.

### Git Hook for auto formatting

As a workaround, you can use git hooks on your local copy of the repository to auto-format changed rust files.

Create a file called `.git/hooks/pre-commit` with the following contents:

```bash
#!/usr/bin/env bash

# for all files, if it has extension .rs, run cargo fmt on it
for file in $(git diff --name-only --staged)
do
  # https://stackoverflow.com/questions/44217138/get-extension-of-files-in-bash
  ext="${file##*.}"
  if [[ "$ext" = "rs" ]]
  then
    rustfmt --unstable-features --skip-children "$file"
  else
    echo "rustfmt: skipping $file"
  fi

done

# have we changed any files
if [[ "$(git ls-files -m)" != "" ]]
then
  git add $(git ls-files -m)
fi

```

Git will run this script before every commit.

For more details, see [Git manual: Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks).