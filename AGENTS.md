# AGENTS.md — arch-zfs-builder

Go server, Vue web UI and Kubernetes/Docker build runner that builds and serves Arch Linux `zfs-linux` and `zfs-utils`
packages. The documentation in `docs/` (Zensical, published to GitHub Pages) is the reference; read the page of the
area before changing it:

| Area | Page |
|---|---|
| Commands, checks before a commit, releases | `docs/development/index.md` |
| Packages, serving rules, Kubernetes, web UI conventions, OpenZFS support, package removal | `docs/development/architecture.md` |
| Build jobs: steps, runners and fakes, log lines the classifier needs, signatures, static binary, vercmp | `docs/development/builder.md` |
| Environment variables and flags, the repository directory | `docs/reference/configuration.md` |
| API, metrics | `docs/reference/api.md`, `docs/reference/metrics.md` |
| Failure categories, OpenZFS states, held-back updates | `docs/guides/` |

## Documentation

- `just docs` builds the site into `site/` like CI: `zensical build --clean --strict` (a broken link or anchor fails)
  and `scripts/check-terms.py`. `just docs-serve` previews it on http://localhost:8001 with live reload.
- Sections are folders, as in the navigation: `getting-started/` (install, first client), `guides/` (one goal from
  start to end), `reference/` (every option, the API, metrics), `development/` (how it works inside and why).
- The home page says what it is, why, and shows one example and the web UI; no defaults or edge cases.
- Links between pages are relative (`../guides/signing.md#set-it-up`, anchors as the site makes them).
- Notes use the site's admonitions (`!!! note`, `!!! warning "Title"`), not GitHub's `> [!NOTE]`; the README is for
  GitHub and keeps `> [!NOTE]`.
- `docs/javascripts/terms.js` links the first mention of a term on each page to the section that explains it. A new
  setting or concept with a section of its own gets an entry; `just docs` checks the targets. Write the term the same
  way everywhere, so it is found.

## Rules

- Before a commit: `go test ./...`, `gofmt -l .` (no output); with changes in `web/` also `just test-ui` and
  `just build-ui`; with changes in `docs/` also `just docs` (strict, fails on broken links).
- Update the docs with every change of behavior. A new page goes into the section of its kind and into `nav` in
  `zensical.toml`. Links to files outside `docs/` are absolute GitHub URLs.
- The builder's package installs must stay full upgrades (`pacman -Su`), never `-Sy` followed by `-S`.
- Keep the log lines `internal/compat` parses unchanged (`TestBuildLogIsUnderstoodByTheCompatClassifier`).
- Never pass `--skippgpcheck` to makepkg.
- No private host names, cluster IP addresses, local absolute paths or machine names in the repository; examples use
  `zfs.example.com`.
