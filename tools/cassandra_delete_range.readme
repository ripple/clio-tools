### `cassandra_delete_range`

This tool allows you to delete data from specific ranges in Cassandra tables.

#### Steps to use

1. **Check available ledger ranges:**

First run the Following to confirm that you can connect to your database and the go tool can find the corresponding ledger_range

```bash
go run cassandra_delete_range.go get-ledger-range --keyspace "<keyspace_name>" --username "<username>" --password "<password>" --hosts "<host1,host2,...>"
```

2. Use the following flags to delete data before or after a specific ledger index:
```bash
--delete-before <ledger_index>
--delete-after <ledger_index>
```

Simply replace get-ledger-range with the above command. The go tool will start running. Please note to double check the range you need to delete as there is no redo function.

If the deletion tool breaks or somehow is disruptted in the middle of the deletion, this tool has a checkpoint and continue function. 
Make sure to rerun the same command but simply add a "--resume" at the end.

3. For this tool, you can also specify tables you would like to skip in deletion. Please run go run cassandra_delete_range.go --help to see the option flags.

