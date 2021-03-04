|Role|Org. Membership Type|Org. Team|Privileges|
|----|---------------|----|----------|
|Admins|Owner|@cupy/maintainers, @cupy/code-owners|Admin, Push, CI Trigger|
|Comitter|Member|@cupy/external-committers, @cupy/code-owners|Push, CI Trigger|
|Reviewer|Member|-|CI Trigger|

Members of CuPy organization are required to:

* [Turn on two-factor authentication for your GitHub account](https://help.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
* Report to the CuPy project administrators when your GitHub account has been breached.

## Reviewers

Reviewers can trigger CIs in pull-requests using `pfnCI, test this please` phrase.

To trigger CIs, the visibility of the [CuPy organization membership](https://github.com/orgs/cupy/people) must be [set to Public](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership).