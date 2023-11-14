Handling big id updates can be a challenge, but here are some tips below. 

One of the more challenging parts is getting all dataset keys. Below is a function I wrote to get all the gh issues from `ingestion-management` as a table. This can be used to filter for datasets of interest. 

```R 
pak::pkg_install("jhnwllr/gbifim")
gbifim::gh_issues() %>% # return table of the issues in ingestion-management 
filter(state == "open")  
```
If the data publisher does not provide files, creating separate files for each dataset can be done in R. Note the lack of any file extension. 

```R 
d %>% # perhaps d is a download from gbif
group_split(datasetKey) %>%
map(~ {
ds = .x$datasetKey[1]
.x %>%
select(old,new) %>%
write.table(ds,quote=FALSE,col.names = FALSE,sep=",",row.names=FALSE)
})
```

Next you will need to copy all of the keys files on to remote. 

Remember the structure of the files should be `old_id,new_id` with no header. 

```shell
# don't enter your password each time
eval `ssh-agent -s`
ssh-add

# copy all files onto home/jwaller/
for file in *; do
 echo "Processing file: $file" 
 scp -r $file jwaller@prodcrawler1-vh.gbif.org:/home/jwaller/
done
```

Next migrate the ids. 

```shell 
# log onto remote 
ssh jwaller@prodcrawler1-vh.gbif.org
sudo -u crap -i
cd util

for file in /home/jwaller/*; do
 echo "Processing file: $file"
 filename=$(basename "$file")	
./pipelines-gbif-id-migrator -f $filename -t $filename -p /home/jwaller/$filename
done
```

If you have millions of ids to migrate it might be worthwhile to use `nohup`. 

```shell
nohup sh -c 'for file in /home/jwaller/*; do filename=$(basename "$file"); ./pipelines-gbif-id-migrator -f $filename -t $filename -p /home/jwaller/$filename; done' &
```

At this point I think it is helpful to close all the issues associated with the migrated ids. Example below using the `gh` command line tool. 

```shell 
issues=("805" "804" "803" "802" "801" "800" "799" "798" "797" "796" "795" "794" "793" "792" "791" "790")
for iss in "${issues[@]}"; do
    echo $iss
	gh issue close $iss
done
```

Finally you can recrawl the datasets. 

```shell 
./recrawl --clean-archive --clean-zk --recrawl 8016518a-f762-11e1-a439-00145eb45e9a 871bbe1d-c45f-45cc-b5cd-b79f4eb37485 98c51784-da02-4f0e-81a4-f3635cb3cba7
```

If everything worked, then there shouldn't be new gh issues popping up after the recrawl. 
