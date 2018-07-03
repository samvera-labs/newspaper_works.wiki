# Assumptions

* NDNP wants 150ppi PDFs, and our use cases align with this downsampling.
* We do not strictly know the page width/size of the scanned image, most of the time (esp. either via microform or generated TIFF from PDF source).
  - Presume we do not have and cannot access this metadata, in most cases?
* Assuming 11" width ("Tabloid") size pages unless we come up with something better.
* ImageMagick does not allow specifying width, but allows density in conjunction with pixel size to control point-size of page.

# Implementation

## ImageMagick `convert` PDF output options

### convert to 150 dpi @ 11" wide, grayscale or monochrome source:
```
convert page1.tiff -resize 1650 -density 150 -depth 8 -colorspace Gray -compress jpeg output.pdf
```

### convert to 150 dpi @ 11" wide, color source:
```
convert some-color.tiff -resize 1800 -density 150 -depth 8 -compress jpeg output.pdf
```
