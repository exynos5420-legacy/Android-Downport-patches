# CM7 downport patches: Galaxy Tab S 10.5 LTE (chagalllte, SM-T805, Exynos 5420)

Patches against the CM7 (Android 2.3.7) AOSP/CyanogenMod projects, needed to run the
KitKat-era Exynos 5420 kernel and vendor blobs on Android 2.3.7. Each folder matches the project's
path in the source tree. The device tree, kernel and Exynos HALs are kept in their own
repositories.

Apply on top of a synced CM7 tree:

```sh
for p in $(find . -name '*.patch' -printf '%h\n' | sort -u); do
    (cd "$TOP/$p" && git am "$OLDPWD/$p"/*.patch)
done
```

where `$TOP` is the root of the source tree.
