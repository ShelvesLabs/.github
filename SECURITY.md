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

Plugins run code inside the Steam client and, when allowed, local services. A declared capability is not a sandbox, so "a plugin I installed can do X" is expected behavior, not a vulnerability; the same goes for a format extension you enabled. Reports are most useful in these areas:

### Host service (ShelvesHub)

- **Local control**: only the local user's own session may control the host service. Anything that lets another local user, a web page, a remote machine or an unauthenticated process control it is in scope.
- **Verification**: packages and updates are checked against their hash, and against their publisher's signature when they have one, before they are installed. Any way to make the host accept a tampered or downgraded artifact, skip a signature it expects, or skip verification is in scope.
- **Plugin install path**: installation, staging, rollback and removal must stay inside the expected plugin directories. Path traversal, symlink tricks, writes outside those directories, or files left world-writable are in scope.
- **Privileges**: the host never needs or runs as root. Any path that escalates privileges through the host is in scope.

### Format extensions

- **Consent and signature**: any way to install, enable or run a format extension without its own capability and the user's explicit consent, or from a source whose signature does not verify, is in scope. So is any way for an unsigned extension to get that capability while the host's developer mode is off.
- **Plugins it handles**: any way for a plugin packaged in another format to run without the user allowing it, or to get a capability the host did not show before it was allowed, is in scope.

### Plugins, packages and tools

- Code execution, injection or data exposure caused by a family plugin or package (for example through imported settings, catalogs or manifests).
- Supply-chain problems in published packages: build provenance, unexpected files in a published tarball, compromised dependencies.
- A catalog or source that can grant privileges, change capabilities or override the manifest inside a package.

### Out of scope

- Behavior of third-party plugins or third-party format extensions; report those to their authors.
- Problems that need an already compromised user account or physical access to an unlocked device, unless the host makes them worse.
- Denial of service that only affects your own session.
- Missing hardening headers or best-practice suggestions without a concrete impact (these are welcome as regular issues).
