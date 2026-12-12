# Giacomo Ballarin

Data Science MSc Candidate @ Radboud University  
Focus: **Representation Learning, Generative Modeling, Time-Series & Deep Learning**

[Email](mailto:swagfakechiesa@gmail.com) • [LinkedIn](https://linkedin.com/in/fakechiesa/) • [ORCID](https://orcid.org/0009-0005-2077-7698) • Nijmegen, NL / Italy

---

## Research & Technical Focus

I build end-to-end machine learning pipelines bridging complex, uncurated data modalities (clickstreams, sequential logs, physical signals) into latent representations and generative outputs. 

- **Languages & Core:** Python (PyTorch, NumPy, pandas, scikit-learn), C++/Rust basics, SQL.
- **Methods:** Diffusion Models, Latent Space Mapping, Contrastive Representation Learning, Time-Series Forecasting, Parameter-Efficient Fine-Tuning (LoRA).
- **Engineering:** Clean pipeline design, deterministic benchmarking, modular PyTorch architectures, Git CI/CD.

---

## Selected Research & Projects

### 1. Behavior-to-Image (B2I) Generative Pipeline (Master's Thesis)
*Collaborative Industry Research | PyTorch, Diffusion Models, Representation Learning*
- **Problem:** Translating unstructured, anonymous user clickstream logs into semantic, conditioned visual outputs.
- **Pipeline:** Built an end-to-end framework featuring:
  1. *Behavioral Clustering:* Aggregating raw web interactions into structured intent vectors.
  2. *Latent Manifold Alignment:* Projecting sparse behavioral signals into a continuous shared latent space.
  3. *Conditioned Generation:* Conditioning generative diffusion backbones on learned user representations.
  4. *Validation:* Automated CLIP-score semantic alignment benchmarking alongside qualitative review.
- **Status:** Completed M.Sc. thesis *(production weights and proprietary data withheld under NDA; anonymized summary/code available upon request)*.

---

### 2. Large-Scale Hydrological River Flow Forecasting (Research Internship)
*Academic Research Internship | PyTorch, Deep Learning, Time-Series*
- **Problem:** Long-horizon river discharge forecasting under varying climate and meteorological signals.
- **Pipeline:** Implemented and benchmarked sequence-to-sequence neural architectures and foundation/time-series models against real-world hydrological monitoring stations.
- **Key Outcome:** Evaluated multi-step predictive stability, error accumulation dynamics, and peak discharge behavior across historical multi-year records.
- **Artifacts:** [Preprint (Zenodo DOI: 10.5281/zenodo.24760146)](https://doi.org/10.5281/zenodo.24760146) • [Code Archive (Zenodo DOI: 10.5281/zenodo.24759733)](https://doi.org/10.5281/zenodo.24759733) • [GitHub Repository](https://github.com/FakeChiesa/hydrological-forecasting-benchmark)

---

### 3. Zero-Shot Domain Adaptation for Climate Fact Verification
*Radboud University — Information Retrieval Research Project | PyTorch, LoRA/PEFT, Unsloth*
- **Problem:** Evaluating whether parameter-efficient fine-tuning (LoRA) on general fact-checking claims (FEVER) transfers zero-shot to domain-specific climate claims (CLIMATE-FEVER).
- **Pipeline:** Fine-tuned and evaluated Llama 3.1 (8B) and Qwen 2.5 (0.5B) on FEVER (`145k` claims) and benchmarked out-of-domain generalization across `1,535` real-world climate claims.
- **Key Outcome:** Demonstrated substantial zero-shot domain transfer gains from general fact-verification fine-tuning over base instruction-tuned checkpoints.
- **Artifacts:** [Technical Report (Zenodo DOI: 10.5281/zenodo.25110691)](https://doi.org/10.5281/zenodo.25110691) • [GitHub Repository](https://github.com/NicoSanse/Information-Retrieval)

---

## Education

- **M.Sc. in Data Science**, Radboud University (Netherlands) — *2024 – Expected: 2026*
  - Grade Average: ~7.5+ / 10
- **B.Sc. in Artificial Intelligence and Data Analysis**, Università degli Studi di Trieste (Italy) — *2021 – 2024*
  - Final Grade: 98 / 110
