This article will explain how to handle basic `occurrenceId` ingestion management issues. 

## Assessing new ingestion management issues  

Most issues can be assessed by asking a few basic questions below. 

**Do the ids have obvious substitutions or deletions?** 

| **old** occurrenceId              | **new**  occurrenceId                          |
| ------------------------------| ------------------------------------------ |
| BRA:UFPR:UPCB:37306           | BRA:UFPR:UPCB:**00000**37306               |
| ESPOCH:ESPOCH**ME**:000190 		  | ESPOCH:ESPOCH:000190                   |
| urn:catalog:CM:**VertPaleo**:090430 |  urn:catalog:CM:**VP**:090430 |
| **urn:catalog:ITESM:ITESM:81-17**e5f0759bdcb967a24adcd38a1808296c | e5f0759bdcb967a24adcd38a1808296c |
| **urn:catalog:AK:AK:MA**73331 | 73331 |

If yes, email the publisher.

**Does the dataset description mention being aggregated or reduced resolution from sampling?**

If yes, it usually isn't necessary to email the publisher. 

You should allow failed identifiers for the dataset. 

Next, you should turn off occurrence id checks for that dataset. 

[Instructions Here](https://github.com/gbif/ingestion-management/wiki/Turning-off-id-checks-for-a-dataset)

**Where the occurrences in the dataset deleted?** 

The ingestion management id checker will also create issues for datasets when a publisher deletes are large amount of records. 

In these cases, it is still a good idea to email the publisher, but perhaps mention that occurrences look like they were deleted. 

**Does the ipt page mentions good reason for id update?** 

If yes, maybe still email the publisher to make sure they know the consequences. 

**Are there more than one dataset for the same ipt or publisher?** 

You can use the GitHub tags `inst: uuid` and `pub : uuid` to see all other issues open from the same source. 

If there are many datasets, try to send only one email for all of the datasets. 

## After the publishers responds

If the publisher wants to fix the problem, you can send them the article below, which explains what they should do. 

[Advice for publishers](https://github.com/gbif/ingestion-management/wiki/Advice-for-publishers)

## Remapping ids 

See article : 

[Running the pipelines-gbif-id-migrator](https://github.com/gbif/ingestion-management/wiki/Running-the-pipelines%E2%80%90gbif%E2%80%90id%E2%80%90migrator)

## When should you give up and "allow failed identifiers"? 

As a rule of thumb, if the publishers haven't responded to any messages in **2 months** you can **allow failed identifiers** and close the issue. 

Also, add the tag `resumes ingestion with new occurrenceIDs`. 

Keep in mind the "2 months limit" is a guideline, which you can choose to ignore if you extra information about the publisher (like maybe the dataset if very large so maybe it's worth contacting them again). 

## Closing the issue

When either the publisher hasn't responded or you have fixed the problem, it's time to close the issue. 

Please tag the issue with the appropriate label, depending how the issue was resolved. 

See article : 

[Labels-and-what-they-mean](https://github.com/gbif/ingestion-management/wiki/Labels-and-what-they-mean)

