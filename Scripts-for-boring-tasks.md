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

Get the `datasetKey` tag from an issue. 

```shell 
gh issue view 123 --json labels | jq '.labels[].name' | grep -P '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | grep -vE 'pub:|inst:'
```

