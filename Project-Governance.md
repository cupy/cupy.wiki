|Role|Org. Membership Type|Org. Team|Privileges|
|----|---------------|----|----------|
|Admin ("The Core Team")|Owner|@cupy/maintainers, @cupy/code-owners|Admin, Push, CI Trigger|
|Comitter|Member|@cupy/external-committers, @cupy/code-owners|Push, CI Trigger|
|Reviewer|Member|-|CI Trigger|

The role will be designated by consent of all members of the Core Team. Current members of the core team is as follows:

* @maehashi
* @asi1024
* @toslunar
* @emcastillo

All members of CuPy organization are required to:

* [Turn on two-factor authentication for your GitHub account](https://help.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
* Report to the CuPy project administrators when your GitHub account has been breached.

## Pull Request CI Guide

The following continuous integration (CI) systems are integrated to pull requests.

* Tests automatically triggered for every push
  * **GitHub Actions**: tests coding style compliance, ROCm (build only), etc.
  * **ReadTheDocs**: tests that the docs can be rendered correctly.
* Tests manually triggered via test phrases in pull-requests.
  * **FlexCI** (a.k.a. "pfnCI", `pfn-public-ci/*`): runs unit tests with CUDA
  * **Jenkins**: runs unit tests with ROCm

Only reviewers (or higher) can trigger CIs by using a trigger phrase in pull requests.
Those triggering tests are required to check the content of the pull request to make sure that malicious code is not included (although the test environment is isolated for each test run.)

Trigger phrases are:

* `/test [comma-separated test tags]` (e.g., `/test mini, head`): triggers FlexCI projects that matches the [tag](https://github.com/cupy/cupy/blob/master/.pfnci/config.tags.json) and Jenkins
* `/test skip`: Skip all FlexCI projects (i.e., this triggers Jenkins only)

To trigger CIs, the visibility of the [CuPy organization membership](https://github.com/orgs/cupy/people) must be [set to Public](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership).