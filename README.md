# CM9 downport patches: Galaxy Tab S 10.5 LTE (chagalllte, SM-T805, Exynos 5420)

Patches against the CM9 (Android 4.0.4) AOSP/CyanogenMod projects, needed to run the
KitKat-era Exynos 5420 kernel and vendor blobs on Android 4.0.4. Each folder matches the project's
path in the source tree. The device tree, kernel and Exynos HALs are kept in their own
repositories.

Apply on top of a synced CM9 tree:

```sh
for p in $(find . -name '*.patch' -printf '%h\n' | sort -u); do
    (cd "$TOP/$p" && git am "$OLDPWD/$p"/*.patch)
done
```

where `$TOP` is the root of the source tree.

## Extra repositories

- `external/openssl3`: OpenSSL 3.5 as `libcrypto3`/`libssl3`
  ([android_external_openssl3](https://github.com/exynos5420-legacy/android_external_openssl3), branch cm-9.0).
  libcore, dalvik (libnativehelper), external/chromium and external/webkit link it for TLS 1.3;
  the system OpenSSL 1.0.1 stays for the KitKat vendor blobs.
