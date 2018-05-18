## Console testing (pdfingest branch), thus far:

```ruby
require 'newspaper_works'
rootpath = Pathname.new(Gem::Specification.find_by_name("newspaper_works").gem_dir)
pathname = rootpath.join("spec/fixtures/files/page1.tiff")  # a Pathname obj
work = NewspaperWorks::NewspaperIssue.new
work.title = ["SciFi Times, January 20, 2042"]
work.depositor = User.batch_user.user_key
adapter = NewspaperWorks::Ingest::NewspaperPageIngest.new(work)
adapter.ingest(pathname)
```

## Scenarios

* Ingest PDF as upload to issue in Hyrax.
* Ingest PDF as issue

## Coding ingest to work with Hyrax

* Does Hyrax create a file set for each upload, or one for all uploads?
  - **Each file uploaded to a work gets [its own fileset](https://github.com/samvera/hyrax/blob/master/app/jobs/attach_files_to_work_job.rb#L14).**

* How/where is mime type set on the file set?
  - Appears to be in [CharacterizeJob](https://github.com/samvera/hyrax/blob/master/app/jobs/characterize_job.rb)?

* How can we mimick or re-use `Hyrax::AttachFilesToWorkJob.perform_now` to attach files to work?
  * What things need to be done to make file/upload ready?
    - Likely need to wrap each file's info in `Hyrax::UploadedFile` model (but don't persist these to RDBMS, they are just throw-away).  Make an array of these to pass to the job's perform/perform_now?
  * What things need to be done to make work ready?
    - Likely need depositor set.

## Methodological differences

* Upload is both highly asynchronous and complex, and must use both jobs and actor stack.  There is no way around this.
* Programmatic ingest could be simpler, but we want to support a Ruby interface that (eventually) allows for derivative and child work creation in ActiveJob jobs.
* Programmatic ingest could be (likely) implementation backend for something like a REST API, should we want processes to ingest assets over HTTP.
  - This means high likelihood of need for async jobs.

## Assumptions about performance

* Splitting pages is expensive.  Presumption is that we will use MiniMagick as our default to do this, as it ships with Hyrax, and is more direct than using hydra-derivatives as a wrapper around it.
  - Requires ghostscript;
  - should work regardless of whether we configure MiniMagick to use ImageMagic (default) or GraphicsMagick (configurable).  Latter may be preferable for JP2 creation.
  - We can try using DocSplit 
* 

## Technical challenges

* Generated actor for work runs at bottom of actor stack, and for various reasons related to the default stack, cannot intercept an upload; for through-the-web (Hyrax UI) uploads of issue, we must intercept higher in the actor stack.
* FileSets on works are created in jobs; we cannot split PDF uploaded through Hyrax UI from a (Fedora-stored) FileSet, instead we must intercept uploaded files left on disk by CarrierWave-based components.
  - We should have a planned, documented best practice for dealing with temporary files. 
    - My understanding is that Hyrax does not clean these up.
      - Good: we can use these files in our own jobs;
      - Bad: we have to eventually remove these, as does every Hyrax installation, but that is left to site admins, and my preference is to come up with a careful recommendation to users of newspaper_works (e.g. use find with `-mtime` flag to "only prune temp/uploaded files over 3 weeks old" or similar).
  - I have a proof of concept already from ASC2018 for injecting an actor at the right spot, will leverage that; however, there are some decisions to be made about what part of dealing with issue should be in job vs actor.  My hunch is to make a `MultiPageUploadActor` actor pretty thin, and only trigger for combined whitelist of file types plus work types.  This actor is to be injected before `Hyrax::Actors::CreateWithFilesActor` to intercept upload info at a time it is avilable in the actor environment attributes, and use some combination of the filesystem and the Hyrax database if necessary to get more information on the upload.
* Derivative creation process may be harder to hook into with hydra-derivatives for simple image processing vs. using MiniMagick directly, per recommendations from multiple experienced developers on this stack.
  - That said, where possible, we should rely on and fire off jobs Hyrax ships OOTB to make derivatives.

## Open questions

* Is it safe to presume, for now, that all assets are likely to be black and white?
* What is the primary image format to be created for pages?
  - Single page PDF, CCITT compression
  - JP2
  - TIFF (6.0, 8-bit gray scale, 300dpi-400dpi)
* What derivative formats do we want to store, and how does primary file type choice affect?
* How do IIIF viewer assumptions affect the above two questions?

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