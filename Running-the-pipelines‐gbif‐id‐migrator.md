Here is the general way to run `pipelines-gbif-id-migrator` after a publisher has given you the mappings between the old and new `occurrenceIds`. See also: https://github.com/gbif/pipelines/tree/8a0affed7bcfd0cc560e19fee1e1ed71f0d7299a/gbif/identifiers/diagnostics

## How to run 

Open a terminal that has `ssh` and `scp` installed. These should be available on **Mac** or **Windows WSL**. Also you can use **PowerShell** on Windows. 

The publisher should have supplied you with a id migration text file. The file should be a simple text file comma delimited file with no header giving the `old,new` relationship. I am calling this file **old_new_ids.csv**, but you can name the file whatever you want. 

**old_new_ids.csv**
```
old_id_1,new_id_1
old_id_2,new_id_2
old_id_3,new_id_3
old_id_4,new_id_4
old_id_5,new_id_5
old_id_6,new_id_6
old_id_7,new_id_7
```

Copy this file onto `prodcrawler1-vh.gbif.org` using `scp`. 

Replace **jwaller** with your username. You will need, of course, GBIF admin access to do this. 

```shell
scp -r old_new_ids.csv jwaller@prodcrawler1-vh.gbif.org:/home/jwaller/
```

Next log into `prodcrawler1-vh.gbif.org`. Replace **jwaller** with your username. 

```shell
ssh jwaller@prodcrawler1-vh.gbif.org
```
If you are logged on your prompt should say this `prodcrawler1-vh ~ $`

Once logged onto to `prodcrawler1-vh.gbif.org` switch to user `crap` and navigate to the `util` directory where the migrator script is located. 

```shell 
sudo -u crap -i
cd util
```

Next, run the `pipelines‐gbif‐id‐migrator` script. 

Replace this dummy uuid **c340b172-9584-4bc5-988c-cff78ad77e53**, with uuid of the dataset you are remapping ids for. 

```shell 
./pipelines-gbif-id-migrator -f c340b172-9584-4bc5-988c-cff78ad77e53 -t c340b172-9584-4bc5-988c-cff78ad77e53 -p /home/jwaller/old_new_ids.csv
``` 

If you are migrating occurrenceIDs between datasets, then the script should be `from` (`-f`) **old dataset UUID** `to` (`-t`) **new dataset UUID** 

```shell 
./pipelines-gbif-id-migrator -f af3bce08-0599-45a6-9bfc-08188bcd868e -t e5c5cad9-b987-4bb4-b07b-85488c5fdd80 -p /home/jwaller/old_new_ids.csv
``` 

Next, you should can recrawl the dataset. Replace the dummy uuid **c340b172-9584-4bc5-988c-cff78ad77e53**.

```shell
./recrawl --clean-archive --clean-zk --recrawl c340b172-9584-4bc5-988c-cff78ad77e53
```

If everything worked, then there shouldn't be new ingestion management GitHub issues appearing after the recrawl.

To `exit` from the user `crap` and `prodcrawler1-vh.gbif.org`, run it twice. 

```shell
exit 
exit
```

If it worked, you can close the issue with the label `occurrenceID migrated`. You might also want to email the publishers, telling them the migration was successful. 
