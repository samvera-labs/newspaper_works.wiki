## What Hyrax Does OOTB

* Use mime type of file set (detected from characterization job) to determine which kind of derivatives to create.
* For purposes of our project, there are only two types of sources:
  - PDF
  - Image
* Hyrax creates thumbnails for images, PDFs, documents, and video.
  - We always want thumbnails.
* Hyrax presumes that we want text extraction for PDF sources (but not images).
  - We likely want finer-grained control over where text is extracted from a document, particularly via OCR.  We likely do not want OCR text for NewspaperIssue, unless that issue PDF is native digital (not scanned).
  - Hyrax uses `Hydra::Derivatives::Processors::FullText` which sends an HTTP POST request to Solr to do the text extraction.  The presumption is that Tika can handle either a PDF with embedded text (either resulting from digital workflow or OCR), or call tesseract.
  - Running OCR if/where we do not need may be wasteful.

## What Hyrax DOES NOT do OOTB

* Hyrax does not create any other image derivative beside thumbnail.
* Hyrax does not appear to make any derivative choices configurable via declaration.
  - Rather, it is a plugin system, in which you inject your own sequence of services.
* Hyrax does not make whether to run text extraction configurable.
  - But it seems reasonable to subclass and replace the default `FileSetDerivativesService` with a refinement.

## The Hyrax Derivative Process

- `Hyrax.CreateDerivativesJob` _calls_ → 
  - `FileSet.create_derivatives` _implemented by_ → 
    - `Hyrax::FileSet::Derivatives` mixin, _which delegates the `create_derivatives` call to → 
      - `Hyrax::DerivativeService` _a configurable runner of one or more actual derivative services_, including → 
        - `Hyrax::FileSetDerivativesService`, _a class that selects what to create (using hydra-derivatives) based on mime-type (which presumes characterization of the work's files is already done)_.

## How to extend Hyrax Derivative pipeline
