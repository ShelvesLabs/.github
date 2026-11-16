# Contributing

This is the default guide for every `shelveslabs` repository; a repository with its own `CONTRIBUTING.md` uses that one, and its README covers setup.

## Making a change

For anything bigger than a small fix, open an issue first so we can agree on the approach. Questions go to [Discord](https://discord.gg/EChuVEDakk), and security problems are reported privately as [SECURITY.md](https://github.com/shelveslabs/.github/blob/main/SECURITY.md) says.

Branch from `main`, or from `release/X.Y` for a fix to a released line, and keep each pull request to one change. Before you push, run the repository's checks:

- **TypeScript:** `pnpm install`, `pnpm check`, `pnpm build`. pnpm is the package manager, and `pnpm-lock.yaml` the lockfile.
- **Python:** `uv sync`, the repository's tests (`uv run pytest` or `uv run python -m unittest discover`), `uv run ruff check`, `uv run ruff format --check`.
- **Rust:** `cargo fmt --check`, `cargo clippy`, `cargo test`.

Add or update tests for the behavior you change. `ci / validate` and `compliance / validate` must be green before review.

Pull requests are squash-merged, so the title becomes the commit and, in a package that publishes, its `CHANGELOG.md` line. Write it as [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), in the imperative and lowercase, without a final period, within 72 characters: `fix(service): keep running after a Steam restart`. A breaking change adds `!` after the type and says in the description what to do instead. Don't edit `CHANGELOG.md` or the version; both are set when a release is cut.

Everything committed is in English. Comments say why, not what. Don't turn off a lint rule to get CI to pass.

## Dependencies

Prefer no new runtime dependency, and explain any you add. Its license, and those of everything it pulls in, must be one of `MIT`, `MIT-0`, `ISC`, `0BSD`, `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0`, `CC0-1.0`, `Zlib`, `Unicode-3.0`, `BlueOak-1.0.0`, `PSF-2.0`, `Python-2.0`, `BSL-1.0` or `CDLA-Permissive-2.0`; `CC-BY-4.0` is accepted only for packages that ship data. The compliance workflow checks JS production dependencies, the runtime dependencies in a Python `uv.lock` and Rust crates against this list. An approved exception goes in the repository's `.github/license-exceptions.json`, one entry per package, with its exact version or `*`, after a maintainer agrees in an issue.

The repositories stay apart on purpose:

- `host` depends on nothing in the family, and `ui` never imports `host`.
- The hub knows plugins only through `host` and their manifests.
- `deck-shelves-core` never depends on a host, the hub or the Steam client, and only Deck Shelves and the plugins that extend it depend on `@deck-shelves/api`.
- Plugins depend on `host`, `ui` and `@deck-shelves/api`; `plugin-sdk`, `dev-host` and `conformance` are dev dependencies only.
- No cycles: when a package needs a few types of another, it declares a small local interface.

## Code from elsewhere

Third-party code comes in only under a compatible license, with its notice kept, and the pull request says where it came from. A known technique is reimplemented, not copied. Code written for, or depending on, other parties that change the client is not accepted. Format extensions are allowed: extensions for real plugin formats are third-party work and live outside the organization, and the repositories hold only an example and a test provider for made-up formats.

Your contribution is licensed under the repository's `LICENSE`. Commits need no sign-off.
