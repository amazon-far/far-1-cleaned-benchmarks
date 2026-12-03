# EgoPlan-Bench2: review labels

Labels from a human review of [EgoPlan-Bench2](https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2). **This directory contains no data from EgoPlan-Bench2**:
only upstream item ids and labels. Get the benchmark from its official source.

## Source and version
- Official source: https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2
- Version reviewed: `21d21960195a6029ae5d1f51c9474e7e02f339ca`, file(s) `EgoPlan-Bench2.json`
- Scope: A random sample of 150 of the 1,321 items, listed in `reviewed_indices.txt`. Items outside the sample were not reviewed.
- Upstream license: none stated by the authors (see the official source)

## Files
| File | Contents |
|---|---|
| `labels.jsonl` | One record per flagged item: the upstream item id and its labels |
| `reviewed_indices.txt` | The 150 `index` values that were reviewed |
| `LICENSE` | CC BY-NC 4.0 |
| `NOTICE` | Attribution and copyright |

## Labels
41 items are flagged. Reviewed items that are not listed were not flagged by our reviewers.
Item id: `index`: the 0-based position of the item in `EgoPlan-Bench2.json` (a JSON list of
1,321 items) at the version above.

| Label | Items |
|---|---|
| `drop` | 31 |
| `wrong_answer` | 5 |
| `needs_rewording` | 5 |

An item can carry more than one label. See [docs/labels.md](../../docs/labels.md) for definitions.

## Citation
Please cite the original benchmark: Qiu et al., *EgoPlan-Bench2: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios*, arXiv:2412.04447 (2024). https://github.com/qiulu66/EgoPlan-Bench2

This work relies on the Ego4D database. Its license requires the following attribution: "Egocentric Live 4D Perception (Ego4D) Database: A large-scale first-person video database, supporting research in multi-modal machine perception for daily life activity. Ego4D Consortium 2020. https://sites.google.com/view/ego4d/home"
