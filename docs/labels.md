# Label definitions

Each line of a `labels.jsonl` file is one flagged item: its upstream id field(s), as given in that
benchmark's README, and a list of labels. For example:

```json
{"id": 30, "labels": ["needs_rewording"]}
{"split": "Location", "id": 0, "labels": ["wrong_mask"]}
```

| Label | Meaning |
|---|---|
| `drop` | Our reviewers removed the item: it is ambiguous, unanswerable from its inputs, has no single correct option, or the reviewers could not agree on one answer. |
| `wrong_answer` | Our reviewers changed the answer key: the published key is incorrect, or, together with `needs_rewording`, the key changed as part of the rewording. |
| `needs_rewording` | The question, options or instruction is ambiguous or incorrect as written and needs rewording before the item can be scored reliably. |
| `wrong_mask` | Our reviewers replaced the target mask (pointing benchmarks only): it does not match the instruction, or, together with `needs_rewording`, it was redrawn to fit the reworded instruction. |

An item can carry several labels. Reviewed items that are not listed were not flagged by our
reviewers (for EgoPlan-Bench2, only the items in `reviewed_indices.txt` were reviewed). The
files give no replacement answers, wording or masks.
