## Why we need to convert first to intermediate netpbm pgm/ppm file

- ImageMagick on Ubuntu 16.04 does not support JP2.
- GraphicsMagick does support JP2, but only if jasper is installed, and consumes vast memory.
- JasPER binaries (in `jasper` package) do not support reading TIFF.
- OpenJPEG binaries supports reading TIFF on Ubuntu 14.04, but not on Ubuntu 16.04.
- Flushing a bitmap to disk is not necessarily more memory efficient, but it is not likely to be less.
  - Decoding and encoding NetPBM are relatively fast.
  - Intermediate conversion tools like ImageMagick and GraphicsMagick are going to decode to an intermediate representation anyway.
    - This is not coming at a particularly _unique_ cost.
- NetPBM (pgm grayscale, ppm color) is a widely supported, simple format.
  - Supported as input by command-line tools distributed with both OpenJPEG and JasPER.

## General Plan

  - Derivative components call imagemagick's `convert` first to create intermediate ppm/pgm tempfile.
    - ppm if color
    - pgm if gray
  - Second stage uses OpenJPEG's `image_to_j2k` tool as preferred JPEG 2000 encoder to output JP2 file.
    - There will be a default set of settings for grayscale.
      - Following NDNP.
      - 1-bit sources will be upsampled to 8-bit grayscale, simply for compliance.
        - _This may mean some JP2s from 1-bit sources will be larger than their corresponding TIFF, presuming PackBits encoding is used in the "uncompressed" TIFF_.
    - There will also be a color default.

## Encoding NDNP Profile Grayscale JP2 with Kakadu `kdu_compress`



## Encoding NDNP Profile Grayscale JP2 with JasPER `jasper`

```
jasper -f out.pgm -F out.jp2 \
  -O imgareatlx=0 -O imgareatly=0 \
  -O tilegrdtlx=0 -O tilegrdtly=0 \
  -O tilewidth=1024 -O tileheight=1024 \
  -O rate=0.85 \
  -O ilyrrates=0.01562,0.01858,0.0221,0.025,0.03125,0.03716,0.04419,0.05,0.0625,0.07,0.088,0.1,0.125,0.15,0.18,0.21,0.25,0.3,0.35,0.4,0.5,0.6,0.7,0.84 \
  -O prg=rlcp \
  -O lazy \
  -O mode=real
```

## Encoding NDNP Profile Grayscale JP2 with OpenJPEG `image_to_j2k`

```
image_to_j2k -i out.pgm -o out_2k.jp2 \
  -d 0,0 -b 64,64 -n 6 -p RLCP -t 1024,1024 -I -M \
  -r 64,53.821,45.249,40,32,26.911,22.630,20,16,14.286,11.364,10,8,6.667,5.556,4.762,4,3.333,2.857,2.500,2,1.667,1.429,1.190,1
```

## Encoding Color JP2 with OpenJPEG `image_to_j2k`
```
image_to_j2k -i color.ppm -o color_2k.jp2 \
  -d 0,0 -b 64,64 -n 6 -p RPCL -t 1024,1024 -I -M \
  -r 2.4,1.48331273,.91673033,.56657224,.35016049,.21641118,.13374944,.0944,.08266171
```
