The ingestion management workflows are still a work in progress.
This means that we want to gather statistics and numbers on the way those issues get resolved. To help gather those numbers, we use the following labels:

* **occurrenceID migrated**: we were sent a table of old to new occurrenceID and migrated the IDs
* **occurrenceID checks disabled**: we know that the occurrenceID will change at every update so the checks were disabled
* **publisher changed back occurrenceIDs**: the publisher put their original identifiers back
* **resumes ingestion with new occurrenceIDs**: we resumed the dataset ingestion without anything else changing
* **Contacted**: the publishers were contacted
* **occurrenceID - large change in record counts**: The issue was created because a large fluctuation in the number of occurrence records.

See also: See the list here: https://github.com/gbif/ingestion-management/labels?q=occurrenceID

Please add the appropriate labels before closing the issues.