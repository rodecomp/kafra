# Changelog

Notable changes to KAFRA. The project follows [Semantic Versioning](https://semver.org/). The `.kafra` format has its
own version number, described in [FORMAT.md](FORMAT.md).

## [Unreleased]

- Version 2 of the `.kafra` format: pictures and ground lightmaps are lossy WebP at quality 90 (colour keys and
  lightmap shadows exact) instead of AVIF, closer to the originals. A version 1 `.kafra` no longer opens: store it
  again. Storing needs `cwebp` instead of `avifenc`.
- GRF entries only the client opens (flags 0x80) are kept as they are, with the GRF's auxiliary block holding their
  keys (transforms 5 and 6). Entries stored without compression are read.

## 0.1.0

The first release.

- `kafra store`, `info`, `list`, `extract` and `verify`.
- Version 1 of the `.kafra` format, with the raw, image, sound, ground and altitude transforms.
- Reads GRF versions 0x200 and 0x300, including EUC-KR paths and DES-scrambled entries.
