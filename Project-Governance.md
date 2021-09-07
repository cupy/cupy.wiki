|Role|Org. Membership Type|Org. Team|Privileges|
|----|---------------|----|----------|
|Admin|Owner|@cupy/maintainers, @cupy/code-owners|Admin, Push, CI Trigger|
|Comitter|Member|@cupy/external-committers, @cupy/code-owners|Push, CI Trigger|
|Reviewer|Member|-|CI Trigger|

Members of CuPy organization are required to:

* [Turn on two-factor authentication for your GitHub account](https://help.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
* Report to the CuPy project administrators when your GitHub account has been breached.

## CI Guide

The following CIs are integrated to pull-requests.

* Automatic (triggered for every commit)
  * GitHub Workflow (`.github/workflows/pretest.yml`): test coding style compliance, etc.
  * ReadTheDocs (`docs/readthedocs.org:cupy`): test that the docs can be built correctly.
* Manual
  * Jenkins: run unit tests.
  * pfnCI (a.k.a. "FlexCI") (`pfn-public-ci/*`): run unit tests on CUDA 11.4+ / Windows.

Reviewers (or higher) can trigger "Manual" CIs by using a "trigger phrase" in pull-requests. Please do not trigger CIs regardlessly; although the test environment is carefully isolated, we don't want to run malicious code in our infrastructure.

Trigger phrases are:

* `pfnCI, test this please` or `Jenkins, test this please`: trigger Jenkins and pfnCI
* `pfnCI, run Jenkins please`: trigger Jenkins only
* `/test`: trigger pfnCI only

To trigger CIs, the visibility of the [CuPy organization membership](https://github.com/orgs/cupy/people) must be [set to Public](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership).

Currently we are migrating CUDA tests from Jenkins to pfnCI.