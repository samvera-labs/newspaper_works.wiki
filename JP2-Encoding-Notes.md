## Using / testing JP2DerivativeService from console

_From `newspaper_works/.internal_test_app` run `rails c test`_

```ruby
fixture_path = File.join(NewspaperWorks::GEM_PATH, 'spec', 'fixtures', 'files')
file_set = FileSet.new
file_set.save
file_set.id.nil? == false
jp2_service = NewspaperWorks::JP2DerivativeService.new(file_set)
path_service = Hyrax::DerivativePath

# A monochrome TIFF
one_bit_source = File.join(fixture_path, 'page1.tiff')
jp2_service.create_derivatives(one_bit_source)
expected = path_service.derivative_path_for_reference(file_set, 'jp2')
File.exist?(expected) && File.size(expected) > 0

# A gray PDF
gray_pdf_source = File.join(fixture_path, 'ndnp-sample1.pdf')
jp2_service.create_derivatives(gray_pdf_source)
expected = path_service.derivative_path_for_reference(file_set, 'jp2')
File.exist?(expected) && File.size(expected) > 0

# A color TIFF
color_source = File.join(fixture_path, '4.1.07.tiff')
jp2_service.create_derivatives(color_source)
expected = path_service.derivative_path_for_reference(file_set, 'jp2')
File.exist?(expected) && File.size(expected) > 0

# An 8-bit gray TIFF
gray_tiff_source = File.join(fixture_path, 'lowres-gray-via-ndnp-sample.tiff')
jp2_service.create_derivatives(gray_tiff_source)
expected = path_service.derivative_path_for_reference(file_set, 'jp2')
File.exist?(expected) && File.size(expected) > 0


```

## Basic flow

_Uses OpenJPEG 2000 2.x (or 1.x, if necessary), and ImageMagick, as needed._

![Flow diagram for NewspaperWorks::JP2DerivativeService.create_derivatives](https://snag.gy/zgNCty.jpg)

## Why we need to convert first to intermediate netpbm pgm/ppm file

- ImageMagick on Ubuntu 16.04 does not support JP2.
- GraphicsMagick does support JP2, but only if jasper is installed, and consumes vast memory.
- JasPER binaries (in `jasper` package) do not support reading TIFF.
- OpenJPEG has two versions we may need to deal with:
  - 2.x — available on Ubuntu 16.04 and later, and Homebrew
  - 1.x — available on Ubuntu 14.04 (supported) and 16.04 (deprecated, AFIACT), but *not* later Ubuntu (no package).
  - Binary for encoding is `image_to_j2k` on 1.x and `opj_compress` on 2.x.
    - Best compatibility for most targets is 2.x
    - Travis throws a tiny wrench here, only supporting 1.x
    - We should have a fallback to using `image_to_j2k` when `opj_compress` is not found in PATH.
      - And we should test this on Ubuntu 16.04 and 14.04.
- OpenJPEG 1.x binaries supports reading TIFF, with conditions:
  - `image_to_j2k` (OpenJPEG 1.x) on Ubuntu 16.04 is not compiled with TIFF support.
    - TIFF support is linked on Ubuntu 14.04, and thus for Travis-CI.
  - `ojp_compress` is picky about two things with TIFF file inputs:
    - 1-bit Group 4 TIFFs not supported
      - Must use intermediate (temp file) output with ImageMagick to NetPBM `pgm` "graymap" file, but this is quick.
    - Picky about filenames; does not like .TIFF or .tiff extension, wants .tif extension (3 characters).
      - I plan to use Symbolic links (in /tmp) to route around this.
- Flushing a bitmap to disk is not necessarily more memory efficient, but it is not likely to be less.
  - Decoding and encoding NetPBM are relatively fast.
  - Intermediate conversion tools like ImageMagick and GraphicsMagick are going to decode to an intermediate representation anyway.
    - This is not coming at a particularly _unique_ cost.
- NetPBM (pgm grayscale, ppm color) is a widely supported, simple format.
  - Supported as input by command-line tools distributed with both OpenJPEG and JasPER.

## General Plan

  - Use OpenJPEG 2.x `opj_compress` binary with fallback to OpenJPEG 1.x binaries for JP2 creation.
    - Options docs in respective man page or found [here](https://github.com/uclouvain/openjpeg/wiki/DocJ2KCodec).
      - Options for our case are the same across 1.x and 2.x.
    - Either is picky about file naming.
    - Neither will directly read a one-bit (group 4) TIFF, which we might have in some cases.
  - If we have a 8-bit gray or 24-bit color TIFF source, then create a symbolic link to it in temporary directory, to comply with odd file naming nit.
    - If the source is one-bit monochrome, call imagemagick's `convert` first to create intermediate pgm (8 bit "gray map") tempfile before calling OpenJPEG binary.
        - _This may mean some JP2s from 1-bit sources will be larger than their corresponding TIFF, presuming PackBits encoding is used in the "uncompressed" TIFF_.
  - If we output econd stage uses OpenJPEG's `opj_compress` (or fallback `image_to_j2k`) tool as preferred JPEG 2000 encoder to output JP2 file.
    - Use set of encoder settings described for grayscale and color, respectively.
      - Grayscale complies with JP2 profile published for NDNP.

## System dependencies

- Ubuntu 16.04 (xenial) or later: 
  - libopenjp2-tools
  - imagemagick
- Ubuntu 14.04 (trusty) and Travis-CI:
  - libopenjpeg-tools
  - imagemagick
- macOS / homebrew: 
  - openjpeg
  - imagemagick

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

## Encoding NDNP Profile Grayscale JP2 with OpenJPEG 2.x `opj_compress`

```
opj_compress -i out.pgm -o out_2k.jp2 \
  -d 0,0 -b 64,64 -n 6 -p RLCP -t 1024,1024 -I -M 1 \
  -r 64,53.821,45.249,40,32,26.911,22.630,20,16,14.286,11.364,10,8,6.667,5.556,4.762,4,3.333,2.857,2.500,2,1.667,1.429,1.190,1
```
 - _`image_to_j2k` is fallback (1.x)._
 - Example shows pgm source file, but TIFF sources supported too, with qualifications.

## Encoding Color JP2 with OpenJPEG `opj_compress`
```
opj_compress -i color.ppm -o color_2k.jp2 \
  -d 0,0 -b 64,64 -n 6 -p RPCL -t 1024,1024 -I -M 1 \
  -r 2.4,1.48331273,.91673033,.56657224,.35016049,.21641118,.13374944,.0944,.08266171
```

 - Example shows pgm source file, but TIFF sources supported too, with qualifications.
 - _`image_to_j2k` is fallback (1.x)._