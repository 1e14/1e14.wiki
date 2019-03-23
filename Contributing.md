Getting Started
---------------

1. `git clone https://github.com/1e14/1e14.git 1e14`
2. `npm i`
3. `grunt build`

Code Structure
--------------

The repo houses multiple modules, and so per-module grunt tasks make sure you don't have to build / test / etc. more than you've actually changed. These tasks are:

* postinstall-[module]: Links dependencies
* test-[module]: Runs tests
* build-[module]: Cleans build output, then lints, compiles, and runs tests
* build-quick-[module]: Cleans build output, then compiles
* bump-[module]: Bumps version. Option '--type' is passed on to `npm version` as patch / minor / major / etc.
* publish-[module]: Publishes package

Aggregate Grunt tasks
---------------------

Some grunt tasks affect all modules:

* clean-dist: Cleans build output
* clean-node-modules: Removes all dependencies
* clean-package-lock: Removes package-lock files. Necessary for linking to work.
* clean: Reverts repo to a clean start. Usually needed before re-running `npm i`
* ts: Compiles only
* test: Runs tests
* build-quick: Cleans build outputs, then compiles
* build: Cleans build outputs, then lints, compiles, and runs tests
* postinstall: Links dependencies

Code Style
----------

Follow established style. Webstorm config will be made available later.

Commit messages
---------------

Commit messages should answer the question *"What does this commit do?"* in a full sentence.

Example:

> Adds npm publish tasks to the grunt process
