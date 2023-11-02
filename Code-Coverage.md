## Running Coverage

To generate coverage for a given rust crate, run `/etc/scripts/gen_coverage.sh` while inside that crate.
This script requires `rustup` and `jq` to be installed.


The coverage for all crates in this repository can be generated at once using `/etc/scripts/gen_coverage_all.sh`.

## Viewing Coverage

Coverage reports are placed in a `coverage` directory created adjacent to the `Cargo.toml` of the project.

Two types of coverage report are generated:

* `html` (for browser, and Github Actions).
* `lcov.info` (for code editors).


### HTML

Open `coverage/html/index.html` in a browser.

### VSCode

Use the [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters) plugin.

### Vim

Use the [vim-coverage](https://github.com/google/vim-coverage) plugin.

### Github Actions / PRs

Github Actions generates code coverage reports for the project on each commit and places these on GitHub Pages.
It also generates them for PRs.

The coverage of the latest commit on main can be found here:

| Crate | URL | 
| --- | ---| 
| Conjure Oxide | https://conjure-cp.github.io/conjure-oxide/coverage/latest/conjure-oxide |
| Minion | https://conjure-cp.github.io/conjure-oxide/coverage/latest/minion |
| Chuffed | https://conjure-cp.github.io/conjure-oxide/coverage/latest/chuffed |


See [GitHub Actions/Code Coverage](https://github.com/conjure-cp/conjure-oxide/wiki/Github-Actions#code-coverage).