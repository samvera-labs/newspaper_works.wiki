In addition to Hyrax's [BasicMetadata](https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb) module, each newspaper work type includes content-type-specific metadata fields for rich description.

## NewspaperTitle
| Property name | Predicate |
|--------------|-----------|
| `alternative_title` | `http://purl.org/dc/terms/alternative`
| `place_of_publication` | `http://id.loc.gov/vocabulary/relators/pup`
| `issn` | `http://id.loc.gov/vocabulary/identifiers/issn`
| `lccn` | `http://id.loc.gov/vocabulary/identifiers/lccn`
| `oclcnum` | `http://purl.org/ontology/bibo/oclcnum`
| `held_by` | `http://id.loc.gov/ontologies/bibframe/heldBy`
| `edition_name` | `http://id.loc.gov/ontologies/bibframe/editionStatement`
| `frequency` | `http://www.rdaregistry.info/Elements/u/P60538`
| `preceded_by` | `http://rdaregistry.info/Elements/u/P60261`
| `succeeded_by` | `http://rdaregistry.info/Elements/u/P60278`
| `publication_date_start` | `http://schema.org/startDate`
| `publication_date_end` | `http://schema.org/endDate`


## NewspaperContainer
| Property name | Predicate |
|--------------|-----------|
| `alternative_title` | `http://purl.org/dc/terms/alternative`
| `place_of_publication` | `http://id.loc.gov/vocabulary/relators/pup`
| `issn` | `http://id.loc.gov/vocabulary/identifiers/issn`
| `lccn` | `http://id.loc.gov/vocabulary/identifiers/lccn`
| `oclcnum` | `http://purl.org/ontology/bibo/oclcnum`
| `held_by` | `http://id.loc.gov/ontologies/bibframe/heldBy`
| `extent` | `http://purl.org/dc/terms/extent`
| `publication_date_start` | `http://schema.org/startDate`
| `publication_date_end` | `http://schema.org/endDate`

## NewspaperIssue
| Property name | Predicate |
|--------------|-----------|
| `alternative_title` | `http://purl.org/dc/terms/alternative`
| `place_of_publication` | `http://id.loc.gov/vocabulary/relators/pup`
| `issn` | `http://id.loc.gov/vocabulary/identifiers/issn`
| `lccn` | `http://id.loc.gov/vocabulary/identifiers/lccn`
| `oclcnum` | `http://purl.org/ontology/bibo/oclcnum`
| `held_by` | `http://id.loc.gov/ontologies/bibframe/heldBy`
| `volume` | `http://purl.org/ontology/bibo/volume`
| `edition_name` | `http://id.loc.gov/ontologies/bibframe/editionStatement`
| `edition_number` | `http://id.loc.gov/ontologies/bibframe/editionEnumeration`
| `issue_number` | `http://purl.org/ontology/bibo/issue`
| `extent` | `http://purl.org/dc/terms/extent`
| `publication_date` | `http://purl.org/dc/terms/issued`

## NewspaperPage
| Property name | Predicate |
|--------------|-----------|
| `text_direction` | `http://www.w3.org/ns/oa#textDirection`
| `page_number` | `http://schema.org/pagination`
| `section` | `http://purl.org/ontology/bibo/section`
| `height` | `http://dbpedia.org/ontology/height`
| `width` | `http://dbpedia.org/ontology/width`


## NewspaperArticle
| Property name | Predicate |
|--------------|-----------|
| `alternative_title` | `http://purl.org/dc/terms/alternative`
| `place_of_publication` | `http://id.loc.gov/vocabulary/relators/pup`
| `issn` | `http://id.loc.gov/vocabulary/identifiers/issn`
| `lccn` | `http://id.loc.gov/vocabulary/identifiers/lccn`
| `oclcnum` | `http://purl.org/ontology/bibo/oclcnum`
| `held_by` | `http://id.loc.gov/ontologies/bibframe/heldBy`
| `text_direction` | `http://www.w3.org/ns/oa#textDirection`
| `page_number` | `http://schema.org/pagination`
| `section` | `http://purl.org/ontology/bibo/section`
| `genre` | `http://www.europeana.eu/schemas/edm/hasType`
| `author` | `http://id.loc.gov/vocabulary/relators/aut`
| `photographer` | `http://id.loc.gov/vocabulary/relators/pht`
| `volume` | `http://purl.org/ontology/bibo/volume`
| `edition_name` | `http://id.loc.gov/ontologies/bibframe/editionStatement`
| `edition_number` | `http://id.loc.gov/ontologies/bibframe/editionEnumeration`
| `issue_number` | `http://purl.org/ontology/bibo/issue`
| `geographic_coverage` | `http://purl.org/dc/terms/spatial`
| `extent` | `http://purl.org/dc/terms/extent`
| `publication_date` | `http://purl.org/dc/terms/issued`