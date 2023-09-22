This article will explain how to handle basic `occurrenceId` ingestion management issues. 

### Decision tree for new occurrenceId issues  

Checklist for deciding whether to email publisher: 

1. Do the `occurrenceId` have obvious substitutions or deletions? 

| **old** occurrenceId              | **new**  occurrenceId                          |
| ------------------------------| ------------------------------------------ |
| BRA:UFPR:UPCB:37306           | BRA:UFPR:UPCB:**00000**37306               |
| ESPOCH:ESPOCH**ME**:000190 		  | ESPOCH:ESPOCH:000190                   |
| urn:catalog:CM:**VertPaleo**:090430 |  urn:catalog:CM:**VP**:090430 |
| **urn:catalog:ITESM:ITESM:81-17**e5f0759bdcb967a24adcd38a1808296c | e5f0759bdcb967a24adcd38a1808296c |
| **urn:catalog:AK:AK:MA**73331 | 73331 |

If yes, email the publisher? 

2. Check if dataset mentions being aggregated or reduced resolution. 

If yes, it usually isn't necessary to email the publisher. 

3. Check if ipt page mentions good reason for id update. 
   - if yes -> maybe still email publisher

Finally, Check if more from same ipt installation (if many open issues), and send only one email for all of the datasets.  
