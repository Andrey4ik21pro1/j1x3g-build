# LineageOS 14.1 CI for Samsung Galaxy J1 (2016) SM-J120H (`j1x3g`)

## Building from source

### Create directories:
```sh
mkdir lineage
cd lineage
```

### Init:
```sh
repo init --depth=1 --git-lfs -u https://github.com/LineageOS/android.git -b cm-14.1
mkdir -p .repo/local_manifests
cp local_manifest.xml .repo/local_manifests/j1x3g.xml
```

### Sync:
```sh
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags
```

### Apply patches
```bash
(cd device/samsung/j1x3g/patches && bash apply_sprd-diff.sh)
```

### Build:
```sh
source build/envsetup.sh
lunch lineage_j1x3g-userdebug
mka bacon -j2
```

The ROM zip is uploaded as the `lineage-14.1-j1x3g` GitHub Actions artifact for
90 days.
