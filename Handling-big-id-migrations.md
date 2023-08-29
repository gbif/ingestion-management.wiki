Handling big id updates can be a challenge, but here are some tips below. 

One of the more challenging parts is getting all of the gh issues and dataset keys that are relevant for processing a below is a `ingestion-management`. Below is a function I wrote to get all the gh issues as a table. This can be used to filter datasets. 

```R 
pak::pkg_install("jhnwllr/gbifim")
gbifim::gh_issues() %>% # return table of the issues in ingestion-management 
filter(state == "open")  
```

Next you will need to copy all of the 

old id, new id no header 

```
# copy all files onto home/jwaller/
for file in *; do
 echo "Processing file: $file" 
 scp -r $file jwaller@prodcrawler1-vh.gbif.org:/home/jwaller/
done

```