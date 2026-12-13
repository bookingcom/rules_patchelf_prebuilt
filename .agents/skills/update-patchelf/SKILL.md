---
name: update-patchelf
description: Update the patchelf version to the latest NixOS/patchelf GitHub release, updating source URLs, SHA-256 checksums, MODULE.bazel, and version.bzl.
---

# Update patchelf

Follow these steps to update `patchelf` to the latest upstream release:

1. **Check the latest `NixOS/patchelf` release**:
   ```bash
   LATEST_VERSION=$(curl -fsSL https://api.github.com/repos/NixOS/patchelf/releases/latest | jq -r '.tag_name | ltrimstr("v")')
   echo "Latest patchelf version: ${LATEST_VERSION}"
   ```
   Compare `${LATEST_VERSION}` with the version currently in `tools/patchelf_sources.bzl`. If it is already the same, no update is needed.

2. **Download the source archive and compute its SHA-256 checksum**:
   ```bash
   URL="https://github.com/NixOS/patchelf/releases/download/${LATEST_VERSION}/patchelf-${LATEST_VERSION}.tar.bz2"
   SHA256=$(curl -fsSL "${URL}" | sha256sum | awk '{print $1}')
   echo "URL: ${URL}"
   echo "SHA256: ${SHA256}"
   ```

3. **Update repository files for the single version**:
   - `tools/patchelf_sources.bzl`: Replace the `VERSIONS` entry with `"${LATEST_VERSION}"`, `url`, and `sha256`.
   - `MODULE.bazel`: Update `use_repo(patchelf_sources, "patchelf_sources_v${LATEST_VERSION}")`.
   - `patchelf_prebuilt/version.bzl`: Update the fallback version in `_get_version_and_is_prerelease()` to `"${LATEST_VERSION}"`.

4. **Verify**:
   - Run `bazel run --enable_bzlmod //.github/workflows:buildifier` to format Starlark/Bazel files, then `bazel run --enable_bzlmod //.github/workflows:buildifier.check` to verify.
   - Run `bazel test //...` in the repository root.
   - Run `bazel test //...` in `e2e/smoke`.
