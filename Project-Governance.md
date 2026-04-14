## Roles in the Project

|Role|[Organization Membership](https://github.com/orgs/cupy/people)|Organization Teams|Repository Privileges|
|----|---------------|----|----------|
|Admin|Owner|@cupy/maintainers, [@cupy/code-owners](https://github.com/orgs/cupy/teams/code-owners)|Admin, Push, CI Trigger|
|Committer|Member|@cupy/external-committers, [@cupy/code-owners](https://github.com/orgs/cupy/teams/code-owners)|Push, CI Trigger|
|Reviewer|Member|-|CI Trigger|
|Contributor|-|-|-|

**Admin**, also known as the Core Team, is responsible for all decisions made in the CuPy project. Current members are as follows:

* @kmaehashi
* @asi1024
* @toslunar

**Committer** and **Reviewer** roles will be designated to active community participants by the consent of all members of the Core Team.

The term "the Development Team" refers to a group of members with Admin, Committer, and Reviewer roles.

All members of the Development Team are required to:

* [Turn on two-factor authentication for your GitHub account](https://help.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
* Report to one of the **Admin** members when your GitHub account has been breached.

## Pull Request CI Guide

The following continuous integration (CI) systems are integrated to pull requests.

* CPU CIs: automatically triggered for every push
  * **GitHub Actions (GitHub-hosted runner)**: tests coding style compliance, compilation, docs build, etc.
  * **ReadTheDocs**: tests that the docs can be rendered correctly
* GPU CIs: manually triggered via test phrases in pull-requests (see [CI configuration](https://github.com/cupy/cupy/tree/main/.pfnci) for details)
  * **PFN CI** (`pfn-public-ci/*`): for CUDA
  * **GitHub Actions (self-hosted runner)**: for ROCm

Only reviewers (or higher) can trigger CIs by using a trigger phrase in pull requests.
Those triggering tests are required to check the content of the pull request to make sure that malicious code is not included (although the test environment is isolated for each test run.)

Trigger phrases are:

* `/test [comma-separated test tags (evaluated as AND condition)]` (e.g., `/test mini`): triggers PFN CI projects that matches the [tag](https://github.com/cupy/cupy/blob/master/.pfnci/config.tags.json)
* `/test rocm`: triggers GitHub Actions (self-hosted runner).
* `/test skip`: skips all GPU CIs
* `/test force-skip`: ignore all test failures in previous `/test` executions - only use this when you are confident that the failure is unrelated to the pull request!

To trigger CIs, the visibility of the [CuPy organization membership](https://github.com/orgs/cupy/people) must be [set to Public](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership).