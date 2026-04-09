# Renovate Maven `semver` Reproducer

This repository reproduces a Renovate issue with `net.bytebuddy:byte-buddy`.

## Problem

The current dependency version in `pom.xml` is `1.18.7`.

Available newer versions include:

- `1.18.8`
- `1.18.8-jdk5`

Observed behavior:

- Without `"versioning": "semver"`, Renovate proposes an update to `1.18.8-jdk5`.
- With `"versioning": "semver"` in `renovate.json5`, Renovate does not propose any update.

Expected behavior:

- Renovate should still find the plain semver release `1.18.8`.

## Files

- `pom.xml`: minimal Maven project depending on `net.bytebuddy:byte-buddy:1.18.7`
- `renovate.json5`: Renovate config that applies `"versioning": "semver"` for `net.bytebuddy:byte-buddy`

## Reproduction

Example command:

```sh
podman run -it -v $(pwd):/usr/src/app:z -e LOG_LEVEL=debug renovate/renovate:43.110 --platform=local
```

1. Run Renovate against this repository with the current `renovate.json5`.
2. Observe that no update is proposed for `net.bytebuddy:byte-buddy`.
3. Remove the package rule setting `"versioning": "semver"` from `renovate.json5`.
4. Run Renovate again.
5. Observe that Renovate now proposes `1.18.8-jdk5`.

## Observed Output

With `"versioning": "semver"`, debug output shows that Renovate detects the dependency but produces no candidate updates:

```text
DEBUG: packageFiles with updates (repository=local)
       "config": {
         "maven": [
           {
             "datasource": "maven",
             "packageFile": "pom.xml",
             "deps": [
               {
                 "datasource": "maven",
                 "depName": "net.bytebuddy:byte-buddy",
                 "currentValue": "1.18.7",
                 "updates": [],
                 "packageName": "net.bytebuddy:byte-buddy",
                 "versioning": "semver",
                 "currentVersion": "1.18.7",
                 "fixedVersion": "1.18.7"
               }
             ]
           }
         ]
       }
```

The important part is that `updates` is empty even though `1.18.8` exists.

Without `"versioning": "semver"`, Renovate produces an update, but it selects `1.18.8-jdk5`:

```text
DEBUG: packageFiles with updates (repository=local)
       "config": {
         "maven": [
           {
             "datasource": "maven",
             "packageFile": "pom.xml",
             "deps": [
               {
                 "datasource": "maven",
                 "depName": "net.bytebuddy:byte-buddy",
                 "currentValue": "1.18.7",
                 "updates": [
                   {
                     "newVersion": "1.18.8-jdk5",
                     "newValue": "1.18.8-jdk5",
                     "updateType": "patch"
                   }
                 ],
                 "packageName": "net.bytebuddy:byte-buddy",
                 "versioning": "maven",
                 "currentVersion": "1.18.7",
                 "fixedVersion": "1.18.7"
               }
             ]
           }
         ]
       }
```


## Summary

This reproducer shows that enabling semver versioning prevents Renovate from selecting the normal `1.18.8` release, even though a newer semver-compatible version exists.
