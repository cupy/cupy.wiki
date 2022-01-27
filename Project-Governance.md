|Role|Org. Membership Type|Org. Team|Privileges|
|----|---------------|----|----------|
|Admin|Owner|@cupy/maintainers, @cupy/code-owners|Admin, Push, CI Trigger|
|Comitter|Member|@cupy/external-committers, @cupy/code-owners|Push, CI Trigger|
|Reviewer|Member|-|CI Trigger|

Members of CuPy organization are required to:

* [Turn on two-factor authentication for your GitHub account](https://help.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
* Report to the CuPy project administrators when your GitHub account has been breached.

## CI Guide

The following continuous integration (CI) systems are integrated to pull requests.

* Tests automatically triggered for every push
  * **GitHub Actions**: tests coding style compliance, ROCm (build only), etc.
  * **ReadTheDocs**: tests that the docs can be rendered correctly.
* Tests manually triggered via test phrases
  * **FlexCI** (a.k.a. "pfnCI", `pfn-public-ci/*`): runs unit tests with CUDA
  * **Jenkins**: runs unit tests with ROCm

Reviewers (or higher) can trigger CIs by using a trigger phrase in pull requests.
Please do not trigger CIs regardlessly; although the test environment is carefully isolated, we don't want to run malicious code in our infrastructure.

Trigger phrases are:

* `/test [comma-separated test tags]` (e.g., `/test mini, head`): triggers FlexCI and Jenkins
* `run Jenkins please`: triggers Jenkins only

To trigger CIs, the visibility of the [CuPy organization membership](https://github.com/orgs/cupy/people) must be [set to Public](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership).