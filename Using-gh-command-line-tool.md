Sometimes it necessary to process or re-label a lot of issues in bulk. This can be done using the 

If you clone the ingestion-management repo to your local computer, it's possible to use the GitHub command line tool to work directly with issues. 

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
