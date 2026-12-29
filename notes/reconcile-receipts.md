# Why do the totals match after a lost request?

Two print requests each need seven pages. The service prints the first request twice and drops the second. The expected and observed totals both equal fourteen. The second customer still receives nothing.

| Request | Planned pages | Recorded receipts |
| --- | ---: | --- |
| Iris | 7 | 7, 7 |
| Moss | 7 | None |

Compare occurrences of each pair of request ID and page count. Keeping a count for every pair preserves duplicates. A set loses multiplicity and a dictionary keyed by ID can silently overwrite an earlier receipt.

## Choose the comparison

- If arrival order is irrelevant, compare multisets of receipts.
- If a request may be split, compare totals per request and check each part's ID once.
- If order is part of the contract, verify the sequence as well.

To check the example manually, remove a matching receipt for each planned request. One Iris receipt remains and one Moss receipt is missing. The totals alone concealed both errors.
