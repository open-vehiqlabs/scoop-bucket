# scoop-bucket

The [Scoop](https://scoop.sh) bucket of vehiqlabs. Its manifests install the Windows programs that vehiqlabs publishes as open source.

## Install

```
scoop bucket add vehiqlabs https://github.com/open-vehiqlabs/scoop-bucket
scoop install vehiqlabs/passthru-doctor
```

`scoop update passthru-doctor` installs a newer release, and `scoop uninstall passthru-doctor` removes it.

## Programs

| Program | What it does |
| --- | --- |
| [passthru-doctor](https://github.com/open-vehiqlabs/passthru-doctor) | Checks the pass-thru drivers installed on a Windows PC, for SAE J2534 pass-thru devices, and says how to fix each problem it finds. |

Each manifest downloads the release zip from GitHub and checks it against the SHA-256 sum that the manifest holds. That sum is the one in the `SHA256SUMS` file of the release.

## Licence

The manifests in this bucket are licensed under the [Apache License 2.0](LICENSE), like the programs they install. vehiqlabs is not affiliated with or endorsed by SAE International.
