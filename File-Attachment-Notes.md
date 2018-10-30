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
