[rstninja]: http://rst.ninjs.org/

This page describes the deployment process for D3R onto nif1.

**NOTE: THESE INSTRUCTIONS ARE FOR DOING A RELEASE ONLY AND NOT FOR REGULAR COMMITS**

### NOTE: Releases should be done from **master** branch. 

# Testing

Before deploy verify code is working by invoking:

```Bash
make coverage
```
The above command runs the unit tests and calculates code coverage of the unit tests.  

```Bash
 make test
````
All tests should pass

```Bash
make lint
```
Lint should not complain

# Committing code

Before doing a release, the code must be assigned a new version, committed to github, and tagged in the github repo.  

First run **git tag** to find the latest version.  Pick the next highest version number.  The tags in github start with **v** because versions cannot start with numeric value.  

**git tag example:**

```Bash
$ git tag
v0.2.0
v0.3.0
v0.4.0
```

Now update the **VERSION** with a new version.  Omit the **v** when setting the version. 
Commit the above changes and push to **master**:

```Bash
git commit -m 'message...' VERSION
git push origin master
```

# Tagging code

Now tag source with version:

```Bash
git tag -a v0.4.0 -m 'Information describing release'
```

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v0.4.0
```

# Create distributable binaries

From D3R source tree generate the wheel and tar.gz files

```Bash
make dist
```
Under **dist/** will be files such as these:

```Bash
TODO
```

# Documenting release on github

**Be sure to add release notes to HISTORY.rst file in source tree and be sure the text is in restructured text format otherwise it will fail to install on [PyPI][pypi]. To check text [paste it into this site][rstninja]**

1. From https://github.com/slash-segmentation/deep3m click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **HISTORY.rst**.
1. Attach distributable binaries created above to release via the **Attach binaries** link on the page.
1. Click publish release.

