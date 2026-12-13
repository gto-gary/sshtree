# Releasing sshtree

How to cut a new release, end to end. Examples use `0.2.0`; substitute
the version you're releasing.

Versions follow [Semantic Versioning](https://semver.org/): while on
`0.x`, bump the minor (`0.2.0` → `0.3.0`) for new features or notable
changes, and the patch (`0.2.0` → `0.2.1`) for bug-fix-only releases.

## Prerequisites (one-time)

- **GoReleaser** installed: `go install github.com/goreleaser/goreleaser/v2@latest`
  (installs to `~/go/bin`, so that must be on your `PATH`:
  `export PATH="$HOME/go/bin:$PATH"` in `~/.zshrc`).
- The GitHub remote is named **`github`**, not `origin`
  (check with `git remote -v`).

## 1. Prepare the release commit

1. Set the new version in `internal/ui/version.go`:

   ```go
   var Version = "0.2.0"
   ```

   This is the fallback shown by a plain `go build`; release builds get
   the version from the git tag instead (via GoReleaser's `-ldflags`).

2. Add a section to `CHANGELOG.md`, just below `## [Unreleased]`, moving
   anything listed under Unreleased into it:

   ```markdown
   ## [0.2.0] - YYYY-MM-DD

   ### Added
   - ...

   ### Fixed
   - ...
   ```

3. Run the tests, then commit:

   ```sh
   go vet ./... && go test ./...
   git add internal/ui/version.go CHANGELOG.md
   git commit -m "Release 0.2.0"
   ```

## 2. Push and tag

```sh
git push github main                         # send the release commit
git tag -a v0.2.0 -m "Release 0.2.0"         # tag that commit
git push github v0.2.0                       # tags aren't pushed by default
```

- **`-a`** makes an *annotated* tag (records who, when, and a message);
  release tags should always be annotated.
- Tag names keep the leading **`v`** (Go convention).
- Once a tag is pushed, treat it as permanent: don't move or delete it.
  Go's module proxy and users may already have seen it. If something's
  wrong, fix it and release the next patch version instead.

**Check:** `git log --oneline --decorate -1` should show
`(HEAD -> main, tag: v0.2.0, github/main)` on the release commit.

## 3. Build the release files with GoReleaser

From the repo root:

```sh
goreleaser check             # validate .goreleaser.yml (optional)
goreleaser release --clean   # build everything into dist/
```

- `release: disable: true` in `.goreleaser.yml` means this **only
  builds**; it doesn't upload anything to GitHub.
- `--clean` deletes the previous `dist/` first (required if it exists).
- GoReleaser refuses to run if the working tree has uncommitted changes
  ("dirty state") or the current commit isn't tagged.

It produces, in `dist/`:

| File | Purpose |
| --- | --- |
| `sshtree_linux_amd64.tar.gz` | Linux, Intel/AMD |
| `sshtree_linux_arm64.tar.gz` | Linux, ARM |
| `sshtree_darwin_amd64.tar.gz` | macOS, Intel |
| `sshtree_darwin_arm64.tar.gz` | macOS, Apple Silicon |
| `checksums.txt` | SHA-256 of each archive, used by `install.sh` |

Everything else in `dist/` is GoReleaser's working output and isn't
uploaded. `dist/` is gitignored.

**Check:** `./dist/sshtree_linux_amd64_v1/sshtree` should show
`sshtree v0.2.0` in its banner.

## 4. Publish the GitHub release

1. Open <https://github.com/gto-gary/sshtree/releases/new>.
2. **Choose a tag:** pick the existing `v0.2.0` (don't type a new name;
   that would create a new tag).
3. **Title:** `v0.2.0`.
4. **Notes:** paste the version's section from `CHANGELOG.md`.
5. **Attach binaries:** drag in the five files from the table above.
   Wait for every upload to finish.
6. **Pre-release:** leave **unticked** (pre-releases are never "Latest",
   so `install.sh` would skip it).
7. **Set as the latest release:** make sure it's **ticked**.
8. Click **Publish release**.

**Check:**

- The releases page shows `v0.2.0` with a green **Latest** badge and the
  five assets.
- Install it the way users will, and confirm the banner shows the new
  version:

  ```sh
  curl -fsSL https://raw.githubusercontent.com/gto-gary/sshtree/main/install.sh | sh
  sshtree
  ```

`install.sh` downloads from whichever release is marked Latest, using
the archive names above, so it picks up the new release automatically.
If those names ever change in `.goreleaser.yml`, `install.sh` must
change too.

## 5. Update the AUR package (if published)

In the separate AUR package repo (e.g. `~/workspace/aur-sshtree`):

```sh
# in PKGBUILD: pkgver=0.2.0, pkgrel=1
updpkgsums                           # fetch the new tarball, update sha256sums
makepkg -si                          # build and install locally to test
makepkg --printsrcinfo > .SRCINFO    # regenerate metadata the AUR reads
git add PKGBUILD .SRCINFO
git commit -m "Update to 0.2.0"
git push origin master               # the AUR only accepts master
```

Bump only `pkgrel` (not `pkgver`) when changing the PKGBUILD without a
new sshtree version.

## Quick checklist

- [ ] `version.go` and `CHANGELOG.md` updated, tests pass, committed
- [ ] `git push github main`
- [ ] `git tag -a vX.Y.Z -m "Release X.Y.Z"` and `git push github vX.Y.Z`
- [ ] `goreleaser release --clean`
- [ ] GitHub release created from the tag, five assets attached, marked Latest
- [ ] `install.sh` installs the new version
- [ ] AUR package updated (if published)
