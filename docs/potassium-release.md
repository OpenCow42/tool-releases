# Potassium Release Runbook

This documents how to build and publish the Potassium CLI `pot` using the same
release shape as the metaBrain CLI: notarized macOS universal zip, Linux
archives, and Debian packages for the OpenCow APT repo.

Potassium source is currently private, so public release assets are published
from `OpenCow42/tool-releases` with tool-scoped tags such as
`potassium-0.0.2`.

Use local environment variables for private paths and builder identities. Do not
commit machine names, local network details, SSH host aliases, IP addresses, or
private filesystem topology to this public repository or to GitHub release notes.

## Artifact Names

For version `0.0.2`:

```text
potassium-0.0.2-macos-universal.zip
potassium-0.0.2-macos-universal.zip.sha256
potassium-0.0.2-linux-x86_64.tar.gz
potassium-0.0.2-linux-x86_64.tar.gz.sha256
potassium-0.0.2-linux-aarch64.tar.gz
potassium-0.0.2-linux-aarch64.tar.gz.sha256
potassium_0.0.2_amd64.deb
potassium_0.0.2_amd64.deb.sha256
potassium_0.0.2_arm64.deb
potassium_0.0.2_arm64.deb.sha256
```

Place them under:

```text
$RELEASE_REPO/artifacts/potassium/<version>/
```

## Preflight

From `$SOURCE_REPO`:

```bash
git status --short
git rev-parse HEAD
swift build -c debug
.build/debug/pot version
```

For `0.0.2`, the source commit was:

```text
9f1f3ad4bb8c29958f8894291ef3c53f60b7e8fc
```

The release build used PotassiumChannel exact `0.0.2` and `pot version`
returned `0.0.2`.

## macOS Universal Zip

Build on Apple silicon macOS with Swift 6.3 or newer. Public macOS release
archives must be Developer ID signed and notarized before upload.

Set these local variables before building:

```bash
SOURCE_REPO=/path/to/private/potassium
RELEASE_REPO=/path/to/tool-releases
VERSION=0.0.2
SIGN_IDENTITY=<developer-id-sha-or-name>
```

Load notarization credentials from your private local setup. Do not commit
credential file paths or account metadata into the public release repo.

Build, sign, notarize, and checksum:

```bash
set -euo pipefail

DIST="$RELEASE_REPO/artifacts/potassium/$VERSION"
BUILD_ROOT="${TMPDIR:-/tmp}/potassium-release-$VERSION-macos"
REL="potassium-$VERSION-macos-universal"

rm -rf "$BUILD_ROOT" "$DIST/$REL" "$DIST/$REL.zip" "$DIST/$REL.zip.sha256"
mkdir -p "$BUILD_ROOT" "$DIST/$REL/bin"
cd "$SOURCE_REPO"

for arch in arm64 x86_64; do
  scratch="$BUILD_ROOT/$arch"
  swift build -c release --product pot --arch "$arch" --scratch-path "$scratch"
done

arm_bin="$(swift build -c release --product pot --arch arm64 --scratch-path "$BUILD_ROOT/arm64" --show-bin-path)/pot"
x86_bin="$(swift build -c release --product pot --arch x86_64 --scratch-path "$BUILD_ROOT/x86_64" --show-bin-path)/pot"

lipo -create "$arm_bin" "$x86_bin" -output "$DIST/$REL/bin/pot"
chmod 0755 "$DIST/$REL/bin/pot"
lipo -info "$DIST/$REL/bin/pot"

install -m 0644 README.md "$DIST/$REL/README.md"
printf 'Potassium %s\nCommit: %s\nBuilt: %s\n' \
  "$VERSION" "$(git rev-parse HEAD)" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  > "$DIST/$REL/SOURCE.txt"

codesign --force --timestamp --options runtime --sign "$SIGN_IDENTITY" "$DIST/$REL/bin/pot"
codesign --verify --strict --verbose=2 "$DIST/$REL/bin/pot"

(
  cd "$DIST"
  COPYFILE_DISABLE=1 ditto -c -k --norsrc --keepParent "$REL" "$REL.zip"
)

xcrun notarytool submit "$DIST/$REL.zip" \
  --wait \
  --timeout 30m \
  <private-notary-credential-args>

(
  cd "$DIST"
  shasum -a 256 "$REL.zip" > "$REL.zip.sha256"
  shasum -a 256 -c "$REL.zip.sha256"
)

"$DIST/$REL/bin/pot" version
rm -rf "$DIST/$REL"
```

For `0.0.2`, Apple notarization returned `Accepted`. The notarization
submission ID is intentionally kept out of the public runbook.

Observed macOS linker warning:

```text
building for macOS-12.0, but linking with Swift dylibs built for newer version 13.0
```

That warning came from the local Swift toolchain and did not prevent signing,
notarization, or execution.

## Linux Archives And Debs

Build on native Ubuntu builders, one for x86_64 / Debian `amd64` and one for
ARM64 / Debian `arm64`. Keep the private builder names and network details in
local shell variables only.

Stage a clean source archive from the Potassium repo:

```bash
SOURCE_REPO=/path/to/private/potassium
REMOTE_X86=<private-x86_64-builder>
REMOTE_ARM=<private-arm64-builder>
REMOTE_BUILD_DIR=/tmp/potassium-release-0.0.2

cd "$SOURCE_REPO"
git archive HEAD | ssh "$REMOTE_X86" "rm -rf '$REMOTE_BUILD_DIR' && mkdir -p '$REMOTE_BUILD_DIR' && tar -xf - -C '$REMOTE_BUILD_DIR'"
git archive HEAD | ssh "$REMOTE_ARM" "rm -rf '$REMOTE_BUILD_DIR' && mkdir -p '$REMOTE_BUILD_DIR' && tar -xf - -C '$REMOTE_BUILD_DIR'"
```

Run this build script on each native Linux builder from the staged source
directory:

```bash
set -euo pipefail

VERSION=0.0.2
SRC="$PWD"
DIST="$SRC/dist"
BUILD_ROOT="$SRC/.build/release-linux-artifacts"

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

rm -rf "$DIST" "$BUILD_ROOT"
mkdir -p "$DIST" "$archive_dir/bin" "$deb_root/DEBIAN" \
  "$deb_root/usr/bin" "$deb_root/usr/share/doc/potassium"

swift build -c release --product pot --static-swift-stdlib
bin_dir="$(swift build -c release --product pot --show-bin-path)"
built_binary="$bin_dir/pot"
test -x "$built_binary"

install -m 0755 "$built_binary" "$archive_dir/bin/pot"
strip "$archive_dir/bin/pot"
install -m 0644 README.md "$archive_dir/README.md"
printf 'Potassium %s\nPlatform: %s\nBuilt: %s\n' \
  "$VERSION" "$platform_slug" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  > "$archive_dir/SOURCE.txt"

tar -C "$BUILD_ROOT" -czf "$archive_path" "$archive_name"
(cd "$DIST" && sha256sum "$(basename "$archive_path")" > "$(basename "$archive_path").sha256")

install -m 0755 "$archive_dir/bin/pot" "$deb_root/usr/bin/pot"
install -m 0644 README.md "$deb_root/usr/share/doc/potassium/README.md"
printf 'Potassium %s\nPlatform: %s\nBuilt: %s\n' \
  "$VERSION" "$platform_slug" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  > "$deb_root/usr/share/doc/potassium/SOURCE.txt"

installed_size="$(du -sk "$deb_root/usr" | awk '{print $1}')"
cat > "$deb_root/DEBIAN/control" <<EOF
Package: potassium
Version: $VERSION
Section: utils
Priority: optional
Architecture: $deb_arch
Depends: libc6, libstdc++6, libgcc-s1
Installed-Size: $installed_size
Maintainer: OpenCow42 <noreply@github.com>
Description: Infomaniak suite command line client
 Potassium provides the pot command line tool for Infomaniak public APIs,
 including kDrive, kChat, Mail, and URL shortener operations.
EOF

dpkg-deb --root-owner-group --build "$deb_root" "$deb_path"
(cd "$DIST" && sha256sum "$(basename "$deb_path")" > "$(basename "$deb_path").sha256")

"$archive_dir/bin/pot" version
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

Copy artifacts back using private local variables:

```bash
RELEASE_REPO=/path/to/tool-releases
REMOTE_X86=<private-x86_64-builder>
REMOTE_ARM=<private-arm64-builder>
REMOTE_BUILD_DIR=/tmp/potassium-release-0.0.2

scp "$REMOTE_X86:$REMOTE_BUILD_DIR/dist/"* "$RELEASE_REPO/artifacts/potassium/0.0.2/"
scp "$REMOTE_ARM:$REMOTE_BUILD_DIR/dist/"* "$RELEASE_REPO/artifacts/potassium/0.0.2/"
```

Verify locally:

```bash
cd "$RELEASE_REPO/artifacts/potassium/0.0.2"
for f in *.sha256; do
  shasum -a 256 -c "$f"
done
```

## Homebrew Tap Follow-Through

After creating the GitHub release, update the custom Homebrew tap formula to
use the macOS zip URL and checksum:

```ruby
class Potassium < Formula
  desc "Infomaniak suite command line client"
  homepage "https://github.com/OpenCow42/tool-releases"
  version "0.0.2"
  url "https://github.com/OpenCow42/tool-releases/releases/download/potassium-0.0.2/potassium-0.0.2-macos-universal.zip"
  sha256 "<macos-zip-sha256>"

  def install
    bin.install "bin/pot"
  end

  test do
    assert_equal "0.0.2", shell_output("#{bin}/pot version").strip
  end
end
```

## APT Repo Follow-Through

Copy the Debian packages into the public APT repo using local paths:

```bash
RELEASE_REPO=/path/to/tool-releases
APT_REPO=/path/to/apt-repo
VERSION=0.0.2

cd "$APT_REPO"
mkdir -p pool/main/p/potassium
cp "$RELEASE_REPO/artifacts/potassium/$VERSION/potassium_${VERSION}_amd64.deb" pool/main/p/potassium/
cp "$RELEASE_REPO/artifacts/potassium/$VERSION/potassium_${VERSION}_arm64.deb" pool/main/p/potassium/

for suite in ubuntu24.04 ubuntu26.04 stable; do
  mkdir -p "dists/$suite/main/binary-amd64" "dists/$suite/main/binary-arm64"
  dpkg-scanpackages --arch amd64 pool > "dists/$suite/main/binary-amd64/Packages"
  dpkg-scanpackages --arch arm64 pool > "dists/$suite/main/binary-arm64/Packages"
  gzip -kf "dists/$suite/main/binary-amd64/Packages"
  gzip -kf "dists/$suite/main/binary-arm64/Packages"
  apt-ftparchive release "dists/$suite" > "dists/$suite/Release"
done
```

Then commit and push the APT repo, and verify the published package metadata.

## Publish In Tool-Releases

From `$RELEASE_REPO`:

```bash
git add README.md docs/potassium-release.md artifacts/potassium/0.0.2
git commit -m "release: add potassium 0.0.2 artifacts"
git push origin main

gh release create potassium-0.0.2 \
  artifacts/potassium/0.0.2/* \
  --repo OpenCow42/tool-releases \
  --title "Potassium 0.0.2" \
  --notes-file "$NOTES_FILE"
```

If the release already exists, use:

```bash
gh release upload potassium-0.0.2 artifacts/potassium/0.0.2/* \
  --repo OpenCow42/tool-releases \
  --clobber
```
