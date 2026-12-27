# Security policy

## Supported versions

Security fixes are applied to the latest commit on the default branch of this repository.

## Reporting a vulnerability

Please do not open a public issue for a suspected vulnerability. Use GitHub's private
vulnerability reporting form: open the **Security** tab of
[NotAFatalist/Lab-2](https://github.com/NotAFatalist/Lab-2) and choose
**Report a vulnerability**. Describe the affected version, the steps to reproduce the problem
and the possible impact. Do not attach real API keys, passwords or other live credentials.

You can expect an initial response within seven days. Once the issue is fixed, a coordinated
disclosure can be agreed in the private advisory.

## Handling leaked secrets

If a credential was committed by accident, revoke it at the provider first, then remove it
from the repository and its history. Deleting only the current line is not enough: the value
stays reachable in the Git history.
