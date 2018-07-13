1. Imagemagick packaged on Ubuntu 16.10 has zero JP2 support.  
  - This means that relying on the `identify` command to get basic metadata won't work.
  - We need to be careful if a source/master file is ever JP2.
  - It also likely means we have a soft/optional/recommended dependency on graphicsmagick as a fallback (now, or eventually).
2. OpenJPEG 2000 - ideally, our requirement is OpenJPEG 2000 2.x built with TIFF support.
  - On Trusty (Travis-CI) is going to be 1.x only, and does have TIFF support.
    - We likely only want to support this for CI purposes?
    - We recommend 1.x only for older environments, and only with explicit TIFF support.
  - OpenJPEG 1.x is _available_ on Xenial, but *without TIFF* support.
    - For our purposes, that means Xenial with only OpenJPEG 1.x might break `NewspaperWorks::JP2DerivativeService`.
  - OpenJPEG 2.x is only version available on anything released after Xenial.
3. OpenJPEG quirks:
  - *Intermediate bitmap files*: an intermediate/temporary bitmap file (pgm) is only created by `NewspaperWorks::JP2DerivativeService` for one-bit monochrome sources (to make OpenJPEG `opj_compress` happy).
    - It appears that OpenJPEG uses libtiff, but won't support all formats (e.g. group 4 compression).
    - NetPBM (`pgm` grayscale) bitmaps are quick to create (via imagemagick `convert`).
      - `create_derivatives` method does clean up after its temporary files, including these pgm files.
  - *File naming / extension for source*: OpenJPEG command line tools only like 3-character extensions, like `.tif` but not `.tiff`.
    - `NewspaperWorks::JP2DerivativeService` gets around this by creating symlinks.
      - `create_derivatives` method does clean up after its temporary files, including these symlinks.