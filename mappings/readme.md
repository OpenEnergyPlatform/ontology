# OEO Mappings
This folder contains sets of mappings between the OEO and other energy-related ontologies.

## Notes on File Structure

The mappings are documented according to [SSSOM](https://mapping-commons.github.io/sssom/dev/) (Simple Standard for Sharing Ontology Mappings). For each mapping set, three files are provided:
- `header_subject-object.yml`: a YAML file containing metadata for the mapping set.
- `mappings_subject-object.tsv`: a TSV file containing the mapping set.
- `subject-object.sssom.tsv`: a SSSOM/TSV file containing both the header and the mapping set.

In the file names, `subject` is replaced with an abbreviation for the subject ontology, and `object` is replaced with an abbreviation for the object ontology.

## Notes on Terminology

- Each line in a tsv file is a single *mapping*. The entire tsv file is a *mapping set*.

## tsv File Fields

1. **subject_id**
   - The CURIE for the source of the mapping.
2. **subject_label**
   - A human-readable label for the source of the mapping.
   - This should match the `rdfs:label` annotation of the term.
3. **predicate_id**
   - The relation between the subject/source and the object/target.
   - `skos:broadMatch` indicates that the object term is broader than the subject term.
   - `skos:narrowMatch` indicates that the object term is narrower than the subject term.
   - Refer to [this page](https://mapping-commons.github.io/sssom/dev/spec-model/#allowed-and-common-mapping-predicates) for a list of common predicates and basic usage guidelines.
   - Refer to [this page](https://mapping-commons.github.io/sssom/dev/mapping-predicates/) for more detailed usage guidance (e.g. differences between "related", "close", "exact", "narrow" and "broad" in SKOS terminology).
4. **object_id**
   - The CURIE for the target of the mapping.
5. **object_label**
   - A human-readable label for the target of the mapping.
   - This should match the `rdfs:label` annotation of the term.
6. **mapping_justification**
   - The method used to obtain the mapping.
   - Refer to [this page](https://mapping-commons.github.io/sssom/dev/mapping-justifications/) for an overview of allowable entries for this field.
   - Use `semapv:ManualMappingCuration` if the mapping was created by a human based on their domain knowledge.
7. **confidence**
   - A number between 0 and 1 indicating the mapping author's confidence in the accuracy of the mapping.
   - 0 indicates 0%/no confidence. 1 indicates 100%/full confidence.
8. **author_id**
   - A CURIE referencing the person/people who created the mapping.
   - ORCIDs are preferred (e.g. `orcid:0009-0009-2960-3474`).
   - Separate multiple authors using `|` (e.g. `orcid:author1|orcid:author2`).
9. **reviewer_id**
   - A CURIE referencing the person/people who have reviewed the mapping for accuracy.
   - ORCIDs are preferred (e.g. `orcid:0009-0009-2960-3474`).
   - Separate multiple reviewers using `|` (e.g. `orcid:reviewer1|orcid:reviewer2`).
10. **reviewer_agreement**
      - A number between -1 and 1 indicating the reviewer's confidence in the accuracy of the mapping.
      - -1 indicates full confidence that the mapping is incorrect.
      - 1 indicates full confidence that the mapping is correct.
      - 0 indicates that the reviewer is not sure if the mapping is correct.
11. **comment**
      - Any additional comments regarding the mapping.

## Notes on SSSOM Usage

- Abbreviations for the CURIEs in the mapping set are all listed under `curie_map` in the YAML header file.
- SSSOM **cannot** model complex mappings where entities are mapped to multiple terms (e.g. "A is a close match to 'B with condition C'").
- It is allowed to create multiple mappings for a single subject and a single predicate (e.g. "A is a related match to B" and "A is a related match to C").
- If no suitable entity is found in the object ontology to map to a given subject term, or in the subject ontology to map to a given object term, create a mapping with the value `sssom:NoTermFound` as demonstrated here:
  
    | subject_id        | subject_label | predicate_id    | object_id         | object_label |
    |-------------------|---------------|-----------------|-------------------|--------------|
    | cim:TermA         | TermA         | skos:exactMatch | sssom:NoTermFound |              |
    | sssom:NoTermFound |               | skos:exactMatch | oeo:99990001      | TermB        |

- There are no concrete rules for determining the confidence level of a manually created mapping; the creator should use their best judgement. More information from https://mapping-commons.github.io/sssom/dev/mapping-justifications/:
  
    > [confidence](https://mapping-commons.github.io/sssom/dev/confidence/) is an incredibly useful metric for downstream users, including ETL engineers and data analysts. In an ideal world, all mappings have some kind of confidence associated with them. confidence scores should be read as "the strength of evidence provided in this record/table row (i.e mapping justification) leads us to believe the mapping (e.g. OMOP:44499396 --[skos:broadMatch]--> OMOP:4028717) is correct with 90% confidence.
    > 
    > In manual curation, confidence expresses the domain expertise degree of conviction that the asserted mapping holds true. While manual mapping curation is still considered a gold standard, in practice human agents have (a) varying levels of expertise on the subject domain, (b) varying levels of understanding of the intuitions behind "semantic spaces" and associated concepts and (c) varying levels of metadata associated with a concept to be able to determine a match (definitions, labels, papers, synonyms, etc). Documenting confidence can be very useful both to increase the transparency of data science pipelines that involve entity mappings, and as a means to increase curation speed: rather than trying to achieve 100% confidence for a mapping, which can be extremely time-consuming, it is often better to first "wave through" a mapping with lower confidence to reach coverage, and later revisit low confidence mappings iteratively.
