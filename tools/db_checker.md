# `db_checker`

This Go tool validates data integrity across different Cassandra tables used by Clio or XRPL-backed databases.

## Overview

`db_checker` supports validation of transactions, objects, diffs, and ledger hashes across a specified ledger range.  
It connects to either **ScyllaDB** or **AWS Keyspaces** and checks for inconsistencies or missing data.

## Dependencies
This tool requires clio_etl to be built. Additionally, it requires src/shamap to be built.

## Usage

```bash
./tools/db_checker/db_checker --tx \
  --username <user> --password <pass> \
  --keyspace <keyspace> \
  --hosts "<host1,host2,...>" \
  --fromLedgerIdx <start> --toLedgerIdx <end>
```

### Common Flags

| Flag | Description |
|------|--------------|
| `--tx` | Validate transactions table |
| `--objects` | Validate objects table |
| `--diff` | Validate diff table |
| `--ledgerHash` | Validate `ledger_hashes` table |
| `--ledgerHashFix` | Fix missing or mismatched ledger hashes |
| `--aws-keyspaces` | Enable AWS Keyspaces mode (requires `--cert-path`) |
| `--step` | Number of transactions to check concurrently |
| `--fromLedgerIdx`, `--toLedgerIdx` | Ledger range to validate |

Run with `--help` to see all options.

Examples
Check Transactions
```bash
./tools/db_checker/db_checker --tx \
  --username user --password pass \
  --keyspace xrpl --hosts "10.0.0.1" \
  --fromLedgerIdx 86562170 --toLedgerIdx 86562172
```
