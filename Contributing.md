- Make a fork.
- Create a branch on your fork, do not develop on main.
- Create a pull request as soon as you want others to be able to see your progress, comment, help.
- Keep the PR in draft status until you think it's ready to be merged.
- Assign PR to reviewer(s) when it's ready to be merged.
- We are happy to squash-merge, so feel free to push small commits to the PR. You can also tidy up the history (i.e. force-push) instead of a squash-merge if you choose to do that.

**When updating / creating your fork, make sure to initialise and update git submodules with `./tools/update-submodules.sh`.**

* To prevent unknown unknowns, skim the documentation and [What We Didn't Do](https://github.com/conjure-cp/conjure-oxide/wiki/What-We-Didn't-Do).

## Improving Compilation Speed

Installing [sccache](https://github.com/mozilla/sccache) improves compilation speeds of this project by caching crates and C/C++ dependencies system-wide. This makes a huge difference, especially with Minion and other C dependencies.

* Install [sccache](https://github.com/mozilla/sccache) and follow the setup instructions for Rust. Minion detects and uses sccache out of the box, so no C++ specific installation steps are required.

## System Requirements

Currently, we require Linux or MacOS for developing and running this project. Windows users should install [WSL](https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password), and then follow the Linux Ubuntu instructions below:

* We assume the latest version of stable Rust, installed using [Rustup](https://www.rust-lang.org/tools/install).
  - On St Andrews CS Systems, this can be installed as normal, but may need to be reinstalled when switching computers.

* MacOS users must have a working installation of XCode Command Line Tools (installable using `xcode-select --install`, but you probably already have it if you have `brew` installed)

* Linux users must have a working C++ compilation toolchain:
  - For Debian and Ubuntu users, this can be installed by doing `sudo apt update && sudo apt install build-essential`.
  - This is preinstalled on St Andrews CS Systems.

* We also require a working installation of [Conjure](https://github.com/conjure-cp/conjure). If you also have ImageMagick 
  installed - it is preinstalled on some Linuxes -  make sure Conjure is early in the path so it is used instead of ImageMagick's `conjure` 
  command.

    - On St Andrews CS Systems, this should be installed to `/cs/home/<username>/usr/bin` as documented on the [Wiki](https://wiki.cs.st-andrews.ac.uk/index.php?title=Linux_Lab_PC_Software#Building_software_for_yourself).


(To be expanded)
