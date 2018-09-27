## Expectations of Process

* First phase focused on fully-functional import, presumed enumeration over a single batch.
* No initial emphasis on performance or concurrent import.
* Building a de-coupled set of components:
  - reading NDNP-modeled content into Ruby objects that can be traversed and used;
  - Copying metadata, files into respective places of persistence (ActiveFedora for metadata, master to FC, Solr; Derivatives to filesystem).
  - For now, presuming standard ActiveFedora mechanisms for saving, where persistence and indexing are coupled serially; later we may consider alternatives to this, if necessary.
* Focus user stories on issues and pages.
* Presume we have or create a publication (`NewspaperTitle`) work as the parent for issue ingest.

## Goals

1. Be able to ingest existing batches of newspaper content previously exported for NDNP purposes.
2. Use this ability to support a large existing base of users who have such content.
3. Use this ability to support our team's internal testing of scale, re: ingest and application performance using ready-to-import high-quality content.
4. Presume that building NDNP import will provide a basis for and inform future bulk ingest scenarios.
5. Use NDNP ingest as an opportunity to explore and implement tools to ingest from rails console, command-line, and from some kind of web-UI to initiate (the latter should have careful considerations re: security/sandboxing).

## Proposed approach

* Read batches into intermediate/transient objects representing the `issue <>--- page` model, and then pass these issues (as enumerator) to an method importing single issue in the context of a NewspaperTitle (publication) object.
  - Read metadata as needed on enumeration
  - Defer master, derivative file IO to just-in-time
  - Intermediate objects have metadata attribute/accessor schema that looks like the (persisted) model objects to be based upon them.
* Ingest tools construct issues in context of existing or new title/publication (`NewspaperTitle`) for a given batch, by enumerating issues, and within enumerating pages, as these intermediate objects, whose values are to be copied and normalized (as needed) into model objects persisted.
* File storage: import existing file content as master, derivatives, and create thumbnail and additional text derivatives.  Inject derivatives directly into appropriate places (via `Hyrax::DerivativePath`).

## File Storage

* Store (uncompressed) TIFF as master, as-is
* Ingest prepared derivatives
    * ALTO
        * Save as-is
        * --> and create flattened JSON from ALTO
    * JP2, as-is; presume already conforming to profile.
    * PDF page, as-is
    * Extract plain text from PDF or from ALTO, TBD?
        * ALTO seems path of least resistance.
* Create derivatives on ingest
    * Thumbnail JPG
    * Plain text
    * Flattened JSON word-coordinate data.

## Tasks, to be discussed, refined, and turned into issues

### Foundational, pre-requisite tasks?

- [ ] ALTO to JSON flattened word-coordinates
    * Component in NewspaperWorks::TextExtraction namespace.
- [ ] ALTO to plain-text
    * Component in NewspaperWorks::TextExtraction namespace.
- [ ] Derivative attaching adapter:
    * NewspaperWorks::Data::AttachDerivatives.new(page_work).attach(path='/this/that/file', name='json')
    * Ability to attach single, or multiple derivatives (hash) in a single call.
- [ ] Thumbnail maker (programmatic wrapper around what already exists in Hyrax).

### Batch Enumeration

- [ ] NewspaperWorks::Ingest::IssueBatch class:
    * Enumerable, yields path to issue metadata file.
    * from_ndnp(path) class method reads batch metadata.
    * `get` method returns...
        * if IssueBatch was constructed via from_ndnp, an ndnp flag is set, and from_ndnp(path) is called to construct...
- [ ] NewspaperWorks::Ingest::IssueData
    * from_ndnp(path) class method (alternate constructor) reads metadata and sets properties.
    * data property / attribute / accessor contains read data, in whatever source format.
    * accessor methods
        * master — returns path to master file
        * derivatives — returns hash of already made derivatives, keyed by name, value is path.
        * (various attr_accessor, for all metadata fields available to issue).
        * container — returns identifier for container (reel).
        * publication — returns name of publication, possibly including location
- [ ] Page Ingest, TBD. _More to be described here..._
  - Need something that creates an intermediate representation of the page, which has:
    - Path to master
    - Paths to each derivative, by name
    - Page number, which can and should be *extracted from PDF-embedded XMP*, as preferred first source, and _only when not available, fall back to use of numeric order of the reference to the page file(s) group inside the issue manifest XML_.
    - Reference to parent issue.
- [ ] Container (Reel) ingest should be considered a lower-priority refinement, as we want to focus on ingest of issue first, and then make associations to Reel once everything works with issue ingest.

#### Goals for intermediate objects:

* Objects that look a lot like the model objects they are getting imported into.
* Avoid directly creating model objects, and any baggage associated with that.
* Objects that can be easily enumerated over in an natural, idiomatic way.
* Ability to generalize much of the ingest process as a copy of metadata from like-schema objects, and a standard interface to get and import derivatives for works, as they are created.
* Smaller components, looser coupling, contract-driven (where the metadata schema is the contract as much as possible, 1:1).
* Issue objects likely reference an object that looks like a publication/title.  We only use this if we are creating a title not already in the system.  We must presume that the spelled name of publication as spelled in batch and file metadata is consistent.