[make]: https://www.gnu.org/software/make/
[bats]: https://github.com/sstephenson/bats
[cat]: http://www.linfo.org/cat.html
[sed]: https://www.geeksforgeeks.org/sed-command-in-unix/

This page describes how CDeep3M releases work.

[Disclaimer](Disclaimer)

CDeep3M relies on a [Makefile][make] with several targets that package and deploy CDeep3M. 

# Overview

There are several important [make][make] targets that relate to the release of software. The following bullet points provide summary descriptions of what these targets do.

* **checkrepo**
   Verifies the git repo is the official **CDeep3M** repo by using the `git remote get-url origin` (added in git 2.7) command to get the repo url. 

* **updateversion**
   Prompts user for new version which is saved in the `VERSION` file

* **test**

   Runs [bats][bats] (version 0.4.0) tests which are located in the `tests/` directory

* **dist**

   This target packages CDeep3M into a tarball under the `dist/` directory and contains a lot of tasks. First this target copies over CDeep3M code (and `README.md`) into `dist/cdeep3m-<VERSION>/` directory. Then using [cat][cat], the `aws/motd` file is copied into that same directory and the `@@VERSION@@` keyword is replaced using the [sed][sed] command. Also using [cat][cat] the `aws/basic_cloudformation.json` file is copied to `dist/cdeep3m_<VERSION>_basic_cloudformation.json` and using [sed][sed] `@@VERSION@@` tag is replaced in the file. Using [sed][sed] the version and the [CloudFormation][cloudformation] link is updated in the `README.md` file. Finally the `dist/cdeep3m-<VERSION>/` is gzipped and tarred into a file named `dist/cdeep3m-VERSION.tar.gz`

* **release**
