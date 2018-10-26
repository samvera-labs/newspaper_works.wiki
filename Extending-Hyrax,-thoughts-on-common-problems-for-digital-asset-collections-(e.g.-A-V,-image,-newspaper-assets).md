## Areas of common concern for newspaper, image, and A/V collections
_...in regard to extending Hyrax to meet the needs of these application categories._

### File import and handling?

* We are working on file CRUD APIs (adapter of work object) to simplify file attachment and fetching, both for derivatives and primary file.  Is anyone else trying to tackle this kind of abstraction in other place in the community?
  - Related: is there any kind of consensus community guideline for when a work should model/persist its contingent file components as a multi-file work vs. storing a single primary file/fileset (single-file work) with multiple derivatives?
    - _e.g. we store OCR text files as derivative, but could choose to make a multi-(file+fileset) work._
* Fedora Commons tuning, are there standard practices for large files that ought to be used everywhere (e.g. disabling content-addressable SHA signatures).
* Large file upload, resumable?  Is anyone using tus.io, or similar?
* Unsure if newspaper content front-end will require HTTP range requests, since each page is likely to be requested in whole, individually (w/ IIIF viewer), but it would be ideal that file-CRUD APIs support byte-range fetching from files (whether original or derivative)?
* Multi-file works vs. storing derivatives on single-file work?
* Handling derivative download, we [supplement Hyrax with this override](https://github.com/marriott-library/newspaper_works/blob/master/app/views/hyrax/file_sets/_actions.html.erb#L35-L42) in newspaper_works.

### Derivatives and Characterization

* hyrda-derivatives is tightly coupled to ActiveFedora
* Ruby bindings to system libraries mean risk and memory footprint of in-process vs. using out-of-process command-line tools.
* Large file storage
* Hyrax has no pointers to what derivatives are available stored in repository, so there's always a scan of 
* Only one derivative per file extension
  - `Hyrax::DerivativePath` "destination name" (with exception of thumbnail) is identical to file extension.
    - And even in case of thumbnail, it is 1:1 bijective mapping of destination name to extension.
  - This situation creates problems
    - Audio/video: what if you have different MP4 files with different bitrates and h264 profiles?
    - Images: can we support pre-baked, named scales for still images (e.g. "small", "medium").
      - We presume, I think, in many cases a IIIF server is solution for this,
        but what about cases where we are not using a viewer,
        but needing to consume in a simpler way?
    - Multiple structured text derivatives (XML/HTML) in different formats
      - e.g. for a newspaper article both ALTO vs. NITF or HTML for display vs hOCR.
  - How to overcome this 1:1?
    - Extend Hyrax::DerivativePath
    - Don't use Hyrax::DerivativePath, and override UI bits with something else.
    - Don't use Hyrax::DerivativePath and make your own controllers for downloads.
  
* What are implications for using cloud storage for derivatives?

#### Characterization

* Is FITS good enough one-size-fits-all for technical metadata, or are there other approaches to dealing with domain-specific (A/V, image, PDF) extraction of metadata from files.

#### Batch job and queue issues

* Async jobs: dealing with digital image, audio, video, document files often means transcoding or similar expensive operations.

  - Queuing order, is there a better pattern than jobs queuing other jobs?
  - Long-running: if a process (say, OCR or ffmpeg encoding) is slow
  - Retry: best practices for configuring retry of:
    - explicitly failed job?
    - "stuck" job?
  - Notification:
    - on failure
    - log on success?
    - Monitoring?

### Metadata

* Handling auto-complete fields?  We had a much more tedious time than desired adding a single auto-complete field, due in part to Hyrax JavaScript.


### Other

* Overriding Hyrax
  - Easy with partials/ERB, other pieces can be much more difficult from engine.
  - Easier from app than engine (e.g. controllers, helpers).
  - Trying to figure out a pattern where a reusable *specialization* of the *generic* Hyrax solution bundle can be a rails engine without injecting lots of boilerplate into app?
* Handling relationships between works (e.g. parent/child) without hitting Fedora repository performance traps.

