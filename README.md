# dummy.aur.package

Dummy package used to exercise the [aur-workflow](https://github.com/its-me/aur-workflow) CI/publish pipeline.

It tracks tagged releases of [dummy.releases](https://github.com/its-me/dummy.releases): the source is the `v${pkgver}` release tarball.

This package is for testing only and is not published to AUR.

## Build

```
makepkg -si
```

## License

[MIT](LICENSE)
