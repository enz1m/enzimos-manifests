# enzimOS Manifests

These manifests describe the enzimOS distribution, the apps it plans to ship
and the artifacts required for a release.

- [`product.json`](product.json) defines the storage, boot, installer,
  update and system defaults for the Arch-based distribution.
- [`apps.json`](apps.json) lists the default apps and how each is delivered.
  enzim Browser is planned for delivery through the enzimOS Flatpak repository.
- [`artifacts.json`](artifacts.json) lists the required payload roles and the
  checks that still need to be completed before an OS release. Its package
  replacement map names the four packages introduced by the rolling migration.

The offline Voice Typing role covers the dictation client, its user service,
and the bundled English streaming recognizer and weights.

The product and artifact manifests leave unqualified inputs unset. The app
manifest leaves Flatpak IDs unset until they are verified and for apps shipped
as native packages. Image builds take their package snapshots, source pins and
signing inputs separately.

## Validation

With the enzimOS Build Tools checked out alongside this repository, run:

```sh
python3 ../enzimos-build/cli.py validate --manifests .
python3 ../enzimos-build/cli.py plan --manifests .
```

The first command checks the manifests against the expected schema and
distribution policy. The second shows the required artifacts and the remaining
release checks.

## Community

Questions, ideas or something to show? Join the [enzimOS forum](https://forum.enzim.dev).

## License

[MIT](LICENSE)
