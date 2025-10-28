# Clio Tools

This repository contains a set of tools designed to work with **Clio**.

## Features

- Data deletion
- Data verification
- Import and export of data
- And more utilities to manage Clio datasets efficiently

## Usage

Most of the tools, except for data verification, are located in the `tools` folder.

### `cassandra_delete_range`

This tool allows you to delete data from specific ranges in Cassandra tables.

#### Steps to use:

1. **Check available ledger ranges:**

```bash
go run cassandra_delete_range.go get-ledger-range --keyspace "<keyspace_name>" --username "<username>" --password "<password>" --hosts "<host1,host2,...>"

This will display the ledger ranges available in your Cassandra keyspace.

Delete a specific range:

You can delete data before or after a specific ledger index using the flags:

--delete-before <ledger_index>
--delete-after <ledger_index>


