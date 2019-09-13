## Notes on attachment APIs

# Important Notice
* NewspaperWorks overrides Hyrax's default `:after_create_fileset` event handler, in order to attach pre-existing derivatives in some ingest use cases.  The file attachment adapters for NewspaperWorks use this callback to allow programmatic assignment of pre-existing derivative files before the primary file's file set has been created for a new work.  The callback ensures that derivative files are attached, stored using Hyrax file/path naming conventions, once the file set has been created.  Because the Hyrax callback registry only allows single subscribers to any event, application developers who overwrite this handler, or integrate other gems that do likewise, must take care to create a custom composition that ensures all work and queued jobs desired run after this object lifecycle event.

### Observations about popular generalized Ruby attachment APIs
_In comparing ActiveStorage to Shrine, re: calling semantics for attach, some brief conclusions:_

1. ActiveStorage really only has `.attach` method semantics that appear synchronous.  I'm not sure if some of the uploader components that it uses for backends do things asynchronously (I presume that might happen, if you upload to app server, and it has an obligation to upload to something like S3).  I'm not sure, but whatever it does under the hood, there's no interface-level dichotomy between mark-for-attachment and attach-now.
2. `Shrine::Attacher` is conceptually similar in idea to what I'm trying to do with adapter-around-work.  It has two different methods: (a) `.assign` which stages attachment by making a copy to a temporary file in a cache directory, only to be flushed to storage when the record (work) to which it is attached is saved (presumably with callbacks); (b) `.store!` and `.set` methods, which skips staging/marking and stores the file, then attaches it, in two methods.

### Store-now calling semantics

*Adapter of work stores attachments; imperative, mostly synchronous.*

```ruby
page = NewspaperPage.new
page.title = ['Page 1']
page.save!
attachment = NewspaperWorks::Data::WorkFile.of(page)
attachment.attach('path/to/page1-primary.tiff')
attachment.derivatives.attach('path/to/page1-alto.xml')
attachment.derivatives.attach('path/to/page1.jp2')
```

#### Pros:
- Simplest calling interface for authors of new ingest processes.
- We are not obligated to use default actor stack (not sure if this is a pro or con).

#### Cons:
- We cannot re-use default actor stack OOTB.
- We cannot re-use `AttachFilesToWorkJob` from Hyrax OOTB, without re-using only pieces, and mimicking others.
- Requires more mimicry and less re-use of OOTB Hyrax components.  The list of things to re-implement by mimcry gets big enough for blind spots despite the simplicity advantage of the calling interface versus the assign-all-then-commit-everything approach below.
- More likely as consequence of above to have implementation rough edges causing additional risk of incomplete ingest and time-consuming repeat?

### Assign for attachment semantics, implementation note:
_This may require writing a custom component to address pre-made derivatives injected somehow into the Hyrax async jobs that create primary filesets, and calling would look (a bit, not exactly) like Shrine `.assign` approach._  It might look like:

```ruby
page = NewspaperPage.new
page.title = ['Page 1']
page.save!
attachment = NewspaperWorks::Data::WorkFile.of(page)
attachment.assign('path/to/page1-primary.tiff')
attachment.derivatives.assign('path/to/page1-alto.xml')
attachment.derivatives.assign('path/to/page1.jp2')
# calling the commit! method below will:
#   - Create environment for all remote file uploads
#   - Invoke default actor stack
#     - And by consequence use AttachFilesToWorkJob
#     - Somehow to which we inject a callback to deal with
#        pre-made derivatives only after we have a fileset id
#  - Everything that needs to be saved, is saved.
#  - Things like derivatives, visibility, characterization, etc.
#     are all dealt with asychronously, just like an upload
#     through browser would be, via Hyrax.
#  - This puts bulk of the work on the async processes,
#     so that may influence where one allocates horsepower
#     (RAM, CPU) for a big ingest process.
attachment.commit!
```

#### Pros:
- In behavior, closest to OOTB Hyrax (e.g. uploading through a browser).
- Less likely to have implementation blind-spots that create rough edges, or lack of fit-finish.
  - Therefore mitigate additional risk of incomplete ingest and time-consuming repeat?


#### Cons:
- We are able/obligated to use default actor stack (not sure if this is a pro or con).
- Enables less mimicry and more re-use of OOTB Hyrax components.
- Requires us to hook into result of async job with a callback on fileset creation to deal with pre-made derivatives; this is some additional implementation complexity that may be harder to test.

## Older notes, need editing TBD...

Hyrax `AttachFilesToWorkJob` simply adds a fileset+file to a work.
The simple way to leverage Hyrax for file attachment is with this job, which has the following implications:

1. Hyrax is always responsible for creating file set, not the application or `newspaper_works`.
2. If we want to attach a new file to a work, this is fine.
3. If we want to replace a file on a single-file work, we should delete any existing fileset, and then let Hyrax `AttachFilesToWorkJob` create a new fileset in its place (doing both async requires a job in `newspaper_works` to delete, then queue `AttachFilesToWorkJob`).
4. We cannot add pre-made derivatives ever before the master file (see #1).  This is a reasonable ordering constraint, but...
5. We cannot know when the `AttachFilesToWorkJob` is done to add those derivatives, if run asynchronously — unless we make an `after_perform` callback; that is complex.
6. Per #4, we might need to remove any attempt to make a fileset in `NewspaperWorks::Data::WorkDerivatives` (via this mixin; instead of doing this, we need to raise an exception when a fileset is not already present): https://github.com/marriott-library/newspaper_works/blob/1c83a8e4cd107cb74ba0d23e415334ede0e81809/lib/newspaper_works/data/fileset_helper.rb#L20-L28

Things that seem like non-solutions:
- Importing primary files and derivatives in distinct process.
- Only supporting callbacks to create derivatives upon job completion for primary.  I think this adds complexity and obligation to ingest code.

My goal has been to make simple components to allow attach of all files for any page in an NDNP batch in sequence.  This may be easier if we use the following workaround:  Do not use async job for file attachment; instead use lower-level Hydra::Works and ActiveFedora APIs for file attach, and queue the Hyrax `CharacterizeJob` (which will characterize and subsequently queue thumbnail derivative job upon completion).

Benefits to this change:

In this scenario, we can control fileset creation, which means we do not have problems with order of attachment.
