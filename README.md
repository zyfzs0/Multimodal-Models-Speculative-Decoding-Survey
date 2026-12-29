# Speculative Decoding for Multimodal Models: A Survey

<h5 align="center">If you like our project, please give us a star ⭐ on GitHub for the latest update.</h5>

<h2 align="center">Awesome Multimodal Speculative Decoding</h2>

A curated reading list accompanying **Speculative Decoding for Multimodal Models: A Survey**, published in *Transactions on Machine Learning Research* (December 2026). This repository indexes the methods covered by the current survey version and summarizes the taxonomy used in the paper.

> **Scope of this version.** The survey covers six domains: Vision–Language, Vision–Language–Action, Video–Language, Speech and Audio, autoregressive Text-to-Image (Vision AR), and Diffusion. The catalog in Table 5 contains **50 methods**. Point-cloud and mesh-generation papers from an earlier repository draft are not part of this version’s six-domain catalog.

All credit for the listed research belongs to the original authors. Publication labels and method classifications below follow the survey’s Table 5; they describe the evidence and taxonomy recorded in the paper, not a ranking of technical quality.

## 📖 Table of Contents

- [⚡ News](#-news)
- [📌 What is this survey about?](#-what-is-this-survey-about)
- [🧭 Taxonomy at a glance](#-taxonomy-at-a-glance)
- [🗂️ How to read the catalog](#-how-to-read-the-catalog)
- [📚 Paper List: 50 methods across six domains](#-paper-list-50-methods-across-six-domains)
  - [Vision-Language Models (Image + Text)](#vision-language-models-image--text)
  - [Vision-Language-Action Models (Image + Text + Action)](#vision-language-action-models-image--text--action)
  - [Video Large Language Models (Video + Text)](#video-large-language-models-video--text)
  - [Speech & Audio](#speech--audio)
  - [Autoregressive Text-to-Image Generation](#autoregressive-text-to-image-generation)
  - [Diffusion Models](#diffusion-models)
- [🧰 Frameworks and Systems](#-frameworks-and-systems)
- [📊 Benchmarking and Reproducibility](#-benchmarking-and-reproducibility)
- [📝 Citation](#-citation)
- [🔧 Scope and Maintenance](#-scope-and-maintenance)

## ⚡ News

- **December 2026:** The survey is published in *Transactions on Machine Learning Research* (TMLR).
- The paper list and taxonomy have been aligned with the published survey’s six-domain, 50-method catalog.

## 📌 What is this survey about?

Classical speculative decoding separates generation into two stages: a lightweight drafter proposes candidate tokens, and a target model verifies them. In multimodal systems, the candidate unit and the verification rule may extend beyond ordinary text tokens—for example, to visual tokens, speech-codec tokens, action sequences, phrases, continuous latent states, or diffusion trajectory segments.

The survey therefore treats multimodal speculative decoding as a broader family of draft/propose and verify/correct mechanisms. Its central question is not simply whether a method uses a smaller model, but how it reduces end-to-end inference cost while controlling output-distribution or task-quality changes.

## 🧭 Taxonomy at a glance

The taxonomy follows the speculative-decoding workflow. Its branches are **complementary dimensions rather than mutually exclusive method groups**; one method may appear under more than one branch.

| Stage | Dimension | Categories covered in the survey |
|---|---|---|
| Draft generation | Draft architecture | Independent drafter; shared-backbone drafter; drafter-free speculation |
| Draft generation | Draft execution | Multi-token expansion; multi-candidate branching |
| Draft generation | Draft optimization | Token/input compression; KV-cache optimization; target-informed transfer; drafter–target alignment |
| Verification and acceptance | Verification execution | Linear; tree-based; path-level; iterative/Jacobi-style |
| Verification and acceptance | Verification optimization | Cost reduction; relaxed acceptance; verify-to-draft feedback |
| Systems | Framework support | Serving frameworks and adjacent infrastructure for multimodal workloads |

![Repository overview illustration](assets/All_structures.png)

*The repository retains this single overview illustration as a visual entry point. For the formal taxonomy and the detailed draft-generation and verification diagrams, see Figures 3–13 in the survey.*

## 🗂️ How to read the catalog

Each entry uses the repository’s original compact format: a bracketed venue/year label, the paper title, and a **Paper** link when a direct URL is available. Entries marked **ArXiv YYYY.MM** identify the preprint month. The survey reports 42 methods as published or accepted, four as workshop papers, and four as preprints; these publication categories describe maturity, not technical quality.

The paper list follows the six-domain grouping in Table 5. Method architecture, tuning status, and verification criteria are discussed in the survey’s taxonomy and comparison tables; they are intentionally not repeated in every list entry so that the repository keeps the original concise reading-list format. “Strict,” “relaxed,” “convergence,” and “exact coupling” are not interchangeable guarantees: the survey discusses their modality-specific meanings in §4.

“Tuning-free” is used in the deployment sense adopted by the survey; it does not imply that every component was never trained. See the Codec-MTP, SSD, and MuLo-SD notes below for the qualifications explicitly recorded in Table 5.

A paper link is included when a direct URL was present in the earlier README or in the supplied survey bibliography. Where the supplied materials contain citation metadata but no direct URL, the entry is left unlinked rather than assigning an unverified address.

## 📚 Paper List: 50 methods across six domains

### Vision-Language Models (Image + Text)

·    **[CVPR Workshop 2024]** On Speculative Decoding for Multimodal Large Language Models [[Paper\]](https://arxiv.org/pdf/2404.08856)

·    **[Findings of EMNLP 2025]** MASSV: Multimodal Adaptation and Self-Data Distillation for Speculative Decoding of Vision-Language Models [[Paper\]](https://aclanthology.org/2025.findings-emnlp.656.pdf)

·    **[NeurIPS 2025]** ViSpec: Accelerating Vision-Language Models with Vision-Aware Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2509.15235)

·    **[ArXiv 2025.09]** SpecVLM: Fast Speculative Decoding in Vision-Language Models [[Paper\]](https://arxiv.org/pdf/2509.11815)

·    **[IJCNLP-AACL 2025]** FastVLM: Self-Speculative Decoding for Fast Vision-Language Model Inference [[Paper\]](https://arxiv.org/pdf/2510.22641)

·    **[IEEE TMM 2026]** Speculative Decoding Reimagined for Multimodal Large Language Models [[Paper\]](https://arxiv.org/pdf/2505.14260) [[Code\]](https://github.com/Lyn-Lucy/MSD)

·    **[ACM Multimedia 2026]** SpecFLASH: A Latent-Guided Semi-Autoregressive Speculative Decoding Framework for Efficient Multimodal Generation [[Paper\]](https://doi.org/10.1145/3767308.3835955)

·    **[ICML Workshop 2025]** Spec-LLaVA: Accelerating Vision-Language Models with Dynamic Tree-Based Speculative Decoding [[Paper\]](https://openreview.net/pdf?id=GiILZG2fjG)

·    **[ArXiv 2026.02]** SAGE: Accelerating Vision-Language Models via Entropy-Guided Adaptive Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2602.00523)

·    **[CVPR Findings 2026]** HiViS: Hiding Visual Tokens from the Drafter for Speculative Decoding in Vision-Language Models [[Paper\]](https://arxiv.org/pdf/2509.23928)

·    **[DAC 2025]** AASD: Accelerate Inference by Aligning Speculative Decoding in Multimodal Large Language Models [[Paper\]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11132960)

·    **[NeurIPS 2025]** DREAM: Drafting with Refined Target Features and Entropy-Adaptive Cross-Attention Fusion for Multimodal Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2505.19201)

·    **[ICLR Workshop 2025]** In-Batch Ensemble Drafting: Robust Speculative Decoding for LVLMs [[Paper\]](https://openreview.net/pdf?id=ffDhpmwqdu)

·    **[Findings of EACL 2026]** TABED: Test-Time Adaptive Ensemble Drafting for Robust Speculative Decoding in LVLMs [[Paper\]](https://aclanthology.org/2026.findings-eacl.205.pdf)

·    **[IEEE TMC 2026]** EdgeSD: Efficient Speculative Decoding with Vision-Decoding Disaggregation for MLLM Inference in Edge-Cloud Networks [[Paper\]](https://doi.org/10.1109/TMC.2026.3667591)

·    **[ICLR 2026]** Small Drafts, Big Verdict: Information-Intensive Visual Reasoning via Speculation [[Paper\]](https://openreview.net/pdf?id=XG8wZ31oUE) [[Code\]](https://github.com/Tinaliu0123/speculative-verdict)

·    **[ECCV 2026]** HSD: Training-Free Acceleration for Document Parsing Vision-Language Models with Hierarchical Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2602.12957)

·    **[ArXiv 2026.03]** ViSkip (evaluated in MMSpec: Benchmarking Speculative Decoding for Vision-Language Models) [[Paper\]](https://arxiv.org/abs/2603.14989)

### Vision-Language-Action Models (Image + Text + Action)

·    **[EMNLP 2025]** Spec-VLA: Speculative Decoding for Vision-Language-Action Models with Relaxed Acceptance [[Paper\]](https://arxiv.org/pdf/2507.22424)

·    **[ICML 2026]** SpecPrune-VLA: Accelerating Vision-Language-Action Models via Action-Aware Self-Speculative Pruning [[Paper\]](https://proceedings.mlr.press/v306/wang26jj.html)

·    **[DAC 2026]** KERV: Kinematic-Rectified Speculative Decoding for Embodied VLA Models [[Paper\]](https://doi.org/10.1145/3770743.3804238)

·    **[ArXiv 2026.03]** HeiSD: Hybrid Speculative Decoding for Embodied Vision-Language-Action Models with Kinematic Awareness [[Paper\]](https://arxiv.org/pdf/2603.17573v2)

### Video Large Language Models (Video + Text)

·    **[ACL 2025 Short Papers]** Sparse-to-Dense: A Free Lunch for Lossless Acceleration of Video Understanding in LLMs [[Paper\]](https://arxiv.org/pdf/2505.19155)

·    **[EMNLP 2025]** SpecVLM: Enhancing Speculative Decoding of Video LLMs via Verifier-Guided Token Pruning [[Paper\]](https://aclanthology.org/2025.emnlp-main.366.pdf) [[Code\]](https://github.com/zju-jiyicheng/SpecVLM)

·    **[EMNLP 2026]** HIPPO: Accelerating Video Large Language Model Inference via Holistic-Aware Parallel Speculative Decoding [[Paper\]](https://doi.org/10.18653/2026.emnlp-main.155)

·    **[ACL 2026 Long Papers]** Sparrow: Text-Anchored Window Attention with Visual-Semantic Glimpsing for Speculative Decoding in Video LLMs [[Paper\]](https://arxiv.org/pdf/2602.15318)

·    **[ACL 2026 Long Papers]** FastV-RAG: Towards Fast and Fine-Grained Video QA with Retrieval-Augmented Generation [[Paper\]](https://arxiv.org/pdf/2601.01513)

·    **[CVPR 2026]** ParallelVLM: Lossless Video-LLM Acceleration with Visual Alignment Aware Parallel Speculative Decoding [[Paper\]](https://openaccess.thecvf.com/content/CVPR2026/papers/Kong_ParallelVLM_Lossless_Video-LLM_Acceleration_with_Visual_Alignment_Aware_Parallel_Speculative_CVPR_2026_paper.pdf) [[Code\]](https://github.com/imKQv/ParallelVLM)

### Speech & Audio

·    **[Interspeech 2025]** Accelerating Autoregressive Speech Synthesis Inference with Speech Speculative Decoding [[Paper\]](https://doi.org/10.21437/Interspeech.2025-2447)

·    **[ICASSP 2025]** Fast and High-Quality Auto-Regressive Speech Synthesis via Speculative Decoding [[Paper\]](https://doi.org/10.1109/ICASSP49660.2025.10888194)

·    **[DAC 2025]** SpecASR: Accelerating LLM-Based Automatic Speech Recognition via Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2507.18181)

·    **[Interspeech 2025]** Simultaneous Masked and Unmasked Decoding with Speculative Decoding Masking for Fast ASR without Accuracy Loss [[Paper\]](https://www.isca-archive.org/interspeech_2025/okabe25_interspeech.pdf)

·    **[ICASSP 2025]** Accelerating Codec-Based Speech Synthesis with Multi-Token Prediction and Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2410.13839)

·    **[Interspeech 2026]** Edge-Cloud Collaborative Speech Emotion Captioning via Token-Level Speculative Decoding in Audio-Language Models [[Paper\]](https://doi.org/10.21437/Interspeech.2026-901)

·    **[Interspeech 2026]** Self-Speculative Decoding for LLM-Based ASR with CTC Encoder Drafts [[Paper\]](https://doi.org/10.21437/Interspeech.2026-2680)

### Autoregressive Text-to-Image Generation

·    **[ICLR 2025]** LANTERN: Accelerating Visual Autoregressive Models with Relaxed Speculative Decoding [[Paper\]](https://arxiv.org/pdf/2410.03355) [[Code\]](https://github.com/jadohu/LANTERN)

·    **[ICLR Workshop 2025]** LANTERN++: Enhancing Relaxed Speculative Decoding with Static Tree Drafting for Visual Autoregressive Models [[Paper\]](https://arxiv.org/pdf/2502.06352)

·    **[AAAI 2026]** Annealed Relaxation of Speculative Decoding for Faster Autoregressive Image Generation [[Paper\]](https://ojs.aaai.org/index.php/AAAI/article/download/39489/43450) [[Code\]](https://github.com/xingyaoL/COOL-SD)

·    **[ICCV 2025]** Grouped Speculative Decoding for Autoregressive Image Generation [[Paper\]](https://arxiv.org/pdf/2508.07747)

·    **[ICLR 2025]** Accelerating Auto-Regressive Text-to-Image Generation with Training-Free Speculative Jacobi Decoding [[Paper\]](https://arxiv.org/pdf/2410.01699) [[Code\]](https://github.com/tyshiwo1/Accelerating-T2I-AR-with-SJD/)

·    **[NeurIPS 2025]** Speculative Jacobi-Denoising Decoding for Accelerating Autoregressive Text-to-Image Generation [[Paper\]](https://arxiv.org/pdf/2510.08994)

·    **[ICML 2026]** Speculative Coupled Decoding for Training-Free Lossless Acceleration of Autoregressive Visual Generation [[Paper\]](https://proceedings.mlr.press/v306/so26a.html)

·    **[CVPR 2026]** VVS: Accelerating Speculative Decoding for Visual Autoregressive Generation via Partial Verification Skipping [[Paper\]](https://arxiv.org/pdf/2511.13587)

·    **[IEEE TPAMI 2026]** SJD++: Improved Speculative Jacobi Decoding for Training-Free Acceleration of Discrete Autoregressive Text-to-Image Generation [[Paper\]](https://doi.org/10.1109/TPAMI.2026.3700227)

·    **[ECCV 2026]** Continuous Speculative Decoding for Autoregressive Image Generation [[Paper\]](https://arxiv.org/pdf/2411.11925)

·    **[ACM Multimedia 2026]** SJD-PV: Speculative Jacobi Decoding with Phrase Verification for Autoregressive Image Generation [[Paper\]](https://doi.org/10.1145/3767308.3835183)

·    **[CVPR 2026]** Multi-Scale Local Speculative Decoding for Image Generation [[Paper\]](https://arxiv.org/pdf/2601.05149)

### Diffusion Models

·    **[ACM Multimedia 2025]** SpeCa: Accelerating Diffusion Transformers with Speculative Feature Caching [[Paper\]](https://arxiv.org/pdf/2509.11628)

·    **[ICML 2025]** Accelerated Diffusion Models via Speculative Sampling [[Paper\]](https://arxiv.org/pdf/2501.05370)

·    **[ICML 2025]** Diffusion Models Are Secretly Exchangeable: Parallelizing DDPMs via Auto Speculation [[Paper\]](https://arxiv.org/pdf/2505.03983)

### Catalog notes and boundary cases

The symbols ⋆, †, ‡, and § correspond to the qualifications attached to SV, SSD, HSD, and SpecPrune-VLA in Table 5 of the survey.

- **SV (Verdict):** included as a reasoning framework inspired by speculation, rather than canonical lossless speculative-decoding acceleration (⋆ in Table 5).
- **HSD:** the entry refers to the document-parsing VLM setting (‡ in Table 5).
- **SpecPrune-VLA:** retained as a boundary method because it prunes a single backbone without a conventional draft-and-verify loop (§ in Table 5).
- **ViSkip:** its proposal source and verification pattern are inherited from the underlying speculative decoder; the method contributes a vision-relevance gate rather than a new draft architecture. The survey associates this entry with the MMSpec preprint.
- **SSD:** Table 5 uses a fixed “Distillation” label to describe target-derived drafter construction. The survey text specifies layer inheritance and selective fine-tuning with cross-entropy, rather than a distillation loss († in Table 5).
- **Codec-MTP:** “tuning-free” refers to the inference-time speed/quality trade-off after the multi-token prediction model has been trained; it does not mean that training the prediction heads is unnecessary.
- **VVS:** “Strict” describes its ordinary verified steps. The complete pipeline also uses relaxed visual acceptance and selects candidate paths at steps where target verification is skipped.
- **MuLo-SD:** the training requirement applies to its learned latent-space upsampler; the survey also discusses a pretrained pixel-space super-resolution variant that requires no additional training.
- **VideoSpeculateRAG:** the survey uses this method label for the work cited under the paper title *FastV-RAG: Towards Fast and Fine-Grained Video QA with Retrieval-Augmented Generation*.

Some bibliography entries in the supplied manuscript do not provide a direct paper URL, and the earlier README does not contain one for those works. Their list entries therefore show the title and venue without an invented link. The catalog contains 50 methods; ViSkip is listed as an evaluated gate/integration associated with the MMSpec preprint, not as a separately titled paper.

## 🧰 Frameworks and Systems

Section 5 reviews systems support separately from the 50-method research catalog. The important distinction is between **multimodal model serving**, **text-token speculative decoding conditioned on multimodal inputs**, and **native multimodal speculation** that proposes or verifies non-text states.

### Serving and inference frameworks

- **vLLM** — speculative-decoding methods and proposer support; selected VLM paths can condition text proposals on visual inputs. [Documentation](https://docs.vllm.ai/en/stable/features/speculative_decoding/)
- **SGLang** — speculative-decoding modes and scheduling/execution support. [Server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments)
- **TensorRT-LLM** — NVIDIA datacenter inference framework. [Speculative-decoding documentation](https://nvidia.github.io/TensorRT-LLM/features/speculative-decoding.html)
- **TensorRT Edge-LLM** — embedded inference runtime. [Speculative-decoding documentation](https://nvidia.github.io/TensorRT-Edge-LLM/user_guide/examples/speculative-decoding.html)
- **LMDeploy** — TurboMind and PyTorch inference backends. [GitHub](https://github.com/InternLM/lmdeploy)
- **Text Generation Inference (TGI)** — retained in the survey as a legacy framework reference; the paper records that its repository entered maintenance mode and was archived in March 2026. [GitHub](https://github.com/huggingface/text-generation-inference)
- **Hugging Face Transformers** — assisted decoding APIs, including assistant models, prompt lookup, early exit assistance, and Universal Assisted Decoding. [Documentation](https://huggingface.co/docs/transformers/assisted_decoding)

### Omni-modality and adjacent infrastructure

- **vLLM-Omni** — staged/disaggregated multimodal inference. [GitHub](https://github.com/vllm-project/vllm-omni)
- **SGLang-Omni** — multi-stage inference pipeline for omni models. [GitHub](https://github.com/sgl-project/sglang-omni)
- **SGLang Diffusion** — image/video diffusion inference infrastructure. [Project announcement](https://www.lmsys.org/blog/2025-11-07-sglang-diffusion/)
- **TensorRT-LLM VisualGen** — visual-generation inference support. [Documentation](https://nvidia.github.io/TensorRT-LLM/models/visual-generation.html)
- **NVIDIA Dynamo** — orchestration and disaggregation infrastructure; it is not itself an SD algorithm. [GitHub](https://github.com/ai-dynamo/dynamo)

### Algorithm libraries and ecosystem tools

The survey also discusses EAGLE, EAGLE-2, and Medusa as reusable speculative-decoding components; **Spec-Bench** as a text-only SD benchmark; **SpecForge** as a tool for training draft heads for SGLang; and **Speculators** as a library supporting several drafter families, including documented Qwen3-VL workflows. [SpecForge](https://github.com/sgl-project/specforge) · [Speculators](https://github.com/vllm-project/speculators)

> **Important distinction:** broad multimodal serving support does not, by itself, establish native multimodal speculative decoding. The survey finds that documented integrations mainly condition text proposals on encoded multimodal inputs; general proposal and acceptance over non-text states remains limited.

## 📊 Benchmarking and Reproducibility

- **MMSpec** is discussed as a controlled benchmark for VLM speculative decoding, covering Qwen2.5-VL-7B and LLaVA-1.5-7B across six subtasks. [MMSpec preprint](https://arxiv.org/abs/2603.14989)
- The survey reports paired reproduction results for individual methods across VLM, VLA, VideoLM, Speech, Text-to-Image, and Diffusion settings in §6.2.
- At the time assessed in the survey, no analogous shared benchmark provided a common cross-method protocol for VLA, Video, Speech, Text-to-Image, or Diffusion methods.
- Speedups from different source papers should not be treated as a direct ranking: target models, hardware, batch sizes, workloads, quality metrics, and timing boundaries differ. The survey therefore separates source-paper speedups from its paired reproductions and controlled MMSpec results.

## 📝 Citation

To cite this work, please use the published article record:

> *Speculative Decoding for Multimodal Models: A Survey*. **Transactions on Machine Learning Research (TMLR)**, December 2026.
>
> [Official publication record (OpenReview)](https://openreview.net/forum?id=hK5gHS9JvS)

For the complete author list and citation metadata, please use the official publication record linked above. This README does not reproduce a BibTeX entry because the manuscript copy available for this update does not contain complete bibliographic metadata.

## 🔧 Scope and Maintenance

This list follows the method catalog and framework discussion in the December 2026 survey version. When extending it, please keep separate: (1) the method’s modality, (2) where proposals originate, (3) how candidates are organized, (4) the verification/acceptance rule, and (5) the publication status. These are distinct fields and should not be collapsed into a single mutually exclusive method category.
