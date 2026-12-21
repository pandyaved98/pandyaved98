<p align="center">
  <!-- <a href="https://vedantpandya.dev"><img width="1200" height="630" alt="og" src="https://github.com/user-attachments/assets/095e788f-cda0-4e17-9da6-f810f88133b0" /></a> -->
</p>

<h1 align="center">Vedant Pandya</h1>

<p align="center">
  <b>AI researcher working on world models and grounded language models</b><br/>
  Senior Data Scientist (Research) at Globant · M.Tech in AI, IIT Jodhpur<br/>
  <b>Open to PhD research, Fall 2027</b>
</p>

<p align="center">
  <a href="https://vedantpandya.dev"><img src="https://img.shields.io/badge/Portfolio-1a1815?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://scholar.google.com/citations?user=Z_gWyeoAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-b8331f?style=for-the-badge" alt="Google Scholar" /></a>
  <a href="https://www.linkedin.com/in/vedant-pandya-662122135/"><img src="https://img.shields.io/badge/LinkedIn-1f4b3f?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://airesearch.hashnode.dev"><img src="https://img.shields.io/badge/Blog-7a7468?style=for-the-badge" alt="Blog" /></a>
  <a href="https://orcid.org/0009-0001-3072-2317"><img src="https://img.shields.io/badge/ORCID-3a362f?style=for-the-badge" alt="ORCID" /></a>
</p>

## What I work on

Most models are trained once, then used in conditions their training data did not cover. I study what a model should do when that happens, and how we can tell whether it worked.

```mermaid
flowchart LR
    Q["What should a model do when<br/>conditions change?"] --> W["World models that<br/>adapt from experience"]
    Q --> L["Language models that<br/>cite their evidence"]
    W --> E["EPM-JEPA"]
    L --> X["XKD-Dial"]
```

## Now

Designing **PEM-JEPA**, the follow-up to EPM-JEPA. It tests whether experience should change what a world model sees, rather than its weights.

## Papers

**[EPM-JEPA: Operator-Side Experience Modulation in JEPA-Family World Models](https://arxiv.org/abs/2606.12979)**<br/>

<img width="1200" height="630" alt="og-epm-jepa" src="https://github.com/user-attachments/assets/5576ad31-4b42-4ef3-8e17-0070ca2d4a52" />
Sole author · arXiv preprint, June 2026<br/>
Should past experience change a world model's weights or its hidden state? A pre-registered test, with a null result reported as one. Version 2 (December 2026) re-runs all models for equal training time with five seeds; the outcome is unchanged.<br/>
Cited by [LeMémoire](https://arxiv.org/abs/2611.38780) (Pinon et al., 2026).

<details>
<summary>Cite</summary>

```bibtex
@misc{pandya2026epmjepa,
  title         = {EPM-JEPA: Operator-Side Experience Modulation in JEPA-Family World Models},
  author        = {Pandya, Vedant},
  year          = {2026},
  eprint        = {2606.12979},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  doi           = {10.48550/arXiv.2606.12979},
  url           = {https://arxiv.org/abs/2606.12979}
}
```

</details>

**[Progressive Training for Explainable Citation-Grounded Dialogue: Reducing Hallucination to Zero in English-Hindi LLMs](https://arxiv.org/abs/2603.18911)**<br/>

<img width="1200" height="630" alt="og" src="https://github.com/user-attachments/assets/095e788f-cda0-4e17-9da6-f810f88133b0" />
Sole author · arXiv preprint, March 2026<br/>
A four-stage training pipeline, tested on six models from 250M to 7B parameters. Encoder-decoder models reached a 0.0% hallucination rate on an automatic metric.

<details>
<summary>Cite</summary>

```bibtex
@misc{pandya2026xkddial,
  title         = {Progressive Training for Explainable Citation-Grounded Dialogue: Reducing Hallucination to Zero in English-Hindi LLMs},
  author        = {Pandya, Vedant},
  year          = {2026},
  eprint        = {2603.18911},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  doi           = {10.48550/arXiv.2603.18911},
  url           = {https://arxiv.org/abs/2603.18911}
}
```

</details>

## Experience

- **Globant**, Senior Data Scientist (Research), 2026 to present: agentic AI, multimodal reasoning and world models
- **HCLTech**, Technical Lead, GenAI R&D, 2025 to 2026: led a team of 7 engineers
- **Community**: IBM Qiskit Developer Advocate, KaggleX mentor, Google Women Techmakers Ambassador

**Tools:** Python · PyTorch · Hugging Face (Transformers, PEFT, TRL) · SLURM · Docker · Google Cloud · AWS · Qiskit

## Recent writing

My technical note on VL-JEPA was [reposted by Yann LeCun](https://lnkd.in/p/dBWFPcUv).

<!-- RESEARCH_BLOG_LIST:START -->
- [Unlocking the Power of Hybrid RAG Systems: A Deep Dive into LlamaCloud&#39;s City Query Solution](https://airesearch.hashnode.dev/unlocking-the-power-of-hybrid-rag-systems-a-deep-dive-into-llamaclouds-city-query-solution)
- [Gemma 3: Advancing Open-Source Multimodal AI with Scalable Training and Efficient Architectures](https://airesearch.hashnode.dev/gemma-3-advancing-open-source-multimodal-ai-with-scalable-training-and-efficient-architectures)
<!-- RESEARCH_BLOG_LIST:END -->

## Get in touch

I'm glad to hear from PhD supervisors, research collaborators and teams working on grounded generation, Indic-language AI or world models. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/vedant-pandya-662122135/).
