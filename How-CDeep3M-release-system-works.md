[make]: https://www.gnu.org/software/make/
[bats]: https://github.com/sstephenson/bats

This page describes how CDeep3M releases work.

[Disclaimer](Disclaimer)

CDeep3M relies on a [Makefile][make] with several targets that package and deploy CDeep3M. 

# Overview

There are several important [make][make] targets that relate to the release of software. The following bullet points provide summary descriptions of what these targets do.

* **checkrepo**

* **updateversion**

* **test**

 * * Runs [bats][bats] (version 0.4.0) tests which are located in the `tests/` directory

* **dist**

* **release**
