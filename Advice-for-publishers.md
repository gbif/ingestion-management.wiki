If you have gotten an email from us about your the `occurrenceIds` changing, this document will explain what to do. 

### Background

The `occurrenceId` published in a dataset allows GBIF to determine whether an occurrence record is **new** to GBIF. If it is new to GBIF, it needs a new `gbifId`. Sometimes publishers will encode information about the occurrence record, such as the collection or institution code, into their `occurrenceId`, so that when the collection or institiution changes, the `occurrenceId` will change, but the underlying occurrence record remains the same. 

These simple insertion and deletion events, lead GBIF to change the `gbifId`s unnecessarily. 

| old occurrenceId              | new  occurrenceId                          |
| ------------------------------| ------------------------------------------ |
| BRA:UFPR:UPCB:37306           | BRA:UFPR:UPCB:**00000**37306               |
| ESPOCH:ESPOCH**ME**:000190 		  | ESPOCH:ESPOCH:000190                   |
| urn:catalog:CM:**VertPaleo**:090430 |  urn:catalog:CM:**VP**:090430 |
| **urn:catalog:ITESM:ITESM:81-17**e5f0759bdcb967a24adcd38a1808296c | e5f0759bdcb967a24adcd38a1808296c |



However, these identifers often provide a convenient, best-available means of creating consistent, unambiguous references to these individual records.


`occurrenceId`


`occurrenceId` and `gbifId`

### triplet code 

### id update file structure 

The file we need to update should look like this


Can be nice to name the file with the uuid of the dataset



### identifying occurrences

GBIF [occurrence IDs](https://www.gbif.org/developer/occurrence#p_occurrenceId) (gbifIDs) are not designed as persistent identifiers—in fact, they are simply the numeric string used to form the URL of any individual occurrence, for example [2284341217](https://www.gbif.org/occurrence/2284341217)). However, these identifers often provide a convenient, best-available means of creating consistent, unambiguous references to these individual records.


### Path from occurrenceId to gbifId



`occurrenceId` and `gbifId`


Refinements to GBIF's data ingestion processes will enable data managers and publishers to make better, more informed choices when updates to their data alter the unique identifiers assigned to each occurrence record in GBIF.org.

GBIF [occurrence IDs](https://www.gbif.org/developer/occurrence#p_occurrenceId) (gbifIDs) are not designed as persistent identifiers—in fact, they are simply the numeric string used to form the URL of any individual occurrence, for example [2284341217](https://www.gbif.org/occurrence/2284341217)). However, these identifers often provide a convenient, best-available means of creating consistent, unambiguous references to these individual records.

As a result, improving their stability can help the data holders and researchers who cite and link to specimen or observation records, even as they await the results of initiatives across the GBIF community aimed at developing a robust global system of unique persistent identifiers. ([This issue](https://github.com/gbif/pipelines/issues/677) can provide an introduction into the technical details for those interested learning more about the wider topic.)

With the introduction of these back-end improvements, when publishers update datasets, the data-processing pipeline analyses each update and alerts the GBIF help desk if it detects an unusually high number of altered identifiers. Staff can then review the data and work the data publishers to confirm whether the changes are intentional or not. Secretariat staff will monitor and refine the threshold for triggering this process over time.

Data publishers typically change GBIF occurrence IDs for one of three reasons:

Administrative updates reflecting policy decisions, such as the adoption of new identifiers (e.g. [CETAF Stable Identifiers](https://cetaf.org/resources__trashed/best-practices/cetaf-stable-identifiers-csi-2/)) or patterns (e.g. [institutionCode](https://dwc.tdwg.org/terms/#dwc:institutionCode):[collectionCode](https://dwc.tdwg.org/terms/#dwc:collectionCode):[catalogNumber](https://dwc.tdwg.org/terms/#dwc:catalogNumber)), the introduction of website encryption (e.g. http > https), or changes to the data-holding institution's name or packaging of datasets
Unintentional mistakes inadvertently caused behind the scenes by software updates, faulty scripts or other technical glitches
Lack of awareness that introducing widespread or frequent changes to occurrence IDs may have downstream consequences for other users
In case of the first example, the GBIF help desk now has a workflow for engaging data publishers to coordinate administrative changes, detect accidental mistakes and preserve the provenance and consistency of individual records without creating new occurrence IDs.

"Maintaining the stability of gbifIDs is critical for building trust in both research and the systems on which it depends," said [David Shorthouse](https://orcid.org/0000-0002-3207-3584), developer of [Bionomia](https://bionomia.net/), an open curatorial environment for linking and crediting natural history specimen records to the experts who collected and identified them. "Any improvements in the durability and persistence of gbifIDs brings more stability to Bionomia, more trust in links our volunteers establish, and greater potential for completing round-trip workflows to reincorporate digital enhancements back into collections management systems and other local data stores."

"Stable occurrence IDs are a precondition for matching material citations in publications to occurrences and thus to extend access to and knowledge about an occurrence," said [Donat Agosti](https://orcid.org/0000-0001-9286-1200), president of GBIF participant and data publisher [Plazi](https://www.gbif.org/publisher/7ce8aef0-9e92-11dc-8738-b8a03c50a862/metrics). "These matches provide the first step toward revealing occurrences hidden in publications and linking the specimens in natural history collections to taxonomic treatments in their libraries—a hot topic currently supported by the EU-funded [BiCIKL](https://bicikl-project.eu/) project, Swiss universities and the [Arcadia Fund](https://www.arcadiafund.org.uk/)."

With these changes in place, GBIF will now start work on developing tools that monitor the stability of occurrence IDs by institution and country and help data users assessing whether the IDs fulfil their needs.


https://www.gbif.org/news/2M3n65fHOhvq4ek5oVOskc/new-processing-routine-improves-stability-of-gbif-occurrence-ids

As you might already know, when an occurrence record has a new occurrenceID for a given dataset, our system considers it to be a new occurrence.


In this case, this means that the occurrence URLs would be deprecated when ingesting the newest versions of these datasets.

We would like to check with you if those changes were intentional. Do you know if this is the case?
Please let us know, thanks! We are happy to resume the dataset ingestion.

Note that some users rely on those occurrence URLs and gbifids (like https://bionomia.net/ for example). In an attempt to improve
the stability of the occurrence URLs and gbifids, we have implemented a warning system to detect these type of changes in datasets (see this news item).
If the data publisher can provide us with a list of old and new occurrenceIDs per record, we can avoid the identifier and URL changes. Could that be an option?

Please let us know if you have any question. Thanks!

All the best,

You can skip/fix identifier validation using [the registry UI](https://registry.gbif.org/dataset/03e0cd8d-58b5-4c3b-9a71-1f82556afa37/ingestion-history).