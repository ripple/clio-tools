### `cassandra_delete_range`

This tool allows you to delete data from specific ledger ranges in Cassandra tables.
It includes features for resuming interrupted deletions and skipping specific tables.

#### Steps to use

1. **Check available ledger ranges:**

First run the Following to confirm that you can connect to your database and the go tool can find the corresponding ledger_range

```bash
go run cassandra_delete_range.go get-ledger-range --keyspace "<keyspace_name>" --username "<username>" --password "<password>" --hosts "<host1,host2,...>"
```
This will display the available ledger ranges in your Cassandra keyspace.

2. **Delete data before or after a specific ledger index:**
Use the following flags to specify the range of data you want to delete:

```bash
--delete-before <ledger_index>
--delete-after <ledger_index>
```

Simply replace get-ledger-range with one of the above flags.
The tool will begin deletion based on the specified range.

⚠️ Note: Double-check the range before running this command — there is no undo.

If the deletion process is interrupted, the tool supports a checkpoint and resume feature.
To continue from the last checkpoint, rerun the same command with the --resume flag.

Example:
```bash
go run cassandra_delete_range.go --delete-before 70000000 --resume \
  --keyspace "<keyspace_name>" \
  --username "<username>" \
  --password "<password>" \
  --hosts "<host1,host2,...>"
  ```

3. **Skip specific tables**

You can choose to skip certain tables during deletion.
Run the following command to see all available options:
```bash
go run cassandra_delete_range.go --help
  ```
