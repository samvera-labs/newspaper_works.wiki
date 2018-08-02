# OCR Notes

## Overview / Challenges

* Generating ALTO is not going to be as easy as hoped.
* Tesseract's page segmentation models don't really detect newspaper columns divided by a rule, and as a result, have lots of noise.
* We have a significant scope difference between the `Block <>-- Line <>-- Word` storage model (of ALTO and hOCR) and the simpler requirement for word coordinates.
  - What we choose to store may affect our choices of how we transform data.

## We want ALTO, but we have a tenor

* It appeared initially that we could "just use XSLT" to transform hOCR (XHTML) to ALTO.
  - With [existing open-source XSLT](https://github.com/filak/hOCR-to-ALTO), however...
  - ... XSLT 2.0 is not widely supported, which throws a challenge.

### Requirements to use XSLT 2.0 Transforms

* XSLT 2.0 and 3.0 are not widely supported.
* Must use Saxon, or Saxon, or maybe Saxon.
  - Only realistic XSLT
  - Not only is the "free tools" option a monoculture, it is Java-only.
  - Present solutions to integrate these XSLT 2.0 transforms create three new dependencies for every site:
    - Saxon (from dpkg/apt)
    - [XSLT 2.0 Transfroms](https://github.com/filak/hOCR-to-ALTO) (git clone)
    - [Shell scripts to integrate above two tools](https://github.com/UB-Mannheim/ocr-fileformat) (git clone)
  - This seems like a heavyweight burden to pass to downstream users.
  - Introducing a dependency on external process not easily installed on Ubuntu feels like it has more costs than benefits.
    - More complexity to install for CI.
    - More complexity for dev environment.
    - More complexity for users.

## rtesseract

https://github.com/dannnylo/rtesseract

* Ruby library wrapper around Tesseract 3.0+ CLI.
* Cannot create ALTO, but does have a really simplistic and clean [word-coordinate API](https://github.com/dannnylo/rtesseract#bounding-box-to-get-words-with-their-positions).
  - Probably insufficient for the ALTO storage model.
    - No `Block <>-- Line <>-- Word` information, that is lost from hOCR.
    - No word-confidence data.
* The ALTO output from this is going to have some significant limitations.

## DIY Nokogiri-based "Read hOCR, write ALTO"

* Parse the hOCR;
  - Create an block->line->word data model;
  - Preserve the word-confidence data.
* Has most advantages, more work than rtesseract, but better ALTO?


## Tesseract and document quality challenges

* None of Tesseract's page segmentation modes appear to deal well with column separation;
  - this introduces errors into the output, bogus tokens/words.
* Specifically, those modes do not seem to detect columns when columns are
  separated by vertical paste-up rule/line (ubiquitous in historic newspaper typesetting).
* This is the most comprehensive treatment I have seen on the subject of OCR of newspaper works (using line segmentation pre-processing, cutting image, OCR segments, stitch back together): https://github.com/artunit/ossocr/
  - We may presume that any OCR of materials needing this complexity should be done prior to ingest?

## IIIF needs vs. ALTO preservation needs

* IIIF just needs word-coordinate data for consumption (search, annotations)?
* ALTO could be a storage format for just word-coordinates, if we have a slight "hack" to pretends all text is a single line, in a single block, in a page, all having the same coordinates.  This is silly (and not lossless), but should validate against the XSD.
  - *At the point where we do this, though, we might as well just store the annotation lists and punt on ALTO to backlog user-story?*
* Possible minimal ALTO that would support either multi-line/multi-block, or hack described above: https://gist.github.com/seanupton/fea9f589dde95bd37fad8367aaa1622d

