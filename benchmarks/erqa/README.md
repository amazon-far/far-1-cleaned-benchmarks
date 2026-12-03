# ERQA: review labels

Labels from a human review of [ERQA](https://github.com/embodiedreasoning/ERQA). **This directory contains no data from ERQA**:
only upstream item ids and labels. Get the benchmark from its official source.

## Source and version
- Official source: https://github.com/embodiedreasoning/ERQA
- Version reviewed: `5bba488252c5b345a43335bfb9239b6bf12bd91c`, file(s) `data/erqa.tfrecord`
- Scope: All 400 questions.
- Upstream license: CC BY 4.0 (see the official source)

## Files
| File | Contents |
|---|---|
| `labels.jsonl` | One record per flagged item: the upstream item id and its labels |
| `LICENSE` | CC BY-NC 4.0 |
| `NOTICE` | Attribution and copyright |

## Labels
54 items are flagged. Reviewed items that are not listed were not flagged by our reviewers.
Item id: `id`: the 0-based position of the record in `data/erqa.tfrecord`. Some re-packagings of
ERQA number questions from 1 (e.g. `ERQA_1`); subtract 1 to get `id`.

| Label | Items |
|---|---|
| `drop` | 8 |
| `wrong_answer` | 30 |
| `needs_rewording` | 18 |

An item can carry more than one label. See [docs/labels.md](../../docs/labels.md) for definitions.

## Citation
Please cite the original benchmark: Gemini Robotics Team, *Gemini Robotics: Bringing AI into the Physical World*, arXiv:2503.20020 (2025). https://github.com/embodiedreasoning/ERQA
