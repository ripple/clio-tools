# Ledger Comparison Tool

This Go tool compares ledger data between two XRPL endpoints by fetching random ledger indices and reporting matches or mismatches.
Used to verify data after database migration.

## Features

- Compare ledger data between two endpoints
- Automatic retries with exponential backoff
- Ignores `"warning"` fields for clean comparison
- Batch processing with configurable concurrency
- Summary of mismatches and errors

## Configuration

Edit constants in the go file:

```go
const (
    minLedgerIndex = 32750
    maxLedgerIndex = 99000000
    numSamples     = 50000
    maxConcurrency = 1
    maxRetries     = 5

    endpoint1 = "http://35.89.58.127:51233"
    endpoint2 = "https://s1.ripple.com:51233"
)
```

Run the tool by simply doing 
```bash
go run compare_ledger_data.go
```
