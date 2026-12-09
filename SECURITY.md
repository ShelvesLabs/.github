# Security Policy

This is the default security policy for every repository in the `shelveslabs` organization. A repository may add details in its own `SECURITY.md`; the reporting channel stays the same.

## Reporting a vulnerability

**Do not open a public issue, pull request or discussion for a security problem.**

Report it privately through GitHub Security Advisories:

1. Open the affected repository on GitHub.
2. Go to **Security** > **Advisories** > **Report a vulnerability** (or use `https://github.com/<owner>/<repo>/security/advisories/new`).
3. Describe the problem, the affected version(s), the platform (OS, architecture) and the minimal steps to reproduce it. A proof of concept helps, but please do not include real credentials or other people's data.

If you are unsure which repository is affected, report it on the one you think is closest; the advisory can be moved to the right one.

## What to expect

- Reports are usually acknowledged within a few days. This is a small volunteer project, so there is no guaranteed response or fix time.
- We work with you on a fix in a private fork of the advisory and agree on a disclosure date. Credit is given in the advisory unless you prefer to stay anonymous.
- Fixes ship as a new release; the advisory is published once the release is available.

## Supported versions

Only the **latest release of each project** receives security fixes. Pre-releases and older versions are not patched; please update before reporting, and mention it if the problem only reproduces on an older version.

## Scope notes

Reports are most useful in these areas:

- Code execution, injection or data exposure caused by a published package or tool (for example through imported settings or manifests).
- Supply-chain problems in published packages: build provenance, unexpected files in a published tarball, compromised dependencies.

### Out of scope

- Behavior of third-party software that uses our packages; report those to their authors.
- Problems that need an already compromised user account or physical access to an unlocked device.
- Denial of service that only affects your own session.
- Missing hardening headers or best-practice suggestions without a concrete impact (these are welcome as regular issues).
