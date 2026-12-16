# LineageOS 14.1 CI for Samsung Galaxy J1 (2016) SM-J120H (`j1x3g`)

This directory is intended to be pushed as its own GitHub repository (for example
`Andrey4ik21pro1/j1x3g-build`).

## Required repositories

Push the prepared device tree to GitHub under the same account:

- `android_device_samsung_j1x3g` (branch `cm-14.1`) — from
  `staging/device/samsung/j1x3g`
  (it already contains the J1-adjusted common part in `common/`)

`local_manifest.xml` assumes it is located at
`Andrey4ik21pro1/android_device_samsung_j1x3g`. If the account/repo name
differs, edit `local_manifest.xml` before pushing.

The kernel is fetched from `IKGapirov/android_kernel_samsung_j1x3g` branch
`lineage-14.1` into `kernel/samsung/j1x3g`.

`local_manifest.xml` already lists the extra dependencies from
`device/samsung/j1x3g/lineage.dependencies`. If one of them is already present in
the LineageOS `cm-14.1` manifest (which causes a duplicate-path error), remove
that entry from `local_manifest.xml`.

## Local CI build

```sh
repo init --depth=1 -u https://github.com/LineageOS/android.git -b cm-14.1
mkdir -p .repo/local_manifests
cp local_manifest.xml .repo/local_manifests/j1x3g.xml
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
breakfast lineage_j1x3g-userdebug
mka bacon -j2
```

The ROM zip is uploaded as the `lineage-14.1-j1x3g` GitHub Actions artifact for
14 days.

## Notes / TODO

- The build uses kernel source from `kernel/samsung/j1x3g`.
- Vendor blobs for `vendor/samsung/j1x3g` still need to be extracted from the
  SM-J120H stock ROM (or based on the j3xlte vendor repo). The device tree
  inherits `vendor/samsung/j1x3g/j1x3g-vendor.mk` with `inherit-product-if-exists`,
  so the first compile test can run without it, but the resulting ROM will not
  be fully functional until blobs are added.
- `sprd-diff` patches are intentionally not applied for the first build.
- `djeman/android_vendor_sprd` is DMCA-blocked on GitHub, so the manifest uses the
  `ReQoRB/android_vendor_sprd` (`cm-14.1`) mirror. If it disappears, fork/copy it
  into our own repo and update `local_manifest.xml`.
- FM radio, IMS/VoLTE, camera sensors and RIL class are TODO/verify items.
