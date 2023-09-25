Sometimes it necessary to close or re-label a lot of issues in bulk. I found this can be done somewhat easily using the `gh` command line tool. 

If you clone the ingestion-management repo to your local computer, it's possible to use the GitHub command line tool to work directly with issues. 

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

### Helpful `gh` commands 

Here are some helpful commands for dealing with issues in bulk. 

Get a list of issues according to a search 

```shell
gh issue list --search "error no:assignee sort:created-asc"
```

When your search is you have to escape the strings 

gh issue list --search 'is:closed label:\"Country MEXICO\" -label:Contacted'


```shell 
gh issue list --search 'is:closed label:"Country MEXICO" -label:Contacted' | awk '{print $1}' | while read column; do     echo "Value in the second column: $column"
done
```
