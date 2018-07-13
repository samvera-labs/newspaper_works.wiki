## Relevant pages, works in progress

* [[Derivative Storage Notes]]
* [[JP2 Encoding Notes]]
* [[PDF Encoding Notes]]
* [[Image Processing Gotchas on Ubuntu]]

## What Hyrax Does OOTB

* *Stores derivatives on filesystem, not in Fedora*.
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

* Hyrax does not store derivatives in Fedora, and it seems that while Hyrax (or Sufia) may have done so in the past, it does not do this now.  Rather, things are stored on the filesystem according to a deterministic naming convention coded into `Hyrax::DerivativePath`.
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

* `Hyrax::DerivativeService.services` is an array of plugins.  We can modify this, either by injection or replacement.  Implied: control of order of operations.
* Most importantly, we should create our own service component (e.g. `NewspaperWorksImageDerivatives`) that is pushed into `Hyrax::DerivativeService.services` in our engine config.
  - The purpose of this component is implementing image derivatives in #28 that are not thumbnails.
    - JPEG 2000 NDNP profile.
    - PDF for each page.
      - Challenge is meeting NDNP guidelines, we don't want to embed OCR text now (scope creep).
  - This component can use any derivative-generating implementation we like.
    - hydra-derivatives, or alternative (e.g. VIPS).
    - We can choose to use (via hydra-derivatives or directly) OSS JPEG 2000 encoder, if we do not detect presence of kdu_compress.
    - Our first take for (making/testing) JPEG 2000 should be free/OSS tools?
* An engine could replace or override the default `FileSetDerivativesService` that Hyrax implements, but this seems like something that could be considered treading on site/app-specific?  If one Hyrax app is hosting newspaper_works and other gems, having an engine override the default may be considered rude?
  * Maybe, we ought to make it possible and simply document how to do this.
* RSpec tests might benefit from surgically (and temporarily) overriding the default plugin list with an empty array to speed up certain tests.
