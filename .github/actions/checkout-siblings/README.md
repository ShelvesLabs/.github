# Checkout sibling repositories

Clones each listed repository next to the current one and runs `pnpm install --frozen-lockfile --ignore-scripts` and `pnpm run build` in it, so a `link:../<repo>` dependency (`link:../../<repo>` from a subfolder) points at a built package when the job runs `pnpm install`. A consumer that depends on a version range of a sibling drops it from the list.

```yaml
- name: Checkout and build sibling repositories
  uses: shelveslabs/.github/.github/actions/checkout-siblings@main
  with:
    repositories: host
    app-client-id: ${{ vars.ORG_BOT_CLIENT_ID }}
    app-private-key: ${{ secrets.ORG_BOT_PRIVATE_KEY }}
```

Place it after `pnpm/action-setup` and `actions/setup-node`, and list the siblings in build order, including the ones a sibling links to itself. `build: "false"` only clones, for siblings whose files are read but not built. The token goes to `git` per command, never into a `.git/config`; without the App the clones are anonymous.

## Which commit of a sibling

A sibling is a name, or `name@ref` to take a branch, a tag or a full commit SHA:

```yaml
repositories: host ui@next shps@v1.2.0 formats@3f2a9c41d0b7e5a86c1f4d2e9b0a7c5d3e1f6a84
```

A public repository of another organization is written `owner/name`, with or without a ref, and is cloned as `../<name>` without the App's token, which reaches only this organization:

```yaml
repositories: open-gaming-tools/game-criteria data ui
```

A name alone follows the branch the run is for: the base branch of a pull request, otherwise the branch the run is on. A sibling that has a branch of that name is cloned there, so a pull request into `next` builds against the `next` of the siblings that have one; a sibling without it, and every sibling in a run on a tag or for a `release/*` branch, is cloned at its default branch. Write `data@release/0.1` to follow a sibling's release line.

Each sibling is checked out at one commit, with no branch. The job summary names that commit, one line per sibling, and the `commits` output gives them as `name@sha` (`owner/name@sha` for another organization's) separated by spaces.

## The organization's GitHub App

One App serves every workflow that needs more than the default token: this action, the repository settings, the `Prepare release` pull request, a package's GitHub release and the notice a plugin release sends to the catalog. Each workflow mints a one-hour token for just the repositories and permissions its step needs.

1. Organization settings → Developer settings → GitHub Apps → New GitHub App. Turn off the webhook and set the repository permissions **Administration**, **Contents**, **Issues** and **Pull requests** to read and write. Allow installation only on this account.
2. Note the **Client ID**, generate a private key and install the App on all repositories of the organization.
3. Store the variable `ORG_BOT_CLIENT_ID` and the secret `ORG_BOT_PRIVATE_KEY` (the whole `.pem`), then delete the local `.pem`. Where organization secrets and variables don't reach a repository, set both in the repository (`gh secret set` and `gh variable set` with `--repo`). A public repository can keep the key for its release and settings jobs in an environment open only to `main` and the `v*` tags (`gh secret set --env`), and pass its name as `environment` to those workflows.

If the other repositories can't use this repository's actions and workflows, set Settings → Actions → General → Access to "Accessible from repositories in the organization".
