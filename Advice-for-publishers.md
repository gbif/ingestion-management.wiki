If you have gotten an email from us about **ingesting pausing** because of `occurrenceId` changes, this document will explain what to do. 

### Background

The `occurrenceId` published in a dataset allows GBIF to determine whether an occurrence record is **new** to GBIF. If it is new to GBIF, it needs a new `gbifId` (A big integer like 12039293). Sometimes publishers will encode information about the occurrence record, such as the collection or institution code, into their `occurrenceId`, so that when the collection or institution changes, the `occurrenceId` will change, but the underlying occurrence record remains the same. 

These simple insertion and deletion events, lead GBIF to change the `gbifId` unnecessarily. Real examples below with changes in **bold**.

| **old** occurrenceId              | **new**  occurrenceId                          |
| ------------------------------| ------------------------------------------ |
| BRA:UFPR:UPCB:37306           | BRA:UFPR:UPCB:**00000**37306               |
| ESPOCH:ESPOCH**ME**:000190 		  | ESPOCH:ESPOCH:000190                   |
| urn:catalog:CM:**VertPaleo**:090430 |  urn:catalog:CM:**VP**:090430 |
| **urn:catalog:ITESM:ITESM:81-17**e5f0759bdcb967a24adcd38a1808296c | e5f0759bdcb967a24adcd38a1808296c |
| **urn:catalog:AK:AK:MA**73331 | 73331 |

### What should you do? 

If you know that you changed your ids because of the occurrences are actually different, you can let us know, and we will ingest the dataset with the changes. 

Examples of legitimate `occurrenceId` changes : 
* The occurrences are totally different.
* The dataset creates artificial occurrences through aggregation. 

If your id changed for a reason not listed above, then `gbifId` should not be changed. In these cases, the old and new id relationship should probably be preserved. This can be done by providing GBIF with the relationship between the old `occurrenceId` and new `occurrenceId`. 

If you send **helpdesk@gbif.org** the relationship between the old and new ids, we can re-map the current `gbifId` to your new `occurrenceId`. 

The file should be a **comma delimited** file with **no header** giving the `old,new` relationship. 

```
your_old_occurrenceId_1,your_new_occurrenceId_1
your_old_occurrenceId_2,your_new_occurrenceId_2
your_old_occurrenceId_3,your_new_occurrenceId_3
your_old_occurrenceId_4,your_new_occurrenceId_4
your_old_occurrenceId_5,your_new_occurrenceId_5
your_old_occurrenceId_6,your_new_occurrenceId_6
your_old_occurrenceId_7,your_new_occurrenceId_7
```

The mappings of `old` -> `new` don't have to be in any particular order. It is also nice if you can name the file with the GBIF datasetKey uuid, but it's not necessary. 

### Creating stable occurrenceIds

If you are already changing your `occurrenceId`, it might be time to think about creating an more stable identifier. A good choice, but not the only one, is to use a [uuid](https://en.wikipedia.org/wiki/Universally_unique_identifier). Generally, avoiding encoding information into your `occurrenceId`, like institution code or collection information, is going to make them more stable because you won't have to change the `occurrenceId` if this information changes. 

