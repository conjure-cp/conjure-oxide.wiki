- Make a fork.
- Create a branch on your fork, do not develop on main.
- Create a pull request as soon as you want others to be able to see your progress, comment, help.
- Keep the PR in draft status until you think it's ready to be merged.
- Assign PR to reviewer(s) when it's ready to be merged.
- We are happy to squash-merge, so feel free to push small commits to the PR. You can also tidy up the history (i.e. force-push) instead of a squash-merge if you choose to do that.


**When updating your fork, it is recommended to clean-build the project and its dependencies using `./clean.sh` then `cargo build`.**

## Integration tests

The integration tests require a working installation of [Conjure](https://github.com/conjure-cp/conjure) in your `$PATH`. If you also have ImageMagick installed - it is preinstalled on some Linuxes -  make sure Conjure is early in the path so it is used instead of ImageMagick's `conjure` command.

(To be expanded)
