Sometimes it necessary to close or re-label a lot of issues in bulk. I found this can be done somewhat easily using the `gh` command line tool. 

### Setup 

You can install `gh` on Windows, but I am using it on [Windows WSL](). 

How to install on Windows WSL. Probably will work for other systems. This worked for me, but you might have to look up something for your specific setup. 

```shell
sudo apt update
sudo apt install gh
```

Also, for `gh` to work you have to clone the repo to your local machine. 

```shell 
gh repo clone gbif/ingestion-management
cd ingestion-management
```

### Simple but not very useful `gh` commands 

Here are some simple `gh` commands to get started with, but these are not very useful in real life. 

**Get a list of issues according to a search** 

```shell
gh issue list --search "is:closed label:"Country MEXICO"
```

**Close an issue with issue number**

```shell 
gh issue close 123
```

**Assign yourself or someone else to an issue** 

```shell
gh issue assign 123 jhnwllr
```

### Useful bulk scripts 

Doing single command like above isn't very useful because it is easier to just use the web interface. However, if you need to close a lot of issue or re-label them, `gh` becomes more useful. 

**Close all issues and re-label them according to a search** 

```shell 
gh issue list --search 'is:issue is:open label:"Country MEXICO" label:"Contacted"' --limit 5000 |
awk '{print $1}' |
while read issue; do 
echo $issue
gh issue edit $issue --add-label "occurrenceID migrated"
gh issue close $issue
done
```

**Extract the datasetKey from an issue**

```shell
issue=$123
DATASET_KEY=$(
gh issue view $issue --json labels | 
jq '.labels[].name' | 
grep -P '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | 
grep -vE 'pub:|inst:' | 
tr -d '"'
)
```

**Close all issues older than 2 months, allow failed ids, and recrawl**

```shell 
# fill in your password and user  
export GBIF_PWD=""
export GBIF_USER=""

# Calculate the date two months ago
current_date=$(date '+%Y-%m-%d')
two_months_ago=$(date -d "$current_date -2 months" '+%Y-%m-%d')
echo "Current date: $current_date"
echo "Two months ago: $two_months_ago"

# run allowed failed identifiers and label issue 
gh issue list --search "is:issue created:<$two_months_ago assignee:jhnwllr is:open label:contacted" --limit 1000 |
awk '{print $1}' |
while read issue; do 
echo $issue
# Extract datasetKey from issue 
DATASET_KEY=$(
gh issue view $issue --json labels | 
jq '.labels[].name' | 
grep -P '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | 
grep -vE 'pub:|inst:' | 
tr -d '"'
)
echo $DATASET_KEY
# Allow failed ids via the API
curl -i -X POST -u "$GBIF_USER:$GBIF_PWD" -H "Content-Type:application/json" -d '' "https://api.gbif.org/v1/pipelines/history/identifier/$DATASET_KEY/allow"
# recrawl the dataset 
curl -i -X POST -u "$GBIF_USER:$GBIF_PWD" "https://api.gbif.org/v1/dataset/$DATASET_KEY/crawl" -H 'accept: */*' -d ''
# add label to issue 
gh issue edit $issue --add-label "resumes ingestion with new occurrenceIDs"
# add comment about script so people aren't confused
gh issue comment $issue --body "This issue was closed with a script because it was older than two months, please re-open if you think this is incorrect."
# finally close the issue 
gh issue close $issue
done
```

**Skip id checks for a datasets in a search** 

```shell
gh issue list --search 'is:issue is:closed label:"inst: f9df6cff-21d4-4d4b-8da4-eda454f5a086"' --limit 5000 |
awk '{print $1}' |
while read issue; do 
echo $issue
DATASET_KEY=$(
gh issue view $issue --json labels | 
jq '.labels[].name' | 
grep -P '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | 
grep -vE 'pub:|inst:' | 
tr -d '"'
)
echo $DATASET_KEY

# add labels that checks were disabled
gh issue edit $issue --add-label "occurrenceID checks disabled"
gh issue edit $issue --add-label "resumes ingestion with new occurrenceIDs"
# add comment why you did it
gh issue comment $issue --body "Id checks skipped because OBIS."

# skip id checks 
curl -i -X 'POST' -u "$GBIF_USER:$GBIF_PWD" \
  "https://api.gbif.org/v1/dataset/$DATASET_KEY/machineTag" \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "namespace": "pipelines.gbif.org",
  "name": "id_threshold_skip",
  "value": "true"
}'
# recrawl 
curl -i -X POST -u "$GBIF_USER:$GBIF_PWD" "https://api.gbif.org/v1/dataset/$DATASET_KEY/crawl" -H 'accept: */*' -d ''
# close issue 
gh issue close $issue
done
```
**Migrate all ids in a search**

```shell
gh issue list --search 'is:issue is:open label:"pub: bcbe7ef4-5cc8-4197-bccc-1e279fb498a7"' --limit 1000 |
awk '{print $1}' |
while read issue; do 
echo $issue
DATASET_KEY=$(
gh issue view $issue --json labels | 
jq '.labels[].name' | 
grep -P '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | 
grep -vE 'pub:|inst:' | 
tr -d '"'
)
echo $DATASET_KEY

# add labels that ids were migrated
gh issue edit $issue --add-label "occurrenceID migrated"

# recrawl 
curl -i -X POST -u "$GBIF_USER:$GBIF_PWD" "https://api.gbif.org/v1/dataset/$DATASET_KEY/crawl" -H 'accept: */*' -d ''

# close issue 
gh issue close $issue
done
```