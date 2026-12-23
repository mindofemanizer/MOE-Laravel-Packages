# Repository Model

The standalone package repositories are authoritative for package source,
history, branches, tags, releases, and CI. This collection repository is only
the governance and integration workspace.

## Collection Role

- The 24 package directories are Git submodules declared in `.gitmodules`.
- A collection commit records the exact package commit to use; it does not
  replace the package repository's history.
- Package source changes belong in the corresponding standalone repository.
  Collection-level work may update documentation, CI, or an intentional
  submodule pointer, but must not silently rewrite package contents.
- Consumers should install packages from their standalone GitHub repositories,
  not from a checkout of this collection.

## Inventory Rule

The authoritative Laravel inventory is the 24 entries in `.gitmodules`. The
documentation tables and integration prompt must describe those same entries.
The untracked `MOE-Laravel-Packages-Test/` directory is a local harness and is
not part of the collection inventory.

## Safe Updates

Never force-push a package repository. Push the checked-out branch normally,
review package changes in that standalone repository, then update this
collection's submodule pointer only when that pointer is intentionally part of
the collection change.
