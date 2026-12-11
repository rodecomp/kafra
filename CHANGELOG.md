# Changelog

Notable changes to KAFRA. The project follows [Semantic Versioning](https://semver.org/). The `.kafra` format has its
own version number, described in [FORMAT.md](FORMAT.md).

## [Unreleased]

- Version 3 of the `.kafra` format: pictures and ground lightmaps are lossy JPEG XL at distance 0.6 (colour keys
  and lightmap shadows exact) instead of AVIF, closer to the originals. A version 1 or 2 `.kafra` no longer opens:
  store it again. Storing needs `cjxl` instead of `avifenc`.
- Rebuilt TGA and PNG pictures are written uncompressed, so a 32-bit reader gets the size recorded at store time
  (its JPEG XL decode can differ by one step on a few pixels). Archives stored before this need storing again.
- GRF entries only the client opens (flags 0x80) are kept as they are, with the GRF's auxiliary block holding their
  keys (transforms 5 and 6). Entries stored without compression are read.

## 0.1.0

The first release.

- `kafra store`, `info`, `list`, `extract` and `verify`.
- Version 1 of the `.kafra` format, with the raw, image, sound, ground and altitude transforms.
- Reads GRF versions 0x200 and 0x300, including EUC-KR paths and DES-scrambled entries.
