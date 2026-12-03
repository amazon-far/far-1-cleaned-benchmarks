# Where2Place: review labels

Labels from a human review of [Where2Place](https://huggingface.co/datasets/wentao-yuan/where2place). **This directory contains no data from Where2Place**:
only upstream item ids and labels. Get the benchmark from its official source.

## Source and version
- Official source: https://huggingface.co/datasets/wentao-yuan/where2place
- Version reviewed: `54e4be4680a4f6c3b9348e5af3497cc36dedc08d`, file(s) `point_questions.jsonl`
- Scope: All 100 items.
- Upstream license: Apache-2.0 (see the official source)

## Files
| File | Contents |
|---|---|
| `labels.jsonl` | One record per flagged item: the upstream item id and its labels |
| `LICENSE` | CC BY-NC 4.0 |
| `NOTICE` | Attribution and copyright |

## Labels
49 items are flagged. Reviewed items that are not listed were not flagged by our reviewers.
Item id: `question_id`: the `question_id` field in `point_questions.jsonl`. `bbox_questions.jsonl` has the same
questions and masks but was not reviewed separately.

| Label | Items |
|---|---|
| `wrong_mask` | 22 |
| `needs_rewording` | 32 |

An item can carry more than one label. See [docs/labels.md](../../docs/labels.md) for definitions.

## Citation
Please cite the original benchmark: Yuan et al., *RoboPoint: A Vision-Language Model for Spatial Affordance Prediction for Robotics*, arXiv:2406.10721 (2024).
