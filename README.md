<div align="center">

# Beyond Scene Priors
### Fine-Grained Traffic Scene Reasoning with Benchmarking and Query-Guided Small-Object Focus

Waikit Xiu · Qiang Lu · Zian Wang · Xinjie Yang · Zhiwei Chen · Chen Sun · Xiying Li

[**Paper**](https://arxiv.org/abs/2607.04149) · [**PDF**](https://arxiv.org/pdf/2607.04149) · [**Author homepage**](https://xiuwk0820.github.io/waikit_homepage/)

</div>

## Overview

Traffic-scene questions can depend on small, localized cues that are easy to miss in complex backgrounds. This work studies **critical evidence dilution** and introduces a benchmark and a model designed for fine-grained traffic reasoning.

- **FGTR-Bench** evaluates traffic questions that require attention to local visual evidence.
- **TSR-MLLM** uses a query-conditioned small-object focus map to guide visual reasoning.
- The model is designed for single-pass inference without an external detector or image re-encoding.

See the [paper](https://arxiv.org/abs/2607.04149) for the benchmark construction, model details, and experimental results.

## Repository status

This repository currently contains the paper information and license. Code, model weights, and benchmark files are not included here at present.

## Citation

```bibtex
@article{xiu2026beyond,
  title   = {Beyond Scene Priors: Fine-Grained Traffic Scene Reasoning with Benchmarking and Query-Guided Small-Object Focus},
  author  = {Xiu, Waikit and Lu, Qiang and Wang, Zian and Yang, Xinjie and Chen, Zhiwei and Sun, Chen and Li, Xiying},
  journal = {arXiv preprint arXiv:2607.04149},
  year    = {2026},
  url     = {https://arxiv.org/abs/2607.04149}
}
```

## License

See [LICENSE](LICENSE).
