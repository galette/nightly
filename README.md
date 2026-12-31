# Galette nightly builds

Every night, the `develop` branch of [Galette](https://github.com/galette/galette) and of
every active plugin of [galette-plugins](https://github.com/galette-plugins) is built and
published here, one release per project. They are all listed on
**https://galette.github.io/nightly/**.

| Release | Archive |
|---------|---------|
| [`galette`](https://github.com/galette/nightly/releases/tag/galette) | `galette-dev.tar.bz2` |
| `plugin-<slug>`, e.g. [`plugin-maps`](https://github.com/galette/nightly/releases/tag/plugin-maps) | `galette-plugin-<name>-dev.tar.bz2` |

**Nightly builds are not meant for production use.** They are for testing what is coming
next, and for reporting what breaks before it is released.

## Downloading

The links to give out are the galette.eu ones, which redirect here:

- https://galette.eu/download/galette-dev.tar.bz2
- https://galette.eu/download/plugins/galette-plugin-maps-dev.tar.bz2 (and so on for each plugin)

A project is only rebuilt when its `develop` branch has moved, so an archive may be several
days old. Its release notes give the commit it was built from and link the changes since
the last stable version.

## Verifying a download

Archives are not signed with GPG any more. Each one carries a build provenance attestation,
which ties it to the workflow of this repository that built it and to the commit it was
built from:

```sh
gh attestation verify galette-dev.tar.bz2 --repo galette/nightly
```

## How it works

[`.github/workflows/nightly.yml`](.github/workflows/nightly.yml) runs every night:

1. `bin/discover` lists the public, non-archived `plugin-*` repositories of galette-plugins,
   and keeps the projects whose `develop` has moved since their last nightly. Archiving a
   plugin drops its nightly, creating one adds it: nothing here has to be edited.
2. Galette is built with its own `bin/release`; each plugin with
   [`galette/.github/actions/release-plugin`](https://github.com/galette/.github/tree/main/actions/release-plugin)
   in `build-only` mode. Both attest the archive.
3. `bin/publish` replaces the archive and the notes of the project's release. Releases are
   prereleases created against `main`; their tags never move.
4. `bin/page` writes the page listing them from the releases, and deploys it on GitHub
   Pages. It runs every night, built or not, so the ages it shows stay right.
   The logo of a plugin is `images/plugins/<slug>.svg`, copied from
   [galette/icons](https://github.com/galette/icons/tree/main/plugins); a plugin without
   one is listed by its name only. Logos are listed in `.galette-icons.json`, and copied
   with `bin/galette-icons sync` of that repository.

Run the workflow by hand with `force` to rebuild everything, whether it changed or not.

The repository variable `NIGHTLY_PLUGINS`, a comma separated list of plugin slugs
(`oauth2,maps`), restricts the plugins built while they are being moved here from their own
repositories. Empty or absent, every active plugin is built.

## Immutable releases

Releases here are rewritten every night, which immutable releases forbid. This repository
must therefore stay **out of the organisation's immutable releases policy**: when the policy
is set to selected repositories, galette/nightly is never one of them. Should a release
here become immutable anyway, the workflow stops with an error saying so; deleting an
immutable release burns its tag name for good.
