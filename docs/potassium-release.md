# Potassium Release Runbook

This documents how to build and publish the Potassium CLI `pot` using the same
release shape as the metaBrain CLI: notarized macOS universal zip, Linux
archives, and Debian packages for the OpenCow APT repo.

Potassium source is currently private, so public release assets are published
from `OpenCow42/tool-releases` with tool-scoped tags such as
`potassium-0.1.0`.

Use local environment variables for private paths and builder identities. Do not
commit machine names, local network details, SSH host aliases, IP addresses, or
private filesystem topology to this public repository or to GitHub release notes.

## Release Checklist

1. Publish the exact source commit and its signed version tag to the GitHub source repository and the configured source mirror.
2. Build the universal macOS archive and the Linux archives and Debian packages from that commit. Sign and notarize the macOS binary.
3. Publish the archives, packages, and SHA-256 files in the public GitHub release. Download the published assets and check their digests.
4. Update and verify the Homebrew tap and the live APT repository. Record the source tag, public release, and both distribution commits in the handoff.

## Artifact Names

For version `0.1.0`:

```text
potassium-0.1.0-macos-universal.zip
potassium-0.1.0-macos-universal.zip.sha256
potassium-0.1.0-linux-x86_64.tar.gz
potassium-0.1.0-linux-x86_64.tar.gz.sha256
potassium-0.1.0-linux-aarch64.tar.gz
potassium-0.1.0-linux-aarch64.tar.gz.sha256
potassium_0.1.0_amd64.deb
potassium_0.1.0_amd64.deb.sha256
potassium_0.1.0_arm64.deb
potassium_0.1.0_arm64.deb.sha256
```

Place them under:

```text
$RELEASE_REPO/artifacts/potassium/<version>/
```

## Source Preflight

Set the release version to the value compiled into `pot`. Commit the intended
changes, validate the tests and generated reports, and use a clean checkout of
the release commit.

```bash
VERSION=0.1.0
cd "$SOURCE_REPO"
test -z "$(git status --porcelain)"
SOURCE_COMMIT=$(git rev-parse HEAD)
swift test --force-resolved-versions --skip '/live|KChatChannelMembersByIdsAPITests'
swift build --force-resolved-versions --product pot
test "$(swift run --skip-build pot version --format text)" = "$VERSION"
```

Sign the source tag. Push the release commit on the source release branch and
the version tag to GitHub and the configured mirror. Query each remote and confirm that the
tag, peeled to a commit, and the published source branch both resolve to
`SOURCE_COMMIT`. Build from that commit with the checked-in
`Package.resolved`. Run separately authorized integration tests as needed.

## macOS Universal Zip

Use the selected Xcode on Apple silicon. The combined SwiftPM build with
`--arch arm64 --arch x86_64` was verified with Xcode 27.3 for Potassium 0.1.0.
Set `SOURCE_REPO`, `RELEASE_REPO`, `VERSION`, and `SOURCE_COMMIT` from the
source preflight. Load `SIGN_IDENTITY`, `NOTARY_KEY_PATH`, `NOTARY_KEY_ID`, and
`NOTARY_ISSUER_ID` from the operator's private configuration. Select the
Developer ID Application identity by fingerprint when multiple identities are
installed.

```bash
set -euo pipefail

DIST="$RELEASE_REPO/artifacts/potassium/$VERSION"
BUILD_ROOT=$(mktemp -d "${TMPDIR:-/tmp}/potassium-macos.XXXXXX")
REL="potassium-$VERSION-macos-universal"
STAGE="$BUILD_ROOT/$REL"
ZIP="$DIST/$REL.zip"

mkdir -p "$STAGE/bin" "$DIST"
cd "$SOURCE_REPO"
test "$(git rev-parse HEAD)" = "$SOURCE_COMMIT"
test -z "$(git status --porcelain)"
xcodebuild -version
swift --version

swift build --force-resolved-versions -c release --product pot \
  --arch arm64 --arch x86_64 --scratch-path "$BUILD_ROOT/build"
bin_dir=$(swift build --force-resolved-versions -c release \
  --arch arm64 --arch x86_64 --scratch-path "$BUILD_ROOT/build" --show-bin-path)
install -m 0755 "$bin_dir/pot" "$STAGE/bin/pot"
xcrun lipo -archs "$STAGE/bin/pot" | awk '
  { for (i = 1; i <= NF; i++) seen[$i] = 1 }
  END { exit !(seen["arm64"] && seen["x86_64"]) }
'
install -m 0644 README.md "$STAGE/README.md"
printf 'Potassium %s\nCommit: %s\nBuilt: %s\n' \
  "$VERSION" "$SOURCE_COMMIT" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" > "$STAGE/SOURCE.txt"

codesign --force --timestamp --options runtime --sign "$SIGN_IDENTITY" "$STAGE/bin/pot"
codesign --verify --strict --all-architectures "$STAGE/bin/pot"
test "$(/usr/bin/arch -arm64 "$STAGE/bin/pot" version --format text)" = "$VERSION"
test "$(/usr/bin/arch -x86_64 "$STAGE/bin/pot" version --format text)" = "$VERSION"

ditto -c -k --norsrc --keepParent "$STAGE" "$ZIP"
xcrun notarytool submit "$ZIP" --wait --timeout 30m --output-format json \
  --key "$NOTARY_KEY_PATH" --key-id "$NOTARY_KEY_ID" --issuer "$NOTARY_ISSUER_ID" \
  | tee "$BUILD_ROOT/notarization.json"
jq -e '.status == "Accepted"' "$BUILD_ROOT/notarization.json"
(cd "$DIST" && shasum -a 256 "$REL.zip" > "$REL.zip.sha256")
```

The x86_64 version check uses Rosetta on Apple silicon. If Rosetta is
unavailable, run that check on an Intel Mac before publication. Keep the
notarization receipt in the private release record. ZIP archives use Apple's
online notarization ticket.

## Linux Archives And Debs

Build on native Ubuntu builders, one for x86_64 / Debian `amd64` and one for
ARM64 / Debian `arm64`. Keep the private builder names and network details in
local shell variables only.

Stage a clean source archive from the Potassium repo:

```bash
# Set REMOTE_X86, REMOTE_ARM, and an unused REMOTE_BUILD_DIR locally.
cd "$SOURCE_REPO"
git archive "$SOURCE_COMMIT" | ssh "$REMOTE_X86" "mkdir '$REMOTE_BUILD_DIR' && tar -xf - -C '$REMOTE_BUILD_DIR'"
git archive "$SOURCE_COMMIT" | ssh "$REMOTE_ARM" "mkdir '$REMOTE_BUILD_DIR' && tar -xf - -C '$REMOTE_BUILD_DIR'"
```

Run this build script on each native Linux builder from the staged source
directory:

```bash
set -euo pipefail

# Set VERSION and SOURCE_COMMIT to the values from the source preflight.
SRC="$PWD"
DIST="$SRC/dist"
BUILD_ROOT=$(mktemp -d)

case "$(uname -m)" in
  x86_64|amd64) platform_slug=linux-x86_64; deb_arch=amd64 ;;
  aarch64|arm64) platform_slug=linux-aarch64; deb_arch=arm64 ;;
  *) echo "Unsupported Linux architecture: $(uname -m)" >&2; exit 1 ;;
esac

archive_name="potassium-$VERSION-$platform_slug"
archive_dir="$BUILD_ROOT/$archive_name"
archive_path="$DIST/$archive_name.tar.gz"
deb_name="potassium_${VERSION}_${deb_arch}"
deb_root="$BUILD_ROOT/$deb_name"
deb_path="$DIST/$deb_name.deb"

mkdir -p "$DIST" "$archive_dir/bin" "$deb_root/DEBIAN" \
  "$deb_root/usr/bin" "$deb_root/usr/share/doc/potassium"

swift build --force-resolved-versions -c release --product pot --static-swift-stdlib
bin_dir="$(swift build --force-resolved-versions -c release --show-bin-path)"
built_binary="$bin_dir/pot"
test -x "$built_binary"

install -m 0755 "$built_binary" "$archive_dir/bin/pot"
strip "$archive_dir/bin/pot"
install -m 0644 README.md "$archive_dir/README.md"
printf 'Potassium %s\nCommit: %s\nPlatform: %s\nBuilt: %s\n' \
  "$VERSION" "$SOURCE_COMMIT" "$platform_slug" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  > "$archive_dir/SOURCE.txt"

tar -C "$BUILD_ROOT" -czf "$archive_path" "$archive_name"
(cd "$DIST" && sha256sum "$(basename "$archive_path")" > "$(basename "$archive_path").sha256")

install -m 0755 "$archive_dir/bin/pot" "$deb_root/usr/bin/pot"
install -m 0644 README.md "$deb_root/usr/share/doc/potassium/README.md"
printf 'Potassium %s\nCommit: %s\nPlatform: %s\nBuilt: %s\n' \
  "$VERSION" "$SOURCE_COMMIT" "$platform_slug" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  > "$deb_root/usr/share/doc/potassium/SOURCE.txt"

installed_size="$(du -sk "$deb_root/usr" | awk '{print $1}')"
mkdir debian
cat > debian/control <<'EOF'
Source: potassium
Section: utils
Priority: optional
Maintainer: OpenCow42 <noreply@github.com>

Package: potassium
Architecture: any
Description: Infomaniak suite command line client
EOF
depends="$(dpkg-shlibdeps -O -e"$deb_root/usr/bin/pot" | sed -n 's/^shlibs:Depends=//p')"
test -n "$depends"
cat > "$deb_root/DEBIAN/control" <<EOF
Package: potassium
Version: $VERSION
Section: utils
Priority: optional
Architecture: $deb_arch
Depends: $depends
Installed-Size: $installed_size
Maintainer: OpenCow42 <noreply@github.com>
Description: Infomaniak suite command line client
 Potassium provides the pot command line tool for Infomaniak public APIs,
 including kDrive, kChat, Mail, and URL shortener operations.
EOF

dpkg-deb --root-owner-group --build "$deb_root" "$deb_path"
(cd "$DIST" && sha256sum "$(basename "$deb_path")" > "$(basename "$deb_path").sha256")

test "$("$archive_dir/bin/pot" version --format text)" = "$VERSION"
(
  cd "$DIST"
  sha256sum -c "$(basename "$archive_path").sha256"
  sha256sum -c "$(basename "$deb_path").sha256"
)
dpkg-deb -I "$deb_path"
dpkg-deb -c "$deb_path" | grep '/usr/bin/pot$'
```

If a private builder has local Git configuration that interferes with private
SwiftPM dependency fetches, isolate the SwiftPM command from that config in the
local operator notes. Do not document the builder name or network details in
the public runbook.

Observed Linux warning from Swift static Foundation:

```text
warning: the use of `mktemp' is dangerous, better use `mkstemp' or `mkdtemp'
```

That warning comes from the Swift static runtime archive, not Potassium source.

Copy the artifacts and checksum files back from both builders:

```bash
DIST="$RELEASE_REPO/artifacts/potassium/$VERSION"
mkdir -p "$DIST"
scp "$REMOTE_X86:$REMOTE_BUILD_DIR/dist/"* "$DIST/"
scp "$REMOTE_ARM:$REMOTE_BUILD_DIR/dist/"* "$DIST/"
(cd "$DIST" && shasum -a 256 -c ./*.sha256)
```

## Publish In Tool-Releases

Commit the artifacts, checksums, and updated release documentation to
`OpenCow42/tool-releases` and push the release commit. Create the draft against
that commit, inspect the assets and release notes, then publish it.

```bash
cd "$RELEASE_REPO"
DIST="artifacts/potassium/$VERSION"
RELEASE_TAG="potassium-$VERSION"
RELEASE_COMMIT=$(git rev-parse HEAD)

gh release create "$RELEASE_TAG" "$DIST"/* --draft \
  --repo OpenCow42/tool-releases --target "$RELEASE_COMMIT" \
  --title "Potassium $VERSION" --notes-file "$NOTES_FILE"
gh release edit "$RELEASE_TAG" --repo OpenCow42/tool-releases --draft=false

downloads=$(mktemp -d)
gh release download "$RELEASE_TAG" --repo OpenCow42/tool-releases --dir "$downloads"
(cd "$downloads" && shasum -a 256 -c ./*.sha256)
```

Check the published archive on a clean macOS machine before updating Homebrew.
Confirm that the release page shows the universal ZIP, matching Linux archives
and packages, and their checksums.

## Homebrew Tap Follow-Through

Update `Formula/potassium.rb` in `OpenCow42/homebrew-tap` with the published
macOS ZIP URL and its verified SHA-256. Keep the existing install instructions
and update the version assertion to request text output explicitly.

```ruby
test do
  assert_equal version.to_s, shell_output("#{bin}/pot version --format text").strip
  assert_match "Potassium", shell_output("#{bin}/pot --help")
end
```

Run `brew style Formula/potassium.rb`, then commit and push the formula. In a
clean client or tap checkout, update the tap, fetch the release, then install
or upgrade it. Confirm the installed executable reports the release version.
Homebrew 7 may require trust on a fresh checkout. After reviewing the published
formula, grant trust to this formula with `brew trust --formula opencow42/tap/potassium`.

```bash
brew tap opencow42/tap
brew update
brew fetch --force opencow42/tap/potassium
if brew list --versions opencow42/tap/potassium >/dev/null 2>&1; then
  brew upgrade opencow42/tap/potassium
else
  brew install opencow42/tap/potassium
fi
test "$("$(brew --prefix opencow42/tap/potassium)/bin/pot" version --format text)" = "$VERSION"
brew test opencow42/tap/potassium
```

## APT Repo Follow-Through

Copy the verified Debian packages into `OpenCow42/apt-repo`. Regenerate the
plain and gzip indexes for both architectures in `ubuntu24.04`,
`ubuntu26.04`, and `stable`. Generate each `Release` from a staging directory
that contains its updated indexes.

```bash
cd "$APT_REPO"
ARTIFACT_DIR="$RELEASE_REPO/artifacts/potassium/$VERSION"
metadata_stage=$(mktemp -d)
mkdir -p pool/main/p/potassium
for arch in amd64 arm64; do
  cp "$ARTIFACT_DIR/potassium_${VERSION}_$arch.deb" pool/main/p/potassium/
done

for suite in ubuntu24.04 ubuntu26.04 stable; do
  for arch in amd64 arm64; do
    index="dists/$suite/main/binary-$arch/Packages"
    mkdir -p "$(dirname "$index")"
    dpkg-scanpackages --arch "$arch" pool > "$index"
    gzip -n -c "$index" > "$index.gz"
  done
  mkdir "$metadata_stage/$suite"
  cp -R "dists/$suite/main" "$metadata_stage/$suite/"
  apt-ftparchive release "$metadata_stage/$suite" > "dists/$suite/Release"
done
```

Commit and push the packages and metadata. Wait for the GitHub Pages deployment.
Check that all six live `Packages.gz` indexes at
[OpenCow APT](https://opencow42.github.io/apt-repo) advertise `potassium` at
`$VERSION` with the expected architecture, filename, and SHA-256. Verify that
the live `Release` records each index checksum and the package URLs return
the expected bytes. On a clean Ubuntu client, check the candidate version with
`apt-cache policy potassium`, install it, and verify
`/usr/bin/pot version --format text`.
