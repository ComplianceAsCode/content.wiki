# Contributing to SSG

## Ways to Contribute

There are many ways you can contribute to the SCAP Security Guide project:

* **Providing feedback**
* **Fix a bug** 
* **Implement a new feature**
* **[Write XCCDF content](https://github.com/OpenSCAP/scap-security-guide/wiki/Writing-XCCDF-Content)**
* **[Write OVAL content](https://github.com/OpenSCAP/scap-security-guide/wiki/Writing-OVAL-Content)**
* **Test SSG content** and [report any bugs](https://github.com/OpenSCAP/scap-security-guide/wiki/How-to-Report-an-Issue) that you find. 
* **Write unit tests** for SSG.
* **[Review pull requests](https://github.com/OpenSCAP/scap-security-guide/pulls)**, give feedback to the pull request authors, and merge approved pull requests.

### Providing Feedback

**Bugs** 

Be sure to search existing issues [bug fixes] first. Include steps to consistently reproduce the problem, actual vs. expected results, any output from your terminal, your OS version, and the version of scap-security-guide package in which the issue appears.

[Read more guidelines for filing bug reports here.](https://github.com/OpenSCAP/scap-security-guide/wiki/Reporting-Issues)

**Feature Requests** 

Please first check our [Enhancements](https://github.com/OpenSCAP/scap-security-guide/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement) to see if the feature request already exists. If not, request a new feature.


### Submitting a pull request

**Before you start coding**, join the [SCAP Security Guide mailing list](https://lists.fedorahosted.org/mailman/listinfo/scap-security-guide), introduce yourself, and let us know what you would like to work on.

To initiate a pull request, see [Contributing Code](#contributing-code) below.


### Contributing Code

Before submitting any pull request, please make sure to:

1. [Create a fork](https://github.com/OpenSCAP/scap-security-guide/wiki/SSG-on-GitHub-Primer#forking-ssg) of the OpenSCAP/scap-security-guide repository.
2. Discuss any major changes or questions in the OpenSCAP mailing list.
3. Test your changes of new [XCCDF](https://github.com/OpenSCAP/scap-security-guide/wiki/Testing-XCCDF-Content) or [OVAL](https://github.com/OpenSCAP/scap-security-guide/wiki/Testing-OVAL-Content) content.
4. [Validate](https://github.com/OpenSCAP/scap-security-guide/wiki/Building-from-Source)  that the OVAL or XCCDF content is valid content.
5. If needed, [rebase your local repository](https://github.com/OpenSCAP/scap-security-guide/wiki/SSG-on-GitHub-Primer#rebasing) to keep it up-to-date with the `master` and prevent any merge conflicts.
6. Follow the [Pull Request Guide](https://github.com/OpenSCAP/scap-security-guide/wiki/SSG-on-GitHub-Primer#generating-pull-requests).

 
## The Code Review Process

SSG project committers are responsible for reviewing all pull requests, providing feedback, and
ultimately merging code into the `master` branch.

Once you've opened a pull request, a committer will respond with an initial set of comments or merge your code. If no one reviews or responds to your pull request, please email the OpenSCAP mailing list.

Once your pull request is merged, it will appear in the next release of the SCAP Security Guide!

**Interested in becoming a committer?** See the [OpenSCAP Committer Guide](https://github.com/OpenSCAP/scap-security-guide/wiki/OpenSCAP-Committer-Guide)
for details. Committers are expected to review pull requests and providing feedback and suggestions on the
direction of the project.

Even if you're not a committer, you're still welcome to give feedback on any pull request!

## [Current Contributors](https://github.com/OpenSCAP/scap-security-guide/wiki/Contributors)