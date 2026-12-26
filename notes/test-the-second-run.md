# Test the second run

A retry may be the first observable sign of a duplicate write. Counting successful requests misses this failure.

For a bookmark import, write down the expected IDs and labels. Import the same sample twice into an isolated store. Compare both snapshots, including order where it is part of the contract. Two successful runs with four rows instead of two expose a duplicate.

A count alone also misses replacement errors. Two lists may contain the same number of rows while assigning different IDs. Add one conflicting label to determine which version survives.

[Reproduce the comparison](https://github.com/Tif-Yang/AI-Lab/tree/main/experiments/bookmark-import) · [Review the result](https://github.com/Tif-Yang/Agent-Workflows/blob/main/examples/bookmark-import.md)
