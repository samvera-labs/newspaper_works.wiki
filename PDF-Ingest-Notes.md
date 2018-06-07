## Console testing (pdfingest branch), thus far:

### Ingest a TIFF into a page:

```ruby
require 'newspaper_works'
rootpath = Pathname.new(Gem::Specification.find_by_name("newspaper_works").gem_dir)
pathname = rootpath.join("spec/fixtures/files/page1.tiff")  # a Pathname obj
work = NewspaperPage.new
work.title = ["Page 1"]
work.depositor = User.batch_user.user_key
adapter = NewspaperWorks::Ingest::NewspaperPageIngest.new(work)
adapter.ingest(pathname)
# note, this page is orphaned with respect to `NewspaperIssue` containing, and
#    describing that association is outside the scope of this example.
```

### Ingest a PDF into an issue, creating child pages as effect:

```ruby
require 'newspaper_works'
# Pathname to GEM:
rootpath = Pathname.new(Gem::Specification.find_by_name("newspaper_works").gem_dir)
# Path to test sample PDF fixture:
pdfpath = rootpath.join("spec/fixtures/files/sample-4page-issue.pdf").to_s
work = NewspaperIssue.new
work.title = ["SciFi Times, January 20, 2042"]
work.depositor = User.batch_user.user_key
adapter = NewspaperWorks::Ingest::NewspaperIssueIngest.new(work)
adapter.ingest(pdfpath)
# optionally, verify things:
file_sets = work.members.select { |m| m.class == FileSet }
file_sets.size == 1
# how many files is question of whether your derivatives are done, e.g. whether running
#    ActiveJob inline:
file_sets[0].files.size >= 1
file_sets[0].title.include? 'page1.tiff'
```

## Scenarios

* Ingest PDF as upload to issue in Hyrax.
* Ingest PDF as issue

## Coding ingest to work with Hyrax

* Hyrax creates a file set for each upload, and stores a master coupled with its derivatives in that set.
  - **Each file uploaded to a work gets [its own fileset](https://github.com/samvera/hyrax/blob/master/app/jobs/attach_files_to_work_job.rb#L14).**

* Mime type is set on the file set in [CharacterizeJob](https://github.com/samvera/hyrax/blob/master/app/jobs/characterize_job.rb).

* Derivative and characterization jobs run (or are queued) as a consequence of `AttachFilesToWorkJob`.

* We re-use `Hyrax::AttachFilesToWorkJob.perform_now` to attach files to work.
  * We wrap each file's info in `Hyrax::UploadedFile` model (but don't persist these to RDBMS, they are just throw-away).  We ake an array of these to pass to the job's perform_now.
  * The `depositor` attribute on a work must be set for this job to run.
    - For programmatic use, `User.batch_user.user_key` works as value to set on work.

## Methodological differences

* Upload is both highly asynchronous and complex, and must re-use Hyrax jobs — and for anything uploaded through Hyrax work forms, the actor stack.
* Programmatic ingest must avoid re-inventing the wheel, and re-use (call job) as much of existing Hyrax functionality as possible.  Programmatic ingest should create same derivatives as through-the-web Hyrax upload.
* Programmatic ingest could be (likely) implementation backend for something like a REST API, and command-line local ingest executables, should we want processes to ingest assets over HTTP or as a systems administration task.
  - This means high likelihood of need for async jobs.

## Assumptions about performance

* Splitting pages of a PDF is mildly expensive.  Previous assumptions included use of hydra-derivatives or MiniMagick, however, we ended up using ghostscript with some help from poppler to do this.  _This still takes less time than derivative creation._

## Technical challenges

* We don't clean up temporary files, so presume that this is a site-specific systems administration task.
  - my preference is to come up with a careful recommendation to users of newspaper_works (e.g. use find with `-mtime` flag to "only prune temp/uploaded files over 3 weeks old" or similar).
  - There may be need for clean up in different directories, e.g. where uploads are kept, vs. where Ruby/system keeps temporary files.
* Generated actors for work runs at bottom of actor stack, and for various reasons related to the default stack, cannot intercept an upload; for through-the-web (Hyrax UI) uploads of issue, we must intercept higher in the actor stack.
* FileSets on works are created in jobs; we cannot split PDF uploaded through Hyrax UI from a (Fedora-stored) FileSet, instead we must intercept uploaded files left on disk by CarrierWave-based components.  _This may require a simple ActiveRecord query/enumeration to the Uploads class/table._
  - I have a proof of concept already from ASC2018 for injecting an actor at the right spot, will leverage that; however, there are some decisions to be made about what part of dealing with issue should be in job vs actor.  My hunch is to make a `MultiPageUploadActor` actor pretty thin, and only trigger for combined whitelist of file types plus work types.  This actor is to be injected before `Hyrax::Actors::CreateWithFilesActor` to intercept upload info at a time it is avilable in the actor environment attributes, and use some combination of the filesystem and the Hyrax database if necessary to get more information on the upload.
* We use hydra-derivatives for what Hyrax uses it for (derivative creation, via existing Hyrax jobs), but not for image processing related to page splitting of PDFs, per recommendations from multiple experienced developers on this stack.

## Open questions

* Formats supported?
  - Black and white CCITT Group 4 encoded scans in PDF.
  - Grayscale (e.g. JPG) 8 bit images inside PDF.
  - Mixed and/or color images (may be scans or digitally native output) inside PDF.
  - We don't care about PDFs that have hidden or obscured OCR text, since ghostscript 

* What is the primary image format to be created for pages?
  - TIFF, CCITT compression (for black and white sources).
  - TIFF, grayscale (for gray 8-bit sources)
  - TIFF, color (for color sources).
  - 400PPI default for all of the above, try to avoid upsampling/downsampling, if possible.
* Other formats (see #28):
  - Secondary JP2, NDNP profile
* What derivative formats do we want to store, and how does primary file type choice affect?
  - See #28.
* How do IIIF viewer assumptions affect the above two questions?
  - See #28.

## Goals

* Adapters to "componentize" code into common implementations — avoid repetition, and try to have as much code in common for "API ingest" and "Upload ingest".
* Complete programmatic ingest first.
* Everything should have full test coverage.

## Approaching the problem, Deliverables (in-progress):

* `NewspaperWorks::Ingest` module, living in `lib/newspaper_works/ingest`
* Implement `NewspaperWorks::Ingest::NewspaperPageIngest` adapter for `NewspaperPage`.
  - Implement programmatic API to ingest any kind of image file (PDF+CCITT, JP2, TIFF) on page.
    - Should kick off job to create derivatives.
    - Should be possible to create derivatives synchronously;
      - (inside an already async job) without jobs spawning other jobs?
* Implement a page splitting helper method using MiniMagick, like [this](https://github.com/janko-m/image_processing/wiki/Splitting-a-PDF-into-multiple-images#minimagick).
* Implement `NewspaperWorks::Ingest::NewspaperIssueIngest` adapter for `NewspaperIssue`.
  - Should kick off the actor stack to do normal hyrax things with upload, but also...
  - ...split pages, and create child works.
    - Do normal Hyrax dance (default actor stack) for derivatives, etc on child works.
      - But Hyrax assumes uploads, so we might need to make our ingest look like one instead of adding fileset directly?
      - The above won't look conceptually pretty, but may be least likely to re-invent the wheel.
* Implement an actor to intercept PDF upload into issue.
* Implement jobs fired off by above actor to run the `NewspaperIssueIngest` adapter.
  - And this may be a good case for making our programmatic API make fake uploads, to re-use the actor stack for the child page works.