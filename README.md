# far-1-cleaned-benchmarks: Review Labels for Vision-Language and Robotics Benchmarks

Human review labels for four public benchmarks. For each benchmark we list the items our
reviewers found problematic: items to drop, items with a wrong answer key, items whose question
or instruction needs rewording, and items whose target mask is wrong.

These labels were released alongside FAR-1. Read more in our [blog post](https://far.amazon/blog/far-1-base/).

**This repository contains no data from the benchmarks themselves**: no images, questions,
answers or masks. Each item is identified by its id in the official release. Get the benchmarks
from their official sources (linked below), at the version listed.

## Benchmarks

| Directory | Benchmark | Version reviewed | Items reviewed | Items flagged | Upstream license |
|---|---|---|---|---|---|
| [`benchmarks/erqa/`](benchmarks/erqa/) | [ERQA](https://github.com/embodiedreasoning/ERQA) | `5bba488` | 400 | 54 | CC BY 4.0 |
| [`benchmarks/refspatial/`](benchmarks/refspatial/) | [RefSpatial-Bench](https://huggingface.co/datasets/BAAI/RefSpatial-Bench) | `5cb4c34` | 200 (Location + Placement) | 150 | Apache-2.0 |
| [`benchmarks/where2place/`](benchmarks/where2place/) | [Where2Place](https://huggingface.co/datasets/wentao-yuan/where2place) | `54e4be4` | 100 | 49 | Apache-2.0 |
| [`benchmarks/egoplan_bench2/`](benchmarks/egoplan_bench2/) | [EgoPlan-Bench2](https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2) | `21d2196` | 150 (random sample) | 41 | None stated by the authors |

Each directory has a `README.md` with the exact source, version and id convention, a
`labels.jsonl`, a `LICENSE` and a `NOTICE`. Label definitions: [docs/labels.md](docs/labels.md).

## Using the labels

Load the official benchmark, then look up each item's id in `labels.jsonl`. To evaluate on the
reviewed subset, leave out every flagged item: the labels say what is wrong but give no
corrections. For EgoPlan-Bench2, first restrict to the indices in `reviewed_indices.txt`, since
only that sample was reviewed. Report which items you excluded.

The review protocol is described in our report (see Citation).

## License

All content in this repository (labels, id lists and documentation) is licensed under
**CC BY-NC 4.0** (see `LICENSE`). The benchmarks themselves are not included and remain under
their own terms; see the table above and each official source.

## Disclaimer

- This project is not affiliated with or endorsed by the authors of the benchmarks. Please cite
  their work (see each directory's README).
- The labels reflect our reviewers' judgment and may contain errors.
- Scores computed after excluding flagged items are not comparable to scores on the full
  benchmarks or their leaderboards.
- Provided "as is", without warranty of any kind.

## Citation

If you use these labels, please cite our report and the benchmarks you use:

```bibtex
@misc{far2026far1,
  title  = {FAR-1: a robotics-native omni-model},
  author = {{FAR Technical Staff}},
  year   = {2026},
  month  = {December},
  eprint        = {2612.06623},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url    = {https://arxiv.org/abs/2612.06623},
}
```
