# RefSpatial-Bench: review labels

Labels from a human review of [RefSpatial-Bench](https://huggingface.co/datasets/BAAI/RefSpatial-Bench). **This directory contains no data from RefSpatial-Bench**:
only upstream item ids and labels. Get the benchmark from its official source.

## Source and version
- Official source: https://huggingface.co/datasets/BAAI/RefSpatial-Bench
- Version reviewed: `5cb4c34a36c09962442fc5b76e2e462b75008329`, file(s) `Location/question.json`, `Placement/question.json`
- Scope: The 200 items of the Location and Placement splits. The Unseen split was not reviewed.
- Upstream license: Apache-2.0 (see the official source)

## Files
| File | Contents |
|---|---|
| `labels.jsonl` | One record per flagged item: the upstream item id and its labels |
| `LICENSE` | CC BY-NC 4.0 |
| `NOTICE` | Attribution and copyright |

## Labels
150 items are flagged. Reviewed items that are not listed were not flagged by our reviewers.
Item id: `split` (`Location` or `Placement`) and `id`: the `id` field in `<split>/question.json`. The Hugging Face `datasets` splits use
lowercase names (`location`, `placement`) with the same `id`.

| Label | Items |
|---|---|
| `wrong_mask` | 143 |
| `needs_rewording` | 33 |

An item can carry more than one label. See [docs/labels.md](../../docs/labels.md) for definitions.

## Citation
Please cite the original benchmark: Zhou et al., *RoboRefer: Towards Spatial Referring with Reasoning in Vision-Language Models for Robotics*, arXiv:2506.04308 (2025). https://github.com/Zhoues/RoboRefer
