<div align="center">

<img src="./assets/cover.svg" alt="Awesome LLM Tech Report" width="100%">

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![GitHub](https://img.shields.io/badge/GitHub-JiwenJ%2FAwesome--LLM--Tech--Report-181717.svg?style=flat-square&logo=github)](https://github.com/JiwenJ/Awesome-LLM-Tech-Report)
[![Reports](https://img.shields.io/badge/Reports-1347-b31b1b.svg?style=flat-square&logo=arxiv&logoColor=white)](./data/reports.csv)
[![Coverage](https://img.shields.io/badge/Window-2026--01--01_to_2026--12--10-6f42c1.svg?style=flat-square&logo=bookstack&logoColor=white)](./data/reports.csv)

A curated list of technical reports from large language models and foundation models,<br>
covering LLMs, multimodal, speech, video, robotics and training infrastructure.

</div>

| Date | Technical Report | Direction |
| --- | --- | --- |
| 2026-12-10 | [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918v1) | vision-language-action model / multiscale latent-action pretraining and robot policy fine-tuning |
| 2026-12-10 | [JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://arxiv.org/abs/2612.16321v1) | retail VLM family / domain-adaptive mid-training, iterative SFT, RL and multi-teacher distillation |
| 2026-12-10 | [LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence](https://arxiv.org/abs/2612.16318v1) | medical MoE LLM / mixed-corpus pretraining, clinical mid-training, SFT, specialist RL and distillation |
| 2026-12-10 | [LongCat-AudioDiT2: Unified Post-Training for Autoregressive and Non-Autoregressive Diffusion TTS](https://arxiv.org/abs/2612.16022v1) | diffusion TTS / bilingual speech pretraining, reinforcement learning and few-step distillation |
| 2026-12-09 | [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277v1) | world-action model / joint video-action pretraining and guidance-augmented post-training |
| 2026-12-09 | [Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v1) | robot world-action model / joint two-tower pretraining and benchmark-specific post-training |
| 2026-12-09 | [Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data](https://arxiv.org/abs/2612.15177v1) | world-action model / two-stage continual pretraining with replay and task-specific fine-tuning |
| 2026-12-09 | [Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models](https://arxiv.org/abs/2612.15069v1) | world-action model study / egocentric video pretraining and matched robot demonstration post-training |
| 2026-12-09 | [Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model](https://arxiv.org/abs/2612.14880v1) | Spanish-English compact LLM / 80B-token scratch pretraining and bilingual instruction SFT |
| 2026-12-09 | [Qwen-Audio-3.1-Captioner Technical Report](https://arxiv.org/abs/2612.14740v1) | audio-language captioner / continued pretraining, staged instruction tuning and GRPO |
| 2026-12-09 | [Vectaix C1: Compact Bilingual Chemistry Reasoning, Calibrated Verification, and Budget-Optimal Multi-Model Fusion](https://arxiv.org/abs/2612.14710v1) | bilingual chemistry LLM family / domain continued pretraining, hybrid-thinking SFT and verifiable RL |
| 2026-12-08 | [Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](https://arxiv.org/abs/2612.13810v1) | embodied model family / cross-embodiment pretraining and target-robot post-training |
| 2026-12-08 | [Atlas: Autoregressive View Synthesis from Reconstruction to Generation](https://arxiv.org/abs/2612.12474v1) | multimodal world model / from-scratch image-video pretraining, few-step distillation and depth-Gaussian post-training |
| 2026-12-08 | [MaxSail: Navigating the Sea of Web Information with Agentic Search](https://arxiv.org/abs/2612.12367v1) | search agent LLM family / capability mid-training, trajectory SFT and reinforcement learning |
| 2026-12-08 | [DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer](https://arxiv.org/abs/2612.12225v1) | on-device image generation and editing / progressive pretraining, SFT, RL and distillation |
| 2026-12-07 | [cohere-transcribe-2.0: Robust Speech Recognition with Timestamps](https://github.com/Cohere-Labs/cohere-transcribe-2.0-tech-report/blob/d01b47c68b70f90ba7725f67b82da52a177034a6/cohere_transcribe_2_0_report.pdf) | multilingual ASR model family / from-scratch speech recognition training and frozen-backbone timestamp-head adaptation |
| 2026-12-07 | [SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi](https://arxiv.org/abs/2612.11651v1) | Sindhi LLM adaptation / continued pretraining, SFT and tokenizer compatibility |
| 2026-12-07 | [OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech](https://arxiv.org/abs/2612.11176v1) | multimodal encoder family / from-scratch pretraining, expert upcycling and embedding distillation |
| 2026-12-07 | [WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention](https://arxiv.org/abs/2612.10741v1) | humanoid world-action model / latent-action video pretraining and multi-task robot post-training |
| 2026-12-07 | [Strong Post-Training from Permissive, Reasoning-Dominant, Web-Scale Pretraining](https://arxiv.org/abs/2612.10296v1) | MixtureVitae LLM suite / from-scratch pretraining, long-context extension, SFT and DPO |
| 2026-12-06 | [Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://arxiv.org/abs/2612.10041v1) | European multilingual LLM / shared 500B-token continual pretraining, instruction SFT and multi-turn GRPO |
| 2026-12-06 | [DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data](https://arxiv.org/abs/2612.09718v1) | dexterous world-action model / egocentric human pretraining and few-shot robot post-training |
| 2026-12-05 | [Dhīr: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs](https://arxiv.org/abs/2612.09052v1) | multilingual compact LLM family / from-scratch pretraining, mid-training, SFT and RL |
| 2026-12-05 | [OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling](https://arxiv.org/abs/2612.09231v1) | multimodal 3D foundation model / any-to-any pretraining and task-specific LoRA adaptation |
| 2026-12-05 | [TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models](https://arxiv.org/abs/2612.08770v1) | dexterous VLA / human motion pretraining and robot-specific supervised post-training |
| 2026-12-05 | [Automated assessment of outcome reporting bias and safety signals across clinical trials using a domain-adapted language model](https://arxiv.org/abs/2612.08747v1) | clinical trial reasoning LLM / continued pretraining, supervised instruction tuning and GRPO |
| 2026-12-04 | [VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustable Inference Cost](https://arxiv.org/abs/2611.41102v2) | multilingual ASR model / from-scratch joint-view pretraining and preference fine-tuning |
| 2026-12-04 | [RednoteMT:Technical Report](https://arxiv.org/abs/2612.06874v1) | social-media translation LLM family / cultural-data construction, SFT, GRPO and agentic trajectory distillation |
| 2026-12-04 | [Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868v2) | retrieval decision LLM family / supervised relevance distillation and model soups; separate unreleased GRPO study |
| 2026-12-04 | [HyFF: Atomic Foundation Models on the Speed-Accuracy Frontier](https://arxiv.org/abs/2612.07616v1) | atomic foundation model family / equivariant pretraining and molecular-materials adaptation |
| 2026-12-04 | [Sico-GUI: Training GUI Agents through Data and Model Co-Evolution](https://github.com/microsoft/Sico/blob/fbc8c3719468c4deb734c0806da76771e9ee0259/docs/papers/sico-gui.pdf) | GUI-agent VLM family / seven-round data-model co-evolution and supervised LoRA training |
| 2026-12-04 | [Rethinking Text-First Pretraining for Audio Language Models](https://arxiv.org/abs/2612.06721v1) | audio language model research suite / joint text-audio pretraining, matched-budget CPT and speech QA SFT |
| 2026-12-03 | [Isaac 0.5: Percepts Scale Control](https://arxiv.org/abs/2612.07098v1) | embodied foundation model / mixed video-percept and robot-action pretraining with full-model adaptation |
| 2026-12-03 | [Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training](https://arxiv.org/abs/2612.05807v1) | unified image generation and editing / continual pretraining, SFT, MoE reward optimization and dense distillation |
| 2026-12-03 | [Guará 0.8B: A Small Language Model for Brazilian Contexts](https://arxiv.org/abs/2612.05680v1) | Brazilian Portuguese compact LLM / continued pretraining and mixed instruction tuning |
| 2026-12-03 | [VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training](https://arxiv.org/abs/2612.05507v1) | Vietnamese 120B-A12B MoE LLM / CPT, 8K-128K SFT, multi-environment RLVR and on-policy distillation |
| 2026-12-03 | [Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech](https://arxiv.org/abs/2612.05410v1) | conversational speech generation / text-free speech-language-model pretraining and TTS fine-tuning |
| 2026-12-03 | [Paxa PoopeyASR: A Syllable-Rate Speech Recognizer for Thai and English](https://arxiv.org/abs/2612.05198v1) | Thai-English ASR model / syllable-rate encoder-decoder training, cross-rate distillation and GRPO |
| 2026-12-03 | [MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures](https://arxiv.org/abs/2612.05121v1) | multimodal deep-research agent / visual-task synthesis, full-parameter SFT and mixed-task reinforcement learning |
| 2026-12-03 | [MiniMax-M4: Scaling Model Intelligence Under Compute Constraints](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf) | multimodal MoE LLM / sparse-attention pretraining, 1M-context mid-training, specialist RL and multi-teacher distillation |
| 2026-12-03 | [EKA-1 Technical Report](https://soket.ai/reports/eka-1-technical-report.pdf) | hybrid multilingual MoE LLM / 6.52T-token pretraining, 64K context extension and SFT-only post-training |
| 2026-12-03 | [FAR-1: a robotics-native omni-model](https://arxiv.org/abs/2612.06623v1) | robotics-native omni-model / visual codebook training, 10T-token pretraining, mid-training and multi-task GRPO |
| 2026-12-03 | [$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation](https://arxiv.org/abs/2612.06431v1) | humanoid foundation policy / future-image world-model training, variable-length VLA pretraining and whole-body post-training |
| 2026-12-03 | [SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning](https://arxiv.org/abs/2612.06090v1) | embodied foundation model / unified autoregressive robot pretraining and flow-action adaptation |
| 2026-12-03 | [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003v1) | FLUNG 8B language flow model / from-scratch pretraining, mid-training, SFT, distillation and DPO-GRPO post-training |
| 2026-12-03 | [AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics](https://arxiv.org/abs/2612.05175v1) | interactive video world model / synthetic broad-dynamics learning and precise action-alignment post-training |
| 2026-12-03 | [A Generalist World Model of Human Anatomy from Sparse Medical Observations](https://arxiv.org/abs/2612.04833v1) | VESALIUS anatomical foundation world model / multi-modality masked-plane pretraining and task adaptation |
| 2026-12-03 | [Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid](https://arxiv.org/abs/2612.04818v1) | hybrid 8B LLM / Transformer-to-Mamba2 conversion, continued pretraining, SFT and distillation |
| 2026-12-02 | [Data Diversity Matters: How Varied Data Mixtures Lead to Robust Pretrained Language Models for Luxembourgish](https://arxiv.org/abs/2612.04461v1) | Luxembourgish encoder family / masked pretraining on varied data mixtures and supervised task adaptation |
| 2026-12-02 | [Praxis-1: From Video Pretraining to Robot Control](https://arxiv.org/abs/2612.04352v1) | world-action foundation model / video pretraining, embodied-video and joint action mid-training, embodiment fine-tuning and QAT |
| 2026-12-02 | [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://allenai.org/papers/molmoweb2) | visual web-agent LLM family / synthetic trajectory curation, two-stage SFT and asynchronous online RL |
| 2026-12-02 | [Prelude 9B: An OpenEuroLLM Base Model Trained in the Open](https://huggingface.co/openeurollm/prelude-base) | open multilingual dense LLM / 10T-token from-scratch pretraining and annealing |
| 2026-12-02 | [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](https://arxiv.org/abs/2612.04257v1) | physics foundation model / multi-vehicle simulation pretraining and fine-resolution adaptation |
| 2026-12-02 | [DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1) | multi-camera driving world model / conditioned video adaptation, causalization and consistency-distribution distillation |
| 2026-12-02 | [Emergent Biological Capabilities in a Foundation Model for Molecular Interactions](https://arxiv.org/abs/2611.14504v2) | Bonbon protein-ligand foundation model / self-supervised 3.2T-token pretraining and frozen-representation evaluation |
| 2026-12-02 | [Introducing Coatl-1, a unified biological foundation model](https://recension.ai/posts/coatl-1/) | multimodal biological LLM / from-scratch nine-modality pretraining and on-policy GRPO-DPO post-training |
| 2026-12-01 | [Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval](https://arxiv.org/abs/2612.02850v1) | multilingual multimodal retrieval model family / contrastive training, pruning, distillation and staged reranking training |
| 2026-12-01 | [OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights](https://arxiv.org/abs/2612.02432v1) | multimodal embedding model family / curated contrastive adapter training and decoupled knowledge distillation |
| 2026-12-01 | [TranscribePsy-250M: Pareto-Optimal Multilingual Speech Recognition for On-Device Use](https://arxiv.org/abs/2612.01891v1) | multilingual speech-recognition family / structured pruning, language-routed feature distillation and on-device quantization |
| 2026-12-01 | [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](https://arxiv.org/abs/2612.01618v1) | native pixel-space multimodal MoE / progressive alignment pretraining and generation-editing SFT |
| 2026-12-01 | [Xing-Audio4.0-ASR Technical Report](https://arxiv.org/abs/2612.01575v1) | instruction-following speech foundation model / encoder pretraining, speech-text alignment, structured SFT and RLVR |
| 2026-12-01 | [DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://allenai.org/papers/dr-tulu2) | deep-research agent LLM / RL-only post-training in synthesized web, science and finance environments |
| 2026-12-01 | [Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models](https://arxiv.org/abs/2612.01206v1) | video world model renderer / scratch flow-matching training and one-step adversarial post-training |
| 2026-12-01 | [Contact-WAM: Unifying Geometry and Touch in World Action Models](https://arxiv.org/abs/2612.01086v1) | visuotactile world-action model / robot mid-training, contact-focused continual training and benchmark fine-tuning |
| 2026-12-01 | [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978v1) | generalist world-action foundation model / 200K-hour egocentric pretraining and multimode embodied post-training |
| 2026-12-01 | [MolGPF: A Periodic-Table-Wide Generative Pre-trained Flow Model for 3D Molecules](https://arxiv.org/abs/2612.00782v1) | molecular foundation flow model / five-source equivariant pretraining and property-conditional LoRA adaptation |
| 2026-12-01 | [Reciprocal World-Action Pretraining for Action-Only Control Across Embodiments](https://arxiv.org/abs/2612.00657v1) | JAM generalist world-action model / reciprocal video-action pretraining and cross-embodiment adaptation |
| 2026-12-01 | [Predicting Transcriptional Responses to Diverse Perturbations with CellGemma](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf) | biological LLM / gene-native continued pretraining, residual-perturbation SFT and expression-decoder training |
| 2026-11-30 | [Olmicro: Scaling Down to Accelerate the Science of Language Models](https://allenai.org/papers/olmicro) | open hybrid LLM suite / controlled pretraining, 64K context extension, math SFT and RL-Zero |
| 2026-11-30 | [Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory](https://arxiv.org/abs/2611.40926v1) | native multimodal MoE / modality-aware pretraining, routing, memory and multi-domain post-training |
| 2026-11-30 | [InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence](https://arxiv.org/abs/2611.41324v1) | progressive LLM / pretraining, context extension and SFT-RL post-training |
| 2026-11-30 | [HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643v1) | humanoid behavior foundation model / dense-to-sparse distillation, DAgger and world-model RL |
| 2026-11-30 | [Gravis: Embodied-Native Pretraining for Generalizable World Action Models](https://arxiv.org/abs/2611.40617v1) | embodied-native world-action model / from-scratch video pretraining, heterogeneous embodied pretraining and robot adaptation |
| 2026-11-30 | [RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797v1) | robotics VLM policy / SFT and GRPO post-training with agent-generated environments |
| 2026-11-30 | [Clipstral: Image, Video, and Multilingual Text Embedder](https://arxiv.org/abs/2611.40240v1) | multimodal embedding foundation model / contrastive image-text pretraining, spatio-temporal alignment and video-text fine-tuning |
| 2026-11-30 | [LFM3 Technical Report](https://arxiv.org/abs/2612.00514v1) | multimodal model family / 22T-token pretraining, 256K context extension, SFT, mixed RL, MOPD and agentic RL |
| 2026-11-29 | [MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents](https://arxiv.org/abs/2611.39870v1) | on-device agentic LLM / 1.2T-token pretraining, recursive data mixtures, SFT and OPD |
| 2026-11-29 | [Osler: Open Medical Decision Models and MedDecide-Bench](https://arxiv.org/abs/2611.39842v1) | medical decision-model family / attention-only LoRA, distillation and anti-forgetting adaptation |
| 2026-11-29 | [DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training](https://arxiv.org/abs/2611.39651v1) | discrete world-action model / staged embodied pretraining, SFT and path-level PPO |
| 2026-11-28 | [CaDiS: Causal Diffusion Transformer for Streaming Speech Generation](https://arxiv.org/abs/2611.38447v1) | streaming speech-generation model / diffusion teacher training and causal consistency-DMD distillation |
| 2026-11-28 | [OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis](https://arxiv.org/abs/2611.38637v1) | hardware-engineering agent / trajectory SFT and native-harness long-context GRPO |
| 2026-11-28 | [Yuheng: Toward Universal Progress Modeling through In-Context Learning and Semantic Alignment](https://arxiv.org/abs/2611.38542v1) | robot progress-model family / rubric-grounded multimodal adaptation and in-context semantic alignment |
| 2026-11-28 | [MopMonk-DS-1.0-Preview Technical Report: Continuous Pre-Training and Post-Training on Cyber Security Ability](https://github.com/MopMonkAI/MopMonk-DS-1.0-Preview/blob/957b9794b20013ac1ec42cfed1c5667d05c68b9b/MopMonk-DS-1.0-Preview_Technical_Report.pdf) | domain-specialized LLM / continual pretraining and supervised post-training |
| 2026-11-27 | [Granite Docling V2: Technical Report](https://arxiv.org/abs/2611.37727v1) | document VLM family / vision alignment, document pretraining, SFT and RL |
| 2026-11-27 | [SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1) | audio-video foundation model / staged stream pretraining, joint adaptation and efficient generation |
| 2026-11-27 | [SwaFlow: A Fully Open Suite for Studying Riemannian Flow Language Models Across Training and Scale](https://arxiv.org/abs/2611.38244v1) | flow and autoregressive LLM suite / traceable pretraining, mid-training and supervised adaptation |
| 2026-11-27 | [Intern-Med: Step-Level Credit Assignment for Medical Reasoning](https://arxiv.org/abs/2611.37274v1) | medical LLM / structured cold-start SFT, MedState-GPO, specialist training and MOPD |
| 2026-11-27 | [LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model](https://arxiv.org/abs/2611.37375v1) | multimodal decision model / unified distribution supervision, SFT and RLCD |
| 2026-11-27 | [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](https://arxiv.org/abs/2611.37948v1) | generalist VLA / robot, ImageAct and human pretraining with full-model fine-tuning |
| 2026-11-27 | [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268v1) | physical world foundation model / progressive from-scratch video pretraining and reward post-training |
| 2026-11-27 | [World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1) | causal world foundation representation / asymmetric teacher distillation and generation-control adaptation |
| 2026-11-27 | [HoloNav-0: Specialist Foundation Models as Tools for Generalist Navigation](https://arxiv.org/abs/2611.36834v1) | generalist navigation VLM / two-stage action SFT and DAgger with modular foundation-model tools |
| 2026-11-26 | [TabPFN-3.5: Technical Report](https://arxiv.org/abs/2609.17895v4) | tabular foundation model / multimodal harnesses and inference scaling |
| 2026-11-26 | [TabPFN-3: Technical Report](https://arxiv.org/abs/2605.13986v4) | tabular / time-series foundation model |
| 2026-11-26 | [Iris Content Guard: Conversation Review at Scale](https://arxiv.org/abs/2611.36611v1) | content-safety MoE model / structural compression and teacher-supervised classification |
| 2026-11-26 | [Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model](https://arxiv.org/abs/2611.35966v1) | sensor-agnostic Earth-observation foundation model / two-stage masked pretraining and teacher distillation |
| 2026-11-26 | [GigaChat 4: Technical Report](https://giga.chat/blog/en/posts/gigachat-4-tech-report) | hybrid MoE LLM / proxy-guided pretraining, mid-training, 1M-context extension, specialist RL and MOPD |
| 2026-11-25 | [HoloBrain-0.5 Technical Report](https://arxiv.org/abs/2611.34449v1) | embodied VLA family / heterogeneous manipulation pretraining and embodiment-aware post-training |
| 2026-11-25 | [LingSante MedGuard Technical Report](https://arxiv.org/abs/2611.25509v4) | medical guardrail LLM family / continual pretraining, structured SFT and DAPO-style RL |
| 2026-11-25 | [LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?](https://arxiv.org/abs/2611.34821v1) | MoE language-model research suite / matched-budget pretraining and optimizer-controlled scaling |
| 2026-11-25 | [AliceAI-Foundation-80B-A3B-Base](https://arxiv.org/abs/2611.34529v1) | base MoE LLM / 17.5T-token pretraining, context extension and reasoning adaptation |
| 2026-11-25 | [Sage-Med: Scaling Medical Multimodal Intelligence](https://arxiv.org/abs/2611.34575v1) | medical multimodal MoE / CPT, mid-training, progressive SFT and adaptive RL |
| 2026-11-25 | [G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822v2) | long-context world-action model / robot-human pretraining, ICL mid-training and real-world post-training |
| 2026-11-25 | [MoSk: A Unified Motion-Skeleton Foundation Model for Human Motion Understanding and Generation](https://arxiv.org/abs/2611.34022v1) | motion-skeleton foundation encoder / masked-motion pretraining and understanding-generation adaptation |
| 2026-11-25 | [Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2) | human-video in-context world-action model / aligned-pair pretraining and contrastive context supervision |
| 2026-11-24 | [Avalon-M1: Reinforcement Learning from Collective Rewards](https://arxiv.org/abs/2611.32539v1) | multi-agent LLM / supervised fine-tuning and reinforcement learning from collective rewards |
| 2026-11-24 | [BioLoom: Scaling Biomedical Vision-Language Models by Learning from the Structure of Scientific Articles](https://arxiv.org/abs/2611.33151v1) | biomedical contrastive VLM / 52.4M-pair structure-aware pretraining |
| 2026-11-24 | [VenusOCR2.0: Towards Efficient and Effective Document Parsing](https://arxiv.org/abs/2611.32617v1) | document VLM / alignment, broad pretraining, curated SFT, RLVR and parallel-drafter training |
| 2026-11-24 | [Bathys: Advancing Deep Search Agents](https://arxiv.org/abs/2611.32660v1) | deep-search agent LLM / supervised adaptation, KTO and compression-aware GSPO |
| 2026-11-24 | [Towards a Multimodal Aesthetic Agent for Photographic Reference Grading](https://arxiv.org/abs/2611.32299v1) | photographic grading VLM / parameter-grounded continued pretraining, reference-based SFT and GRPO |
| 2026-11-24 | [LoopedWAM: Looped World Action Models for Elastic Inference](https://arxiv.org/abs/2611.25595v3) | compact world-action model family / donor initialization, robot adaptation and elastic self-distillation |
| 2026-11-24 | [Any2Act: Scaling In-Context Robot Learning from Heterogeneous Demonstrations](https://arxiv.org/abs/2611.32353v1) | in-context robot foundation model / demonstration-following pretraining and source-routed adaptation |
| 2026-11-24 | [Motubrain 2.0: An Agentic World Action Model with Aligned and Scaled Data](https://www.motubrain.com/assets/motubrain-2-tech-report.pdf) | embodied world-action model family / mixed video-action pretraining, robot SFT and few-step DMD |
| 2026-11-23 | [Typhoon OCR 2: From Thai Document Transcription to Multilingual, Multi-Task OCR](https://arxiv.org/abs/2611.27494v2) | multilingual OCR VLM family / curated task SFT and GRPO |
| 2026-11-23 | [Nemotron-Labs-VisualCreation: Pixel as Code for Agentic Visual Creation](https://arxiv.org/abs/2611.31358v1) | agentic visual-generation suite / tokenizer training, visual mid-training, SFT and RL |
| 2026-11-23 | [TeleChat to Xing4: Advancing Frontier Agentic Models on Domestic Chips and Frameworks](https://arxiv.org/abs/2611.22115v2) | agentic MoE and training infrastructure / domestic-chip pretraining and asynchronous RL |
| 2026-11-23 | [WeMM-Ecom: Advancing Multimodal Content Understanding for WeChat E-Commerce](https://arxiv.org/abs/2611.30662v1) | e-commerce VLM family / two-stage CPT, hybrid-thinking OPD, merging and GRPO |
| 2026-11-23 | [ModernELECTRA: Replaced-Token Detection with Boundary-Window Reconstruction for Compact Encoders that Classify and Embed](https://arxiv.org/abs/2611.31495v1) | compact encoder family / replaced-token pretraining and boundary-window reconstruction |
| 2026-11-23 | [Innata-0: A Native Embodied World System with Model-Agent Co-Design](https://arxiv.org/abs/2611.30254v1) | native embodied world-action system / understanding-video-policy pretraining and tactile SFT |
| 2026-11-23 | [WePM: Hierarchical Conflict Reconciliation for Unified MLLMs](https://arxiv.org/abs/2611.27365v2) | on-device unified multimodal LLM family / full-parameter multitask training, representation-generation distillation and typed decisions |
| 2026-11-23 | [WALL-OSS-1.0: Understand More, Act Better](https://x2robot.com/blogs/wall-oss-1-en/) | robotics VLA family / unified autoregressive VLA pretraining, flow-matching Action Expert and task adaptation |
| 2026-11-22 | [RumiFold: Teaching an LLM to Natively Fold Proteins and Reason About Their Function](https://arxiv.org/abs/2611.29444v1) | protein-language model / folding pretraining, structural QA, functional training and task SFT |
| 2026-11-21 | [KMed-31B Technical Report](https://arxiv.org/abs/2611.28719v1) | medical LLM / task-specialist training and multi-teacher on-policy distillation |
| 2026-11-21 | [Open Vision Banana: An Open Framework for Unified Visual Perception through Generation in RGB Space](https://arxiv.org/abs/2611.28489v1) | generative perception model / Qwen-Image-2.1 LoRA adaptation with task contracts |
| 2026-11-21 | [GLiDE: A Fast, Calibrated Decision Model Distilled from Reasoning Teachers](https://arxiv.org/abs/2611.26509v2) | decision-model family / reasoning-teacher distillation, inference-time recurrent depth and calibration |
| 2026-11-20 | [Introducing Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) | looped multimodal MoE LLM / NVFP4 pretraining, expert pruning and healing, SFT, RL and alignment distillation |
| 2026-11-19 | [Beam Model Technical Report](https://arxiv.org/abs/2611.26358v1) | agentic MoE LLM / 23.8T-token pretraining, 1M-context mid-training, asynchronous RL and MOPD |
| 2026-11-19 | [WeMM-Video: Pushing the Frontiers of Open-Source Omni-Modal Video Understanding](https://arxiv.org/abs/2611.26409v1) | omnimodal video-model family / progressive pretraining, multi-teacher OPD, MrDPO and specialist RL |
| 2026-11-19 | [From Game Generation to Game Playing: Fully Automated Ability Training for Vision-Language-Action Models](https://arxiv.org/abs/2611.11136v2) | game-playing VLA / synthetic verified gameplay and behavior-cloning post-training |
| 2026-11-19 | [Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience](https://arxiv.org/abs/2611.26420v1) | humanoid VLA / whole-body human pretraining and robot-specific post-training |
| 2026-11-19 | [MatVerse: A Foundation Model for Materials Science](https://arxiv.org/abs/2611.25651v1) | materials-science foundation VLM / synthetic scientific reasoning and multimodal full-parameter SFT |
| 2026-11-19 | [Olala v1.0 mini Technical Report](https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B/blob/main/Olala-v1.0-mini.pdf) | hybrid Mamba3-attention MoE LLM / architecture ablations, hyperparameter transfer, pretraining, annealing, SFT and cascaded GRPO |
| 2026-11-18 | [Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement](https://arxiv.org/abs/2611.24651v1) | decision-model family / agent-guided data evolution, SFT and candidate-level RL |
| 2026-11-18 | [MARS Technical Report](https://arxiv.org/abs/2611.24006v1) | recommendation orchestration LLM / confidence-aware SFT, FAPO and sandbox GRPO |
| 2026-11-18 | [M3OPD-Reasoner: An Open Recipe for Post-Training Multimodal Reasoning with Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.23034v2) | multimodal reasoner / domain-specialist training, MOPD and mixed-task RL |
| 2026-11-18 | [Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent](https://arxiv.org/abs/2611.18397v3) | generalist game VLA / cross-game continued pretraining, sparse-reasoning SFT and temporal GRPO |
| 2026-11-18 | [Code World Model 2.0: Towards Infinite Controllable Video Generation](https://arxiv.org/abs/2611.22925v2) | Invoker-Render world-model family / proxy-conditioned video adaptation and progressive causal distillation |
| 2026-11-17 | [Sage S2.1 Flash Technical Report](https://arxiv.org/abs/2611.21072v2) | scientific multimodal agent / modality adaptation, verifiable-environment SFT and RL |
| 2026-11-17 | [LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2) | avatar video model / reward-guided LoRA, few-step distillation and long-video OPSD |
| 2026-11-17 | [$π^4$: A Foundation Model for 4D Scene Geometry and Motion](https://arxiv.org/abs/2611.23144v1) | 4D geometry-motion foundation model / heterogeneous geometry training and frozen-geometry motion adaptation |
| 2026-11-16 | [Nemotron 3.5 Bolt E4B 4GB: An Open and Efficient Small Language Model for Fast Conversational Agents](https://arxiv.org/abs/2611.20771v1) | conversational agent LLM / multi-environment RLVR-RLHF, non-reasoning alignment, verbosity control and quantized deployment |
| 2026-11-16 | [K2-Horizon: A Frontier Fleet of Open Source Language Models](https://arxiv.org/abs/2611.21003v1) | LLM fleet / from-scratch pretraining, 512K mid-training, domain RL experts and merging |
| 2026-11-16 | [MedJev: A System One Vision-Language Decision Model for Fast and Effective Medical Image Understanding](https://arxiv.org/abs/2611.20992v1) | medical decision VLM / candidate-distribution supervised adaptation |
| 2026-11-16 | [Calpha: Toward Native Biomolecular Intelligence in a General-Purpose Language Model](https://arxiv.org/abs/2611.20986v1) | protein-capable chat LLM / folding co-training and structural-head alignment |
| 2026-11-16 | [ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters](https://arxiv.org/abs/2611.21607v1) | frontier-scale VLA / frozen VLM representation transfer and flow-matching action-head training |
| 2026-11-15 | [VoxMel TTS Technical Report](https://arxiv.org/abs/2611.20254v1) | speech-generation family / hierarchical mel pretraining and frozen-head GRPO |
| 2026-11-15 | [quark: 128K context and RL-only agentic post-training at 165M parameters for $4,200 of compute](https://empero.org/assets/papers/quark.pdf) | small hybrid LLM / 500B-token pretraining, 128K context extension and RL-only agentic post-training |
| 2026-11-13 | [ZONOS3-Mini Technical Report](https://arxiv.org/abs/2611.16525v2) | speech-generation MoE / 6.1M-hour pretraining, voice-control fine-tuning, DPO and GRPO |
| 2026-11-12 | [daVinci-Prover: Agent-Native Mid-Training for Formal Theorem Proving](https://arxiv.org/abs/2611.16433v1) | formal-prover LLM family / agent-native mathematical mid-training and SFT |
| 2026-11-12 | [IsharaBART: An efficient BART-Based Framework for Low-Resource Bangla Sign Language Translation](https://arxiv.org/abs/2611.16359v1) | Bangla encoder-decoder model / denoising pretraining and bidirectional sign gloss fine-tuning |
| 2026-11-12 | [Jais 3: Introducing Arabic-centric Agentic AI](https://arxiv.org/abs/2611.10224v2) | Arabic agentic LLM fleet / continual pretraining, SFT, FTPO and RLVR |
| 2026-11-12 | [Lara Mini Base: Language Diversity as a Resource, Not a Trade-off](https://arxiv.org/abs/2611.16956v1) | multilingual base MoE / 6T-token staged pretraining and long-context continuation |
| 2026-11-12 | [X-Nav Technical Report: Real-World Long-Horizon Indoor-to-Outdoor Navigation on a Humanoid Robot](https://arxiv.org/abs/2611.17598v1) | humanoid navigation VLM family / synthetic-real trajectory SFT and DAgger corrections |
| 2026-11-11 | [Hy ASR 3.0 Technical Report](https://arxiv.org/abs/2611.14908v1) | ASR foundation model / self-supervised encoder training, speech pretraining, SFT and expert RL |
| 2026-11-11 | [Open Vision Banana: A Fully Open Recipe for Generative Visual Perception](https://arxiv.org/abs/2611.15844v1) | generative visual-perception foundation models / multi-task image-generator post-training |
| 2026-11-11 | [SWAM: Scaling World Action Models with Cross-Modal Alignment](https://arxiv.org/abs/2611.12870v2) | cross-modal world-action model / multisource pretraining and simulation-real post-training |
| 2026-11-10 | [MNN-Pocket-0.3B Technical Report](https://arxiv.org/abs/2611.12311v2) | on-device bilingual LM / staged pretraining, iterative SFT, distillation and INT4 QAT |
| 2026-11-10 | [Walrus Technical Report](https://arxiv.org/abs/2611.13689v1) | multitask speech-language model / foundation, task expansion and specialization training |
| 2026-11-10 | [Alania-2: Turkish text-to-speech with instant and fine-tuned voice cloning](https://arxiv.org/abs/2611.13845v1) | Turkish speech-generation model / synthetic-data pretraining, voice-design and style adaptation |
| 2026-11-10 | [LaST0.5: A Generalist World Action Model with Interaction-Centric Latent Reasoning](https://arxiv.org/abs/2611.14048v1) | generalist world-action model / interaction-latent pretraining and robot-task adaptation |
| 2026-11-09 | [OCRia-1 Technical Report](https://arxiv.org/abs/2611.00092v2) | document OCR VLM / real and synthetic page SFT, structure-aware RLVR and speculative drafter training |
| 2026-11-09 | [SpecXMaster Technical Report](https://arxiv.org/abs/2603.23101v6) | agent / deep research |
| 2026-11-09 | [Kelix Technical Report](https://arxiv.org/abs/2602.09843v4) | multimodal / VLM |
| 2026-11-09 | [HyPLM Technical Report](https://arxiv.org/abs/2611.12000v1) | protein language model / 726B-token masked pretraining and structure-aware context extension |
| 2026-11-09 | [GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) | generalist world-action foundation model / human-robot video-action pretraining, task SFT and RL post-training |
| 2026-11-09 | [Compass 1: Towards Open-World and Persistent Embodied Navigation from Monocular RGB Videos](https://arxiv.org/abs/2611.12087v1) | navigation foundation model / unified language-video-action post-training |
| 2026-11-08 | [T2T Technical Report: Synthesizing GUI Agent Trajectories at Scale from Video Tutorials](https://arxiv.org/abs/2611.18715v1) | GUI agent VLM / video-tutorial trajectory synthesis and multi-platform SFT |
| 2026-11-08 | [LAION-Audio-XL: A Web-Scale Corpus and Scaling Studies for Contrastive Language-Audio Pretraining](https://arxiv.org/abs/2611.11592v1) | audio-text foundation model suite / 365M-pair contrastive pretraining and scaling studies |
| 2026-11-06 | [XekRung Technical Report](https://arxiv.org/abs/2605.00072v2) | domain / security / legal LLM |
| 2026-11-06 | [Introducing Arete-27B: Qwen3.8-27B Post-Trained To Reinforce Western Values](https://nousresearch.com/arete) | alignment LLM / teacher-supervised full-parameter SFT |
| 2026-11-06 | [Compact Greek Language Models from Scratch: Pretraining 500M- and 1B-Parameter Decoder-Only Transformers](https://arxiv.org/abs/2611.10209v1) | Greek LLM family / from-scratch 22B-token pretraining and instruction SFT |
| 2026-11-06 | [M5-TTS: A Mini-Scale Multilingual and Multi-Dialect Text-to-Speech Language Model with Multi-Token Prediction](https://arxiv.org/abs/2611.10162v1) | multilingual speech LM / 400K-hour pretraining, curated continuation and GRPO |
| 2026-11-05 | [Meituan-Robotics-0: A Vision-Language-Action Foundation Model for Desktop Manipulation](https://arxiv.org/abs/2611.08577v1) | VLA / discrete multimodal pretraining, cross-embodiment flow matching and real-world post-training |
| 2026-11-05 | [SLA: Scaling Spatial-Language-Action Model via Continual Pre-training](https://arxiv.org/abs/2611.08373v1) | spatial VLA / cross-embodiment continual pretraining and geometry-aligned post-training |
| 2026-11-05 | [CardioLM: A multilingual suite of small language models for the cardiology domain](https://arxiv.org/abs/2611.07940v1) | multilingual cardiology encoders / biomedical continued pretraining and named-entity fine-tuning |
| 2026-11-05 | [Concertina: Embodying Manipulation and Cognition in One Diffusion Vision-Language Model](https://arxiv.org/abs/2611.07513v1) | diffusion VLA / multimodal pretraining, multi-embodiment action pretraining and downstream fine-tuning |
| 2026-11-05 | [Open-HumanWAM: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models](https://arxiv.org/abs/2611.06817v2) | world-action foundation models / egocentric video pretraining, human–robot data scaling and robot post-training |
| 2026-11-05 | [OpenNWM: A Generalist Navigation World Model with Latent Action Pretraining](https://arxiv.org/abs/2611.01844v2) | navigation world model / latent-action video pretraining and action-conditioned post-training |
| 2026-11-05 | [WAM-Sim0.1: World Anchored Memory Meets Online RL for Consistent and Realistic Driving Simulation](https://arxiv.org/abs/2611.07939v1) | driving world model / structural pretraining, hierarchical memory alignment and online flow-matching RL |
| 2026-11-05 | [PLaMo 3 Translate: World-Class Translation with Open Weights—Here’s How We Built It](https://www.preferred.jp/en/blog/tech/plamo-3-translate-weight-release) | translation LLM family / staged SFT, iterative DPO and distillation |
| 2026-11-05 | [Introducing Inkling 2 Small](https://thinkingmachines.ai/news/inkling-2-small/) | multimodal MoE LLM / NVFP4 pretraining, mid-training and unified asynchronous RL |
| 2026-11-05 | [WeLM-Image: A Unified Image Generation Model towards Visual Intelligence](https://arxiv.org/abs/2611.07392v1) | image generation foundation model / progressive multimodal pretraining, task-separated RL and distillation |
| 2026-11-05 | [Towards Foundation Decision Models: Drex](https://arxiv.org/abs/2611.07854v1) | multimodal decision model family / SFT, adjusted-feedback RL and vision tuning |
| 2026-11-04 | [Spatial-UMI-Dream: Scaling World Action Models with Metric Geometry for UMI Manipulation](https://arxiv.org/abs/2611.07229v1) | spatial world-action model / RGB-D world adaptation, joint world-action pretraining and robot fine-tuning |
| 2026-11-04 | [A 3D foundation model unifying CT interpretation and segmentation](https://arxiv.org/abs/2611.06471v1) | 3D medical VLM / modality alignment, multitask pretraining and multitask tuning |
| 2026-11-04 | [AssameseLM-E2B: An Open-Weight Assamese Language Model for Efficient Consumer-Grade Deployment](https://arxiv.org/abs/2611.06170v1) | Assamese LLM / vocabulary expansion, LoRA continual pretraining and instruction SFT |
| 2026-11-04 | [Adapting Qwen3 to Tajik from 0.6B to 8B: Lower Text Loss Did Not Mean Better Understanding](https://arxiv.org/abs/2611.06062v1) | Tajik Qwen3 adaptation / continual pretraining and response-only instruction tuning |
| 2026-11-04 | [NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale](https://arxiv.org/abs/2611.02102v3) | computer-use agent model family / GUI mid-training, trajectory SFT and joint desktop-web RL |
| 2026-11-04 | [PDRVLA: A Vision-Language-Action Model with Physical Dynamics Representations](https://arxiv.org/abs/2610.37381v3) | physics-aware VLA / physical-dynamics pretraining and action-policy learning |
| 2026-11-04 | [Confucius4-R2T2: A Stable-Prefix Streaming ASR Model for Real Real-Time Transcription](https://arxiv.org/abs/2611.06043v1) | streaming ASR / stable-prefix SFT and GRPO |
| 2026-11-04 | [Introducing SWE-2 Flash](https://cognition.com/blog/swe-2-flash) | agentic coding MoE LLM / data-mixture mid-training and agentic RL |
| 2026-11-04 | [Introducing Ripple-65B Preview, a Frontier Open-Weight Model](https://www.ricursive.com/ripple) | dense coding LLM / 12T-token pretraining, model ladder experiments, synthetic SFT and mixed RL |
| 2026-11-03 | [Mistral Large 4](https://www.alphaxiv.org/abs/2611.mistral-large-4) | multimodal agentic MoE / staged pretraining, attention surgery, SFT and asynchronous RL |
| 2026-11-03 | [No Second Run: Does RSI Stop at Frontier Pre-training?](https://arxiv.org/abs/2611.10719v1) | 801-30B-A3B MoE LLM / 11.8T-token pretraining and Tiny-SFT transfer evaluation |
| 2026-11-03 | [Möbius: A Unified Motion-Language Model Bridging Understanding and Generation](https://arxiv.org/abs/2611.05279v1) | unified motion-language model / motion understanding alignment and generation curriculum |
| 2026-11-03 | [PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations](https://arxiv.org/abs/2611.04870v1) | robotics world model / cross-embodiment mid-training, causal distillation and self-rollout post-training |
| 2026-11-03 | [Axion 1.0: Open Agent Foundation Models, Simplified](https://arxiv.org/abs/2611.03233v2) | agent LLM / model-aware reasoning SFT, tool-use SFT and reinforcement learning |
| 2026-11-03 | [ARLoop: Fully-Open Pre-trained Looped Transformers with Attention Residuals](https://arxiv.org/abs/2611.05234v1) | looped LLM family / attention residuals and from-scratch pretraining |
| 2026-11-03 | [VeriSpoof: Beyond Real or Fake with One Audio LLM](https://arxiv.org/abs/2611.04634v1) | audio forensic LLM / perception alignment, question tuning and rationale tuning |
| 2026-11-03 | [PRIME W0: Physical Priors from World Models for Embodied Manipulation](https://arxiv.org/abs/2610.39528v2) | world-model-conditioned VLA / visuomotor pretraining, flow-matching decoder and end-to-end SFT |
| 2026-11-03 | [Krea 3 Technical Report](https://www.krea.ai/blog/krea-3-technical-report) | image generation foundation model / pretraining, SFT, agentic reward RL and DPO |
| 2026-11-02 | [Keepace.ai: A Technical Report on a Large Language Model for Sports and Health](https://arxiv.org/abs/2610.38249v3) | domain LLM / safety-constrained sports-and-health SFT and DPO |
| 2026-11-02 | [Dory1.0-4B: A Looped Normalized-GPT](https://arxiv.org/abs/2611.03998v1) | looped 4B LLM / 6T-token pretraining, NVFP4, 256K context extension, SFT and RLVR |
| 2026-11-02 | [AIRoA-0: Long-Horizon, Precise, Cross-Embodiment Manipulation from Handheld Data](https://arxiv.org/abs/2611.03815v1) | bimanual manipulation VLA / handheld demonstration pretraining and stage-aware post-training |
| 2026-11-01 | [MedPsy: State-of-the-Art Small Medical Language Models for Efficient Edge Deployment](https://arxiv.org/abs/2611.02011v1) | medical LLM family / synthetic medical supervision, two-stage SFT and two-stage DAPO |
| 2026-11-01 | [Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence](https://arxiv.org/abs/2611.01677v1) | driving and embodied world model / causal video pretraining, multiview mid-training and distillation |
| 2026-11-01 | [RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions](https://arxiv.org/abs/2610.34356v2) | robot manipulation VLA / 3D-grounded latent-action pretraining and embodiment-specific post-training |
| 2026-11-01 | [LongCat-2.5 Native Multimodality for Agentic Tasks](https://longcat.ai/blog/longcat-2.5) | multimodal MoE LLM / long-context mid-training, SFT, agentic RL and MOPD |
| 2026-10-31 | [X-World 1.6: Building Controllable Virtual Cities with World Models](https://arxiv.org/abs/2611.00596v1) | driving world model / bidirectional base training, causal adaptation, self-forcing and RL |
| 2026-10-31 | [GSLM2: Multi-Stream Speech Representation Learning and Generative Spoken Language Modeling](https://arxiv.org/abs/2611.01143v1) | generative spoken language model / speech encoder pretraining and multi-stream language-model training |
| 2026-10-31 | [Leap-VLA: High-Rate Robot Control from a Low-Rate VLM Backbone](https://arxiv.org/abs/2611.01011v1) | asynchronous VLA / motion-aware visual pretraining and staleness-aware action learning |
| 2026-10-30 | [Movens-Zero: Scaling Humanoid Motion Foundation Models with Large-Scale Human Videos](https://arxiv.org/abs/2610.41877v1) | humanoid motion foundation model / executable data curation and task-mixed flow matching |
| 2026-10-30 | [Saidzoda-Tajik-LFM-2.6B: Adapting a 2.6B Hybrid Model to Tajik Tool Calling, and What Continued Pretraining Takes Away](https://arxiv.org/abs/2610.41576v1) | Tajik 2.6B LLM / LoRA continued pretraining and tool-call SFT |
| 2026-10-30 | [Seeing and Imagining as One: Unified Video Generation and 4D Perception for Embodied World Modeling](https://arxiv.org/abs/2610.39232v2) | embodied video world model / joint flow training for future video and dense 4D perception |
| 2026-10-30 | [Unlimited OCR Works 2](https://arxiv.org/abs/2610.39308v2) | long-document OCR MoE VLM / sparse-reference attention adaptation and document post-training |
| 2026-10-29 | [Apriel Voice 27B Preview: An Open Model for Speech, Reasoning, and Tool Use](https://arxiv.org/abs/2610.40738v1) | speech-language model / speech-interface adaptation, speech SFT and online distillation |
| 2026-10-29 | [Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors](https://arxiv.org/abs/2610.40401v1) | world-action model / cross-embodiment function pretraining and policy alignment |
| 2026-10-29 | [AcrossDEX 1.0: From Human Motion Pretraining to Bimanual Dexterous Manipulation across Hand Embodiments](https://arxiv.org/abs/2610.40210v1) | dexterous robot policy / human motion pretraining and cross-hand robot adaptation |
| 2026-10-29 | [Youtu-Parsing-Omni: One Encoder, One Schema, All Modalities](https://arxiv.org/abs/2610.39301v1) | omnimodal parsing VLM / staged pretraining, schema SFT, RLVR and on-policy distillation |
| 2026-10-29 | [WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining](https://arxiv.org/abs/2610.39278v1) | video and 3D-motion world model / staged Cosmos-Nano adaptation and joint rectified flow |
| 2026-10-29 | [Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses](https://arxiv.org/abs/2610.40747v1) | hybrid computer-use VLM / GUI mid-training, specialized and hybrid SFT, online RL |
| 2026-10-29 | [OpenEBFM: Energy-based Foundation Models Are Scalable Architecture](https://arxiv.org/abs/2610.33005v2) | energy-based language model suite / from-scratch pretraining, scaling studies and Nanochat SFT |
| 2026-10-29 | [Spend the Wasted Epochs: Preference Post-Training from the Saturation Checkpoint for Sample-Efficient Language Modeling](https://aclanthology.org/2026.babylm-main.52/) | compact hybrid language model / masked-causal pretraining and minimal-pair preference post-training |
| 2026-10-28 | [Nemotron 3.5 Super and Lightning: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Models for Agentic AI](https://arxiv.org/abs/2610.38095v1) | hybrid Mamba-Transformer MoE VLM / 1T-token distillation, Indic CPT, agentic mid-training, SFT-RL and MOPD |
| 2026-10-28 | [Lev-3B: A Data Recipe for Compact Probabilistic Log Decision Models](https://arxiv.org/abs/2610.38915v1) | probabilistic log-decision LLM / natural-language decision adaptation and mixed-task log post-training |
| 2026-10-28 | [Nemotron 3.5 Transcribe Technical Report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf) | speech LLM / multi-task SFT and transcription RL |
| 2026-10-28 | [BSC Submission for WMT26 General Machine Translation Shared Task](https://aclanthology.org/2026.wmt-main.72/) | multilingual translation LLM / two-round continual pretraining, translation SFT and selective preference optimization |
| 2026-10-28 | [MITRA-MT: Continued Pretraining, Parallel Corpus Mining, and Multi-Directional Machine Translation for Sanskrit, Tibetan, and Buddhist Chinese](https://aclanthology.org/2026.wmt-main.26/) | classical Asian translation LLM / 22.56B-token continued pretraining, translation SFT and GRPO |
| 2026-10-28 | [HITSZ at WMT 2026: Mixed Continued Pre-training and Supervised Fine-tuning for Low-Resource Sorbian](https://aclanthology.org/2026.wmt-main.214/) | Sorbian language adaptation / mixed continued pretraining and full-parameter multitask SFT |
| 2026-10-28 | [Hy-MT2-1.8B for WMT26: Staged Multilingual Adaptation for Chinese–Southeast Asian Translation](https://aclanthology.org/2026.wmt-main.184/) | multilingual translation LLM / monolingual continued pretraining and matched LoRA versus full SFT |
| 2026-10-28 | [Xiaoyu-MT: Kunming University of Science and Technology at WMT 2026 Chinese-Southeast Asian Multilingual MT Task](https://aclanthology.org/2026.wmt-main.182/) | Chinese–Southeast Asian translation LLM / monolingual continual pretraining, language-aware SFT and DPO |
| 2026-10-27 | [Think Twice: The Metis-1.6 Technical Report](https://arxiv.org/abs/2610.37903v1) | looped MoE LLM family / from-scratch pretraining, context extension, SFT and RL experiments |
| 2026-10-27 | [PailitaoMMSearch2.0 Technical Report: Scaling Generative Retrieval to Unified End-to-End Multimodal Search](https://arxiv.org/abs/2610.36958v1) | generative multimodal retrieval / e-commerce CPT, mixed-budget SFT and unified RL |
| 2026-10-27 | [RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions](https://arxiv.org/abs/2610.36791v1) | cross-embodiment video world model / latent-action pretraining and robot post-training |
| 2026-10-27 | [Timestral](https://arxiv.org/abs/2610.37585v1) | time-series foundation model family / synthetic-only pretraining and mixed-data long-context post-training |
| 2026-10-27 | [TAPESTRY: A Single Backbone for Video Generation and Robot Control](https://arxiv.org/abs/2610.36823v1) | world-action model / shared video-action denoising and robot-policy fine-tuning |
| 2026-10-27 | [Hy-Nomas: Towards Free-form Interactive World Generation](https://arxiv.org/abs/2610.36729v1) | interactive video world model / continual pretraining, causal history adaptation and distillation |
| 2026-10-27 | [EmbeddingGemma 2: Unified and Efficient Multimodal Representations](https://arxiv.org/abs/2610.37364v1) | multimodal embedding model / staged distillation, contrastive fine-tuning and QAT |
| 2026-10-27 | [Zooming without Zooming v2: From Seeing Details to Connecting Evidence for Generalizable Multimodal Perception](https://arxiv.org/abs/2610.37037v1) | multimodal perception VLM family / verified evidence-connection data synthesis and RL-only post-training |
| 2026-10-26 | [OmniBrain-0: A Unified Agentic Model for Embodied Intelligence](https://arxiv.org/abs/2610.36013v1) | embodied agent VLM / embodied pretraining, expert distillation and multi-teacher on-policy distillation |
| 2026-10-26 | [Octen-WebGR: Scaling Generative Retrieval to 200 Million Web Pages](https://arxiv.org/abs/2610.35256v1) | generative retrieval LLM family / URL-string continual pretraining and staged semantic-ID training |
| 2026-10-25 | [HobbyLM: A Sparse Mixture-of-Experts Model Family on a Hobby Budget](https://arxiv.org/abs/2610.34582v1) | sparse MoE LLM family / from-scratch pretraining, chat SFT and multimodal adaptation |
| 2026-10-25 | [HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience](https://arxiv.org/abs/2610.34186v1) | humanoid VLA family / egocentric pretraining, humanoid adaptation and downstream fine-tuning |
| 2026-10-25 | [X-World: Transferring Video Priors to Variable-View Robot Control](https://arxiv.org/abs/2610.34105v1) | variable-view robot policy / video adaptation, action-only pretraining and joint target-domain post-training |
| 2026-10-24 | [Qwen-Image-PE: Learning Visual Design for Text-to-Image Prompt Enhancement](https://arxiv.org/abs/2610.33472v1) | text-to-image prompt-enhancer LLM / reverse-distillation SFT and groupwise design-reward RL |
| 2026-10-24 | [Chronos: Chronology-Grounded Continued Pre-training for Language Model Adaptation to Materials Science](https://aclanthology.org/2026.emnlp-main.2341/) | materials science language models / chronological continued pretraining and task-specific fine-tuning |
| 2026-10-23 | [Multimodal Generative AI Assists Comprehensive Echocardiographic Interpretation](https://arxiv.org/abs/2610.32880v1) | medical MLLM / echocardiography instruction tuning and clinical reasoning supervision |
| 2026-10-23 | [Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making](https://arxiv.org/abs/2610.23170v2) | Chinese decision LLM family / distribution-supervised LoRA adaptation and calibration |
| 2026-10-23 | [Uni-Stream: A Unified Streaming Speech Language Model for Speech Synthesis and Recognition](https://arxiv.org/abs/2610.32187v1) | unified streaming speech language model / two-stage SFT and synthesis-preserving distillation |
| 2026-10-23 | [Learning from Next-Frame Prediction: Towards Unified and Scalable Visual World Modeling](https://arxiv.org/abs/2610.30724v2) | VANE visual foundation encoder / from-scratch image-video predictive pretraining, long-video adaptation and high-resolution cooldown |
| 2026-10-23 | [Awomo-0.5 Technical Report](https://arxiv.org/abs/2612.11741v1) | embodied world-action model family / 36K-hour mixed pretraining and simulation/real-robot SFT |
| 2026-10-22 | [Kolibri: A Sovereign European Model on the Pareto Frontier](https://arxiv.org/abs/2610.31945v1) | bilingual MoE LLM / pretraining, long-context extension and agentic SFT-RL |
| 2026-10-22 | [WeVisOne-VL: Unified Visual Perception from Objects to Pixels](https://arxiv.org/abs/2610.31329v1) | unified perception VLM / curriculum SFT, pixel-decoder training and mixed-task GRPO |
| 2026-10-22 | [Spark-Audio 1.0 Technical Report](https://arxiv.org/abs/2610.31292v1) | speech-language MoE / encoder pretraining, staged audio-LLM training, SFT and distillation |
| 2026-10-22 | [IQuest-Q1: Advancing Foundation Capabilities for Agentic CLI Systems](https://arxiv.org/abs/2610.30949v1) | agentic MoE LLM / 29T-token pretraining and mid-training, SFT, RL and MOPD |
| 2026-10-22 | [FLORA: An Open Model Suite for Scaling Robotics Data Engines](https://arxiv.org/abs/2610.31779v1) | robotics data-engine VLM suite / segmentation-captioning SFT-GRPO and multitask reward-model SFT |
| 2026-10-22 | [Trion-1: Unifying Language, Protein Sequence, and Structure with Diffusion Language Models](https://arxiv.org/abs/2610.31215v1) | protein-language foundation model / autoregressive continual pretraining, diffusion adaptation and multimodal SFT |
| 2026-10-22 | [See What I Need, Dream What I Want: A Navigation Foundation Model on a Self-Constructed Representation Space](https://arxiv.org/abs/2610.31762v1) | RepresentNav navigation VLM / learned visual interface, JEPA latent reasoning and two-stage multi-task post-training |
| 2026-10-22 | [LAMB: A Modern Contextual Language Model for Latin](https://arxiv.org/abs/2610.31723v1) | Latin foundation language encoder / from-scratch ModernBERT pretraining, morphology-guided masking and contrastive adaptation |
| 2026-10-22 | [Mimir: A Sub-2B Hierarchical Reasoning Model Trained on Permissible Data Punches Above Its Weight Class](https://arxiv.org/abs/2608.13517v3) | reasoning LLM / permissible-data training from scratch |
| 2026-10-22 | [Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation](https://arxiv.org/abs/2610.31305v1) | hierarchical continuous-latent language model / dynamic-compression VAE and latent diffusion-prior pretraining |
| 2026-10-21 | [Don't Stop Long-Context Continual Pre-Training Too Early: An Empirical Scaling Law](https://arxiv.org/abs/2610.29352v1) | long-context LLM training study / 4K-to-32K continual pretraining and downstream SFT |
| 2026-10-21 | [$λ_0$: Scaling Open-World Egocentric Human Data for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.18950v2) | humanoid foundation policy / egocentric human pretraining, mid-training and robot adaptation |
| 2026-10-21 | [HeyGen Voice: Scene-Aware Voice Cloning for Talking Videos](https://arxiv.org/abs/2610.30470v1) | scene-aware speech generation / multilingual pretraining, cross-scene SFT, GRPO and DPO adapters |
| 2026-10-21 | [pplx-embed-v2-late Technical Report](https://arxiv.org/abs/2610.29523v1) | multimodal retrieval models / contrastive teacher training and cross-scale representation distillation |
| 2026-10-21 | [AQL-Lite: Enabling Efficient Knowledge Acquisition for Arabic LLMs via Data-Centric Continual Pretraining](https://arxiv.org/abs/2610.30344v1) | Arabic LLM / data-centric continual pretraining and assistant instruction tuning |
| 2026-10-21 | [GeoMem-VLA: Internalizing 3D Scene Understanding into Temporal Memory for Vision-Language-Action Models](https://arxiv.org/abs/2610.29866v1) | geometry-memory VLA / Qwen3-VL adaptation, geometric flow supervision and temporal-memory training |
| 2026-10-21 | [Physical Words: A Vocabulary for Structuring Latent Reasoning in Robot Manipulation](https://arxiv.org/abs/2610.26854v3) | visuotactile VLA / multimodal predictive pretraining and reasoning-action fine-tuning |
| 2026-10-21 | [NeuralSRender: G-Buffer Guided Video Diffusion for Sim-to-Real Rendering](https://arxiv.org/abs/2610.29200v1) | sim-to-real video generation / G-buffer projector and staged LoRA adaptation |
| 2026-10-21 | [LaLa-World: Scaling Latent World Models with Natural Language Actions](https://arxiv.org/abs/2610.27851v2) | language-conditioned latent world model / heterogeneous transition pretraining and policy fine-tuning |
| 2026-10-20 | [MemT-1.0: Towards Memory-Native Evolution](https://arxiv.org/abs/2610.26825v2) | memory-native foundation model family / Gated DeltaNet-2 continued pretraining and post-training |
| 2026-10-20 | [Qwen-Audio-3.1-ASR Technical Report](https://arxiv.org/abs/2610.28711v1) | audio-language MoE ASR family / encoder pretraining, audio-LLM pretraining, cooldown, SFT, GRPO and multi-teacher OPD |
| 2026-10-20 | [StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](https://arxiv.org/abs/2610.17309v2) | decision LLM family / probabilistic SFT, attention adaptation and calibrated reasoning RL |
| 2026-10-20 | [SolarRenderer: Few-Step Generative Reference Rendering](https://arxiv.org/abs/2610.28630v1) | structure-conditioned video model / control LoRA training and few-step distribution-matching distillation |
| 2026-10-20 | [JUICE: Unified Multimodal Modeling in Pretrained Representation Spaces](https://arxiv.org/abs/2610.28801v1) | unified image-text foundation model / from-scratch joint flow pretraining and multimodal SFT |
| 2026-10-20 | [Joints, Camera, Action! Co-Generating 3D Motion and Video for Arbitrary Rigs](https://arxiv.org/abs/2610.28632v1) | joint video-motion generator / motion pretraining, video LoRA adaptation and cross-modal joint training |
| 2026-10-20 | [UniWALM: Unified World Action Language Model for Embodied Robot Control](https://arxiv.org/abs/2610.28626v1) | world-action-language model / joint video-action-language diffusion training and memory-conditioned control |
| 2026-10-20 | [Physical Canvas: A Vision Tactile World Model For Robot Policy Evaluation And Learning](https://arxiv.org/abs/2610.28613v1) | visuotactile world model / multimodal future-prediction training, reward post-training and policy GRPO |
| 2026-10-20 | [Learning the 4D World through Point Trajectory Forecasting](https://arxiv.org/abs/2610.28594v1) | multi-view video-point world model / staged generative adaptation, trajectory supervision and action learning |
| 2026-10-20 | [Large Flow Language Models](https://arxiv.org/abs/2610.28559v1) | flow language model family / autoregressive-to-flow adaptation and flow-map distillation |
| 2026-10-20 | [GALA: Geometry-Aware Language Model for Controllable Object Arrangement](https://arxiv.org/abs/2610.28280v1) | geometry-language model / point-cloud alignment and autoregressive placement fine-tuning |
| 2026-10-20 | [Building Telecom Language Models with RSOD: Domain Data, Specialist Post-Training, Memory-Conscious Distillation, and Networking Evaluation](https://arxiv.org/abs/2610.27993v1) | telecom LLM / continued pretraining, specialist SFT and routed on-policy distillation |
| 2026-10-20 | [OvisOCR3 Technical Report](https://arxiv.org/abs/2610.33066v1) | document OCR VLM / continued pretraining, domain-balanced mid-training, MOPD and MixRL |
| 2026-10-19 | [VLX-Go: Robust Embodied Tracking through Multi-Stage Learning and On-Policy Refinement](https://arxiv.org/abs/2610.19361v2) | embodied tracking VLM policy / alignment, reasoning mid-training and DAgger refinement |
| 2026-10-19 | [DoAtlas-2: A Foundation for Self-Evolving Causal Biomedical Discovery](https://arxiv.org/abs/2609.35107v2) | LLM scientific-agent system / causal discovery and evidence-revision orchestration |
| 2026-10-19 | [Train Separately, Merge Together: Modular Post-Training with Mixture-of-Experts](https://arxiv.org/abs/2604.18473v2) | modular post-training / MoE |
| 2026-10-19 | [Xiaomi-Lens-0 Technical Report](https://arxiv.org/abs/2610.23279v2) | region-grounded MLLM / mask-supervised visual latents and grounded reasoning-trace training |
| 2026-10-19 | [Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience](https://arxiv.org/abs/2610.26855v1) | egocentric loco-manipulation world foundation model / human-robot pretraining, post-training and real-time distillation |
| 2026-10-19 | [A general-purpose System One decision model for clinical records](https://arxiv.org/abs/2610.27099v1) | clinical decision LLM / full-parameter fine-tuning with soft teacher, exact and outcome labels |
| 2026-10-19 | [recAMPLIFY: Large-Scale Pretraining of Recursive Protein Language Models](https://arxiv.org/abs/2610.26747v1) | recursive protein language model / 2T-token masked pretraining and adaptive recurrence |
| 2026-10-18 | [Invent a Dataset: Measuring dataset generation abilities with zero seed](https://arxiv.org/abs/2610.01674v2) | LLM data infrastructure / zero-seed synthetic post-training data |
| 2026-10-17 | [Index SLM Technical Report](https://arxiv.org/abs/2607.09885v4) | small language model / LLM training |
| 2026-10-17 | [Vibe Coding XR: Accelerating AI + XR Prototyping with XR Blocks and Gemini](https://arxiv.org/abs/2603.24591v3) | LLM code-generation system / semantic XR runtime and simulator-to-device prototyping |
| 2026-10-17 | [Gargi: a 384M thinking language model trained from scratch on about 17B tokens](https://udgamlabs.com/research/gargi.pdf) | small thinking language model / from-scratch pretraining, 32K long-context training and reasoning SFT |
| 2026-10-17 | [Muse Glimmer 30B: An On-Device Agentic Model](https://arxiv.org/abs/2610.24628v1) | on-device multimodal 30B LLM / logit-distilled pretraining, 128K mid-training, SFT, OPD and RL |
| 2026-10-16 | [Lychee-Reranker: Fast but Not Late Interaction for Compressed Document Reranking](https://arxiv.org/abs/2606.22807v5) | retrieval / reranker |
| 2026-10-16 | [GroundAnything: Reconciling Parallel Decoding with Precise Visual Grounding at Flash Speed](https://arxiv.org/abs/2609.39600v2) | diffusion grounding VLM / grounding pretraining, AR-to-diffusion conversion, SFT and GRPO |
| 2026-10-16 | [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601v2) | grounding VLM for physical intelligence / multimodal-spatial pretraining, SFT and GRPO |
| 2026-10-16 | [EdgeRock: Strong Reasoning at Constant Memory](https://arxiv.org/abs/2610.10118v2) | constant-memory multimodal reasoning model / learned fixed-size KV memory anchors converted from a source model |
| 2026-10-16 | [MOSS-Image Technical Report](https://arxiv.org/abs/2610.23374v1) | bilingual text-to-image DiT / from-scratch pretraining for long-text rendering and layout control |
| 2026-10-16 | [Beam Safety Technical Report](https://reflection.ai/beam-safety-report) | 501B open-weight MoE LLM / safety SFT, context-aware safety RL and multi-teacher on-policy distillation |
| 2026-10-15 | [Pearl-Chat: Engineering a native Luganda language model from first principles in JAX and Flax NNX](https://arxiv.org/abs/2610.22529v1) | Luganda conversational LM / foundational pretraining and dialogue SFT |
| 2026-10-15 | [RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366v1) | architectural design LLM / geometry-as-code continued pretraining, layout SFT and preference optimization |
| 2026-10-15 | [HIMMEL: Hierarchical Interleaved Multi-stream Motion Encoding for Long Video Understanding](https://arxiv.org/abs/2605.08158v3) | video generation / understanding |
| 2026-10-15 | [Frontier Pre-training at Microsoft AI](https://microsoft.ai/pdf/Frontier-Pre-training-at-Microsoft-AI.pdf) | frontier MoE base model / 50T-token pretraining, Muon, repetition-aware scaling ladders and native vision data |
| 2026-10-15 | [VoxTurn: Answering Several Turn-Taking Questions in One Pass with One Model](https://arxiv.org/abs/2610.21150v1) | speech-language decision model / conversational-pause LoRA training and multi-question supervision |
| 2026-10-15 | [Nemotron 3.5 Bolt 74B-A9B 24GB: A Hybrid Vision-Language Model for Local AI](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-Technical-Report.pdf) | compressed hybrid MoE VLM / architecture-search distillation, vision alignment, SFT-RL healing and two-bit quantization-aware distillation |
| 2026-10-15 | [Hy-Memory-30B-A3B: Attributed Reinforcement Learning for Long-Term Memory Writing](https://arxiv.org/abs/2610.22196v1) | memory-writing MoE LLM / harness-native on-policy distillation, attributed chunk-level GRPO and persistent policy-written state |
| 2026-10-15 | [Inside Step 5 Preview: Architecture and Training for Agentic Work](https://platform.stepfun.ai/blog/inside-step-5-preview) | frontier multimodal MoE LLM / deep FP8 training, sparse GQA, agentic data and long-horizon RL |
| 2026-10-14 | [VITAL: From Visual Motion to Precise Action](https://arxiv.org/abs/2610.20604v1) | driving world-action model / visual-motion tokenization and bounded residual RL |
| 2026-10-14 | [Qwen-MT-Lumen at WMT2026: Instruction-Specialized Translation via Quality-Aware Training and On-Policy Distillation](https://arxiv.org/abs/2610.19758v1) | multilingual translation LLM / continued pretraining, translation SFT, online RL and distillation |
| 2026-10-14 | [Fish Audio Drama 3 Technical Report](https://arxiv.org/abs/2610.18010v2) | speech generation MoE / staged pretraining, instruction SFT and preference RL |
| 2026-10-14 | [Generative World Simulation with DAO and JING](https://arxiv.org/abs/2610.19726v1) | interactive audiovisual world model / staged adaptation, memory and distillation |
| 2026-10-14 | [LLM-jp-4 Technical Report](https://arxiv.org/abs/2610.19331v1) | Japanese sovereign LLM / from-scratch pretraining, long-context mid-training and SFT-DPO |
| 2026-10-14 | [TurboVGGT: Fast Visual Geometry Reconstruction with Adaptive Alternating Attention](https://arxiv.org/abs/2605.14315v2) | visual geometry |
| 2026-10-14 | [UniWAM: Unified World-Action Model](https://arxiv.org/abs/2610.02054v4) | unified world-action model / VQA, egocentric-human and robot pretraining with flow-matching post-training |
| 2026-10-14 | [BluePixel: Toward Native 4K Agentic Image Editing](https://arxiv.org/abs/2610.19882v1) | native-4K image editing model / progressive VAE resolution adaptation, continual learning, RL and step distillation |
| 2026-10-14 | [Manacá-1B-Instruct-2: Reproducible Safety Alignment for a Native Brazilian-Portuguese LLM. Negative DPO Results, a Controlled Composition Scan, and a Silent Failure Mode of the LLM Judge](https://arxiv.org/abs/2610.20570v1) | native Brazilian-Portuguese LLM / instruction SFT, negative DPO trials and iterative safety SFT |
| 2026-10-14 | [TransX Technical Report: Scaling Sequence Transduction for Recommendation](https://arxiv.org/abs/2610.20913v1) | industrial recommendation foundation model / scaled sequence-transduction training and retrieval-ranking post-training |
| 2026-10-14 | [NSFOCUS SecLLM Model on CyberGym Technical Report](https://nsfocusglobal.com/nsfocus-secllm-model-on-cybergym-technical-report/) | cybersecurity domain LLM / security CPT, task SFT, long-horizon trajectory training and multi-teacher OPD |
| 2026-10-14 | [Intern Lumina U2: A Multi-Codebook Diffusion Large Language Model for Omni-Visual Understanding and Image Generation](https://arxiv.org/abs/2610.20818v1) | unified multimodal diffusion LLM / staged visual pretraining, omni-visual mid-training and instruction SFT |
| 2026-10-14 | [Limite 1B - Violetto: Technical Report](https://arxiv.org/abs/2611.21646v1) | math reasoning LLM / from-scratch pretraining, offline distillation, SFT, DPO and RLVR |
| 2026-10-13 | [Kandinsky S2V 1.0: Audio-Driven Avatar Video Generation](https://arxiv.org/abs/2610.19290v1) | speech-to-video foundation models / continuous pretraining and few-step distillation |
| 2026-10-13 | [FACT: A Multimodal Force-Action-Track Foundation Model for Human-to-Robot Dexterity](https://arxiv.org/abs/2610.19155v1) | dexterous manipulation foundation model / joint force-action pretraining and per-task adaptation |
| 2026-10-13 | [GreenWAM: A World Foundation Model for Robotics](https://arxiv.org/abs/2610.18774v1) | robot world foundation model / cross-embodiment pretraining and policy distillation |
| 2026-10-13 | [Agaram 2.5B: The First Tamil-First Language Model Trained from Scratch with Tool Calling. A Playbook for Under-Represented Languages](https://arxiv.org/abs/2610.18420v1) | Tamil-English LLM / budgeted from-scratch pretraining and targeted instruction tuning |
| 2026-10-13 | [LensErase: A Foundation Model for Erase Anything](https://arxiv.org/abs/2610.18072v1) | image-erasing foundation model / 100M-pair pretraining, SFT and removal-specific RL |
| 2026-10-13 | [LoopVL: Recurrent Visual Intelligence](https://arxiv.org/abs/2609.38426v2) | recurrent loop-transformer VLM / from-scratch language pretraining, multimodal training and post-training |
| 2026-10-13 | [Video Prediction Policy 2: Predict Better, Act Better](https://arxiv.org/abs/2610.10270v3) | world-action robot policy / event-level video continued pretraining, planner distillation and MoT action learning |
| 2026-10-13 | [AesCode: Aesthetic Code Generation with Decoupled Cross-Modal Rewards](https://arxiv.org/abs/2610.18860v1) | visual code-generation VLM family / teacher SFT and graph-structured multi-reward reinforcement learning |
| 2026-10-13 | [LFM2.5-24B-A2B: Built for Fast On-Device Agents](https://www.liquid.ai/blog/lfm2-5-24b-a2b) | on-device MoE LLM / 33T-token pretraining, two-stage context extension, SFT, distillation and agentic RL |
| 2026-10-12 | [HexaBee-4B: Six-Language Translation with Multilingual Answering and Bidirectional Supervision](https://arxiv.org/abs/2610.16361v1) | multilingual translation LLM / Wikipedia continued pretraining and two-stage bidirectional SFT |
| 2026-10-12 | [StepAudio 3 Realtime Technical Report](https://arxiv.org/abs/2609.14005v3) | realtime audio-language foundation model / think-while-speaking duplex interaction |
| 2026-10-12 | [Index-Translate: A Multilingual Translation Model Family -- Text, Speech, Controlled Dubbing, and Long-Document Translation](https://arxiv.org/abs/2609.40181v2) | multilingual LLM / shared translation mid-training, expert RL and multimodal distillation |
| 2026-10-12 | [InfoVis: Unified Slide Image Generation and Editing](https://arxiv.org/abs/2610.16784v1) | unified slide image generation and editing model / continual pretraining and slide-specific SFT |
| 2026-10-12 | [Chitra Tiny: a 212M-parameter text-to-image model trained from scratch for about $100](https://udgamlabs.com/research/chitra-tiny.pdf) | small text-to-image diffusion transformer / from-scratch rectified-flow training on public-domain and CC0 images |
| 2026-10-12 | [ASENA: Self-evolving Agents for Embodied Navigation](https://arxiv.org/abs/2609.39207v2) | ASENA-VLN navigation VLM / trajectory-token policy post-training and fixed-weight agent workspace evolution |
| 2026-10-11 | [A Sovereign, Indic-First, Reasoning Model](https://arxiv.org/abs/2610.15371v1) | Indic-English hybrid MoE LLM / vocabulary expansion, continual pretraining and multilingual RL |
| 2026-10-11 | [Apertus 1.5: From Open Text Models to Open Multimodal Reasoners](https://arxiv.org/abs/2610.15542v1) | open multimodal LLM / continued pretraining, long-context extension and SFT-RL-DPO |
| 2026-10-10 | [Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems](https://arxiv.org/abs/2604.14228v3) | AI agent systems / comparative architecture |
| 2026-10-10 | [Lingdan-V2: Large language models for clinically grounded reasoning in traditional Chinese medicine](https://arxiv.org/abs/2610.14705v1) | traditional Chinese medicine LLM family / continued pretraining, reasoning supervision and prescription-level RL |
| 2026-10-10 | [Udgam-384M: a small on-device tool-calling model trained from scratch](https://udgamlabs.com/research/udgam-384m.pdf) | on-device tool-calling small LM / from-scratch pretraining, 4K context stage and tool-use SFT |
| 2026-10-10 | [Kisoku 1.6B: A Solo, From-Scratch Pretrain on a Free TPU Grant](https://github.com/0arch-io/kisoku/blob/7a0e3690aa3cd14db920e9309d9103285a7e9a03/report/kisoku-report-draft.md) | small open base and chat LM / solo TPU pretraining, staged long-context extension, SFT and DPO |
| 2026-10-09 | [Neurograf v1: An End-to-End Romanian-First Language Model Family](https://arxiv.org/abs/2610.13134v1) | Romanian-first LLM family / 131B-token pretraining and synthetic conversational SFT |
| 2026-10-09 | [GE-Act 2.0: Pretraining and Scaling a World-Action Model for Robotic Manipulation](https://arxiv.org/abs/2609.05588v2) | robotics / world-action model pretraining and scaling |
| 2026-10-09 | [Scaling RNA Foundation Models through Iterative Refinement](https://arxiv.org/abs/2610.13106v1) | RNA foundation model / recurrent-depth masked pretraining and task adaptation |
| 2026-10-09 | [RLinf-USER: A Unified and Extensible System for Real-World Online Policy Learning in Embodied AI](https://arxiv.org/abs/2602.07837v5) | embodied RL / real-world training infrastructure |
| 2026-10-09 | [H-OPD: Confidence Aware Heterogeneous Multi-Teacher Multimodal On-policy Distillation](https://arxiv.org/abs/2607.02592v3) | multimodal reasoning / distillation |
| 2026-10-08 | [MiMo-V2.6: Scaling Reinforcement Learning Towards Self-Improvement](https://arxiv.org/abs/2610.11959v1) | omnimodal MoE LLM / large-batch mixed agentic RL and multi-teacher on-policy distillation |
| 2026-10-08 | [HI3D 3.0 (Twinkle3D): Object-specific 3D Asset Generation with High Resolution](https://arxiv.org/abs/2610.11685v1) | image-to-3D foundation generation / high-resolution geometry DiT and distributed training |
| 2026-10-08 | [JOSIE-2 Technical Report: Curated Post-Training for Reasoning and Behavior in Small Language Models](https://huggingface.co/blog/Goekdeniz-Guelmez/josie-2-technical-report-curated-post-training-for) | compact reasoning LLM / curated SFT, multi-turn GRPO and behavioral post-training |
| 2026-10-08 | [Being-M0.7: A Latent World-Action Model for Humanoid Robots](https://arxiv.org/abs/2610.11283v1) | humanoid latent world-action model / human-video pretraining, robot mid-training and action post-training |
| 2026-10-08 | [Project Greenhouse: Progress Toward Fully Open and Sovereign Agentic Search](https://arxiv.org/abs/2610.11922v1) | fully open decoder-only reranker / from-scratch pretraining and supervised fine-tuning on public data |
| 2026-10-08 | [Salesforce Koa: An Enterprise Language Model for Agentic Tool Use](https://arxiv.org/abs/2609.15066v2) | enterprise agentic tool-use LLM / spec-driven two-stage GRPO post-training and FP8 deployment |
| 2026-10-07 | [Sign Language Video Synthesis via Loss-Guided Multi-Expert GANs](https://arxiv.org/abs/2608.13368v3) | video generation / large multi-expert GAN training |
| 2026-10-07 | [Seeing Is No Longer Believing: Frontier Image Generation Models, Synthetic Visual Evidence, and Real-World Risk](https://arxiv.org/abs/2604.24197v3) | image generation / safety |
| 2026-10-07 | [InfiMed2: A Generalist Medical Multimodal Foundation Model from Contextual Evidence and Stability-Aware Supervision](https://arxiv.org/abs/2609.34798v2) | medical multimodal foundation model / staged continued pretraining, stability-aware SFT and RLVR |
| 2026-10-06 | [SMART: Zero-Shot Sim-to-Real Articulated Object Manipulation via Large-Scale Synthetic Pretraining](https://arxiv.org/abs/2610.07652v1) | articulated-manipulation VLA / scalable synthetic pretraining and sim-to-real post-training |
| 2026-10-06 | [Lythri Technical Report](https://doi.org/10.5281/zenodo.23179312) | on-device companionship MoE LLM / continued pretraining, adaptive-thinking SFT and GRPO with judge reward |
| 2026-10-05 | [Scaling Audio-Text Retrieval with Multimodal Large Language Models](https://arxiv.org/abs/2602.18010v2) | audio-text retrieval / MLLM |
| 2026-10-05 | [EgoSteer: An Open-Source Full-Stack System Towards Steerable Dexterous Manipulation from Egocentric Videos](https://arxiv.org/abs/2607.09701v2) | dexterous VLA / egocentric human-video pretraining, robot post-training and DAgger refinement |
| 2026-10-04 | [Kandinsky 6.0 Video: Foundation Models for Synchronized Video and Audio Generation](https://arxiv.org/abs/2610.05608v1) | audio-video foundation generation / separate-joint pretraining, SFT, RL and distillation |
| 2026-10-04 | [Pythia: Toward Foundation World Models for Multimodal Time Series](https://arxiv.org/abs/2610.05240v1) | multimodal time-series foundation model / latent predictive pretraining and probabilistic readout adaptation |
| 2026-10-04 | [Training Agents to Evolve with Their Harness: TaoLive Digital Avatar Agent Technical Report](https://arxiv.org/abs/2608.15763v5) | digital-avatar agent / harness-aware SFT, distillation and RL |
| 2026-10-03 | [Developmental Trajectories in a Sparse Language Model with 348M Active Parameters](https://doi.org/10.5281/zenodo.23117644) | sparse language-model pretraining / developmental checkpoints and expert expansion |
| 2026-10-02 | [Yway: A Burmese System One Decision Model](https://doi.org/10.5281/zenodo.23094628) | Burmese language-model adaptation / calibrated typed decisions and answer checking |
| 2026-10-02 | [Auditable Long-Term Memory: A Deterministic Retrieval Chain Measured at 479/475 of 500 on LongMemEval-S](https://arxiv.org/abs/2609.38021v2) | agent memory / auditable long-term retrieval runtime |
| 2026-10-02 | [A Language Model from 1913: Pretraining on Historical Text](https://arxiv.org/abs/2606.02991v2) | historical-text LLM / from-scratch pretraining on 54B pre-1913 tokens and lexically grounded instruction tuning |
| 2026-10-02 | [Large Language Continuous Diffusion Models](https://arxiv.org/abs/2610.02665v1) | continuous diffusion language model / AR warm-started blockwise pretraining and reasoning SFT |
| 2026-10-01 | [VISTA: A Visual Harness for Reasoning in an Interactive World](https://arxiv.org/abs/2610.02200v1) | visual agent harness / long-horizon visual memory |
| 2026-10-01 | [Permutation-Robust Decision Modeling with Candidate-Independent Block-Causal Attention](https://arxiv.org/abs/2610.01601v1) | LLM decision-model architecture / permutation-robust attention |
| 2026-10-01 | [Supercharging Olmo-core for Efficient and Scalable MoE Training](https://allenai.org/papers/olmocore3) | MoE training infrastructure / distributed training, routing and MXFP8 |
| 2026-09-30 | [AnyJev Technical Report](https://arxiv.org/abs/2610.00831v1) | LLM inference / calibrated typed-decision readout |
| 2026-09-30 | [PivotOPD: Learning to Recover from Pivotal Mistakes in Multi-Turn Agents](https://arxiv.org/abs/2609.40285v1) | agentic LLM post-training / preventive and recovery distillation |
| 2026-09-30 | [LARC: Low-Rank Adaptive Residual Connections for Learning in Frozen Models](https://arxiv.org/abs/2609.40063v1) | LLM continual adaptation / low-rank feedback memory |
| 2026-09-30 | [EWAM: Emergent Depth-Wise Specialization in a Unified Embodied Model -- From Semantic Understanding through Visual Foresight to Action](https://arxiv.org/abs/2609.39973v1) | embodied foundation model / human-video pretraining and target-robot co-training |
| 2026-09-30 | [QuantCode Model: Specializing Language Models for Executable Algorithmic Trading Code](https://arxiv.org/abs/2609.39420v1) | specialized code LLM / framework continued pretraining and validated request-to-code SFT |
| 2026-09-30 | [UniWAM Technical Report: Unified Mobile Manipulation via Mixed-Stream World-Action Modeling and Manipulation Anchor Pose Supervision](https://arxiv.org/abs/2609.39388v1) | robotics / unified mobile-manipulation world-action model |
| 2026-09-30 | [Bongard: Training Machine Intuition](https://arxiv.org/abs/2609.39111v1) | System-One language model / probabilistic decision post-training |
| 2026-09-30 | [HELIX: Purified and Unified - Rethinking Feature Interaction and Sequence Modeling for Large-Scale Recommendation](https://arxiv.org/abs/2609.37183v2) | large-scale recommendation / unified feature and sequence scaling |
| 2026-09-30 | [XEmbodied: A Foundation Model with Enhanced Geometric and Physical Cues for Large-Scale Embodied Environments](https://arxiv.org/abs/2604.18484v2) | embodied geometric VLM foundation model / 3D adapters, progressive domain curriculum and RL post-training |
| 2026-09-30 | [IronMind: Scaling Humanoid Dexterous Manipulation via Camera-Space Ego-Centric Pretraining](https://arxiv.org/abs/2609.39403v1) | humanoid dexterous VLA / egocentric human-video pretraining at scale and robot post-training |
| 2026-09-29 | [STEPQuant: When and Where Errors Matter in Delta-Rule Recurrent State Quantization](https://arxiv.org/abs/2609.38169v1) | LLM inference / delta-rule recurrent-state quantization |
| 2026-09-29 | [MultiTalk: Scaling Full-Duplex Speech Models to Long, Multi-Party, Bilingual Conversation](https://arxiv.org/abs/2609.36903v1) | full-duplex speech model / English-Chinese continued pretraining and multi-party fine-tuning |
| 2026-09-29 | [Tabby: An Open Pretraining Recipe for Time Series Foundation Models](https://arxiv.org/abs/2609.13956v2) | time-series foundation model / open probabilistic pretraining |
| 2026-09-29 | [PhysWAM: Physically Consistent World Action Model for Autonomous Driving](https://arxiv.org/abs/2609.37970v1) | autonomous driving / physically consistent world-action modeling |
| 2026-09-29 | [PolyOCR-Venus: Unified OCR Foundation Models for Text-Centric Visual Intelligence](https://arxiv.org/abs/2609.37712v1) | OCR foundation model / competence-guided RL and distillation |
| 2026-09-29 | [KUPAS MASTER: Distilling the Tacit Expertise of Master Practitioners into Agent-Ready Experience Corpora](https://arxiv.org/abs/2609.37673v1) | agent data infrastructure / tacit-experience corpus engineering |
| 2026-09-29 | [VoxelSage: Tool-Augmented 3D CT Analysis and Simulator-Shielded Sequential Resection Planning for Liver Tumors](https://arxiv.org/abs/2609.37648v1) | medical multimodal agent / tool orchestration and simulator shielding |
| 2026-09-29 | [KwaiMind Technical Report](https://arxiv.org/abs/2609.26375v2) | image editing / e-commerce data engine and reward alignment |
| 2026-09-29 | [IronLLM: Forging Compact Edge-Native Language Models for Real-Time Embodied Intelligence](https://arxiv.org/abs/2609.36860v1) | edge-native LLM / hybrid attention and multi-domain distillation |
| 2026-09-29 | [GRP v0.1 Technical Report](https://arxiv.org/abs/2609.36688v1) | generative recommendation / retrieval-ranking-reward unification |
| 2026-09-29 | [Inference-Layer Security: Defending Against Adversarial Inference and Infrastructure Abuse](https://arxiv.org/abs/2609.38239v1) | LLM-service security infrastructure / adversarial-session detection |
| 2026-09-29 | [Rho: A Foundation for Efficiently Adaptable VLA Models](https://arxiv.org/abs/2609.38164v1) | bimanual VLA family / multi-embodiment pretraining, embodiment midtraining and offline-online adaptation |
| 2026-09-28 | [FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design](https://arxiv.org/abs/2609.36064v1) | architectural layout language model / domain sequence pretraining and human-supervised adaptation |
| 2026-09-28 | [OVD: On-policy Verbal Distillation](https://arxiv.org/abs/2601.21968v2) | reasoning distillation |
| 2026-09-28 | [Xiaomi-OCR-0 Technical Report](https://arxiv.org/abs/2609.36136v1) | OCR VLM / automated corpus and mixed-task reinforcement learning |
| 2026-09-28 | [LongCat-DeepResearch Technical Report](https://arxiv.org/abs/2609.36071v1) | deep-research agent / multi-agent planning and sectionwise revision |
| 2026-09-28 | [Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence](https://arxiv.org/abs/2609.35432v1) | embodied coding agent / executable physical state and self-evolution |
| 2026-09-28 | [[Short Technical Report & Usage] NexteraBERT: Input-Dependent Gating Liquid Mixer and Length-Adaptive Attention for Fast, Long-Context Bidirectional Encoders](https://huggingface.co/blog/RikkaBotan/technical-report-nexterabert) | bidirectional language foundation model / hybrid token-mixer MLM pretraining and long-context extrapolation |
| 2026-09-28 | [EntroPack: Fast and Accurate Entropy-Coded Weight Compression at Arbitrary Bitrates](https://arxiv.org/abs/2609.34185v1) | foundation-model inference / rate-controlled entropy-coded weight compression |
| 2026-09-27 | [JuZhou 1.0 Technical Report: The First Edge-Native Text-to-Image Foundation Model Trained Entirely on China-Developed AI Accelerators](https://arxiv.org/abs/2606.28421v3) | image generation / edge foundation model |
| 2026-09-27 | [YuE2: Unifying Symbolic and Audio Music Generation at Frontier Quality](https://arxiv.org/abs/2609.33757v1) | music foundation system / symbolic planning and unified audio generation |
| 2026-09-27 | [In-Token Learning for High-Fidelity Image Restoration via Diffusion Transformers](https://arxiv.org/abs/2609.33523v1) | diffusion foundation model adaptation / image restoration |
| 2026-09-27 | [Making AI Scientists Auditable from Evidence to Claim](https://arxiv.org/abs/2606.18874v4) | AI scientist / evidence-grounded research-agent harness |
| 2026-09-27 | [Raven: The Harness of Harnesses for Composable Agentic Intelligence](https://arxiv.org/abs/2609.33439v1) | agent system / composable model-specific harness evolution |
| 2026-09-25 | [IndustryLLM: Failure-Driven LLM Training for Industrial Procurement](https://arxiv.org/abs/2609.31871v1) | industrial LLM / failure-driven continual pretraining and SFT |
| 2026-09-25 | [CALLIOPE: A Source-Grounded Oral Assessment System and Synthetic Readiness Evaluation](https://arxiv.org/abs/2610.00290v1) | LLM assessment system / source-grounded speech, dual-provider scoring and review provenance |
| 2026-09-25 | [EXAONE Demand 1.0: A Time Series Foundation Model for Demand Forecasting](https://arxiv.org/abs/2609.30880v1) | demand time-series foundation model / synthetic corpus and routed adapters |
| 2026-09-25 | [Aurora-X: Built for Extreme Time Series Forecasting](https://arxiv.org/abs/2609.31038v1) | time-series foundation MoE / channel-independent pretraining, cross-variable mid-training and variable-resolution post-training |
| 2026-09-25 | [NV-Reason-CT: 3D Visual Language Model for CT Analysis](https://arxiv.org/abs/2609.27511v2) | volumetric medical VLM / native 3D visual adaptation, radiologist-guided SFT and verifiable GRPO |
| 2026-09-24 | [Advancing Model Research in AgentX: Long-Horizon Autonomy for Industrial Recommender Systems](https://arxiv.org/abs/2609.30001v1) | AI-for-AI agent system / long-horizon recommendation research |
| 2026-09-24 | [MILO: Efficient Many-shot In-Context Learning with Block-wise Low-rank Compression](https://arxiv.org/abs/2609.29913v1) | LLM inference / many-shot blockwise KV compression |
| 2026-09-24 | [Qwen-Audio-3.1-Realtime: Towards Reliable Agentic Voice Interaction](https://arxiv.org/abs/2609.25176v2) | realtime audio agent / multimodal distillation and tool-use RL |
| 2026-09-24 | [X-Rec Technical Report](https://arxiv.org/abs/2609.29180v1) | generative recommendation / flow-matching retrieval |
| 2026-09-24 | [ViRDM: Taming Representation Distribution Matching for Few-Step Causal Video Generation](https://arxiv.org/abs/2609.28923v1) | causal video generation / teacher- and critic-free post-training |
| 2026-09-23 | [NVIDIA OmniDreams: Real-Time Generative World Model for Closed-Loop Autonomous Vehicle Simulation](https://arxiv.org/abs/2606.03159v3) | autonomous-driving world model / mid- and post-training |
| 2026-09-23 | [What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery](https://arxiv.org/abs/2609.31760v1) | robot agent system / recursive skill discovery and harness limits |
| 2026-09-23 | [InternW0: A Foundational Physical World Model for Efficient Real-World Interactions](https://arxiv.org/abs/2609.27656v1) | embodied foundation model / asynchronous video-action pretraining |
| 2026-09-23 | [Pistis Technical Report](https://arxiv.org/abs/2609.28554v1) | multimodal LLM / interleaved distillation-RL and auto-harnessing |
| 2026-09-23 | [Verifiable Hidden Dynamics Play: Generating Agentic RL Environments from Solved Mechanisms](https://arxiv.org/abs/2609.27321v1) | agent RL infrastructure / verifiable generated environments |
| 2026-09-23 | [Hunyuan-A13B Technical Report](https://arxiv.org/abs/2609.27284v1) | MoE LLM / STEM-rich pretraining and dual-mode reasoning |
| 2026-09-23 | [BOTANIC-1: a series of long-context plant genomic foundation models in the agentic era](https://www.biorxiv.org/content/10.64898/2026.09.04.749355v3) | genomic foundation-model pretraining / long-context extension and adaptation |
| 2026-09-23 | [Realtime-Venus: A full-duplex interaction system with asynchronous delegation](https://arxiv.org/abs/2609.13814v3) | full-duplex audio and omni LLM family / streaming interaction and asynchronous-delegation post-training |
| 2026-09-22 | [Molt: A Scalable PyTorch-Native Training Framework for Agentic Reinforcement Learning](https://arxiv.org/abs/2607.21653v3) | agent RL training framework |
| 2026-09-22 | [minWM: A Full-Stack Open-Source Framework for Real-Time Interactive Video World Models](https://arxiv.org/abs/2605.30263v2) | interactive world model / video generation |
| 2026-09-22 | [VideoX-Qwen: Data-Centric Instruction-Based Video Editing](https://arxiv.org/abs/2609.26015v1) | video editing / scalable paired-data construction and progressive training |
| 2026-09-22 | [ZYT-World: A Real-Time Controllable World Model for Closed-Loop Autonomous-Driving Simulation](https://arxiv.org/abs/2609.21712v2) | driving world model / one-step streaming distillation and memory |
| 2026-09-22 | [Fysiverse-3D-Vision Technical Report: Generating Executable 3D Worlds from Images through Unified Spatial Reasoning](https://arxiv.org/abs/2609.25741v1) | 3D foundation system / vision-language-geometry spatial reconstruction |
| 2026-09-22 | [OmniFysics-Nano-V2 Technical Report: Understanding the Physical World Across Modalities](https://arxiv.org/abs/2609.25738v1) | omnimodal physical-AI model / physics-aware data and GRPO |
| 2026-09-22 | [MachEmbodied-U0: Unified Understanding and Generation Model for Embodied Intelligence](https://arxiv.org/abs/2609.25627v1) | embodied foundation model / mixture-of-transformers understanding and generation |
| 2026-09-22 | [Route-MHT: Multimodal Transformer Guardrails for Thermal Visual Place Recognition](https://arxiv.org/abs/2607.04745v2) | visual foundation-model system / thermal VPR rejection guardrail |
| 2026-09-22 | [Enhancing Fitness Intelligence through Domain-Specific LLM Post-Training](https://arxiv.org/abs/2607.02118v2) | fitness domain LLM / continual pretraining, SFT and RL on Qwen3 bases |
| 2026-09-22 | [CausalWM: Causal Chain-of-Thought Reasoning for Embodied World Model](https://arxiv.org/abs/2609.23184v2) | embodied video world model / video pretraining, causal CoT mid-training and multi-objective RL |
| 2026-09-22 | [Qwen3.8-Omni: Towards Native Omni-Modal Agents](https://arxiv.org/abs/2609.25611v1) | omni-modal agentic MoE LLM / four-stage 262K-context multimodal pretraining, multi-teacher distillation and RL |
| 2026-09-22 | [Building the first local Lithuanian AI model](https://doi.org/10.5281/zenodo.22895709) | Lithuanian MoE LLM prototype / from-scratch tokenizer and pretraining, LoRA instruction tuning |
| 2026-09-21 | [SingProbe Technical Report](https://arxiv.org/abs/2608.30703v2) | LLM safety / intrinsic streaming guardrail training |
| 2026-09-21 | [MedGPT-oss: Training a General-Purpose Vision-Language Model for Biomedicine](https://arxiv.org/abs/2603.00842v2) | medical VLM |
| 2026-09-21 | [Qwen-Audio-Agent Technical Report](https://arxiv.org/abs/2609.25195v1) | voice agent runtime / foreground-background asynchronous orchestration |
| 2026-09-21 | [Fysiverse-3D-SimReady Technical Report: Agentic Physical Simulation for Pragmatic 3D World Reconstruction](https://arxiv.org/abs/2609.31715v1) | 3D agent system / simulation-ready reconstruction and physical refinement |
| 2026-09-21 | [OmniFysics-Captioner Technical Report: Grounding Omni-Modal Understanding in the Physical World for Better Captioning](https://arxiv.org/abs/2609.31714v1) | omnimodal captioning / grounded physical-evidence training |
| 2026-09-21 | [A Market Mechanism for Rollout Selection in Group-Relative RL](https://www.reliqua.ai/research/rollout-selection-mechanism/paper) | LLM post-training only / decentralized RL-only math and code training from Qwen3-4B-Base |
| 2026-09-20 | [VGGT-Prime: Compute-Adaptive Mixture-of-Heads for Efficient Visual Geometry Transformers](https://arxiv.org/abs/2609.23733v1) | visual foundation inference / compute-adaptive mixture-of-heads |
| 2026-09-20 | [Paint-Anything: Unified Any-Color Control for Image Generation and Editing](https://arxiv.org/abs/2609.20816v2) | image foundation model / hex-color instruction adaptation |
| 2026-09-20 | [ZGCM-1: A Fully Open and Extremely Efficient Foundation Model for Math and Agentic Search](https://arxiv.org/abs/2609.13356v2) | compact math and agentic-search LLM / from-scratch pretraining, 256K context curriculum and MDP mid-training |
| 2026-09-19 | [Block-Sparse Attention with Semantic-Geometric Decoupled Routing](https://arxiv.org/abs/2609.22884v1) | LLM inference / semantic-geometric block-sparse attention |
| 2026-09-19 | [Causilo Technical Report](https://arxiv.org/abs/2609.22866v1) | tabular foundation model / synthetic pretraining and linear-cost summaries |
| 2026-09-19 | [Tsubaki.3: An Anime Multimodal Foundation Model](https://pixai.art/en/tsubaki-3/report) | anime multimodal foundation model / unified pretraining and style-preserving SFT-RL |
| 2026-09-18 | [ufakzeka-1: Building and Evaluating a 151M-Parameter Turkish Language Model from Scratch](https://arxiv.org/abs/2609.25081v1) | Turkish compact LM / 13.5B-token pretraining with Muon and Hyperball, then conversational SFT |
| 2026-09-18 | [SEA-LION-v4.8: A Technical Report](https://arxiv.org/abs/2609.18310v3) | Southeast Asian LLM / continued pretraining and on-policy distillation |
| 2026-09-18 | [MORENA: An African Foundation Model](https://vambo.ai/papers/MORENA.pdf) | African multilingual LLM family / 251.7B-token from-scratch pretraining, 63B-token mid-training and supervised safety tuning |
| 2026-09-17 | [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://arxiv.org/abs/2609.19969v1) | multimodal MoE / KV-cache-efficient long-context pretraining and agentic post-training |
| 2026-09-17 | [GigaBrain-WBC-0.5: A Behavior World Model for Robust Humanoid Whole-Body Tracking with Environment Interaction](https://arxiv.org/abs/2608.18234v4) | embodied behavior world model / PPO and terrain-aware training |
| 2026-09-17 | [OccPlanner: Goal-Aware Occupancy-Conditioned Diffusion Planner for PixelGoal Navigation](https://arxiv.org/abs/2608.14160v2) | embodied navigation / occupancy-conditioned diffusion planning |
| 2026-09-17 | [From Procedural Skills to Strategy Genes: Towards Experience-Driven Test-Time Evolution](https://arxiv.org/abs/2604.15097v4) | test-time evolution |
| 2026-09-17 | [Reverse Neighbor Sliding and Order Selection for Efficient Multi-Proximity Graph Merging](https://arxiv.org/abs/2602.17099v2) | retrieval / vector index infrastructure |
| 2026-09-17 | [K2-V2: A 360-Open, Reasoning-Enhanced LLM](https://arxiv.org/abs/2512.06201v3) | LLM pretraining / mid-training and SFT |
| 2026-09-17 | [Astronex-World 1.0: Real-Time Interactive World Model Foundation](https://arxiv.org/abs/2609.20034v1) | interactive world model / low-resource causal conversion and distillation |
| 2026-09-17 | [Multimodal Conversational Context for LLM-Based ASR: Data Construction, Training, and Benchmark](https://arxiv.org/abs/2609.19765v1) | LLM-based ASR / multimodal conversational-context training |
| 2026-09-17 | [AutoResearch: Insight In, Hallucination Out](https://arxiv.org/abs/2608.17906v4) | scientific agent system / grounded idea generation and evidence-reviewed experiment execution |
| 2026-09-17 | [LongWoF-Bench: Evaluating EvoMap Genes for Verifiable Long-Workflow Tasks](https://arxiv.org/abs/2608.23200v4) | agent memory / verified-experience distillation and cross-model inference reuse |
| 2026-09-17 | [JEPA-Anything: Learning Predictive Models across Different Worlds](https://arxiv.org/abs/2609.20800v1) | scientific world model / orthogonal predictive-factor latent pretraining |
| 2026-09-17 | [Design of the IBM Granite 5.0 TurboCTC ASR Model](https://arxiv.org/abs/2609.20104v1) | compact speech foundation model / CTC training, LLM distillation and robust adaptation |
| 2026-09-17 | [WeVisDoc: From Coverage to Capability for Robust End-to-End Document Parsing](https://arxiv.org/abs/2609.20423v1) | document-parsing VLM / broad-coverage SFT and residual-aware refinement |
| 2026-09-17 | [HunyuanOCR-1.5: Making Lightweight OCR VLMs Faster and Better](https://arxiv.org/abs/2607.04884v3) | OCR-specialized VLM / capability-expansion pretraining, SFT and task-specific RL |
| 2026-09-17 | [Walnoot 8B Technical Report](https://walnoot.ai/en/rapport) | Dutch 8B LLM / continued pretraining, instruction SFT and rejection fine-tuning |
| 2026-09-16 | [WholeBodyWAM: Learning Whole-Body World Action Models with Scalable Motion Priors](https://arxiv.org/abs/2609.18197v1) | humanoid world-action model / language-conditioned motion pretraining and target-robot post-training |
| 2026-09-16 | [Qwen-Music Technical Report](https://arxiv.org/abs/2607.11699v3) | audio / music generation |
| 2026-09-16 | [PhysVGGT: Feed-Forward Dense Physical Property Estimation from A Single Image](https://arxiv.org/abs/2609.18920v1) | visual foundation model / dense physical-property adaptation |
| 2026-09-16 | [RayOrch: Programming and Executing Lineage-Controlled Multi-Grain Dataflows for Foundation-Model Data Preparation](https://arxiv.org/abs/2609.18703v1) | foundation-model data infrastructure / lineage-preserving distributed execution |
| 2026-09-16 | [Technical Report: One-Step Drifting Action Heads for GR00T N1.7](https://arxiv.org/abs/2609.18108v1) | VLA inference / one-step drifting action-head adaptation |
| 2026-09-16 | [ScienceIDE: Turning World's Scientific Codebase into Agent Learnable Environments](https://arxiv.org/abs/2609.19134v1) | scientific agent training / executable codebase environments and verified-trajectory SFT/RL |
| 2026-09-16 | [MiST: Mid-Training LLMs for Cybersecurity](https://arxiv.org/abs/2609.18496v1) | cybersecurity LLM / synthetic-data mid-training and supervised fine-tuning |
| 2026-09-15 | [BlueLM-GUI Technical Report: A Real-Device-Centric Flywheel for Self-Improving Mobile GUI Agents](https://arxiv.org/abs/2609.12394v3) | GUI agent / real-device continual pretraining and RL flywheel |
| 2026-09-15 | [Notes2Skills: From Lab Notebooks to Certainty-Aware Scientific Agent Skills](https://arxiv.org/abs/2606.11897v2) | scientific LLM agent system / certainty-preserving skill compilation and evidence-gated execution |
| 2026-09-15 | [ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents](https://arxiv.org/abs/2609.17523v1) | scientific agent / harness evolution and recursive reinforcement-learning post-training |
| 2026-09-15 | [LimiX-2: A Contextual Mechanism Network Towards General Structured-Data Intelligence](https://arxiv.org/abs/2609.17488v1) | tabular foundation model / contextual-mechanism pretraining |
| 2026-09-15 | [OpenGame: Open Agentic Coding for Games](https://arxiv.org/abs/2604.18394v2) | game-coding agentic LLM / continual pretraining, SFT and execution-grounded RL |
| 2026-09-14 | [Valley3: Scaling Omni Foundation Models for E-commerce](https://arxiv.org/abs/2605.01278v3) | multimodal / omni LLM |
| 2026-09-14 | [Reconstructing Is Not Acting: Action-Centric Latent Dynamics Modeling](https://arxiv.org/abs/2609.15189v1) | world-model representation / action-centric latent dynamics pretraining |
| 2026-09-14 | [Shared KV Caching for Replicated 27B Inference: Correctness Failures and Performance Boundaries](https://arxiv.org/abs/2609.15021v1) | LLM inference infrastructure / replicated shared KV caching |
| 2026-09-14 | [PhysBrain 1.5: From Vision-Language Models to Physical Foundation Models](https://arxiv.org/abs/2609.14973v1) | physical foundation model / autoregressive vision-language-action training |
| 2026-09-14 | [Discovery Foundation Models: Toward Open-Ended Discovery Intelligence](https://arxiv.org/abs/2609.15973v1) | scientific foundation-model systems / evidence-grounded discovery loops and capability formation |
| 2026-09-13 | [Bioinfoysis Technical Report](https://arxiv.org/abs/2609.03871v2) | bioinformatics LLM agents / persistent analysis harness |
| 2026-09-13 | [Enemray: Toward Capable Language Models for Hassaniya](https://arxiv.org/abs/2609.14829v1) | Hassaniya Arabic dialect LLM / layer-selective continual pretraining, update transfer and SFT with replay |
| 2026-09-12 | [Multimodal Duplex Interaction Agent](https://arxiv.org/abs/2609.08977v3) | omnimodal agent / real-time full-duplex interaction |
| 2026-09-12 | [North Small Translate: Advanced Cost-Effective Translation (Cohere CAT+)](https://arxiv.org/abs/2609.13916v1) | multilingual MoE translation LLM / difficulty sampling, SFT, DPO and online GSPO |
| 2026-09-11 | [StepAudio 3 Gen Technical Report](https://arxiv.org/abs/2609.12945v1) | audio foundation model / progressive autoregressive RVQ generation |
| 2026-09-11 | [StepAudio 3 Music Technical Report](https://arxiv.org/abs/2609.16034v1) | music foundation model / symbolic planning and diffusion generation |
| 2026-09-11 | [DiffSynth-Music: Audio-Conditioned KV-Cache Adapters for Controllable Music Generation](https://arxiv.org/abs/2609.12774v1) | music generation / audio-conditioned KV-cache adapter training |
| 2026-09-11 | [PetitGPT: Building and Evaluating a 124.6M-Parameter Language Model](https://github.com/yangqi0/petitgpt/blob/157ef969de38167dbf0dce04e9095344a4a4b177/docs/petitgpt-v1/TECHNICAL_REPORT.md) | compact language model / two-stage pretraining, SFT and weight interpolation |
| 2026-09-10 | [ECHELON: continuity for a model that cannot keep its context](https://github.com/echelon-project/echelon-research/blob/61e67ddae0123e94f2c9709f20175d71fa915498/THESIS.md) | agent memory / long-horizon model continuity |
| 2026-09-10 | [SIRF: A Spec-Internalized Risk Foundation Model for Industrial Content Risk Control](https://arxiv.org/abs/2609.11752v1) | industrial content risk LLM / policy-based continued pretraining and verdict-only SFT |
| 2026-09-10 | [VibeVoice-ASR-Streaming Technical Report](https://arxiv.org/abs/2609.02812v2) | audio / streaming LLM-based speaker-attributed ASR |
| 2026-09-10 | [Pelican-Sim 1.0: A General World Model Simulator for Embodied Intelligence](https://arxiv.org/abs/2609.12036v1) | embodied world model / sparse MoE pretraining and rollout distillation |
| 2026-09-10 | [Xiaomi-CocktailASR-1 Technical Report](https://arxiv.org/abs/2609.11274v1) | audio LLM / target-speaker ASR and rejection-aware supervised training |
| 2026-09-10 | [MOSAIC: Query-Aware Exploration Policy Adaptation for GraphRAG](https://arxiv.org/abs/2609.11065v1) | LLM inference system / query-adaptive GraphRAG exploration |
| 2026-09-10 | [KuaiRP Series Role-playing Models Technical Report](https://arxiv.org/abs/2609.11127v1) | role-playing LLM / SFT, RL and two-stage on-policy distillation |
| 2026-09-10 | [SenseNova-U1.5: Towards Native Unified Visual Intelligence](https://arxiv.org/abs/2609.11929v1) | native unified multimodal model / 4K generation pretraining, SFT, multi-expert RL and on-policy distillation |
| 2026-09-10 | [Introducing SWE-2: Pushing the Pareto Frontier](https://cognition.com/blog/swe-2) | agentic coding LLM / multi-effort RL and length-weighted reward baseline |
| 2026-09-09 | [Unlocking the Power of LLM Reasoning in Antibody Design with OpenDDE-Harness](https://github.com/aurekaresearch/OpenDDE-Harness/blob/e9ab45154fa314bba4ae455a1a9a4a1e2069ba37/docs/assets/OpenDDE_harness_tech_report.pdf) | scientific agent system / LLM-guided antibody design and structure-feedback infrastructure |
| 2026-09-09 | [Light REACT: Building Resilient Whole-Body Intelligence for Scalable Deployment](https://www.lightorigins.com/en/blog/light-react) | humanoid control / teacher RL, multi-teacher distillation and preference RL |
| 2026-09-09 | [A-JIT: Agentic Just-In-Time Software Construction](https://arxiv.org/abs/2609.10248v1) | agentic software system / self-evolving runtime |
| 2026-09-09 | [Data-Centric Post-Training for Financial Reasoning: Mining, Distillation, and Verifiable Learning](https://arxiv.org/abs/2609.10113v1) | finance LLM / retention-aware SFT and RL post-training |
| 2026-09-09 | [Qwen-Audio-3.0-ASR Technical Report](https://arxiv.org/abs/2609.07549v2) | audio / multilingual MoE LLM-based ASR |
| 2026-09-09 | [LightNav-0: Eliciting VLM Spatial Intelligence for Generalist Embodied Navigation](https://arxiv.org/abs/2608.30935v2) | embodied VLM / ER mid-training, SFT and online RL |
| 2026-09-09 | [An Open Recipe for IMO Gold: Training Nemotron for Olympiad Mathematics](https://arxiv.org/abs/2609.10712v1) | mathematical reasoning LLM / long-context SFT, RL and ensemble inference |
| 2026-09-09 | [NCP-ArchPreview Technical Report: Moving towards Latent Space Language Models through Next Concept Prediction](https://arxiv.org/abs/2609.10715v1) | latent-space LLM / joint next-token and next-concept pretraining |
| 2026-09-09 | [LLaDA-UI: Bringing Block-wise Diffusion to Vision-Language GUI Agents](https://arxiv.org/abs/2609.13287v1) | diffusion MoE GUI-agent VLM / multimodal alignment pretraining and GUI-agent SFT |
| 2026-09-09 | [LatamGPT 70B Technical Report](https://latamgpt.org/downloads/latamgpt-report.pdf) | Latin American multilingual 70B LLM / regional continual pretraining, instruction SFT and safety tuning |
| 2026-09-08 | [amad-vlm6: What Merging Two Arabic OCR Models Actually Fixes — and Breaks](https://huggingface.co/amad-iq/amad-vlm6-technical-report/blob/3f93e5027d01744cd9c773416f514795fc2f6f02/README.md) | Arabic OCR VLM / model merging and evaluation |
| 2026-09-08 | [Practical Evaluation of Qwen3.8-27B on an RTX 3060 12 GB](https://doi.org/10.5281/zenodo.22650802) | LLM inference / consumer-GPU long-context serving and Windows-WSL2 runtime analysis |
| 2026-09-08 | [Video-MOPD: Multi-Teacher On-Policy Distillation for Video Understanding](https://arxiv.org/abs/2609.09300v1) | video VLM / multi-teacher on-policy distillation and RL |
| 2026-09-08 | [Prior-free relative 6D pose estimation of multiple object instances](https://arxiv.org/abs/2609.08949v1) | visual foundation model / training-free 6D pose inference |
| 2026-09-08 | [AuK Technical Report: An Open-Source Foundational Model for Speech Generation and Editing](https://arxiv.org/abs/2609.08936v1) | audio foundation model / speech generation and editing |
| 2026-09-08 | [Miles v0.1: Production-Level Post-Training](https://arxiv.org/abs/2609.08368v1) | LLM post-training / frontier-scale RL infrastructure |
| 2026-09-08 | [Palmyra x6 Technical Report: An Agentic, Tool-Use Model Post-Trained via Anchored Supervised Fine-Tuning](https://arxiv.org/abs/2608.16620v3) | agentic LLM / anchored supervised fine-tuning |
| 2026-09-08 | [Multimodal-Multiresolution Foundation Model for Lunar Remote Sensing](https://arxiv.org/abs/2609.13283v1) | remote-sensing foundation model / multimodal lunar pretraining |
| 2026-09-07 | [CAGE Technical Report Series](https://github.com/google/cybernetic-agent-governance-engine/blob/3a9e5b3fbd1d4fb54aa00257200b19b6b50673a9/docs/technical-report/README.md) | multi-agent governance runtime / safety verification and deployment infrastructure |
| 2026-09-07 | [Climate-ModernBERT: Revisiting Corpus Composition for Domain-Adaptive Continued Pretraining](https://arxiv.org/abs/2609.07798v1) | climate language encoder / mixed-corpus continued pretraining and supervised benchmark adaptation |
| 2026-09-07 | [Online Draft Co-Training for Speculative Decoding in Large-Scale, Long-Context RL Post-Training](https://arxiv.org/abs/2609.07108v1) | LLM training/inference infrastructure / speculative decoding |
| 2026-09-07 | [CantoneseLLM v2: Reasoning in a Low-Resource Language](https://arxiv.org/abs/2609.06970v1) | Cantonese LLMs / 784M-token continued pretraining, chat-vector merging, SFT, DPO and RLVR |
| 2026-09-07 | [EXAONE Finance 1.0: An Attention-free Time Series Foundation Model for Financial Time Series](https://arxiv.org/abs/2609.04239v2) | financial time-series foundation model / attention-free pretraining |
| 2026-09-06 | [BinauralVAE: Spatial Audio Reconstruction For World Models](https://arxiv.org/abs/2609.06837v1) | audio world-model representation / binaural VAE training |
| 2026-09-05 | [ENGRAFT: adding facts to a mixture-of-experts language model by gradient descent on eight rows of its n-gram memory table](https://github.com/fulvian/engraft-ngram/blob/6c32ee87ad5ba652666e17895a3f1a5479ac3380/paper/engraft.pdf) | language-model editing / explicit n-gram memory and inference-engine integration |
| 2026-09-05 | [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055v1) | end-to-end driving model / VFM-consolidation perception pretraining, closed-loop PPO teacher and distillation |
| 2026-09-04 | [Agnes Harness (AGH): A Recoverable, Evidence-First Agent Runtime](https://github.com/AgnesAI-Labs/agnes-harness/blob/f02477e7644d510fbe5f216b7e1045d84891543b/agnes-harness-tech-report.pdf) | agent runtime / recoverable evidence-first model harness |
| 2026-09-04 | [Xiaomi-TabLDM: A Tabular Foundation Model Technical Report](https://arxiv.org/abs/2609.03880v2) | tabular foundation model / synthetic pretraining and test-time scaling |
| 2026-09-04 | [VisCAD: A Foundation Model Suite with Multimodal Industrial CAD Intelligence](https://arxiv.org/abs/2609.03811v2) | multimodal CAD foundation model / mid- and post-training |
| 2026-09-04 | [Improving Federated Graph Recommendation with Semantic Guidance](https://arxiv.org/abs/2606.15277v2) | recommendation / LLM |
| 2026-09-03 | [Agnes 2B: A Reproducible and Cost-Aware Two-Stage Pretraining Protocol on Consumer GPU Clusters](https://github.com/AgnesAI-Labs/Agnes-2B-Pretraining/blob/e4193561c901179e0611e3b6d09ae1dffad9b046/Agnes_2B_Pretraining_Technical_Paper.pdf) | language-model pretraining / consumer-GPU distributed training |
| 2026-09-03 | [A Production Architecture for a Cluster-Shared L3 KV-Cache Pool on PCIe GPU Infrastructure](https://github.com/AgnesAI-Labs/agnes-l3-kv-cache-pool/blob/1e2579f0dcce5aa78e12c18445ab93a781720e20/agnes-l3-kv-cache-report-new.pdf) | LLM inference infrastructure / cluster-shared KV-cache design |
| 2026-09-03 | [Mitra-v2 Technical Report](https://arxiv.org/abs/2609.04540v1) | tabular foundation model / synthetic pretraining |
| 2026-09-03 | [How Far Can Synthetic Data Take Thai OCR?](https://arxiv.org/abs/2609.03595v1) | OCR VLM / synthetic-data adaptation |
| 2026-09-03 | [Building and Evaluating Fixed-Voice Thai TTS from Synthetic Speech](https://arxiv.org/abs/2609.03502v1) | audio / teacher-generated synthetic TTS training |
| 2026-09-03 | [Puro-2B: Poor Lab's Qwen2-1.5B Trained on RTX 5090 within $5090](https://arxiv.org/abs/2608.27370v2) | small LLM / cost-efficient from-scratch pretraining |
| 2026-09-03 | [Alignment-Free Text-Audiobox for Voice Dubbing and Full-Duplex Dialogue Synthesis](https://arxiv.org/abs/2609.03992v1) | flow-matching speech generation DiT / 480k-hour speech pretraining and multi-task SFT for dubbing and dialogue |
| 2026-09-02 | [Sparse MoE Control on Qualcomm Hexagon HTP](https://github.com/gat45/htp-npu-runtime/blob/2709e15f6dbc7a6a43d7859bf722d2ef97a1a652/RAPPORT_CONTROLE_MOE_MARCO_HTP_20260902_EN.md) | LLM inference / mobile NPU sparse-MoE profiling |
| 2026-09-02 | [SPAR: Enhancing Industrial-Scale Generative POI Recommendation via Real-World Spatial Perception](https://arxiv.org/abs/2609.02062v1) | location recommendation LLM / urban knowledge continued pretraining and task-vector anchored SFT |
| 2026-09-02 | [Pailitao-MMSearch: Building Native E-Commerce Multimodal Search Foundation](https://arxiv.org/abs/2607.17499v2) | e-commerce multimodal search / continual pretraining |
| 2026-09-01 | [Character Transfer Across Three Model Families](https://www.getsimpledirect.com/research/papers/character-transfer-across-three-model-families) | LLM character alignment / cross-family SFT and DPO |
| 2026-09-01 | [Runtime Pass Is Not Correctness](https://www.getsimpledirect.com/research/papers/runtime-pass-is-not-correctness) | reasoning LLM / SFT-DPO efficiency post-training and verifier audit |
| 2026-09-01 | [Sixty Extra Tokens per Second](https://github.com/ucicelos/flashnext-hybrid/blob/e8bfdb53d32f2be8444b96e8b69add844acc2d26/README.md) | LLM inference infrastructure / hybrid APU-eGPU speculative decoding |
| 2026-09-01 | [Agnes Flash V2.5: Efficient Agentic Post-Training with Verified Environments, Asymmetric PPO, and On-Policy Multi-Teacher Distillation](https://github.com/AgnesAI-Labs/agnes-flash-post-training/blob/2038b7798f6f8a730aa6777ef5ab4db128553a81/Agnes_Flash_V2.5_Technical_Report.pdf) | agentic LLM / proposed SFT asymmetric PPO and on-policy distillation |
| 2026-09-01 | [Instella-MoE Technical Report](https://arxiv.org/abs/2609.00791v1) | open MoE LLM / full-stack pretraining and post-training |
| 2026-09-01 | [Our Journey to Building One of the Fastest Text-to-Image Models](https://huggingface.co/spaces/jasperai/t2i-technical-interactive-report) | text-to-image foundation model / from-scratch pretraining, targeted post-training and few-step distillation |
| 2026-08-31 | [DreamX-Creator: Democratizing Native Audio-Video Generation at 2K Resolution](https://arxiv.org/abs/2608.31106v1) | native audio-video generation / joint pretraining RL and one-step 2K distillation |
| 2026-08-31 | [A.X K2 Technical Report](https://arxiv.org/abs/2608.30181v1) | frontier LLM / MoE pretraining and hybrid-reasoning post-training |
| 2026-08-31 | [TuringLLM: Efficiently Scaling Foundation Models Toward Physical AI](https://arxiv.org/abs/2608.30567v1) | physical-AI LLM / MoE pretraining and long-context continuation |
| 2026-08-31 | [In-Cell Learning: Language Models That Update Their Own Weights in Sequence Without Changing the File They Ship](https://arxiv.org/abs/2608.20873v3) | LLM continual learning / quantization-cell weight updates |
| 2026-08-31 | [On the Design of Qwen3.8-Next Architecture: Evaluation, Efficiency, and Training Stability](https://arxiv.org/abs/2608.30320v1) | multimodal MoE LLM / architecture, pretraining efficiency and stability |
| 2026-08-31 | [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111v1) | autonomous-driving VLM / staged perception, planning and reinforcement training |
| 2026-08-30 | [Arkios: An Open Bilingual English-Nepali Language Model Trained From Scratch, with a Devanagari-Aware Tokenizer](https://arxiv.org/abs/2608.30092v1) | English-Nepali language model / 150B-token scratch pretraining and iterative instruction fine-tuning |
| 2026-08-29 | [Prefilling-dLLM: Predictive Prefilling for Long-Context Inference in Diffusion Language Models](https://arxiv.org/abs/2606.10537v2) | LLM inference / diffusion LM |
| 2026-08-27 | [Thomson: Continual Learning of Frontier Models for SovereignAI](https://arxiv.org/abs/2608.27147v1) | professional-domain frontier LLM / continual pretraining and agentic post-training |
| 2026-08-27 | [Magpie: Real-Time World Renderer for Interactive Games](https://arxiv.org/abs/2608.27168v1) | world model system / real-time generative game rendering |
| 2026-08-27 | [UI-Venus-2 Technical Report](https://arxiv.org/abs/2609.00028v1) | foundation GUI agent / multimodal mid-training, offline RL and on-policy distillation |
| 2026-08-27 | [Riemann-1.0: An Embodied World Action Model for Physical AI](https://arxiv.org/abs/2608.27033v1) | embodied world action model / progressive action-video pretraining and real-robot post-training |
| 2026-08-26 | [InternBootcamp: Boosting LLM Reasoning with Verifiable Task Scaling](https://arxiv.org/abs/2508.08636v4) | agentic LLM / verifiable task-environment SFT and RL |
| 2026-08-26 | [Cubit: Token Mixer with Kernel Ridge Regression](https://arxiv.org/abs/2605.06501v3) | token mixer / architecture |
| 2026-08-26 | [How Far Can Multilingual Text Embeddings Be Trained From Scratch? A Compute-Efficient Study of Arabic, English, and Urdu](https://www.menteeai.org/research) | multilingual text embedding / from-scratch MLM and contrastive distillation |
| 2026-08-26 | [One Policy, Many Embodiments: Unified Camera-Centric Action Geometry Pre-training for Heterogeneous Embodied Manipulation](https://arxiv.org/abs/2608.26058v1) | robotics / VLA pretraining and cross-embodiment action unification |
| 2026-08-26 | [EXAONE Tabular 1.0 : Technical Report](https://arxiv.org/abs/2608.25774v1) | tabular foundation model / synthetic-prior pretraining and in-context learning |
| 2026-08-26 | [OASIS: A Rubric-Based Multimodal Assessment Platform Using Large Language Models](https://arxiv.org/abs/2609.09180v1) | multimodal LLM system / rubric-based grading orchestration and audited deployment |
| 2026-08-25 | [On-Policy Self-Distillation in Diffusion Models](https://arxiv.org/abs/2608.24646v1) | image generation / diffusion reward alignment and on-policy self-distillation |
| 2026-08-25 | [RecGPT-Mobile-V2 Technical Report](https://arxiv.org/abs/2608.24295v1) | recommendation / on-device query-prediction model and RL distillation |
| 2026-08-25 | [WeMM-Embedding: WeChat Multi-Modal Embedding Technical Report](https://arxiv.org/abs/2608.24053v1) | multimodal embedding / alignment pretraining and relevance refinement |
| 2026-08-25 | [Seldon: Foundation, Made Tabular.](https://www.neuralk.ai/white-paper/seldon-foundation-made-tabular) | tabular foundation model / synthetic-prior pretraining and in-context prediction |
| 2026-08-25 | [EstLLM: Enhancing Estonian Capabilities in Multilingual LLMs via Continued Pretraining and Post-Training](https://arxiv.org/abs/2603.02041v2) | Estonian multilingual LLM / continued pretraining with replay, SFT, preference optimization and merging |
| 2026-08-25 | [Granite 4.2 LLMs: How They're Built](https://huggingface.co/blog/ibm-granite/granite-4-2) | agentic LLM family / SFT, staged asynchronous GRPO and RLHF |
| 2026-08-24 | [HelaBERT: Enhancing Sinhala Language Understanding with Dual Pooling Classification Head](https://arxiv.org/abs/2608.22922v1) | Sinhala encoder family / scratch masked pretraining and downstream classification fine-tuning |
| 2026-08-24 | [Macaron-V1: Towards Open Continual Learning with Self-Improvement and Mixture-of-LoRA](https://arxiv.org/abs/2608.09819v2) | agentic LLM / Mixture-of-LoRA continual post-training |
| 2026-08-24 | [FlatVPR: Plug-and-play Geo-linear Residual Adapter for Geometric Rectification of Foundation Model Feature Manifolds](https://arxiv.org/abs/2606.01734v2) | visual foundation model / VPR |
| 2026-08-24 | [Towards a Densing Law for User Representation Learning at Billion-Scale Capacity](https://arxiv.org/abs/2608.23392v1) | user representation / billion-scale tokenization scaling law |
| 2026-08-24 | [FinixDoc: Rethinking Financial Document Parsing Beyond Saturated Benchmarks](https://arxiv.org/abs/2608.22842v1) | financial document VLM / contrastive learning and multi-stage RL |
| 2026-08-24 | [Population-Scalable Multi-Agent World Modeling](https://arxiv.org/abs/2608.08600v3) | multi-agent world model / population-scalable training and rendering |
| 2026-08-24 | [Prime Agent: A Self-Improving RLM Harness](https://arxiv.org/abs/2608.23552v1) | agentic LLM / persistent RLM harness and test-time compute |
| 2026-08-23 | [SkillNet: Create, Evaluate, and Connect AI Skills](https://arxiv.org/abs/2603.04448v3) | agent skill infrastructure / benchmark / routing |
| 2026-08-23 | [MCP-Universe RL: A Framework for Training MCP Tool-Use Agents via Reinforcement Learning](https://arxiv.org/abs/2608.22167v1) | agentic LLM / MCP tool-use reinforcement-learning infrastructure |
| 2026-08-22 | [ZenGen: Social Mind for LLMs](https://github.com/ZenGen-AI/ZenGen/blob/b528af4f60c9a356ed2dad49f5e80a293a196bae/ZenGen_TechReport.pdf) | LLM social reasoning / staged SFT OPD and GRPO post-training |
| 2026-08-22 | [Sample-Efficient Post-Training for LEGO Spatial-Physics Reasoning](https://arxiv.org/abs/2606.07602v2) | LLM post-training / spatial reasoning |
| 2026-08-21 | [AudioWorldSim: Realistic Binaural Audio Datasets For World Models](https://arxiv.org/abs/2608.21075v1) | world-model training infrastructure / binaural audio simulation and dataset generation |
| 2026-08-20 | [PILOT Technical Report](https://arxiv.org/abs/2608.18637v2) | agentic recommendation / experiment optimization |
| 2026-08-19 | [UBio-MolFM: Enabling Biomolecular Dynamics at DFT Accuracy and $10^5$ Atoms with One Untuned Potential](https://arxiv.org/abs/2608.18623v1) | biomolecular foundation model / multi-stage quantum pretraining |
| 2026-08-19 | [SLAI T-Rex: Full-Parameter Post-training of the DeepSeek-V4 Family on Ascend SuperPOD](https://arxiv.org/abs/2607.20145v3) | LLM post-training / trillion-parameter MoE training systems on Ascend |
| 2026-08-18 | [Douyin Multimodal Embedding Model Technical Report](https://arxiv.org/abs/2608.02148v3) | multimodal embedding / contrastive pretraining |
| 2026-08-18 | [Marco-Voice Technical Report](https://arxiv.org/abs/2508.02038v6) | speech generation / voice cloning and controllable emotion training |
| 2026-08-17 | [Nesso2-0.4B-Agentic — Technical Report](https://github.com/mii-llm/zagreus-nesso-slm/blob/49e1b232ffde307e63370842d635e47b4f906452/nesso2/report.html) | bilingual agentic compact LLM / continued pretraining, context extension and SFT |
| 2026-08-17 | [An Empirical Study of Training Pixel-Space Text-to-Image Diffusion Models](https://arxiv.org/abs/2608.16887v1) | pixel-space text-to-image diffusion model / latent-space pretraining and pixel-space transition post-training |
| 2026-08-16 | [UI-Mate: Advancing Open-Weight Foundation GUI Agents with In-Context Demonstrations](https://arxiv.org/abs/2608.15930v1) | GUI agent / environment-grounded SFT and online RL |
| 2026-08-16 | [GigaBrain-0.7: Scaling Embodied Foundation Models to Emergent Capabilities with a Three-System Architecture](https://arxiv.org/abs/2608.15875v1) | embodied foundation model / VLA pretraining and offline-to-online RL |
| 2026-08-15 | [DanceOPD: On-Policy Generative Field Distillation](https://arxiv.org/abs/2606.27377v3) | image generation / distillation |
| 2026-08-15 | [MOSS-VL Technical Report](https://arxiv.org/abs/2608.15045v1) | multimodal VLM / pretraining and real-time interaction SFT |
| 2026-08-15 | [Teutonic-I 10B: Competition Parallel Decentralized Training](https://www.teutonic.ai/teutonic-i-10b.pdf) | LLM pretraining / decentralized competitive checkpoint training |
| 2026-08-15 | [SysEvolve: An AI-native, safe, autonomous adversarial attack-defense co-evolutionary system](https://arxiv.org/abs/2608.15012v1) | cybersecurity agents / adversarial attack-defense co-evolution |
| 2026-08-15 | [Dyna-2: A 1-Million-Hour Scaling Law for World-Action Models](https://www.dyna.co/dyna-2) | robotics world-action model / human-video pretraining and robot-only post-training |
| 2026-08-14 | [Teffic-Audio: Tell Fact from Fiction](https://arxiv.org/abs/2607.28351v2) | audio / speech deepfake detection |
| 2026-08-14 | [OlmoEarth v1.2: A more efficient family of OlmoEarth models](https://arxiv.org/abs/2605.20804v3) | Earth observation foundation model |
| 2026-08-14 | [MegaParts: Scaling Part-Aware 3D Object Generation to 300 Parts via Token-Efficient Autoregressive Modeling](https://arxiv.org/abs/2608.14783v1) | 3D generation / long-context autoregressive LLM |
| 2026-08-14 | [Never the Number: Structural Abstention for AI Systems Whose Answers Are Consumed as Fact](https://arxiv.org/abs/2608.13926v1) | LLM application system / deterministic query kernel and structural abstention |
| 2026-08-14 | [Intern-S2-Mobius: Foundation Model with Decoupled Knowledge and Reasoning](https://arxiv.org/abs/2608.14290v1) | sparse foundation LLM / shared FFN memory, from-scratch and continual pretraining, SFT and RL |
| 2026-08-14 | [MathForm: Scaling Mathematical Autoformalization with Knowledge Retrieval and Verification-Guided Refinement](https://arxiv.org/abs/2608.14221v1) | mathematical autoformalization LLM / verified Lean-data construction, SFT and DAPO reinforcement learning |
| 2026-08-13 | [Fine-Tuning Qwen3-27B for C-to-Rust Code Translation: A Three-Stage Curriculum of Pretraining, Debugging-Aware SFT, and Task-Specific SFT](https://arxiv.org/abs/2608.13681v1) | C-to-Rust code LLM / Rust continued pretraining, debugging SFT and translation SFT |
| 2026-08-13 | [DREAM Technical Report](https://arxiv.org/abs/2608.09408v3) | agentic recommendation / on-policy distillation and offline RL |
| 2026-08-13 | [TabH2O: A Unified Foundation Model for Tabular Prediction](https://arxiv.org/abs/2605.18383v2) | tabular foundation model |
| 2026-08-13 | [AlayaWorld: Interactive Long-Horizon World Modeling - Full Technical Report (v1.1)](https://arxiv.org/abs/2608.13492v1) | world model / conditioning and memory redesign |
| 2026-08-13 | [Transferring Character Post-Training to Mistral 7B](https://www.getsimpledirect.com/research/papers/prova-character-transfer) | LLM character alignment / Mistral 7B SFT and DPO |
| 2026-08-13 | [AutoDesign: Meta-Harness Optimization for Long-Horizon Agentic Design](https://arxiv.org/abs/2608.13560v1) | multimodal design agent / meta-harness optimization |
| 2026-08-13 | [Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing](https://arxiv.org/abs/2608.02711v3) | 3D multimodal foundation model / VLM alignment and unified generative pretraining |
| 2026-08-13 | [Intern-S2-Preview: Scientific Agentic Foundation Model](https://arxiv.org/abs/2608.13505v1) | scientific agentic multimodal foundation model / scientific pretraining, multi-task RL, agentic RL and on-policy distillation |
| 2026-08-12 | [Sona Technical Report](https://arxiv.org/abs/2608.11015v2) | generative recommendation / pretraining and online distillation |
| 2026-08-12 | [RLinf-VLA: A Unified and Efficient Framework for Reinforcement Learning of Vision-Language-Action Models](https://arxiv.org/abs/2510.06710v3) | robotics / VLA RL framework |
| 2026-08-12 | [Confucius4-TTS: Transcript-Free Cross-Lingual Zero-Shot TTS with a Learnable Speaker Encoder](https://arxiv.org/abs/2608.11650v1) | audio / multilingual zero-shot TTS |
| 2026-08-12 | [Luna-TTS Family Technical Report](https://arxiv.org/abs/2608.11593v1) | audio / diffusion TTS pretraining and RL |
| 2026-08-12 | [Meshy T2: Fast Native Mesh Generation with Flow Matching](https://arxiv.org/abs/2607.28675v3) | 3D generation / mesh VAE and flow-matching training |
| 2026-08-12 | [StellaVLA: In-Context Structured Demonstration for Generalizable Vision-Language-Action Models](https://arxiv.org/abs/2608.11671v1) | robotics / VLA structured-context post-training |
| 2026-08-12 | [G0.5: One Autoregressive Stream for Robot Reasoning and Action](https://arxiv.org/abs/2608.11739v1) | autoregressive VLA foundation policy / cross-embodiment robot-VQA pretraining, chain-of-thought actions and robot fine-tuning |
| 2026-08-12 | [Meet North Micro Vision: A 2.4B Native-Resolution Vision-Language Model](https://huggingface.co/blog/CohereLabs/meet-north-micro-vision-instruct) | compact native-resolution VLM / progressive multimodal pretraining, instruction tuning and preference optimization |
| 2026-08-12 | [LFM2.5-VL-3B: A Better and Faster Vision-Language Model for the Edge](https://www.liquid.ai/blog/lfm2-5-vl-3b) | edge vision-language model / expanded visual pretraining, teacher-distilled SFT and multi-reward RL |
| 2026-08-11 | [IndexTTS 2.5 Technical Report](https://arxiv.org/abs/2601.03888v5) | audio / speech model |
| 2026-08-11 | [MEGA: Self-Evolving Agent Optimization Infrastructure via Wisdom Graph](https://arxiv.org/abs/2608.10504v1) | agent optimization / self-evolving wisdom-graph infrastructure |
| 2026-08-11 | [Sekai2: From World Exploration to Interactive World Modeling](https://arxiv.org/abs/2608.09449v2) | world-model pretraining data / long-horizon video and camera-trajectory corpus |
| 2026-08-10 | [UI-MOPD: Multi-Platform On-Policy Distillation for Unified GUI Agents](https://arxiv.org/abs/2607.04425v2) | GUI agent / multi-platform on-policy distillation |
| 2026-08-10 | [dots.tts Technical Report](https://arxiv.org/abs/2606.07080v2) | audio / speech model |
| 2026-08-10 | [Motif 3: Technical Report](https://arxiv.org/abs/2608.09119v1) | frontier MoE LLM / pretraining and specialist-teacher post-training |
| 2026-08-10 | [Cracks in the Foundation: Seemingly Minor Architectural Choices Impact Long Context Extension](https://arxiv.org/abs/2608.10296v1) | LLM architecture / long-context extension |
| 2026-08-10 | [An Agentic Generative Large Language Model for Treatment Planning of Colorectal Cancer](https://arxiv.org/abs/2608.09142v1) | agentic oncology LLM / 282B-token clinical pretraining, model merging, two-stage post-training and agentic RL |
| 2026-08-09 | [Branch2Skill: Efficient Skill Evolution Through Reasoning Trees](https://arxiv.org/abs/2608.08677v1) | agent skill evolution / reasoning-tree supervision |
| 2026-08-08 | [AraSSM: A bidirectional state-space encoder for Arabic masked language modeling](https://arxiv.org/abs/2608.08256v1) | Arabic state-space encoder / masked language pretraining and supervised NLU adaptation |
| 2026-08-08 | [Search over the Visual World: Persistent Visual Memory, Layered Indexes, and Source-Grounded Evidence](https://arxiv.org/abs/2608.08075v1) | visual-agent infrastructure / persistent memory and grounded retrieval |
| 2026-08-07 | [Kimi K3: Open Frontier Intelligence](https://arxiv.org/abs/2607.24653v2) | frontier multimodal LLM / pretraining and agentic RL |
| 2026-08-07 | [Kimi K2.5: Visual Agentic Intelligence](https://arxiv.org/abs/2602.02276v2) | visual agentic intelligence |
| 2026-08-07 | [BigBang: Pursuing Open-Ended Intelligence through Self-Evolving Synthesis of Verifiable Frontier Tasks](https://endlessfrontier.tech/assets/paper.pdf) | agentic LLM / self-evolving synthetic-data post-training |
| 2026-08-07 | [CubicQuant: Parametric Non-Uniform Codebooks for High-Throughput LLM Inference with 1-8-Bit Weights](https://arxiv.org/abs/2608.06763v1) | LLM inference / 1-8-bit post-training weight quantization |
| 2026-08-06 | [MetaboLLM: a metabolomics-specialized large language model for biochemical knowledge integration and predictive metabolite graph construction](https://arxiv.org/abs/2608.06253v1) | metabolomics LLM family / biochemical text continued pretraining and supervised knowledge tasks |
| 2026-08-06 | [Controllable Clothing: Precise Labels and Generation for Virtual Try-On with Latent Diffusion Models](https://arxiv.org/abs/2608.05834v1) | image-generation foundation-model adaptation / controllable virtual try-on |
| 2026-08-06 | [SciQNet: Two-Stage Multimodal Adaptation for Scientific Image Quality Assessment](https://arxiv.org/abs/2608.05691v1) | scientific document VLM / domain-adaptive pretraining and image quality instruction tuning |
| 2026-08-05 | [OctoLong: Mid-Training On Cross-Repository Code Contexts Enhances Long-Context Modeling](https://arxiv.org/abs/2608.05141v1) | long-context code LLM family / cross-repository mid-training and matched instruction tuning |
| 2026-08-05 | [GrandCode: Achieving Grandmaster Level in Competitive Programming via Agentic Reinforcement Learning](https://arxiv.org/abs/2604.02721v3) | competitive programming agentic RL |
| 2026-08-05 | [K-EXAONE 2.0 Technical Report](https://arxiv.org/abs/2608.04505v1) | multilingual MoE LLM / upcycled pretraining and agentic post-training |
| 2026-08-05 | [LLM-Assisted Detection and Repair of Hardware Security Vulnerabilities in Verilog Designs](https://arxiv.org/abs/2608.04907v1) | LLM security-agent system / Verilog vulnerability analysis and simulation-guided repair |
| 2026-08-04 | [TAOT: Topology-Aware Optimal Transport for Dynamic Expert Replica Placement in MoE Training](https://arxiv.org/abs/2608.03676v1) | MoE training infrastructure / topology-aware expert replication |
| 2026-08-04 | [SwanTale: Unified Multi-Speaker Speech and Audio Generation for Instruct and Zero-Shot Tasks](https://arxiv.org/abs/2608.02023v2) | audio generation / curriculum and GRPO post-training |
| 2026-08-04 | [Opt.Gear Technical Report](https://arxiv.org/abs/2608.01034v2) | edge LLM / pretraining and supervised fine-tuning |
| 2026-08-04 | [LocAnyMed: Vision-Language Grounding for Multimodal Medical Images](https://arxiv.org/abs/2608.03322v1) | medical VLM / full-parameter SFT and rationale training |
| 2026-08-04 | [TerraZero: Procedural Driving Simulation for Zero-Demonstration Self-Play at Scale](https://arxiv.org/abs/2607.13028v2) | autonomous driving / self-play RL |
| 2026-08-04 | [Metis: Memory Foundation Model](https://arxiv.org/abs/2607.26760v2) | memory foundation model / native agent memory mid-training |
| 2026-08-04 | [Shieldstral](https://arxiv.org/abs/2607.25857v2) | multimodal safety classifier / policy-adaptive post-training |
| 2026-08-04 | [Dr. AGENTONOMICS: A Didactic Experiment of AGENTONOMICS](https://arxiv.org/abs/2608.03524v1) | LLM tutor system / retrieval-grounded teaching and role-orchestrated agent architecture |
| 2026-08-04 | [LLaDA MoE v2: Scaling Mixture-of-Experts Diffusion Language Models](https://arxiv.org/abs/2608.03457v1) | MoE diffusion language model / scaling-law-guided 23.5T-token pretraining and SFT |
| 2026-08-04 | [Rivet-1B: A From-Scratch 1.09B Reasoning Model](https://huggingface.co/josh-a/rivet-1b-pt/blob/82355f10be9bd91316bf714bf6978d0a079fe1dc/TECHNICAL_REPORT.md) | small reasoning LM / from-scratch pretraining on consumer GPUs, context extension and distilled SFT |
| 2026-08-04 | [LongCat Sparse Attention: Taming the Lightning via Streaming-aware Hierarchical Cross-Layer Indexing](https://arxiv.org/abs/2608.01662v2) | sparse-attention MoE LLM / attention conversion, cross-layer distillation, 1M context extension and SFT |
| 2026-08-04 | [LFM2.5-2.6B: Deploy Agents Everywhere](https://www.liquid.ai/blog/lfm2-5-2-6b) | compact agentic LLM / 34T-token pretraining, 128K context extension, two-stage SFT, distillation and RL |
| 2026-08-03 | [Weak-to-Strong On-Policy Distillation](https://arxiv.org/abs/2607.26246v2) | LLM post-training / on-policy distillation |
| 2026-08-03 | [WanSong v1.0 Technical Report](https://arxiv.org/abs/2607.14749v4) | audio / music generation |
| 2026-08-03 | [Antares: Foundation Models for Agentic Vulnerability Localization](https://arxiv.org/abs/2608.02407v1) | cybersecurity LLM / agentic code localization |
| 2026-08-03 | [Qwen-CUA: Native Computer Use for (almost) Everything](https://arxiv.org/abs/2608.02352v1) | computer-use agent / SFT and verifiable RL |
| 2026-08-03 | [Cross-Domain Hybrid OPD for Generalizable Search Agents](https://arxiv.org/abs/2608.02101v1) | search agent / RL and on-policy distillation |
| 2026-08-03 | [Domain-Adaptive ASR for Telephony AI Agents: Fine-tuning Canary Flash Models for Enterprise Contact Center Applications](https://arxiv.org/abs/2608.24916v1) | audio / telephony-domain ASR fine-tuning |
| 2026-08-03 | [Mastering PokeGym: Graph-Guided Multimodal Evolution at Test Time](https://arxiv.org/abs/2604.08340v2) | vision-language agent / test-time multimodal configuration evolution |
| 2026-08-02 | [AI Sandbox: Technical Report](https://arxiv.org/abs/2608.02679v1) | LLM experimentation infrastructure / governed multi-tenant model access and deployment |
| 2026-08-01 | [Deep Research Pretraining via Predictive Navigation](https://arxiv.org/abs/2608.00432v1) | deep research LLMs / predictive navigation continued pretraining and trajectory SFT |
| 2026-07-31 | [DiffusionGemma Technical Report](https://arxiv.org/abs/2608.00146v1) | diffusion LLM / SFT, RL and sampler distillation |
| 2026-07-31 | [RynnBrain 1.1: Towards More Capable and Generalizable Embodied Foundation Model](https://arxiv.org/abs/2607.17977v2) | embodied foundation model / multimodal pretraining and VLA post-training |
| 2026-07-31 | [openPangu-2.0 Technical Report](https://huggingface.co/openpangu/openPangu-2.0-Pro/blob/main/openPangu-2.0%20Tech%20Report.pdf) | frontier MoE LLM / pretraining long-context extension and OPD post-training |
| 2026-07-31 | [Robostral Navigate](https://arxiv.org/abs/2607.20785v3) | robotics / vision-language navigation SFT and RL |
| 2026-07-31 | [AutoFyn Technical Report: Non-Parametric Expert Iteration for Long-Horizon Agents](https://arxiv.org/abs/2609.05446v1) | agent harness / persistent-state non-parametric expert iteration |
| 2026-07-31 | [DenseOn with the LateOn: Fully Open Dense and Late-Interaction Models for Multilingual, Long-Context, and Code Search](https://arxiv.org/abs/2607.27178v2) | open dense and late-interaction retrieval models / contrastive pretraining, hard-negative SFT and translate-train |
| 2026-07-30 | [LLM-Based Generative Retrieval for Snapchat Content Recommendation](https://arxiv.org/abs/2607.28895v1) | generative recommendation LLM / semantic-ID embedding pretraining and incremental SFT |
| 2026-07-30 | [Qwen-Audio-3.0-Gen-Preview Technical Report](https://arxiv.org/abs/2607.27011v2) | audio / unified audio generation |
| 2026-07-30 | [The MiniMax-M2 Series: Mini Activations Unleashing Max Real-World Intelligence](https://arxiv.org/abs/2605.26494v2) | agentic LLM / MoE |
| 2026-07-30 | [Qwen-UI-Agent Technical Report: Toward Next-Generation Real-World Centric Foundation GUI Agents](https://arxiv.org/abs/2607.28227v1) | GUI agent / SFT and online RL |
| 2026-07-30 | [Echoverse: Deep, Evolving Environments for Training Computer-Use Agents at Scale](https://arxiv.org/abs/2607.28074v1) | computer-use agent / SFT and RL environments |
| 2026-07-30 | [Frontis-MA1: Training an AI4AI Model towards Recursive Self-Improvement in Machine Learning Engineering](https://arxiv.org/abs/2607.28568v1) | agentic LLM / execution-grounded SFT and RL |
| 2026-07-29 | [MedLLM: An Open Medical Language Model at the Sub-Billion Scale](https://arxiv.org/abs/2607.27490v1) | compact medical LLM / general pretraining, MedFineWeb continuation, supervised tuning and DPO |
| 2026-07-29 | [Voice Memory for Agentic Speech Recognition](https://arxiv.org/abs/2607.26410v1) | agentic ASR / inference-time memory |
| 2026-07-29 | [Pangram 4 Technical Report](https://arxiv.org/abs/2607.27183v1) | LLM safety / AI-generated-text detection |
| 2026-07-29 | [AngelSpec: Towards Real-World High Performance Inference with Speculative Decoding](https://arxiv.org/abs/2607.25852v2) | LLM inference / speculative-drafter training |
| 2026-07-28 | [SeFi-Image: A Text-to-Image Foundation Model with Semantic-First Diffusion](https://arxiv.org/abs/2606.22568v5) | image foundation model / semantic-first pretraining, SFT, RL and few-step distillation |
| 2026-07-28 | [더 작고 강해진 Kanana SLM 개발](https://tech.kakao.com/posts/826) | compact bilingual LLM family / scratch pretraining, cascaded pruning-distillation, SFT and RL |
| 2026-07-27 | [Reasoning to Regulate: Chain-of-Thought for Traffic Rule Understanding](https://arxiv.org/abs/2607.24199v1) | autonomous-driving VLM / SFT and RL |
| 2026-07-27 | [Sol-Attn: Accelerating Video Generation Inference via On-the-Fly Attention Sparsification](https://arxiv.org/abs/2607.24027v1) | video generation / sparse-attention inference |
| 2026-07-27 | [Nanbeige4.2-3B: Unlocking Agentic Capabilities in a Compact Model](https://arxiv.org/abs/2607.22083v2) | small agentic LLM / from-scratch pretraining and multi-stage RL |
| 2026-07-27 | [Mage-VL: An Efficient Codec-Native Streaming Multimodal Foundation Model](https://arxiv.org/abs/2607.24904v1) | streaming VLM / codec-native visual pretraining and five-stage supervised curriculum |
| 2026-07-27 | [OxygenREC-v2: Internalizing Discrimination into Generative Recommendation](https://arxiv.org/abs/2607.24255v1) | generative recommendation MoE / behavior-conditioned pretraining and self-distillation policy optimization |
| 2026-07-26 | [VIPER: Visual In-Context Physics Reasoning for Physically Plausible Video Generation](https://arxiv.org/abs/2607.23472v1) | video generation / physical behavior transfer |
| 2026-07-26 | [$N_0$-VTLA: Scaling Vision-Tactile-Language-Action Model with Latent Tactile Tokens](https://arxiv.org/abs/2607.23782v1) | tactile VLA / visuo-tactile pretraining and offline RL |
| 2026-07-26 | [$N_0$-TWAM: Scaling Tactile-Native World-Action Model for Contact-Rich Manipulation](https://arxiv.org/abs/2607.23783v1) | tactile world-action model / visuo-tactile pretraining |
| 2026-07-26 | [Janus: Architecture of a Persistent AI Individual](https://www.standingwave.io/articles/janus-technical-report) | persistent multimodal agent system / context assembly, memory, bounded affect and verification runtime |
| 2026-07-25 | [Athena-Brain Technical Report: An Efficient Robot Brain for General Intelligence and Embodied Interaction](https://arxiv.org/abs/2607.18985v2) | embodied LLM / post-training |
| 2026-07-25 | [VibeVoice-ASR-BitNet Technical Report](https://arxiv.org/abs/2607.21075v2) | audio / quantized edge ASR |
| 2026-07-25 | [N0-Foundation: Towards the Age of Tactile Intelligence](https://research.neoteai.com/n0-foundation/) | tactile foundation system / representation pretraining and embodied evaluation |
| 2026-07-24 | [DataFlow-Harness: A Grounded Code-Agent Platform for Constructing Editable LLM Data Pipelines](https://arxiv.org/abs/2607.16617v2) | code agent / data pipeline platform |
| 2026-07-24 | [RecGPT-V3 Technical Report](https://arxiv.org/abs/2607.15591v2) | recommendation / LLM foundation model |
| 2026-07-24 | [Gemma 4 Technical Report](https://arxiv.org/abs/2607.02770v2) | multimodal LLM / MoE |
| 2026-07-24 | [AI4AI at Scale: A Full-Pipeline System for Enhancing LLM Agentic Capabilities](https://xyz-lab.ai/blogs/ai4ai-at-scale/assets/bounded-exploration-ai4ai-system-optimization.pdf) | agentic LLM / full-pipeline post-training |
| 2026-07-24 | [Solar Open 2 Technical Report](https://arxiv.org/abs/2607.20062v2) | agentic LLM / pretraining and on-policy distillation |
| 2026-07-23 | [DatedGPT: Preventing Lookahead Bias in Large Language Models with Time-Aware Pretraining](https://arxiv.org/abs/2603.11838v2) | time-aware financial LLM family / from-scratch annual-cutoff pretraining and leakage-free instruction tuning |
| 2026-07-23 | [Oxygen-TryOn: Fashion-Native Foundation Model for Any-item Virtual Try-On](https://arxiv.org/abs/2607.21694v1) | virtual try-on image generation model / data engine, continued pretraining, SFT and hybrid-reward RL |
| 2026-07-22 | [A Sovereign, Open-Source Foundation Model for German and English](https://arxiv.org/abs/2607.09424v3) | multilingual LLM / pretraining |
| 2026-07-22 | [FreyaTTS: A Compact Tokenizer-Free Flow-Matching Transformer for Turkish-First Speech Synthesis](https://arxiv.org/abs/2607.09530v2) | audio / speech model |
| 2026-07-22 | [Mage-Flow: An Efficient Native-Resolution Foundation Model for Image Generation and Editing](https://arxiv.org/abs/2607.19064v2) | image generation and editing / native-resolution pretraining, Diffusion-NFT and few-step distillation |
| 2026-07-22 | [Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories](https://arxiv.org/abs/2607.15330v2) | mobile manipulation VLA / 100K-hour UMI trajectory pretraining and embodiment-alignment post-training |
| 2026-07-21 | [WorldScape Policy 2.0: Empowering Steerable World Action Modeling with Reasoning-Augmented Memory](https://arxiv.org/abs/2607.18840v1) | world-action model / event-grounded pretraining, memory-based planning and robot post-training |
| 2026-07-21 | [AgentJet: A Distributed Swarm Training Framework for Agentic Reinforcement Learning](https://arxiv.org/abs/2606.04484v2) | agent RL framework |
| 2026-07-21 | [LinguistAgent Technical Report: A Reflective Multi-Model Platform for Automated Linguistic Annotation](https://arxiv.org/abs/2602.05493v2) | LLM agent platform / linguistic annotation |
| 2026-07-21 | [Mi-Memory: A Lifecycle Memory Framework for Personal AI](https://arxiv.org/abs/2607.18975v1) | agent memory / personal AI |
| 2026-07-21 | [Generative World Renderer at the Speed of Play](https://arxiv.org/abs/2607.18703v1) | world model / real-time rendering |
| 2026-07-21 | [HOMIE: Human-object Centric Video Personalization via Multimodal Intelligent Enhancement](https://arxiv.org/abs/2607.18217v2) | video generation / subject personalization |
| 2026-07-20 | [StepX-Edge: An On-Device UI Vision-Language Model via Architecture-Training-Deployment Co-Design](https://arxiv.org/abs/2607.22708v1) | on-device UI VLM / alignment and multitask pretraining, staged SFT and RL |
| 2026-07-20 | [Hy-Embodied-0.5-VLA: From Vision-Language-Action Models to a Real-World Robot Learning Stack](https://arxiv.org/abs/2606.14409v2) | robotics / VLA |
| 2026-07-20 | [FlashMemory-DeepSeek-V4: Lightning Index Ultra-Long Context via Lookahead Sparse Attention](https://arxiv.org/abs/2606.09079v3) | long-context / sparse attention |
| 2026-07-20 | [Surprise Forcing: What to Remember, When to Skip in Long Video Generation](https://arxiv.org/abs/2607.18436v1) | video generation / inference optimization |
| 2026-07-20 | [AlayaWorld: Interactive Long-Horizon World Modeling -- Full Technical Report](https://arxiv.org/abs/2607.18367v1) | world model / video generation |
| 2026-07-20 | [PGN: Design and Implementation of a Vision-Language Navigation System Based on Pangu Multimodal Foundation Model](https://arxiv.org/abs/2607.17806v1) | vision-language navigation / multimodal adaptation |
| 2026-07-20 | [Octopus v3: Technical Report for On-device Sub-billion Multimodal AI Agent](https://arxiv.org/abs/2404.11459v3) | on-device multimodal agent |
| 2026-07-20 | [Loop the Loopies!](https://arxiv.org/abs/2607.16051v2) | looped-transformer MoE LLM / compute-matched pretraining and reasoning post-training |
| 2026-07-19 | [TimeLens2: Generalist Video Temporal Grounding with Multimodal LLMs](https://arxiv.org/abs/2607.17423v1) | video MLLM / temporal grounding |
| 2026-07-18 | [Boogu-Image-0.1: Boosting Open Agentic Multimodal Generation via Understanding under a Minimal Budget](https://arxiv.org/abs/2607.13125v2) | unified multimodal / image generation and editing |
| 2026-07-17 | [Orca: The World is in Your Mind](https://arxiv.org/abs/2606.30534v3) | world model / video generation |
| 2026-07-17 | [RhinoVLA Technical Report](https://arxiv.org/abs/2606.07383v4) | robotics / VLA |
| 2026-07-17 | [MOSS Transcribe Diarize Technical Report](https://arxiv.org/abs/2601.01554v7) | audio / speech model |
| 2026-07-17 | [Audio-Visual Flamingo: Open Audio-Visual Intelligence for Long and Complex Videos](https://arxiv.org/abs/2607.16107v1) | audio-visual LLM / long-context SFT and RL |
| 2026-07-16 | [HyMobileAgent: Data-Environment Co-Scaling for Efficient GUI Agents](https://arxiv.org/abs/2607.14548v1) | GUI agent VLM / trajectory and general-corpus mid-training, supervised alignment and RL |
| 2026-07-16 | [xHC: Expanded Hyper-Connections](https://arxiv.org/abs/2607.14530v1) | LLM pretraining architecture / residual scaling |
| 2026-07-16 | [Native Video-Action Pretraining for Generalizable Robot Control](https://arxiv.org/abs/2607.08639v2) | embodied video-action foundation model / robot control |
| 2026-07-16 | [In-Place Tokenizer Expansion for Pre-trained LLMs](https://arxiv.org/abs/2607.15232v1) | LLM tokenizer adaptation / continued pretraining |
| 2026-07-16 | [ISABEL: A Method for Training Competitive Sub-150M Language Models from Scratch](https://ideoa.co.uk/isabel-method.html) | compact language model / from-scratch pretraining and benchmark-clean fine-tuning |
| 2026-07-15 | [Infinity-Parser2 Technical Report](https://arxiv.org/abs/2607.07836v3) | OCR / document understanding |
| 2026-07-15 | [RxBrain: Embodied Cognition Foundation Model with Joint Language-Visual Reasoning and Imagination](https://arxiv.org/abs/2607.14187v1) | embodied foundation model / multimodal planning |
| 2026-07-15 | [OvisOCR2 Technical Report](https://arxiv.org/abs/2607.13639v1) | OCR / document understanding |
| 2026-07-15 | [Do Agent Optimizers Compound? A Continual-Learning Evaluation on Terminal-Bench 2.0](https://arxiv.org/abs/2607.14004v1) | agent optimization / continual learning |
| 2026-07-14 | [Oracle Agent Memory as an Enterprise Memory Substrate for Long-Horizon AI Agents](https://arxiv.org/abs/2607.13157v1) | agent memory / database infrastructure |
| 2026-07-14 | [Full-Pipeline Inference Optimization for MiMo-V2.5 Series: Pushing Hybrid SWA Efficiency to the Limit](https://arxiv.org/abs/2607.13095v1) | LLM inference optimization |
| 2026-07-14 | [Hy-Embodied-VLM-1.0: Efficient Physical-World Agents](https://arxiv.org/abs/2607.12894v1) | embodied foundation model / VLM |
| 2026-07-14 | [The GEST-Engine: From Event Graphs to Synthetic Video. A Full Technical Report](https://arxiv.org/abs/2607.12231v1) | synthetic data / world-model infrastructure |
| 2026-07-14 | [Z-Reward: Beyond Scalar Rewards by Internalizing Reasoning into Score Distributions](https://arxiv.org/abs/2606.09076v3) | image generation / reward modeling |
| 2026-07-13 | [Qwen-Audio-VAE Technical Report](https://arxiv.org/abs/2607.11738v1) | audio / audio tokenizer |
| 2026-07-13 | [Prompt Generation Technical Report](https://arxiv.org/abs/2607.11326v1) | generative retrieval / training-serving infrastructure |
| 2026-07-13 | [Scaling the Horizon, Not the Parameters: Reaching Trillion-Parameter Performance with a 35B Agent](https://arxiv.org/abs/2606.30616v2) | agentic LLM / SFT and on-policy distillation |
| 2026-07-13 | [Xiaomi-Robotics-U0: Unified Embodied Synthesis with World Foundation Model](https://arxiv.org/abs/2607.11643v1) | embodied world model / multimodal generation |
| 2026-07-13 | [Youtu-Parsing: Perception, Structuring and Recognition via High-Parallelism Decoding](https://arxiv.org/abs/2601.20430v2) | document VLM / staged training and parallel decoding |
| 2026-07-11 | [GigaChat Audio: Time-aware Large Audio Language Model](https://arxiv.org/abs/2607.10387v1) | time-aware audio MoE LLM / multilingual audio encoder pretraining and timestamp-aware audio SFT |
| 2026-07-11 | [GigaAM Multilingual: Foundation Model for Underrepresented Languages](https://arxiv.org/abs/2607.10371v1) | multilingual ASR foundation model / masked acoustic pretraining and five-language CTC fine-tuning |
| 2026-07-11 | [Embodied-R1.5: Evolving Physical Intelligence via Embodied Foundation Models](https://arxiv.org/abs/2606.11324v2) | embodied foundation model / VLA |
| 2026-07-10 | [Mach-Mind-4-Flash Technical Report](https://arxiv.org/abs/2607.09375v1) | agentic LLM / post-training |
| 2026-07-10 | [Audar-ASR-V1: A Multilingual, Arabic-First Generative Speech Recognition Foundation Model](https://github.com/AudarAI/Audar-ASR-V1/blob/43b5d17461cd47752fe04a5b53c5e2c0adb3c030/report/Audar-ASR-V1-Technical-Report.pdf) | multilingual ASR foundation model / curriculum adaptation and preference alignment |
| 2026-07-10 | [Audar-TTS-V1: A Multilingual, Arabic-First Expressive Speech Synthesis Foundation Model](https://github.com/AudarAI/Audar-TTS-V1/blob/bfbb47c4448d9fd771388b30b4c67a8f4d062aa1/report/Audar-TTS-V1-Technical-Report.pdf) | multilingual TTS foundation model / pretraining and preference alignment |
| 2026-07-10 | [Large Behavior Model: A Promptable Digital Twin of the Retail Customer](https://arxiv.org/abs/2607.06993v2) | retail customer behavior LLM / continued pretraining on verbalized transactions, decision SFT and RLVR |
| 2026-07-09 | [Behavior Foundations for Quadruped Robots: ABot-C0 Technical Report](https://arxiv.org/abs/2607.07370v2) | robotics / behavior foundation model |
| 2026-07-09 | [DeepTutor: Towards Agentic Personalized Tutoring](https://arxiv.org/abs/2604.26962v3) | personalized tutoring agent |
| 2026-07-09 | [DM0.5: Designed for the Open World, Where Generalization Emerges.](https://www.dexmal.com/blog/dm0.5) | embodied foundation model / open-world VLA pretraining and cross-embodiment adaptation |
| 2026-07-08 | [DiaLLM: An Investigation into the Robustness-Generation Gap in English Dialect Adaptation](https://arxiv.org/abs/2607.07669v1) | English dialect adaptation / continual pretraining, instruction SFT and preference alignment |
| 2026-07-08 | [Infinite Worlds with Versatile Interactions](https://arxiv.org/abs/2607.07534v1) | interactive world model / causal pretraining and distillation |
| 2026-07-08 | [Scaling Mixture-of-Experts Video Pretraining for Embodied Intelligence](https://arxiv.org/abs/2607.07675v1) | embodied video foundation model / MoE pretraining |
| 2026-07-08 | [SWE-1.7: Frontier Intelligence at a Fraction of the Cost](https://cognition.com/blog/swe-1-7) | agentic coding LLM / stable asynchronous RL and context self-compaction |
| 2026-07-07 | [The Power of Backdoor Absorption in Community Training](https://arxiv.org/abs/2607.06643v1) | large-model training / security |
| 2026-07-07 | [Harrison.Rad 1.5 Technical Report: A radiology foundation model that can draft reports from images, priors and clinical context](https://arxiv.org/abs/2607.05880v1) | medical multimodal foundation model |
| 2026-07-07 | [Nemotron-Labs-Diffusion: A Tri-Mode Language Model Unifying Autoregressive, Diffusion, and Self-Speculation Decoding](https://arxiv.org/abs/2607.05722v1) | diffusion language model / pretraining and post-training |
| 2026-07-07 | [From Foundation to Application: Improving VLA Models in Practice](https://arxiv.org/abs/2607.06403v1) | robotics / VLA foundation model |
| 2026-07-07 | [Jais 2: A Family of Arabic-Centric Open Large Language Models](https://arxiv.org/abs/2608.13580v1) | Arabic-centric LLM / pretraining and preference alignment |
| 2026-07-07 | [Multiplayer Interactive World Models with Representation Autoencoders](https://arxiv.org/abs/2607.05352v2) | world model / game simulation |
| 2026-07-07 | [Design and Operation of a Federated GPU Cluster for Digital Humanities within DHinfra.at](https://arxiv.org/abs/2609.10552v1) | LLM inference infrastructure / federated GPU cluster and two-tier serving |
| 2026-07-07 | [Vision as Unified Multimodal Generation](https://arxiv.org/abs/2607.06560v1) | multimodal foundation-model post-training / unified generalist vision instruction tuning |
| 2026-07-06 | [aiAuthZ: Off-Host, Identity-Bound Authorization for AI Agents](https://arxiv.org/abs/2607.05518v1) | agent authorization / security |
| 2026-07-06 | [KAT-Coder-V2.5 Technical Report](https://arxiv.org/abs/2607.05471v1) | coding agent / post-training |
| 2026-07-06 | [Vision Pretraining for Dense Spatial Perception](https://arxiv.org/abs/2607.05247v1) | visual foundation model / dense perception |
| 2026-07-06 | [ABot-M0.5: Unified Mobility-and-Manipulation World Action Model](https://arxiv.org/abs/2607.00678v2) | world-action model / robotics |
| 2026-07-06 | [MRMS: A Multi-Resolution Memory Substrate for Long-Lived AI Agents](https://arxiv.org/abs/2607.04617v1) | agent memory |
| 2026-07-05 | [ResearchStudio-Idea: An Evidence-Grounded Research-Ideation Skill Suite from ML Conference Outcomes](https://arxiv.org/abs/2607.04439v1) | research agent / ideation |
| 2026-07-05 | [Kwai Summary Attention Technical Report](https://arxiv.org/abs/2604.24432v2) | long-context attention / KV-cache compression |
| 2026-07-05 | [HNSW with Accuracy Guarantees Using Graph Spanners](https://arxiv.org/abs/2607.02338v2) | retrieval / vector search infrastructure |
| 2026-07-04 | [SkillFab: An Agent-Native Skill Production Platform](https://arxiv.org/abs/2607.03780v1) | agent skill platform |
| 2026-07-04 | [Folding, Reasoning, and Scaling with Open-source Drug Discovery Engine](https://arxiv.org/abs/2607.03787v1) | biomolecular foundation model / all-atom co-folding and drug discovery |
| 2026-07-04 | [GEPARD - Generative, Prosody-aware, Autoregressive text-to-speech model for Realtime Dialogue](https://arxiv.org/abs/2609.04222v1) | audio language model / streaming TTS pretraining, DPO distillation and vLLM serving |
| 2026-07-03 | [AGL-1: The Enterprise AI Governance Layer as a Control Plane for Trusted Enterprise Intelligence](https://arxiv.org/abs/2607.03516v1) | enterprise AI governance / agent systems |
| 2026-07-03 | [CAGE-1: Control, Assurance, and Governance Evaluation for Enterprise Agentic AI](https://arxiv.org/abs/2607.03510v1) | agent governance / evaluation |
| 2026-07-03 | [Kairos: A Regret-Aware Native World-Action Model Stack for Physical AI](https://arxiv.org/abs/2606.16533v3) | physical AI / world-action model |
| 2026-07-03 | [Learning on the Manifold: Unlocking Standard Diffusion Transformers with Representation Encoders](https://arxiv.org/abs/2602.10099v2) | diffusion transformer |
| 2026-07-03 | [VideoSearcher: Empowering Video Deep Research with Multi-Tool Agentic Reasoning via Reinforcement Learning](https://arxiv.org/abs/2607.02927v1) | multimodal agent / video deep research |
| 2026-07-03 | [GR2 Technical Report](https://arxiv.org/abs/2606.31984v3) | recommendation / LLM reranking |
| 2026-07-02 | [AdaCount: Training-Free Similarity-Guided Spatial and Feature Adaptation for Zero-Shot Object Counting](https://arxiv.org/abs/2607.02139v1) | vision foundation model / counting |
| 2026-07-02 | [GigaWorld-1: A Roadmap to Build World Models for Robot Policy Evaluation](https://arxiv.org/abs/2607.02642v1) | robotics world model family / robot-domain continued pretraining, autoregressive training and DMD2 distillation |
| 2026-07-02 | [ViLegalLM: Language Models for Vietnamese Legal Text](https://aclanthology.org/2026.findings-acl.1801/) | Vietnamese legal language models / masked and causal continual pretraining, task adaptation and QLoRA instruction tuning |
| 2026-07-02 | [From Curated Data to Scalable Models: Continual Pre-training of Dense and MoE Large Language Models for Tibetan](https://aclanthology.org/2026.acl-long.1866/) | Tibetan dense and MoE LLMs / vocabulary expansion, short-to-long continual pretraining and instruction tuning |
| 2026-07-02 | [LoopCoder: Scaling Code Intelligence via Looped Language Models](https://aclanthology.org/2026.findings-acl.796/) | looped code LLM / dense-to-loop conversion, recurrent pretraining, instruction tuning and RL |
| 2026-07-01 | [Revisiting Chain-of-Thought Reasoning under Limited Supervision: Semi-supervised Chain-of-Thought Learning](https://arxiv.org/abs/2607.01511v1) | LLM reasoning / semi-supervised CoT |
| 2026-07-01 | [From Runtime Records to Legal Findings: An Evidentiary-Adequacy Criterion for Agentic AI Oversight](https://arxiv.org/abs/2607.00941v1) | agent oversight / audit logs |
| 2026-07-01 | [Revisiting Autoregressive Models for Generative Image Classification](https://arxiv.org/abs/2603.19122v2) | autoregressive image classification |
| 2026-07-01 | [Xiaomi-GUI-0 Technical Report](https://arxiv.org/abs/2606.31410v2) | GUI agent / computer use |
| 2026-06-30 | [SimpleSearch-VL: A Simple Recipe for Multimodal Agentic Deep Search](https://arxiv.org/abs/2606.31504v1) | multimodal agent / deep search |
| 2026-06-29 | [Bash-Commenter: Leveraging Syntax-Aware Preference Optimization to Reinforce Large Language Model for Bash Code Comment Generation](https://arxiv.org/abs/2606.29709v1) | code documentation LLM / continued pretraining, script-comment SFT and syntax-aware preference tuning |
| 2026-06-29 | [Qwen-RobotNav Technical Report: A Scalable Navigation Model Designed for an Agentic Navigation System](https://arxiv.org/abs/2606.18112v3) | robotics / VLA |
| 2026-06-29 | [Home3D 1.0: A High-Fidelity Image-to-3D Asset Generation System for Interior Design](https://arxiv.org/abs/2606.27923v2) | 3D generation |
| 2026-06-29 | [LeVo 2: Stable and Melodious Song Generation via Hierarchical Representation Modeling and Progressive Post-Training](https://arxiv.org/abs/2606.30642v1) | song generation LLM-diffusion model / aesthetics-conditioned pretraining, SFT and offline plus semi-online DPO |
| 2026-06-27 | [SpatiO: Adaptive Test-Time Orchestration of Vision-Language Agents for Spatial Reasoning](https://arxiv.org/abs/2604.21190v3) | VLM spatial reasoning / test-time orchestration |
| 2026-06-27 | [SamatNext v0.2-B: An Exploratory Study of RMS-Normalized Hybrid Decoders for Curriculum Retention in Small Code Models](https://arxiv.org/abs/2606.22248v2) | code model / architecture |
| 2026-06-26 | [From General-Purpose Audio Tagging to Spatially Grounded Sound Event Localization and Detection](https://arxiv.org/abs/2606.27751v1) | audio / sound event model |
| 2026-06-26 | [BashCoder-R1: Towards Robust and Explainable Bash Code Generation with Robustness-Aware Group Relative Policy Optimization](https://arxiv.org/abs/2606.27733v1) | code LLM / Bash continued pretraining, supervised reasoning traces and reinforcement learning |
| 2026-06-26 | [Class-frequency Guided Noise Schedule for Diffusion Models](https://arxiv.org/abs/2606.27696v1) | diffusion / generation |
| 2026-06-26 | [HunyuanImage 3.0 Technical Report](https://arxiv.org/abs/2509.23951v3) | image generation / multimodal foundation model |
| 2026-06-26 | [ELF: Embedded Language Flows](https://arxiv.org/abs/2605.10938v2) | continuous diffusion language model / progressive distillation |
| 2026-06-26 | [HyLaR: Hybrid Latent Reasoning with Decoupled Policy Optimization](https://arxiv.org/abs/2604.20328v2) | multimodal latent reasoning / SFT and RL |
| 2026-06-26 | [Agent-as-a-Router: Agentic Model Routing for Coding Tasks](https://arxiv.org/abs/2606.22902v3) | LLM routing / coding agent |
| 2026-06-26 | [Terse-Micro: A 423M-Parameter Ternary-Weight Language Model Trained From Scratch for $150](https://github.com/michelangeloromerochisco/micro-terse/blob/fa936adc513d7486ad974da905fb00d8c5bb7136/docs/papers/terse-micro-technical-report.md) | compact ternary language model / from-scratch pretraining, SFT and ORPO alignment |
| 2026-06-26 | [Yuvion VL: A Multimodal Foundation Model for Adversarial Content and AI Safety](https://arxiv.org/abs/2606.25034v2) | content-safety multimodal LLM / continued pretraining, instruct and reasoning post-training with contrastive fine-tuning |
| 2026-06-26 | [Yuvion LLM: An Adversarially-Aware Large Language Model for Content And AI Safety](https://arxiv.org/abs/2606.27632v1) | content-safety LLM / knowledge-enhanced continued pretraining, risk-aware SFT, policy RL and agentic safety RL |
| 2026-06-25 | [Qwen-Image-2.0-RL Technical Report](https://arxiv.org/abs/2606.27608v1) | image generation / RLHF |
| 2026-06-25 | [TMP: Tree-structured Mixed-policy Pruning for Large-scale Image Generation and Editing](https://arxiv.org/abs/2606.27089v1) | image generation / pruning |
| 2026-06-25 | [SingGuard: A Policy-Adaptive Multimodal LLM Guardrail with Dynamic Reasoning](https://arxiv.org/abs/2606.22873v3) | multimodal safety LLM / SFT, RL and distillation |
| 2026-06-25 | [ZONOS2 Technical Report](https://arxiv.org/abs/2606.24320v2) | audio / speech model |
| 2026-06-24 | [KRVF: A Source-Aware Semantic Voxel World Representation for Edge Mobile Manipulation](https://arxiv.org/abs/2606.26321v1) | robotics / world model |
| 2026-06-24 | [Riazi-8B: An Urdu Large Language Model for Mathematical Reasoning](https://arxiv.org/abs/2606.25568v1) | Urdu math LLM / continued pretraining and supervised reasoning adaptation |
| 2026-06-24 | [Causal-rCM: A Unified Teacher-Forcing and Self-Forcing Open Recipe for Autoregressive Diffusion Distillation in Streaming Video Generation and Interactive World Models](https://arxiv.org/abs/2606.25473v1) | video generation / world model |
| 2026-06-24 | [Streaming-dLLM: Accelerating Diffusion LLMs via Suffix Pruning and Dynamic Decoding](https://arxiv.org/abs/2601.17917v3) | diffusion LLM decoding |
| 2026-06-24 | [iFLYTEK-Embodied-Omni Technical Report](https://arxiv.org/abs/2607.02542v1) | embodied foundation model / VLA |
| 2026-06-24 | [Improved Large Language Diffusion Models](https://arxiv.org/abs/2606.25331v1) | masked diffusion LLM / from-scratch 12T-token pretraining and large-scale instruction SFT |
| 2026-06-24 | [Kog Laneformer 2B: The Latency-First Model Behind Kog Inference Engine](https://blog.kog.ai/kog-laneformer-2b-the-latency-first-model-behind-kog-inference-engine/) | low-latency coding LLM / 4T-token scratch pretraining, 2T-token mid-training and instruction SFT |
| 2026-06-23 | [LemonHarness Technical Report](https://arxiv.org/abs/2606.24311v1) | agent runtime / benchmark harness |
| 2026-06-23 | [Qwen-AgentWorld: Language World Models for General Agents](https://arxiv.org/abs/2606.24597v1) | agent world model / CPT SFT and RL |
| 2026-06-23 | [Krea 2 Technical Report](https://www.krea.ai/blog/krea-2-technical-report) | image generation foundation model / pretraining and post-training |
| 2026-06-23 | [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800v4) | embodied world model / VLA |
| 2026-06-23 | [Sakana Fugu Technical Report](https://arxiv.org/abs/2606.21228v2) | LLM orchestration / mixture-of-agents |
| 2026-06-22 | [Unlimited OCR Works](https://arxiv.org/abs/2606.23050v1) | OCR / document understanding |
| 2026-06-22 | [Dropstone 1.6: Technical Report](https://blankline.org/research/dropstone-1-6-technical-report) | agent runtime / model routing and serving |
| 2026-06-22 | [Teaching Diffusion to Speculate Left-to-Right](https://arxiv.org/abs/2606.11552v2) | diffusion language model / speculative decoding |
| 2026-06-21 | [Isabel-50M: A Tiny Language Model Trained From Scratch for the Edge](https://huggingface.co/MaliosDark/Isabel-50M/blob/26de3c53f9586d14f5c8d64291762e2abe03635c/PAPER.md) | compact language model / from-scratch pretraining and benchmark-format fine-tuning |
| 2026-06-21 | [moBERTo: A Modern Encoder for Portuguese via Continued Pretraining of ModernBERT](https://arxiv.org/abs/2606.22722v1) | Portuguese encoder / ModernBERT continual pretraining, context extension and supervised task fine-tuning |
| 2026-06-18 | [Vesta: A Generalist Embodied Reasoning Model](https://arxiv.org/abs/2606.20905v1) | embodied reasoning / foundation model |
| 2026-06-18 | [World Engine: Towards the Era of Post-Training for Autonomous Driving](https://arxiv.org/abs/2606.19836v1) | autonomous driving / post-training |
| 2026-06-18 | [NIM4-ASR: Towards Efficient, Robust, and Customizable Real-Time LLM-Based ASR](https://arxiv.org/abs/2604.18105v2) | LLM-based speech recognition model / redesigned pretraining, iterative asynchronous SFT and ASR-specialized RL |
| 2026-06-17 | [Dango: A Strictly L1-Only Large Language Model for Studying Second Language Acquisition](https://arxiv.org/abs/2606.19170v1) | Japanese-first LLM / 100B-token pretraining and staged second-language adaptation |
| 2026-06-17 | [Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models](https://arxiv.org/abs/2606.17846v2) | robotics / VLA |
| 2026-06-17 | [Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation](https://arxiv.org/abs/2606.17030v3) | embodied world model / VLA |
| 2026-06-16 | [How to Train a Real-World Silicon Concierge? Internalizing Complex Business Workflow to Only OneModel](https://arxiv.org/abs/2608.20350v1) | enterprise workflow LLM / business knowledge continued pretraining, logic SFT and alignment |
| 2026-06-16 | [Looped World Models](https://arxiv.org/abs/2606.18208v1) | world model / generative model |
| 2026-06-16 | [Beyond the Sampled Token: Preserving Candidate Support in RLVR](https://arxiv.org/abs/2510.14807v3) | LLM reasoning / RLVR |
| 2026-06-16 | [SubQ-1.1-Small Technical Report](https://subq.ai/docs/subq-1-1-small-model-card.pdf) | long-context / sparse attention |
| 2026-06-16 | [LoopCoder-v2: Only Loop Once for Efficient Test-Time Computation Scaling](https://arxiv.org/abs/2606.18023v1) | looped code LLM / 18T-token text-code training and matched instruction SFT across loop counts |
| 2026-06-16 | [MaineCoon: Pursuing A Real-Time Audio-Visual Social World Model](https://arxiv.org/abs/2606.17800v1) | audio-visual world model / streaming generation |
| 2026-06-16 | [NeuroClaw Technical Report](https://arxiv.org/abs/2604.24696v3) | agent / deep research |
| 2026-06-16 | [TeleStyle V2: Beyond Content-Preserving Style Transfer with Self-Distillation and Distribution-Matching-Distillation](https://arxiv.org/abs/2606.20709v1) | image foundation-model post-training / self-distillation and distribution-matching distillation |
| 2026-06-16 | [Jumini-Ko-1.2B Technical Report](https://huggingface.co/properly59/Jumini-Ko-1.2B/blob/c70e907402afa160df35cf7f4d381cf93e224e4e/Jumini-Ko-1.2B-Technical-Report.pdf) | Korean language model / from-scratch base, continued pretraining and instruction tuning |
| 2026-06-16 | [DeMaVLA: A Vision-Language-Action Foundation Model for Generalizable Deformable Manipulation](https://arxiv.org/abs/2605.31286v2) | deformable-manipulation VLA foundation model / 5,000-hour dual-arm pretraining and data-aggregation folding post-training |
| 2026-06-15 | [ProCUA-SFT Technical Report](https://arxiv.org/abs/2606.17321v1) | GUI agent / computer use |
| 2026-06-15 | [VibeThinker-3B: Exploring the Frontier of Verifiable Reasoning in Small Language Models](https://arxiv.org/abs/2606.16140v1) | small reasoning LM |
| 2026-06-15 | [Olmo Hybrid: From Theory to Practice and Back](https://arxiv.org/abs/2604.03444v4) | LLM pretraining architecture |
| 2026-06-15 | [A Pragmatic VLA Foundation Model](https://arxiv.org/abs/2601.18692v4) | robotics / VLA foundation model |
| 2026-06-15 | [From Detection to Recovery: Operational Analysis on LLM Pre-training with 504 GPUs](https://arxiv.org/abs/2605.09370v5) | LLM pretraining infrastructure |
| 2026-06-15 | [LabVLA: Grounding Vision-Language-Action Models in Scientific Laboratories](https://arxiv.org/abs/2606.13578v2) | laboratory VLA model / FAST action-token pretraining on Qwen3-VL and flow-matching post-training |
| 2026-06-15 | [ACE-Ego-0: Unifying Egocentric Human and Robotic Data for VLA Pretraining](https://arxiv.org/abs/2606.17200v1) | VLA foundation policy / unified egocentric human and robot data pretraining |
| 2026-06-14 | [FireRed-Image-Edit-1.0 Technical Report](https://arxiv.org/abs/2602.13344v2) | image generation |
| 2026-06-13 | [Data-Centric Benchmarking of Exploit Generation in LLMs: Understanding the Impact of Fine-Tuning](https://arxiv.org/abs/2606.15123v1) | LLM security / fine-tuning |
| 2026-06-13 | [Ling and Ring 2.6 Technical Report: Efficient and Instant Agentic Intelligence at Trillion-Parameter Scale](https://arxiv.org/abs/2606.15079v1) | agentic LLM / foundation model |
| 2026-06-13 | [SCOPE: Cost-Efficient Model Selection for Compound AI Systems under Quality Constraints](https://arxiv.org/abs/2606.00774v2) | compound AI / model selection |
| 2026-06-12 | [Nemotron 3 Ultra: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Model for Agentic Reasoning](https://arxiv.org/abs/2606.15007v1) | agentic LLM / pretraining and post-training |
| 2026-06-12 | [MiniMax Sparse Attention](https://arxiv.org/abs/2606.13392v2) | long-context / sparse attention |
| 2026-06-11 | [World Tracing: Generative Pixel-Aligned Geometry Beyond the Visible](https://arxiv.org/abs/2606.13652v1) | 3D / world generation |
| 2026-06-11 | [Brick: Spatial Capability Routing for the Mixture-of-Models (MoM) Paradigm](https://arxiv.org/abs/2606.13241v1) | Mixture-of-Models routing |
| 2026-06-11 | [Scaling Inherently Interpretable Language Models](https://www.guidelabs.ai/papers/scaling-inherently-interpretable-language-models/) | interpretable LLM / concept-supervised pretraining |
| 2026-06-11 | [Compressing Image Style Training into a Single Model Forward](https://arxiv.org/abs/2606.13809v1) | image foundation-model adaptation / amortized image-to-LoRA weight prediction |
| 2026-06-10 | [MentalMARBERT: Domain-Adaptive Pre-training and Two-Stage Fine-Tuning for Arabic Mental Health Disorders Detection](https://arxiv.org/abs/2606.12649v1) | Arabic domain encoder / domain and task adaptive masked pretraining followed by supervised classification |
| 2026-06-10 | [Pythagoras-Prover: Advancing Efficient Formal Proving via Augmented Lean Formalisation](https://arxiv.org/abs/2606.12594v1) | formal proving / reasoning |
| 2026-06-10 | [InternVideo3: Agentify Foundation Models with Multimodal Contextual Reasoning](https://arxiv.org/abs/2606.12195v1) | video multimodal foundation model / long-context SFT and agentic post-training |
| 2026-06-10 | [Apertus LLM Family Expansion via Distillation and Quantization](https://arxiv.org/abs/2605.29128v2) | open compact LLM family / pretraining distillation, SFT-DPO and quantization-aware recovery |
| 2026-06-09 | [ARM: An AutoRegressive Large Multimodal Model with Unified Discrete Representations](https://arxiv.org/abs/2606.11188v1) | multimodal / unified representation |
| 2026-06-09 | [ConvMemory v2: A Recall-Preserving Top-10 Evidence Reranker for Conversational Memory Retrieval](https://arxiv.org/abs/2606.10842v1) | memory / retrieval |
| 2026-06-09 | [Kwai Keye-VL-2.0 Technical Report](https://arxiv.org/abs/2606.10651v1) | agent / deep research |
| 2026-06-09 | [Stop Early, Spend Less: Hidden-State Probes as a Practical Recipe for Streaming Moderation of LLM Outputs](https://arxiv.org/abs/2606.10487v1) | LLM safety / streaming moderation |
| 2026-06-09 | [When Generic Prompt Improvements Hurt: Evaluation-Driven Iteration for LLM Applications](https://arxiv.org/abs/2601.22025v2) | LLM app evaluation |
| 2026-06-07 | [Aperon Technical Report: Hierarchical No-Pointer Tangent-Local Search for High-Dimensional Approximate Nearest Neighbors](https://arxiv.org/abs/2606.08813v1) | vector memory / retrieval infrastructure |
| 2026-06-07 | [Ishigaki-IDS: An Open-Weight Verifier-Aware Model for Information Delivery Specification Drafting in Building Information Modeling](https://arxiv.org/abs/2606.08545v1) | building information specification LLMs / domain continued pretraining, supervised tuning and verifiable RL |
| 2026-06-05 | [How Much Dense Attention is Necessary? Oracle-Guided Sparse Prefill for Full/GQA Layers in Hybrid Long-Context Models](https://arxiv.org/abs/2606.07703v1) | long-context / sparse attention |
| 2026-06-05 | [DuMate-DeepResearch: An Auditable Multi-Agent System with Recursive Search and Rubric-Grounded Reasoning](https://arxiv.org/abs/2606.07299v1) | agent / deep research |
| 2026-06-05 | [VoxCPM2 Technical Report](https://arxiv.org/abs/2606.06928v1) | audio / speech model |
| 2026-06-05 | [MOSS-Audio Technical Report](https://arxiv.org/abs/2606.01802v3) | audio / speech model |
| 2026-06-04 | [Queen-Bee Agents: A BeeSpec-Centered Architecture for Governed Enterprise MCP Orchestration](https://arxiv.org/abs/2606.06545v1) | LLM agent orchestration |
| 2026-06-04 | [F3-Tokenizer: Taming Audio Autoencoder Latents for Understanding and Generation](https://arxiv.org/abs/2606.06357v1) | audio tokenizer |
| 2026-06-04 | [OneReason Technical Report](https://arxiv.org/abs/2606.06260v1) | recommendation / reasoning |
| 2026-06-04 | [Language Modeling Materializes a World Model of Protein Biology](https://www.biorxiv.org/content/10.64898/2026.06.03.729735v1) | ESM Cambrian and ESMFold2 / protein-language pretraining, structure-model training and biological representation analysis |
| 2026-06-04 | [UNIVID: Unified Vision-Language Model for Video Moderation](https://arxiv.org/abs/2606.05748v1) | video moderation VLM / projector pretraining, instruction tuning and continued caption fine-tuning |
| 2026-06-03 | [vLLM Semantic Router: Signal Driven Decision Routing for Mixture-of-Modality Models](https://arxiv.org/abs/2603.04444v4) | LLM routing / inference |
| 2026-06-02 | [HRNN: A Hybrid Graph Index for Approximate Reverse k-Nearest Neighbor Search on High-Dimensional Vectors](https://arxiv.org/abs/2606.03225v1) | retrieval / vector search infrastructure |
| 2026-06-02 | [MAI-Thinking-1: Building a Hill-Climbing Machine](https://microsoft.ai/pdf/mai-thinking-1.pdf) | frontier reasoning LLM / scaling-ladder pretraining and RL post-training |
| 2026-06-02 | [SoulX-Transcriber: A Robust End-to-End Framework for Multi-Speaker Speech Transcription](https://arxiv.org/abs/2606.02400v2) | audio / speech model |
| 2026-06-02 | [PaddleOCR-VL-1.6: Expanding the Frontier of Document Parsing with Under-Optimized Region Refinement and Progressive Post-Training](https://arxiv.org/abs/2606.03264v1) | document-parsing VLM / region-aware data curation, continued pretraining, SFT and GRPO |
| 2026-06-01 | [MOSS-Video-Preview: Toward Real-Time Video Understanding via Cross-Attention](https://arxiv.org/abs/2606.07639v1) | streaming video VLM / visual alignment pretraining, temporal training and offline-to-real-time SFT |
| 2026-06-01 | [PortBERT: Navigating the Depths of Portuguese Language Models](https://arxiv.org/abs/2606.02100v1) | Portuguese language encoders / matched base and large pretraining and supervised task adaptation |
| 2026-06-01 | [Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments](https://arxiv.org/abs/2605.30280v2) | robotics / VLA |
| 2026-06-01 | [Galaxea G0.5 Technical Report](https://opengalaxea.github.io/G05/Galaxea_G0_5.pdf) | robotics VLA / cross-embodiment autoregressive pretraining |
| 2026-06-01 | [Wall-OSS-0.5 Technical Report](https://arxiv.org/abs/2605.30877v2) | robotics / VLA |
| 2026-05-31 | [PMC-InterCPT: Rethinking Biomedical Interleaved Data for Multimodal Continued Pretraining](https://arxiv.org/abs/2606.01049v1) | biomedical VLM adaptation / interleaved continued pretraining and matched multimodal SFT |
| 2026-05-31 | [Step-Audio-R1.5 Technical Report](https://arxiv.org/abs/2604.25719v2) | audio / speech model |
| 2026-05-30 | [Agent-R1: A Unified and Modular Framework for Agentic Reinforcement Learning](https://arxiv.org/abs/2511.14460v2) | agentic RL framework |
| 2026-05-30 | [OCC-RAG: Optimal Cognitive Core for Faithful Question Answering](https://arxiv.org/abs/2606.00683v1) | RAG language model / mid-training and reasoning distillation |
| 2026-05-29 | [Zamba2-VL Technical Report](https://arxiv.org/abs/2606.00390v1) | multimodal / VLM |
| 2026-05-29 | [CRMA: A Spectrally-Bounded Backbone for Modular Continual Fine-Tuning of LLMs](https://arxiv.org/abs/2606.00382v1) | LLM fine-tuning / continual learning |
| 2026-05-29 | [Mellum2 Technical Report](https://arxiv.org/abs/2605.31268v1) | code / software agent |
| 2026-05-29 | [SwanVoice: Expressive Long-Form Zero-Shot Speech Synthesis for Both Monologue and Dialogue](https://arxiv.org/abs/2605.30993v1) | audio / speech model |
| 2026-05-29 | [OrcaRouter: A Production-Oriented LLM Router with Hybrid Offline-Online Learning](https://arxiv.org/abs/2605.30736v1) | LLM routing |
| 2026-05-29 | [GEM-Bench: A Benchmark for Ad-Injected Response Generation within Generative Engine Marketing](https://arxiv.org/abs/2509.14221v3) | LLM agent runtime / retrieval-based advertisement injection and response refinement |
| 2026-05-29 | [COLLEAGUE.SKILL: Automated AI Skill Generation via Expert Knowledge Distillation](https://arxiv.org/abs/2605.31264v1) | LLM agent system / inspectable person-grounded skill generation and lifecycle |
| 2026-05-29 | [AMix-2: Establishing Protein as a Native Modality in Large Language Models](https://arxiv.org/abs/2605.30963v1) | protein-text foundation LLM / continual pretraining and instruction post-training with block-wise diffusion |
| 2026-05-28 | [SegTune: Structured and Fine-Grained Control for Song Generation](https://arxiv.org/abs/2510.18416v2) | audio / song generation |
| 2026-05-28 | [PrecisionCUA: Iterative Visual Refinement for Pixel-Precise Cursor Grounding in Code Editors](https://arxiv.org/abs/2604.13019v3) | GUI agent / computer use |
| 2026-05-28 | [AgentDoG 1.5: A Lightweight and Scalable Alignment Framework for AI Agent Safety and Security](https://arxiv.org/abs/2605.29801v1) | agent safety alignment / lightweight diagnostic guardrail training and runtime monitoring |
| 2026-05-28 | [LFM2.5-8B-A1B: An Even Better On-Device Mixture of Experts](https://www.liquid.ai/blog/lfm2-5-8b-a1b) | on-device MoE LLM / vocabulary expansion, continued pretraining, preference optimization and targeted RL |
| 2026-05-27 | [PEFT-Arena: Understanding Parameter-Efficient Finetuning from a Stability-Plasticity Perspective](https://arxiv.org/abs/2605.28819v1) | PEFT / fine-tuning |
| 2026-05-27 | [Technical Report: Exploring the Emerging Threats of the Agent Skill Ecosystem](https://arxiv.org/abs/2605.28588v1) | agent security |
| 2026-05-27 | [ResearchLoop: An Evidence-Gated Control Plane for AI-Assisted Research](https://arxiv.org/abs/2605.28282v1) | AI-assisted research |
| 2026-05-27 | [ConvMemory: A Lightweight Learned Memory Reranker, a Negative Attribution Result, and a Research-Preview Conflict Editor](https://arxiv.org/abs/2605.28062v1) | memory / retrieval |
| 2026-05-27 | [ABot-OCR Technical Report](https://arxiv.org/abs/2605.27978v1) | OCR / document understanding |
| 2026-05-27 | [Xiaomi Auto World Model: A Joint World Model Integrating Reconstruction and Generation for Autonomous Driving](https://arxiv.org/abs/2605.18137v5) | autonomous driving / world model |
| 2026-05-27 | [Reflective Dialogue between Teacher and Solver Agents for Video Question Answering](https://arxiv.org/abs/2605.27885v1) | video QA / VLM adaptation |
| 2026-05-26 | [Darwin Mobile Agent: A Roadmap for Self-Evolution](https://arxiv.org/abs/2606.20622v1) | GUI agent / self-evolution |
| 2026-05-26 | [Laguna M.1/XS.2 Technical Report](https://arxiv.org/abs/2605.27605v1) | agent / deep research |
| 2026-05-26 | [MobileMoE: Scaling On-Device Mixture of Experts](https://arxiv.org/abs/2605.27358v1) | on-device MoE LLM family / 6T-token pretraining, 500B-token mid-training, instruction SFT and INT4 QAT |
| 2026-05-26 | [MuChator: Enabling Active Music Discovery via Conversational Music LLMs in Douyin Music](https://arxiv.org/abs/2605.27103v1) | conversational music LLM / music knowledge pretraining, recommendation SFT and RL |
| 2026-05-26 | [FTibSuite: A Comprehensive Resource Suite for Tibetan Vision-Language Modeling](https://arxiv.org/abs/2605.26601v1) | Tibetan vision-language model / text continual pretraining, caption alignment and multimodal instruction tuning |
| 2026-05-26 | [LongCat-Video-Avatar 1.5 Technical Report](https://arxiv.org/abs/2605.26486v1) | audio-driven video generation |
| 2026-05-26 | [Generalized Range Filtering Approximate Nearest Neighbor Search: Containment and Overlap [Technical Report]](https://arxiv.org/abs/2605.26474v1) | retrieval / filtered ANN infrastructure |
| 2026-05-26 | [MinT: Managed Infrastructure for Training and Serving Millions of LLMs](https://arxiv.org/abs/2605.13779v2) | LLM training / serving infrastructure |
| 2026-05-26 | [RouteProfile: Graph-Based Profiling for Cold-Start LLM Routing](https://arxiv.org/abs/2605.00180v2) | LLM routing |
| 2026-05-25 | [Llamion Technical Report](https://arxiv.org/abs/2605.25676v1) | code / software agent |
| 2026-05-25 | [ERNIE-Image Technical Report](https://arxiv.org/abs/2605.25347v1) | image generation |
| 2026-05-25 | [PowLU: An Activation Function for Stable Pre-Training of LLMs](https://arxiv.org/abs/2605.25704v1) | LLM architecture / stable low-precision pretraining |
| 2026-05-25 | [Agentic Kernel Optimization: Generating State-of-the-Art GPU Kernels Without Hand-Written CUDA](https://arxiv.org/abs/2608.14560v1) | coding agents / autonomous GPU-kernel optimization |
| 2026-05-24 | [Evidence-Linked Radiology Reporting: A Human-Supervised Reference Architecture for Structured Imaging Intelligence](https://arxiv.org/abs/2605.25120v1) | medical AI / radiology reporting |
| 2026-05-24 | [BitCPM-CANN: Native 1.58-Bit Large Language Model Training on Ascend NPU](https://github.com/OpenBMB/MiniCPM/blob/be1efe05c67575628363d925f62c83e938c22274/docs/BitCPM_CANN.pdf) | ternary LLM / quantization-aware training infrastructure |
| 2026-05-23 | [ChronoVAE-HOPE: Beyond Attention -- A Next-Generation VAE Foundation Model for Specialized Time Series Classification](https://arxiv.org/abs/2605.22684v2) | tabular / time-series foundation model |
| 2026-05-23 | [KairosHope: A Next-Generation Time-Series Foundation Model for Specialized Classification via Dual-Memory Architecture](https://arxiv.org/abs/2605.18657v2) | tabular / time-series foundation model |
| 2026-05-23 | [JT-SAFE-V2: Safety-by-Design Foundation Model with World-Context Data](https://arxiv.org/abs/2605.24414v1) | safety-by-design LLM / world-context-enriched pretraining and safety-strengthening agentic post-training |
| 2026-05-22 | [QUEST: Training Frontier Deep Research Agents with Fully Synthetic Tasks](https://arxiv.org/abs/2605.24218v1) | deep research agent family / full-parameter mid-training, trajectory SFT and asynchronous RL |
| 2026-05-22 | [StepAudio 2.5 Technical Report](https://arxiv.org/abs/2605.23463v1) | audio / speech model |
| 2026-05-22 | [Agent World Model: Infinity Synthetic Environments for Agentic Reinforcement Learning](https://arxiv.org/abs/2602.10090v3) | Arctic-AWM tool-use LLM family / executable synthetic environments and history-aware GRPO post-training |
| 2026-05-21 | [Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention](https://arxiv.org/abs/2605.22791v1) | linear attention / architecture |
| 2026-05-21 | [X-OmniClaw Technical Report: A Unified Mobile Agent for Multimodal Understanding and Interaction](https://arxiv.org/abs/2605.05765v2) | robotics / VLA |
| 2026-05-21 | [Joint Communication and Computation Scheduling for MEC-enabled AIGC Services: A Game-Theoretic Stochastic Learning Approach](https://arxiv.org/abs/2605.22277v1) | diffusion-model serving infrastructure / distributed edge offloading and inference-step scheduling |
| 2026-05-20 | [Spatial Gram Alignment for Ultra-High-Resolution Image Synthesis](https://arxiv.org/abs/2605.20808v1) | image synthesis |
| 2026-05-20 | [Lance: Unified Multimodal Modeling by Multi-Task Synergy](https://arxiv.org/abs/2605.18678v2) | unified multimodal model |
| 2026-05-20 | [JoyAI-Image: Awaking Spatial Intelligence in Unified Multimodal Understanding and Generation](https://arxiv.org/abs/2605.04128v2) | unified multimodal / image generation and editing |
| 2026-05-20 | [Sustained 70B-Class AWQ Inference on a Single NVIDIA L20: Throughput, Stability, Energy, and Quality Characterization](https://arxiv.org/abs/2609.05420v1) | LLM inference infrastructure / single-GPU AWQ serving and sustained-load characterization |
| 2026-05-20 | [Lens: Rethinking Training Efficiency for Foundational Text-to-Image Models](https://arxiv.org/abs/2605.21573v1) | text-to-image foundation model / staged pretraining, rubric-based RL and few-step distillation |
| 2026-05-19 | [Mega-ASR: Towards In-the-wild^2 Speech Recognition via Scaling up Real-world Acoustic Simulation](https://arxiv.org/abs/2605.19833v1) | audio / robust ASR post-training |
| 2026-05-19 | [DeepLens Diagnosis Agent: Agentic Workflow Design Lets a Small Reasoning Model Compete with Frontier LLMs](https://arxiv.org/abs/2607.22555v1) | medical LLM agent / RAG workflow |
| 2026-05-19 | [m3BERT: A Modern, Multi-lingual, Matryoshka Bidirectional Encoder](https://arxiv.org/abs/2605.19568v1) | multilingual encoder / staged masked pretraining and multiscale supervised fine-tuning |
| 2026-05-19 | [HoloMotion-1 Technical Report](https://arxiv.org/abs/2605.15336v2) | robotics / VLA |
| 2026-05-19 | [Motif-Video 2B: Technical Report](https://arxiv.org/abs/2604.16503v2) | video generation / understanding |
| 2026-05-19 | [TorchUMM: A Unified Multimodal Model Codebase for Evaluation, Analysis, and Post-training](https://arxiv.org/abs/2604.10784v2) | multimodal / post-training |
| 2026-05-19 | [Customizing an LLM for Enterprise Software Engineering](https://arxiv.org/abs/2605.16517v2) | enterprise code LLM / trillion-token continued pretraining, mid-training and post-training on internal SWE data |
| 2026-05-18 | [Tongyi DeepResearch Technical Report](https://arxiv.org/abs/2510.24701v3) | agent / deep research |
| 2026-05-18 | [Stable Audio 3](https://arxiv.org/abs/2605.17991v1) | audio generation / latent-diffusion pretraining and adversarial post-training |
| 2026-05-18 | [Protein Autoregressive Modeling via Multiscale Structure Generation](https://arxiv.org/abs/2602.04883v2) | protein autoregressive model |
| 2026-05-17 | [Starchild-1: A real-time multimodal world model](https://starchild.odyssey.ml/starchild-1.pdf) | audio-video world model / causal post-training |
| 2026-05-16 | [EVA01: Unified Native 3D Understanding and Generation via Mixture-of-Transformers](https://arxiv.org/abs/2605.16745v1) | 3D understanding / generation |
| 2026-05-15 | [The Scaling Laws of Skills in LLM Agent Systems](https://arxiv.org/abs/2605.16508v1) | agent / scaling laws |
| 2026-05-15 | [Efficient Image Synthesis with Sphere Latent Encoder](https://arxiv.org/abs/2605.15592v1) | image generation / efficient synthesis |
| 2026-05-15 | [When Latent Geometry Is Not Enough: Draft-Conditioned Latent Refinement for Non-Autoregressive Text Generation](https://arxiv.org/abs/2605.15557v1) | diffusion language model |
| 2026-05-14 | [PhysBrain 1.0 Technical Report](https://arxiv.org/abs/2605.15298v1) | robotics / VLA |
| 2026-05-14 | [MediaClaw: Multimodal Intelligent-Agent Platform Technical Report](https://arxiv.org/abs/2605.14771v1) | agent / deep research |
| 2026-05-14 | [TOPOS: High-Fidelity and Efficient Industry-Grade 3D Head Generation](https://arxiv.org/abs/2605.14594v1) | 3D generation |
| 2026-05-14 | [Learning to Build the Environment: Self-Evolving Reasoning RL via Verifiable Environment Synthesis](https://arxiv.org/abs/2605.14392v1) | reasoning RL |
| 2026-05-14 | [Granite Embedding Multilingual R2 Models](https://arxiv.org/abs/2605.13521v2) | multilingual embedding model |
| 2026-05-13 | [Qwen-Image-VAE-2.0 Technical Report](https://arxiv.org/abs/2605.13565v1) | image generation |
| 2026-05-13 | [Achieving Gold-Medal-Level Olympiad Reasoning via Simple and Unified Scaling](https://arxiv.org/abs/2605.13301v1) | reasoning LM |
| 2026-05-13 | [Domyn-Small: A European 10B Reasoning Language Model](https://arxiv.org/abs/2607.20448v1) | European reasoning LLM / 9T-token pretraining, 32K context extension, SFT and multi-environment GRPO |
| 2026-05-12 | [Pion: A Spectrum-Preserving Optimizer via Orthogonal Equivalence Transformation](https://arxiv.org/abs/2605.12492v1) | LLM optimizer |
| 2026-05-12 | [MindMirror: A Local-First Multimodal State-Aware Support System for Digital Workers](https://arxiv.org/abs/2605.11700v1) | local LLM / multimodal support system |
| 2026-05-12 | [DWDP: Distributed Weight Data Parallelism for High-Performance LLM Inference on NVL72](https://arxiv.org/abs/2604.01621v2) | LLM inference infrastructure |
| 2026-05-12 | [Qwen-Scope: Turning Sparse Features into Development Tools for Large Language Models](https://arxiv.org/abs/2605.11887v1) | LLM interpretability / SAE-assisted training and controllable inference |
| 2026-05-12 | [SenseNova-U1: Unifying Multimodal Understanding and Generation with NEO-unify Architecture](https://arxiv.org/abs/2605.12500v1) | native unified multimodal model / understanding warmup, generation pretraining and SFT-RL-distillation |
| 2026-05-12 | [GLM-5V-Turbo: Toward a Native Foundation Model for Multimodal Agents](https://arxiv.org/abs/2604.26752v3) | native multimodal foundation model / vision pretraining and multi-task SFT-RL |
| 2026-05-11 | [Qwen-Image-2.0 Technical Report](https://arxiv.org/abs/2605.10730v1) | image generation |
| 2026-05-11 | [Phoenix-VL 1.5 Medium Technical Report](https://arxiv.org/abs/2605.10391v1) | multimodal / VLM |
| 2026-05-11 | [Nemotron 3 Nano Omni: Efficient and Open Multimodal Intelligence](https://arxiv.org/abs/2604.24954v2) | multimodal LLM / omni-modal post-training |
| 2026-05-11 | [HiDream-O1-Image: A Natively Unified Image Generative Foundation Model with Pixel-level Unified Transformer](https://arxiv.org/abs/2605.11061v1) | image generation / unified foundation model |
| 2026-05-11 | [AniMatrix: An Anime Video Generation Model that Thinks in Art, Not Physics](https://arxiv.org/abs/2605.03652v3) | video generation |
| 2026-05-11 | [Can Graphs Help Vision SSMs See Better?](https://arxiv.org/abs/2605.11300v1) | visual backbone model family / graph-routed Mamba pretraining and dense-prediction adaptation |
| 2026-05-11 | [AYN: A Tiny Yet Competitive Indian Legal Language Model Pretrained from Scratch](https://aclanthology.org/2026.lrec-1.839/) | Indian legal language model / domain-specific scratch pretraining and full instruction fine-tuning |
| 2026-05-11 | [Instruction-Tuned Urdu LLMs: Efficient Adaptation of Llama Models and Evaluation Resources for Urdu](https://aclanthology.org/2026.lrec-1.832/) | UrduLLaMA 1.1 family / Urdu continued pretraining and LoRA instruction tuning |
| 2026-05-11 | [New Encoders for German Trained from Scratch: Comparing ModernGBERT with Converted LLM2Vec Models](https://aclanthology.org/2026.lrec-1.818/) | German encoder family / scratch pretraining, decoder conversion and supervised retrieval fine-tuning |
| 2026-05-11 | [Building Effective Japanese Medical LLMs with an Open Recipe for Domain Adaptation through Continued Pre-training](https://aclanthology.org/2026.lrec-1.817/) | Japanese medical LLMs / domain continued pretraining and supervised instruction tuning |
| 2026-05-10 | [Statistical Scouting Finds Debate-Safe but Not Debate-Useful Cases: A Matched-Ceiling Study of Open-Weight LLM Reasoning Protocols](https://arxiv.org/abs/2605.09618v1) | LLM reasoning protocol |
| 2026-05-09 | [UserGPT Technical Report](https://arxiv.org/abs/2605.08766v1) | agent / deep research |
| 2026-05-09 | [Improved Mean Flows: On the Challenges of Fastforward Generative Models](https://arxiv.org/abs/2512.02012v2) | diffusion / generative model |
| 2026-05-09 | [One-step Latent-free Image Generation with Pixel Mean Flows](https://arxiv.org/abs/2601.22158v3) | image generation |
| 2026-05-09 | [LLiMba: Sardinian on a Single GPU -- Adapting a 3B Language Model to a Vanishing Romance Language](https://arxiv.org/abs/2605.09015v1) | Sardinian low-resource LLM / continued pretraining and LoRA-family SFT comparison on one GPU |
| 2026-05-08 | [ZAYA1-VL-8B Technical Report](https://arxiv.org/abs/2605.08560v1) | multimodal / VLM |
| 2026-05-08 | [Is the Future Compatible? Diagnosing Dynamic Consistency in World Action Models](https://arxiv.org/abs/2605.07514v1) | world action model |
| 2026-05-08 | [CSR: Infinite-Horizon Real-Time Policies with Massive Cached State Representations](https://arxiv.org/abs/2605.07325v1) | robotics / long-context LLM runtime |
| 2026-05-08 | [Xiaomi OneVL: One-Step Latent Reasoning and Planning with Vision-Language Explanation](https://arxiv.org/abs/2604.18486v3) | robotics / VLA |
| 2026-05-07 | [Sparkle: Realizing Lively Instruction-Guided Video Background Replacement via Decoupled Guidance](https://arxiv.org/abs/2605.06535v1) | video background replacement |
| 2026-05-07 | [A Case-Driven Multi-Agent Framework for E-Commerce Search Relevance](https://arxiv.org/abs/2605.05991v1) | e-commerce search agent |
| 2026-05-07 | [Low-Latency Out-of-Core ANN Search in High-Dimensional Space](https://arxiv.org/abs/2605.05787v1) | retrieval / vector search infrastructure |
| 2026-05-07 | [X-Voice: Enabling Everyone to Speak 30 Languages via Zero-Shot Cross-Lingual Voice Cloning](https://arxiv.org/abs/2605.05611v1) | multilingual TTS / acoustic foundation training and synthetic-prompt SFT |
| 2026-05-06 | [ZAYA1-8B Technical Report](https://arxiv.org/abs/2605.05365v1) | code / software agent |
| 2026-05-06 | [Storage Is Not Memory: A Retrieval-Centered Architecture for Agent Recall](https://arxiv.org/abs/2605.04897v1) | agent memory |
| 2026-05-06 | [InSpatio-WorldFM: An Open-Source Real-Time Generative Frame Model](https://arxiv.org/abs/2603.11911v3) | world model / generative frame model |
| 2026-05-06 | [RLDX-1 Technical Report](https://arxiv.org/abs/2605.03269v2) | robotics / VLA |
| 2026-05-06 | [R3-VAE: Reference Vector-Guided Rating Residual Quantization VAE for Generative Recommendation](https://arxiv.org/abs/2604.11440v3) | recommendation / generative model |
| 2026-05-06 | [Code Broker: A Multi-Agent System for Automated Code Quality Assessment](https://arxiv.org/abs/2604.23088v2) | code / software agent |
| 2026-05-05 | [MiniMind-O Technical Report: An Open Small-Scale Speech-Native Omni Model](https://arxiv.org/abs/2605.03937v1) | audio / speech model |
| 2026-05-05 | [X-Cache: Cross-Chunk Block Caching for Few-Step Autoregressive World Models Inference](https://arxiv.org/abs/2604.20289v2) | world model inference |
| 2026-05-05 | [Foundation Models to Unlock Real-World Evidence from Nationwide Medical Claims](https://arxiv.org/abs/2605.02740v2) | medical claims foundation model / from-scratch pretraining on 43.8B events and post-training |
| 2026-05-04 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://arxiv.org/abs/2605.03042v1) | autonomous research agent |
| 2026-05-04 | [Mamoda2.5: Enhancing Unified Multimodal Model with DiT-MoE](https://arxiv.org/abs/2605.02641v1) | unified multimodal / video generation |
| 2026-05-01 | [Agent Brain: A Biologically Inspired Memory System for Autonomous AI Agents in Property Management](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6575360) | agent memory / retrieval and consolidation |
| 2026-05-01 | [Teaching LLMs Brazilian Healthcare: Injecting Knowledge from Official Clinical Guidelines](https://arxiv.org/abs/2605.01077v1) | Brazilian Portuguese medical LLM / guideline-based continual pretraining and alternative GRPO or SFT adaptation |
| 2026-05-01 | [MedGemma 1.5 Technical Report](https://arxiv.org/abs/2604.05081v2) | multimodal / VLM |
| 2026-05-01 | [GaMMA: Towards Joint Global-Temporal Music Understanding in Large Multimodal Models](https://arxiv.org/abs/2605.00371v1) | music understanding multimodal LLM / progressive pretraining, SFT and RL with mixture of audio encoders |
| 2026-05-01 | [MOSS-Music Technical Report](https://github.com/OpenMOSS/MOSS-Music/blob/96ca3a517782a970d77ef11c9e1b11b7aa9d88ac/README.md) | music understanding model / time-aware continual pretraining, music instruction SFT and reasoning tuning |
| 2026-04-30 | [Technical Report: Activation Residual Hessian Quantization (ARHQ) for Low-Bit LLM Quantization](https://arxiv.org/abs/2605.00140v1) | code / software agent |
| 2026-04-30 | [Echo-α: Large Agentic Multimodal Reasoning Model for Ultrasound Interpretation](https://arxiv.org/abs/2604.28011v1) | medical multimodal reasoning |
| 2026-04-30 | [MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://arxiv.org/abs/2604.27393v1) | omnimodal LLM / joint pretraining and full-duplex post-training |
| 2026-04-30 | [PRTS: A Primitive Reasoning and Tasking System via Contrastive Representations](https://arxiv.org/abs/2604.27472v1) | VLA foundation model / goal-conditioned contrastive RL pretraining on 167B tokens |
| 2026-04-29 | [Granite 4.1 LLMs: How They’re Built](https://huggingface.co/blog/ibm-granite/granite-4-1) | LLM family / staged 15T-token pretraining, long-context extension, SFT and GRPO |
| 2026-04-28 | [A Systematic Post-Train Framework for Video Generation](https://arxiv.org/abs/2604.25427v1) | video generation post-training |
| 2026-04-28 | [MiMo-Embodied: X-Embodied Foundation Model Technical Report](https://arxiv.org/abs/2511.16518v2) | embodied foundation model / VLA |
| 2026-04-28 | [Suiren-1.0 Technical Report: A Family of Molecular Foundation Models](https://arxiv.org/abs/2603.21942v4) | molecular foundation model |
| 2026-04-28 | [Marco-MoE: Open Multilingual Mixture-of-Expert Language Models with Efficient Upcycling](https://arxiv.org/abs/2604.25578v1) | multilingual sparse MoE LLM / dense-to-MoE upcycling, 5T-token pretraining and instruction post-training |
| 2026-04-27 | [GLM-5 Serving Parameter Tuning for OpenClaw: Single-Deployment MaaS Inference Optimization for Long-Context Agent Workloads](https://arxiv.org/abs/2607.02518v1) | LLM serving / long-context agents |
| 2026-04-27 | [X2SAM: Any Segmentation in Images and Videos](https://arxiv.org/abs/2605.00891v1) | segmentation MLLM |
| 2026-04-27 | [GoClick: Lightweight Element Grounding Model for Autonomous GUI Interaction](https://arxiv.org/abs/2604.23941v1) | GUI grounding |
| 2026-04-27 | [GA2-CLIP: Generic Attribute Anchor for Efficient Prompt Tuningin Video-Language Models](https://arxiv.org/abs/2511.22125v2) | video-language model / prompt tuning |
| 2026-04-27 | [VAM: A Multimodal Dynamical Foundation Model for Characterizing Human Aging Dynamics and Enabling Virtual Aging Perturbation](https://doi.org/10.21203/rs.3.rs-9402213/v1) | biomedical foundation model / multimodal pretraining and fine-tuning |
| 2026-04-27 | [Diffusion Templates: A Unified Plugin Framework for Controllable Diffusion](https://arxiv.org/abs/2604.24351v1) | diffusion model systems / composable KV-cache and LoRA control plugins |
| 2026-04-26 | [DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348v1) | LLM pretraining / post-training and long context |
| 2026-04-26 | [RefTon: Reference person shot assist virtual Try-on](https://arxiv.org/abs/2511.00956v6) | virtual try-on / diffusion model |
| 2026-04-25 | [A satellite foundation model for improved wealth monitoring](https://arxiv.org/abs/2604.23166v1) | domain foundation model |
| 2026-04-24 | [$π_{0.7}$: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483v2) | robotic foundation model / multimodal VLA training, specialist-data distillation and visual-subgoal conditioning |
| 2026-04-23 | [Flipping Against All Odds: Reducing LLM Coin Flip Bias via Verbalized Rejection Sampling](https://arxiv.org/abs/2506.09998v2) | LLM sampling / calibration |
| 2026-04-23 | [Decoupled DiLoCo for Resilient Distributed Pre-training](https://arxiv.org/abs/2604.21428v1) | distributed LLM pretraining infrastructure |
| 2026-04-23 | [AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security](https://arxiv.org/abs/2601.18491v2) | agent safety / trajectory-level diagnostic guardrail training and attribution |
| 2026-04-23 | [Sapiens2](https://arxiv.org/abs/2604.21681v1) | human-centric vision foundation model / 1B-image masked-contrastive pretraining and task post-training |
| 2026-04-22 | [Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation](https://arxiv.org/abs/2605.13862v1) | 3D generation |
| 2026-04-22 | [LLaDA2.0-Uni: Unifying Multimodal Understanding and Generation with Diffusion Large Language Model](https://arxiv.org/abs/2604.20796v1) | multimodal diffusion LM |
| 2026-04-21 | [DR-Venus: Towards Frontier Edge-Scale Deep Research Agents with Only 10K Open Data](https://arxiv.org/abs/2604.19859v1) | agent / deep research |
| 2026-04-21 | [VLA Foundry: A Unified Framework for Training Vision-Language-Action Models](https://arxiv.org/abs/2604.19728v1) | robotics / VLA |
| 2026-04-21 | [SmartPhotoCrafter: Unified Reasoning, Generation and Optimization for Automatic Photographic Image Editing](https://arxiv.org/abs/2604.19587v1) | image editing agent |
| 2026-04-21 | [PLaMo 2.1-VL Technical Report](https://arxiv.org/abs/2604.19324v1) | multimodal / VLM |
| 2026-04-21 | [Auditing LLMs for Algorithmic Fairness in Casenote-Augmented Tabular Prediction](https://arxiv.org/abs/2604.19204v1) | LLM evaluation / fairness |
| 2026-04-21 | [MiroThinker: Pushing the Performance Boundaries of Open-Source Research Agents via Model, Context, and Interactive Scaling](https://arxiv.org/abs/2511.11793v3) | agent / deep research |
| 2026-04-21 | [DuQuant++: Fine-grained Rotation Enhances Microscaling FP4 Quantization](https://arxiv.org/abs/2604.17789v2) | LLM quantization |
| 2026-04-21 | [False Security Confidence in Benign LLM Code Generation](https://arxiv.org/abs/2604.17014v2) | agent / deep research |
| 2026-04-21 | [Qwen3.5-Omni Technical Report](https://arxiv.org/abs/2604.15804v2) | multimodal / VLM |
| 2026-04-20 | [Balanced Co-Clustering of Users and Items for Embedding Table Compression in Recommender Systems](https://arxiv.org/abs/2604.18351v1) | recommendation / embedding compression |
| 2026-04-20 | [Training LLM Agents for Spontaneous, Reward-Free Self-Evolution via World Knowledge Exploration](https://arxiv.org/abs/2604.18131v1) | LLM agents / SFT and reinforcement fine-tuning |
| 2026-04-19 | [PoliLegalLM: A Technical Report on a Large Language Model for Political and Legal Affairs](https://arxiv.org/abs/2604.17543v1) | domain / security / legal LLM |
| 2026-04-19 | [Jupiter-N Technical Report](https://arxiv.org/abs/2604.17429v1) | agent / deep research |
| 2026-04-19 | [Knows: Agent-Native Structured Research Representations](https://arxiv.org/abs/2604.17309v1) | AI-assisted research / agent format |
| 2026-04-18 | [GenericAgent: A Token-Efficient Self-Evolving LLM Agent via Contextual Information Density Maximization (V1.0)](https://arxiv.org/abs/2604.17091v1) | agent runtime / memory and self-evolution |
| 2026-04-18 | [Love Game: Full Training Report](https://huggingface.co/sanjuhs/love-game-smollm2-135m-suite) | compact LLM / full-weight SFT, DPO, GRPO and PPO post-training |
| 2026-04-17 | [DINOv3 Beats Specialized Detectors: A Simple Foundation Model Baseline for Image Forensics](https://arxiv.org/abs/2604.16083v1) | visual foundation model / forensics |
| 2026-04-17 | [Mind DeepResearch Technical Report](https://arxiv.org/abs/2604.14518v2) | agent / deep research |
| 2026-04-16 | [Serving Chain-structured Jobs with Large Memory Footprints with Application to Large Foundation Model Serving](https://arxiv.org/abs/2604.14993v1) | foundation model serving |
| 2026-04-16 | [AIPC: Agent-Based Automation for AI Model Deployment with Qualcomm AI Runtime](https://arxiv.org/abs/2604.14661v1) | agent / deep research |
| 2026-04-16 | [One RL to See Them All: Visual Triple Unified Reinforcement Learning](https://arxiv.org/abs/2505.18129v3) | multimodal RL / VLM post-training |
| 2026-04-16 | [Art3D: Training-Free 3D Generation from Flat-Colored Illustration](https://arxiv.org/abs/2504.10466v2) | 3D generation |
| 2026-04-16 | [XRZero-G0: Pushing the Frontier of Dexterous Robotic Manipulation with Interfaces, Quality and Ratios](https://arxiv.org/abs/2604.13001v2) | dexterous manipulation |
| 2026-04-16 | [cuRoboV2: Dynamics-Aware Motion Generation with Depth-Fused Distance Fields for High-DoF Robots](https://arxiv.org/abs/2603.05493v2) | robotics / motion generation |
| 2026-04-15 | [HY-World 2.0: A Multi-Modal World Model for Reconstructing, Generating, and Simulating 3D Worlds](https://arxiv.org/abs/2604.14268v1) | 3D / world generation |
| 2026-04-15 | [AgentOpt v0.1 Technical Report: Client-Side Optimization for LLM-Based Agent](https://arxiv.org/abs/2604.06296v2) | GUI agent / computer use |
| 2026-04-15 | [Domyn-Large: The Journey of a European Sovereign AI Model for Regulated Industries](https://www.domyn.com/blog/domyn-large-the-journey-of-a-european-sovereign-ai-model-for-regulated-industries) | European enterprise LLM / pruning-distillation, multilingual continued pretraining, context extension and SFT |
| 2026-04-14 | [FreqFormer: Hierarchical Frequency-Domain Attention with Adaptive Spectral Routing for Long-Sequence Video Diffusion Transformers](https://arxiv.org/abs/2604.22808v1) | video diffusion transformer |
| 2026-04-14 | [Nemotron 3 Super: Open, Efficient Mixture-of-Experts Hybrid Mamba-Transformer Model for Agentic Reasoning](https://arxiv.org/abs/2604.12374v1) | agentic LLM / pretraining and post-training |
| 2026-04-14 | [ABot-M0: VLA Foundation Model for Robotic Manipulation with Action Manifold Learning](https://arxiv.org/abs/2602.11236v2) | robotics / VLA foundation model |
| 2026-04-14 | [Olmo 3](https://arxiv.org/abs/2512.13961v2) | fully open LLM / staged pretraining, long-context extension and SFT-DPO-RL |
| 2026-04-13 | [SHARE: Social-Humanities AI for Research and Education](https://arxiv.org/abs/2604.11152v1) | domain / social-science LLM |
| 2026-04-13 | [DeepFleet: Multi-Agent Foundation Models for Mobile Robots](https://arxiv.org/abs/2508.08574v3) | robotics / multi-agent foundation model |
| 2026-04-13 | [Efficient Training for Cross-lingual Speech Language Models](https://arxiv.org/abs/2604.11096v1) | cross-lingual speech LLM / speech-text continued pretraining and conversational SFT |
| 2026-04-13 | [INSPATIO-WORLD: A Real-Time 4D World Simulator via Spatiotemporal Autoregressive Modeling](https://arxiv.org/abs/2604.07209v2) | interactive world model / video generation |
| 2026-04-13 | [Audio Flamingo Next: Next-Generation Open Audio-Language Models for Speech, Sound, and Music](https://arxiv.org/abs/2604.10905v1) | audio-language model / curriculum pre-, mid- and post-training |
| 2026-04-12 | [Advancing Polish Language Modeling through Tokenizer Optimization in the Bielik v3 7B and 11B Series](https://arxiv.org/abs/2604.10799v1) | Polish LLM / tokenizer replacement, FOCUS embedding init, multi-stage pretraining and SFT-DPO-GRPO |
| 2026-04-10 | [WisdomInterrogatory (LuWen): An Open-Source Legal Large Language Model Technical Report](https://arxiv.org/abs/2604.06737v2) | domain / security / legal LLM |
| 2026-04-10 | [RightNow-Arabic-0.5B-Turbo: An Open Sub-1B Arabic Language Model via Vocabulary Injection and Edge-First Deployment](https://arxiv.org/abs/2605.28827v1) | compact Arabic LLM / vocabulary injection, continued pretraining, SFT, DPO and checkpoint merging |
| 2026-04-09 | [Soro: A Lightweight Foundation Model and Chatbot for Tajik](https://arxiv.org/abs/2605.27379v1) | Tajik chatbot family / 1.9B-token continual pretraining, instruction tuning and merging |
| 2026-04-09 | [EXAONE 4.5 Technical Report](https://arxiv.org/abs/2604.08644v1) | multimodal / VLM |
| 2026-04-09 | [Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering](https://arxiv.org/abs/2604.08224v1) | LLM agent memory / skills |
| 2026-04-09 | [PASK: Toward Intent-Aware Proactive Agents with Long-Term Memory](https://arxiv.org/abs/2604.08000v1) | proactive agents / memory |
| 2026-04-09 | [Timer-S1: A Billion-Scale Time Series Foundation Model with Serial Scaling](https://arxiv.org/abs/2603.04791v3) | time-series foundation model / reasoning |
| 2026-04-09 | [MinerU2.5-Pro: Pushing the Limits of Data-Centric Document Parsing at Scale](https://arxiv.org/abs/2604.04771v2) | document parsing / OCR |
| 2026-04-09 | [MolmoWeb: Open Visual Web Agent and Open Data for the Open Web](https://arxiv.org/abs/2604.08516v1) | visual web-agent post-training / end-to-end SFT with open human and synthetic trajectories |
| 2026-04-08 | [Raon-Speech Technical Report](https://arxiv.org/abs/2605.23912v1) | audio / speech model |
| 2026-04-08 | [HY-Embodied-0.5: Embodied Foundation Models for Real-World Agents](https://arxiv.org/abs/2604.07430v1) | embodied foundation model / post-training |
| 2026-04-08 | [Logics-Parsing-Omni Technical Report](https://arxiv.org/abs/2603.09677v3) | OCR / document understanding |
| 2026-04-08 | [JoyAI-LLM Flash: Advancing Mid-Scale LLMs with Token Efficiency](https://arxiv.org/abs/2604.03044v2) | mid-scale MoE LLM / 20T-token pretraining, SFT, DPO, FiberPO RL and QAT |
| 2026-04-08 | [ChemVLR: Prioritizing Reasoning in Perception for Chemical Vision-Language Understanding](https://arxiv.org/abs/2604.06685v1) | chemical VLM family / visual-domain continual pretraining, reasoning SFT and DAPO |
| 2026-04-08 | [Avatar V: Scaling Video-Reference Avatar Video Generation](https://arxiv.org/abs/2606.13872v1) | audio-driven avatar video foundation model / T2V and A2V pretraining, personality SFT, DMD and RLHF |
| 2026-04-07 | [MedXIAOHE: A Comprehensive Recipe for Building Medical MLLMs](https://arxiv.org/abs/2602.12705v4) | medical vision-language foundation model / entity-aware continual pretraining, RL and tool-augmented agentic training |
| 2026-04-07 | [Large-scale Codec Avatars: The Unreasonable Effectiveness of Large-scale Avatar Pretraining](https://arxiv.org/abs/2604.02320v2) | full-body 3D avatar model / 1M-video pretraining and curated high-fidelity post-training |
| 2026-04-06 | [StarVLA: A Lego-like Codebase for Vision-Language-Action Model Developing](https://arxiv.org/abs/2604.05014v1) | robotics / VLA |
| 2026-04-06 | [Springdrift: An Auditable Persistent Runtime for LLM Agents with Case-Based Memory, Normative Safety, and Ambient Self-Perception](https://arxiv.org/abs/2604.04660v1) | LLM agent runtime |
| 2026-04-06 | [MedGemma Technical Report](https://arxiv.org/abs/2507.05201v4) | medical multimodal foundation model |
| 2026-04-06 | [Voxtral Realtime](https://arxiv.org/abs/2602.11298v3) | audio / streaming ASR |
| 2026-04-06 | [Embodied-R1: Reinforced Embodied Reasoning for General Robotic Manipulation](https://arxiv.org/abs/2508.13998v2) | embodied foundation model / VLA |
| 2026-04-06 | [Voxtral TTS](https://arxiv.org/abs/2603.25551v2) | multilingual speech generation / codec training, hybrid AR-flow pretraining and DPO |
| 2026-04-03 | [JointFM-0.1: A Foundation Model for Multi-Target Joint Distributional Prediction](https://arxiv.org/abs/2603.20266v2) | domain foundation model |
| 2026-04-02 | [T5Gemma-TTS Technical Report](https://arxiv.org/abs/2604.01760v1) | audio / speech model |
| 2026-04-02 | [Intern-S1-Pro: Scientific Multimodal Foundation Model at Trillion Scale](https://arxiv.org/abs/2603.25040v2) | scientific multimodal foundation model / RL |
| 2026-04-02 | [Exploring Effective Strategies for Building a User-Configured GPT for Coding Classroom Dialogues](https://arxiv.org/abs/2506.07194v2) | LLM application system / modular GPT classroom-dialogue coding configuration |
| 2026-04-02 | [Molmo2: Open Weights and Data for Vision-Language Models with Video Understanding and Grounding](https://arxiv.org/abs/2601.10611v4) | multimodal foundation model / image pretraining, video SFT and long-context grounding |
| 2026-04-01 | [APEX: Adaptive Precision for Expert Models -- A Novel Layer-Wise Gradient Quantization Method for Mixture-of-Experts Language Models](https://github.com/localai-org/apex-quant/blob/main/paper/APEX_Technical_Report.md) | LLM inference / MoE quantization |
| 2026-04-01 | [Nemotron ColEmbed V2: Top-Performing Late Interaction Embedding Models for Visual Document Retrieval](https://arxiv.org/abs/2602.03992v2) | late-interaction visual document embedding / contrastive training, hard-negative mining and model merging |
| 2026-03-31 | [X-World: Controllable Ego-Centric Multi-Camera World Models for Scalable End-to-End Driving](https://arxiv.org/abs/2603.19979v2) | driving world model |
| 2026-03-31 | [InCoder-32B: Code Foundation Model for Industrial Scenarios](https://arxiv.org/abs/2603.16790v3) | industrial code LLM / from-scratch pretraining, annealing, 128K mid-training and execution-grounded post-training |
| 2026-03-31 | [Xuanwu: Evolving General Multimodal Models into an Industrial-Grade Foundation for Content Ecosystems](https://arxiv.org/abs/2603.29211v1) | content-moderation VLM / progressive pretraining, mid-training and post-training with data curation |
| 2026-03-30 | [Synergy: A Next-Generation General-Purpose Agent for Open Agentic Web](https://arxiv.org/abs/2603.28428v1) | general-purpose web agent |
| 2026-03-30 | [MOSS-VoiceGenerator: Create Realistic Voices with Natural Language Descriptions](https://arxiv.org/abs/2603.28086v1) | audio / controllable voice generation |
| 2026-03-30 | [Marco DeepResearch: Unlocking Efficient Deep Research Agents via Verification-Centric Design](https://arxiv.org/abs/2603.28376v1) | deep-research agent / verification-driven post-training |
| 2026-03-30 | [Towards Privacy-Preserving LLM Inference via Covariant Obfuscation (Technical Report)](https://arxiv.org/abs/2603.01499v2) | LLM inference / compression |
| 2026-03-30 | [DreamLite: A Lightweight On-Device Unified Model for Image Generation and Editing](https://arxiv.org/abs/2603.28713v1) | on-device unified image generation and editing diffusion model / progressive pretraining, SFT, RL and distillation |
| 2026-03-29 | [KAT-Coder-V2 Technical Report](https://arxiv.org/abs/2603.27703v1) | code / software agent |
| 2026-03-29 | [LongCat-Next: Lexicalizing Modalities as Discrete Tokens](https://arxiv.org/abs/2603.27538v1) | multimodal tokenization |
| 2026-03-29 | [Building a Turkish Large Language Model via Continual Pre-Training and Parameter-Efficient Adaptation](https://aclanthology.org/2026.sigturk-1.17/) | Turkish LLM / continual pretraining, LoRA instruction tuning and model merging |
| 2026-03-29 | [MaiBERT: A Pre-training Corpus and Language Model for Low-Resourced Maithili Language](https://aclanthology.org/2026.loreslm-1.38/) | Maithili language encoder / masked language pretraining and supervised text classification |
| 2026-03-29 | [NE-BERT: A Multilingual Language Model for Nine Northeast Indian Languages](https://aclanthology.org/2026.loreslm-1.1/) | multilingual encoder / masked language pretraining and supervised tagging adaptation |
| 2026-03-28 | [Falcon Perception](https://arxiv.org/abs/2603.27365v1) | multimodal perception / detection segmentation and OCR |
| 2026-03-28 | [daVinci-LLM:Towards the Science of Pretraining](https://arxiv.org/abs/2603.27164v1) | fully open 3B LLM / from-scratch 8T-token pretraining with two-stage adaptive curriculum |
| 2026-03-27 | [AMALIA Technical Report: A Fully Open Source Large Language Model for European Portuguese](https://arxiv.org/abs/2603.26511v1) | LLM training / alignment |
| 2026-03-26 | [Composer 2 Technical Report](https://arxiv.org/abs/2603.24477v2) | agent / deep research |
| 2026-03-26 | [StreamingClaw Technical Report](https://arxiv.org/abs/2603.22120v2) | robotics / VLA |
| 2026-03-26 | [SportSkills: Physical Skill Learning from Sports Instructional Videos](https://arxiv.org/abs/2603.25163v1) | visual foundation-model adaptation / sports skill representation learning |
| 2026-03-25 | [Xiaomi-Robotics-0: An Open-Sourced Vision-Language-Action Model with Real-Time Execution](https://arxiv.org/abs/2602.12684v2) | robotics / VLA |
| 2026-03-24 | [Mi:dm K 2.5 Pro](https://arxiv.org/abs/2603.18788v2) | Korean enterprise reasoning LLM / depth-upscaled pretraining, 128K context extension, reasoning SFT and async RL |
| 2026-03-23 | [Early Discoveries of Algorithmist I: Promise of Provable Algorithm Synthesis at Scale](https://arxiv.org/abs/2603.22363v1) | research agent / algorithm synthesis |
| 2026-03-23 | [AdditiveLLM2: A Multi-modal Large Language Model for Additive Manufacturing](https://arxiv.org/abs/2603.22017v1) | manufacturing multimodal LLM / text and figure pretraining followed by instruction tuning |
| 2026-03-23 | [AngelSlim: A more accessible, comprehensive, and efficient toolkit for large model compression](https://arxiv.org/abs/2602.21233v3) | audio / speech model |
| 2026-03-22 | [SleepVLM: Explainable and Rule-Grounded Sleep Staging via a Vision-Language Model](https://arxiv.org/abs/2603.26738v1) | sleep-staging vision-language model / waveform pretraining, rule-grounded SFT and rejection sampling |
| 2026-03-22 | [Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation](https://arxiv.org/abs/2603.19220v2) | agentic LLM / post-training |
| 2026-03-22 | [Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998v2) | video-action world model / robot control |
| 2026-03-22 | [LongCat-Flash-Prover: Advancing Native Formal Reasoning via Agentic Tool-Integrated Reinforcement Learning](https://arxiv.org/abs/2603.21065v1) | formal-reasoning 560B MoE LLM / hybrid-expert trajectory synthesis, iterative SFT and HisPO agentic RL |
| 2026-03-21 | [MzansiText and MzansiLM: An Open Corpus and Decoder-Only Language Model for South African Languages](https://arxiv.org/abs/2603.20732v1) | South African multilingual LM / scratch pretraining and task-specific versus multilingual instruction tuning |
| 2026-03-20 | [Diffutron: A Masked Diffusion Language Model for Turkish Language](https://arxiv.org/abs/2603.20466v1) | Turkish masked diffusion LM / continual pretraining and two-stage instruction SFT |
| 2026-03-20 | [Leum-VL Technical Report](https://arxiv.org/abs/2603.20354v1) | multimodal / VLM |
| 2026-03-20 | [BEAVER: A Training-Free Hierarchical Prompt Compression Method via Structure-Aware Page Selection](https://arxiv.org/abs/2603.19635v1) | prompt compression |
| 2026-03-20 | [MOSS-TTSD: Text to Spoken Dialogue Generation](https://arxiv.org/abs/2603.19739v1) | audio / long-form spoken dialogue generation |
| 2026-03-20 | [DLLM Agent: See Farther, Run Faster](https://arxiv.org/abs/2602.07451v3) | diffusion LLM agent / agent-oriented fine-tuning |
| 2026-03-20 | [MOSS-TTS Technical Report](https://arxiv.org/abs/2603.18090v2) | audio / speech model |
| 2026-03-20 | [The Art of Efficient Reasoning: Data, Reward, and Optimization](https://arxiv.org/abs/2602.20945v3) | efficient reasoning |
| 2026-03-19 | [BubbleRAG: Evidence-Driven Retrieval-Augmented Generation for Black-Box Knowledge Graphs](https://arxiv.org/abs/2603.20309v1) | RAG |
| 2026-03-19 | [ClawTrap: A MITM-Based Red-Teaming Framework for Real-World OpenClaw Security Evaluation](https://arxiv.org/abs/2603.18762v1) | agent security / red-teaming |
| 2026-03-19 | [Memento-Skills: Let Agents Design Agents](https://arxiv.org/abs/2603.18743v1) | agent / skill design |
| 2026-03-19 | [Responsible AI Technical Report](https://arxiv.org/abs/2509.20057v4) | AI safety / guardrails |
| 2026-03-19 | [Mobile-VideoGPT: Fast and Accurate Model for Mobile Video Understanding](https://arxiv.org/abs/2503.21782v2) | video understanding / efficient VLM |
| 2026-03-19 | [SQL-Commenter: Aligning Large Language Models for SQL Comment Generation with Direct Preference Optimization](https://arxiv.org/abs/2603.18606v1) | SQL documentation LLM / domain continued pretraining, comment SFT and preference optimization |
| 2026-03-19 | [Multimodal OCR: Parse Anything from Documents](https://arxiv.org/abs/2603.13032v2) | document OCR VLM / staged pretraining on PDF, webpage and SVG data with SFT |
| 2026-03-18 | [Memory Bear AI Memory Science Engine for Multimodal Affective Intelligence: A Technical Report](https://arxiv.org/abs/2603.22306v1) | audio / speech model |
| 2026-03-18 | [EDM-ARS: A Domain-Specific Multi-Agent System for Automated Educational Data Mining Research](https://arxiv.org/abs/2603.18273v1) | agent / deep research |
| 2026-03-18 | [CytoSyn: a Foundation Diffusion Model for Histopathology -- Tech Report](https://arxiv.org/abs/2603.18089v1) | histopathology diffusion foundation model |
| 2026-03-18 | [CRE-T1 Preview Technical Report: Beyond Contrastive Learning for Reasoning-Intensive Retrieval](https://arxiv.org/abs/2603.17387v1) | LLM inference / compression |
| 2026-03-18 | [Ruyi2.5 Technical Report](https://arxiv.org/abs/2603.17311v1) | multimodal / VLM |
| 2026-03-18 | [A Multimodal Large Language Model for Japanese Chart and Table Understanding](https://jp.ricoh.com/-/Media/Ricoh/Sites/jp_ricoh/technology/techreport/48/pdf/RTR48a06.pdf) | Japanese document LMM / synthetic chart-table data and three-stage multimodal adaptation |
| 2026-03-17 | [IQuest-Coder-V1 Technical Report](https://arxiv.org/abs/2603.16733v1) | code / software agent |
| 2026-03-17 | [ExpressMind: A Multimodal Pretrained Large Language Model for Expressway Operation](https://arxiv.org/abs/2603.16495v1) | expressway multimodal LLM / domain pretraining and response-masked full-parameter SFT |
| 2026-03-17 | [Fanar 2.0: Arabic Generative AI Stack](https://arxiv.org/abs/2603.16397v1) | Arabic-centric LLM and multimodal stack / recipe-based continual pretraining, SFT, context adaptation and DPO |
| 2026-03-17 | [NeuronSpark: A Spiking Neural Network Language Model with Selective State Space Dynamics](https://arxiv.org/abs/2603.16148v1) | spiking language model / autoregressive pretraining and conversational SFT |
| 2026-03-16 | [Attention Residuals](https://arxiv.org/abs/2603.15031v1) | attention architecture |
| 2026-03-16 | [Chart-R1: Chain-of-Thought Supervision and Reinforcement for Advanced Chart Reasoner](https://arxiv.org/abs/2507.15509v3) | chart reasoning / VLM |
| 2026-03-16 | [GLM-OCR Technical Report](https://arxiv.org/abs/2603.10910v2) | OCR / document understanding |
| 2026-03-16 | [Covo-Audio Technical Report](https://arxiv.org/abs/2602.09823v2) | audio / speech model |
| 2026-03-16 | [SoulX-Singer: Towards High-Quality Zero-Shot Singing Voice Synthesis](https://arxiv.org/abs/2602.07803v2) | singing voice synthesis |
| 2026-03-16 | [A Family of LLMs Liberated from Static Vocabularies](https://arxiv.org/abs/2603.15953v1) | tokenizer-free byte-level LLM family / HAT conversion of Llama 3.1 and from-scratch pretraining |
| 2026-03-14 | [Colon-X: Advancing Intelligent Colonoscopy toward Clinical Reasoning](https://arxiv.org/abs/2512.03667v2) | medical multimodal reasoning |
| 2026-03-14 | [Penguin-VL: Exploring the Efficiency Limits of VLM with LLM-based Vision Encoders](https://arxiv.org/abs/2603.06569v2) | multimodal / VLM |
| 2026-03-14 | [VIBEVOICE-ASR Technical Report](https://arxiv.org/abs/2601.18184v2) | audio / speech model |
| 2026-03-13 | [Uni-Parser Technical Report](https://arxiv.org/abs/2512.15098v4) | OCR / document understanding |
| 2026-03-13 | [Omni-Video: Democratizing Unified Video Understanding and Generation](https://arxiv.org/abs/2507.06119v4) | video generation / unified multimodal model |
| 2026-03-13 | [Omni-Video 2: Scaling MLLM-Conditioned Diffusion for Unified Video Generation and Editing](https://arxiv.org/abs/2602.08820v2) | video generation / editing |
| 2026-03-12 | [OmniStream: Mastering Perception, Reconstruction and Action in Continuous Streams](https://arxiv.org/abs/2603.12265v1) | continuous-stream multimodal model |
| 2026-03-12 | [Tiny Aya: Bridging Scale and Multilingual Depth](https://arxiv.org/abs/2603.11510v1) | multilingual LLM / from-scratch pretraining and regional post-training |
| 2026-03-12 | [$Ψ_0$: An Open Foundation Model Towards Universal Humanoid Loco-Manipulation](https://arxiv.org/abs/2603.12263v1) | humanoid foundation policy / egocentric human-video pretraining and humanoid action-expert post-training |
| 2026-03-11 | [Continued Pretraining for Low-Resource Swahili ASR: Achieving State-of-the-Art Performance with Minimal Labeled Data](https://arxiv.org/abs/2603.11378v1) | Swahili ASR model / pseudo-labeled continued pretraining and labeled speech fine-tuning |
| 2026-03-11 | [Uni-ASR: Unified LLM-Based Architecture for Non-Streaming and Streaming Automatic Speech Recognition](https://arxiv.org/abs/2603.11123v1) | Chinese-English speech LLM / audio encoder adaptation and five-stage supervised fine-tuning |
| 2026-03-11 | [FireRedASR2S: A State-of-the-Art Industrial-Grade All-in-One Automatic Speech Recognition System](https://arxiv.org/abs/2603.10420v1) | audio / speech model |
| 2026-03-11 | [Fish Audio S2 Technical Report](https://arxiv.org/abs/2603.08823v2) | audio / speech model |
| 2026-03-11 | [Qianfan-OCR: A Unified End-to-End Model for Document Intelligence](https://arxiv.org/abs/2603.13398v1) | document-intelligence VLM / OCR-centric pretraining and layout-reasoning SFT |
| 2026-03-11 | [MedMO: Grounding and Understanding Multimodal Large Language Model for Medical Images](https://arxiv.org/abs/2602.06965v2) | medical MLLM / cross-modal pretraining, multi-task instruction tuning and grounding-aware RLVR |
| 2026-03-10 | [Sabiá-4 Technical Report](https://arxiv.org/abs/2603.10213v1) | Portuguese/legal LLM / continued pretraining and alignment |
| 2026-03-10 | [InternVL-U: Democratizing Unified Multimodal Models for Understanding, Reasoning, Generation and Editing](https://arxiv.org/abs/2603.09877v1) | multimodal / VLM |
| 2026-03-10 | [Covenant-72B: Pre-Training a 72B LLM with Trustless Peers Over-the-Internet](https://arxiv.org/abs/2603.08163v2) | LLM pretraining / decentralized training infrastructure |
| 2026-03-10 | [AlphaApollo: A System for Deep Agentic Reasoning](https://arxiv.org/abs/2510.06261v2) | agentic reasoning system |
| 2026-03-10 | [Scalable Training of Mixture-of-Experts Models with Megatron Core](https://arxiv.org/abs/2603.07685v2) | MoE training infrastructure |
| 2026-03-09 | [IronEngine: Towards General AI Assistant](https://arxiv.org/abs/2603.08425v1) | AI assistant / agent |
| 2026-03-09 | [From Reactive to Map-Based AI: Tuned Local LLMs for Semantic Zone Inference in Object-Goal Navigation](https://arxiv.org/abs/2603.08086v1) | object-goal navigation / LLM |
| 2026-03-09 | [Decomposition-Driven Multi-Table Retrieval and Reasoning for Numerical Question Answering](https://arxiv.org/abs/2603.07950v1) | LLM inference system / multi-table retrieval and programmatic reasoning |
| 2026-03-09 | [RedSage: A Cybersecurity Generalist LLM](https://arxiv.org/abs/2601.22159v2) | cybersecurity LLM / domain continual pretraining and agentic multi-turn SFT |
| 2026-03-08 | [VIVECaption: A Split Approach to Caption Quality Improvement](https://arxiv.org/abs/2603.07401v1) | image/video generation data |
| 2026-03-06 | [Open-Sourcing Sarvam 30B and 105B](https://www.sarvam.ai/blogs/sarvam-30b-105b) | multilingual reasoning MoE LLM / from-scratch pretraining, agentic SFT and asynchronous GRPO |
| 2026-03-05 | [A Simple Baseline for Unifying Understanding, Generation, and Editing via Vanilla Next-token Prediction](https://arxiv.org/abs/2603.04980v1) | unified multimodal generation |
| 2026-03-05 | [Privacy-Aware Camera 2.0 Technical Report](https://arxiv.org/abs/2603.04775v1) | visual foundation-model system / privacy-preserving edge-cloud perception and reconstruction |
| 2026-03-04 | [Phi-4-reasoning-vision-15B Technical Report](https://arxiv.org/abs/2603.03975v1) | multimodal / VLM |
| 2026-03-04 | [Helios: Real Real-Time Long Video Generation Model](https://arxiv.org/abs/2603.04379v1) | video generation / autoregressive diffusion |
| 2026-03-04 | [Yuan3.0 Ultra: A Trillion-Parameter Enterprise-Oriented MoE LLM](https://github.com/Yuan-lab-LLM/Yuan3.0-Ultra/blob/main/Docs/Yuan3.0_Ultra%20Paper.pdf) | trillion-parameter MoE LLM / pretraining pruning and fast-thinking RL |
| 2026-03-04 | [BOTANIC-0: a series of foundation models for plant genomic data](https://www.biorxiv.org/content/10.64898/2026.02.23.706817v2) | genomic foundation-model pretraining / masked-language training and parameter-efficient adaptation |
| 2026-03-03 | [Kling-MotionControl Technical Report](https://arxiv.org/abs/2603.03160v1) | video generation / understanding |
| 2026-03-03 | [AgentAssay: Token-Efficient Regression Testing for Non-Deterministic AI Agent Workflows](https://arxiv.org/abs/2603.02601v1) | agent testing / evaluation |
| 2026-03-03 | [xLLM Technical Report](https://arxiv.org/abs/2510.14686v2) | LLM inference framework |
| 2026-03-03 | [Quantization-Aware Distillation for NVFP4 Inference Accuracy Recovery](https://arxiv.org/abs/2601.20088v3) | multimodal / VLM |
| 2026-03-03 | [Tucano 2 Cool: Better Open Source LLMs for Portuguese](https://arxiv.org/abs/2603.03543v1) | Portuguese open LLM suite / pretraining, continual pretraining, SFT and preference training |
| 2026-03-02 | [FireRed-OCR Technical Report](https://arxiv.org/abs/2603.01840v1) | OCR / document understanding |
| 2026-03-02 | [TransactionGPT](https://arxiv.org/abs/2511.08939v2) | tabular / transaction foundation model |
| 2026-03-02 | [Building a Strong Instruction Language Model for a Less-Resourced Language](https://arxiv.org/abs/2603.01691v1) | Slovene LLM / three-stage continual pretraining of Gemma 3 and two-stage SFT |
| 2026-03-01 | [MM-DeepResearch: A Simple and Effective Multimodal Agentic Search Baseline](https://arxiv.org/abs/2603.01050v1) | multimodal deep research |
| 2026-02-28 | [Qwen3-Coder-Next Technical Report](https://arxiv.org/abs/2603.00729v1) | code / software agent |
| 2026-02-28 | [MiniCPM-SALA: Hybridizing Sparse and Linear Attention for Efficient Long-Context Modeling](https://arxiv.org/abs/2602.11761v2) | long-context / linear attention |
| 2026-02-27 | [Architecture-Aware LLM Inference Optimization on AMD Instinct GPUs: A Comprehensive Benchmark and Deployment Study](https://arxiv.org/abs/2603.10031v1) | LLM inference optimization |
| 2026-02-26 | [Distributed LLM Pretraining During Renewable Curtailment Windows: A Feasibility Study](https://arxiv.org/abs/2602.22760v1) | LLM training / alignment |
| 2026-02-26 | [Ruyi2 Technical Report](https://arxiv.org/abs/2602.22543v1) | multimodal / VLM |
| 2026-02-26 | [GigaBrain-0.5M*: a VLA That Learns From World Model-Based Reinforcement Learning](https://arxiv.org/abs/2602.12099v2) | VLA foundation policy / large-scale robot-data pretraining and world-model-conditioned RL |
| 2026-02-24 | [Unseen-Codebases-Domain Data Synthesis and Training Based on Code Graphs](https://arxiv.org/abs/2602.20799v1) | repository-specific code LLMs / dependency-aware continued pretraining and graph-grounded SFT |
| 2026-02-24 | [AnimeAgent: Is the Multi-Agent via Image-to-Video models a Good Disney Storytelling Artist?](https://arxiv.org/abs/2602.20664v1) | multi-agent video storytelling |
| 2026-02-24 | [AWCP: A Workspace Delegation Protocol for Deep-Engagement Collaboration across Remote Agents](https://arxiv.org/abs/2602.20493v1) | remote agent collaboration protocol |
| 2026-02-24 | [GLM-5: from Vibe Coding to Agentic Engineering](https://arxiv.org/abs/2602.15763v2) | agentic LLM / pretraining and post-training |
| 2026-02-24 | [UI-Venus-1.5 Technical Report](https://arxiv.org/abs/2602.09082v2) | robotics / VLA |
| 2026-02-24 | [SWE-Master: Unleashing the Potential of Software Engineering Agents via Post-Training](https://arxiv.org/abs/2602.03411v2) | agent / deep research |
| 2026-02-23 | [LocateAnything3D: Vision-Language 3D Detection with Chain-of-Sight](https://arxiv.org/abs/2511.20648v2) | 3D detection / VLM |
| 2026-02-23 | [Step 3.5 Flash: Open Frontier-Level Intelligence with 11B Active Parameters](https://arxiv.org/abs/2602.10604v2) | LLM / foundation model |
| 2026-02-22 | [GenesisGeo: Technical Report](https://arxiv.org/abs/2509.21896v2) | geometry reasoning / VLM |
| 2026-02-21 | [Habilis-$β$: A Fast-Motion and Long-Lasting On-Device Vision-Language-Action Model](https://arxiv.org/abs/2602.18813v1) | on-device VLA / language-free play-data pretraining, cyclic-demo post-training and rectified-flow distillation |
| 2026-02-19 | [Arcee Trinity Large Technical Report](https://arxiv.org/abs/2602.17004v1) | LLM / foundation model |
| 2026-02-18 | [Scaling Open Discrete Audio Foundation Models with Interleaved Semantic, Acoustic, and Text Tokens](https://arxiv.org/abs/2602.16687v1) | discrete audio foundation models / interleaved speech-text pretraining and speech translation fine-tuning |
| 2026-02-17 | [Language and Geometry Grounded Sparse Voxel Representations for Holistic Scene Understanding](https://arxiv.org/abs/2602.15734v1) | 3D scene understanding |
| 2026-02-17 | [LuxMT Technical Report](https://arxiv.org/abs/2602.15506v1) | domain / multilingual LLM |
| 2026-02-17 | [World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922v1) | robot world-action foundation model / video-action pretraining and task-specific post-training |
| 2026-02-16 | [How to Train Your Long-Context Visual Document Model](https://arxiv.org/abs/2602.15257v1) | long-context document VLM / multimodal continued pretraining and document instruction tuning |
| 2026-02-16 | [Image Generation with a Sphere Encoder](https://arxiv.org/abs/2602.15030v1) | image generation |
| 2026-02-16 | [PAct: Part-Decomposed Single-View Articulated Object Generation](https://arxiv.org/abs/2602.14965v1) | articulated object generation |
| 2026-02-16 | [EmbeWebAgent: Embedding Web Agents into Any Customized UI](https://arxiv.org/abs/2602.14865v1) | web agent / GUI agent |
| 2026-02-16 | [Frontier AI Risk Management Framework in Practice: A Risk Analysis Technical Report v1.5](https://arxiv.org/abs/2602.14457v1) | frontier AI risk management |
| 2026-02-16 | [The Joy and Pain of Training an LLM from Scratch: A Technical Report on the Development of the Zagreus and Nesso Model Families](https://github.com/mii-llm/zagreus-nesso-slm/blob/49e1b232ffde307e63370842d635e47b4f906452/README.md) | bilingual compact LLM / from-scratch pretraining and instruction post-training |
| 2026-02-16 | [DM0: An Embodied-Native Vision-Language-Action Model towards Physical AI](https://arxiv.org/abs/2602.14974v1) | embodied foundation model / unified VLM-action pretraining, mid-training and post-training |
| 2026-02-15 | [Eureka-Audio: Triggering Audio Intelligence in Compact Language Models](https://arxiv.org/abs/2602.13954v1) | audio / compact audio language model |
| 2026-02-15 | [EuroMoE-2.6B-A0.6B: Technical Report](https://github.com/deep-spin/EuroMoE/blob/0fc649bb8177188cb3700dc3abbd4fdfdbadbaea/EuroMoE-2.6B-A0.6B-report.pdf) | multilingual MoE LLM / 8T-token pretraining and EuroBlocks SFT |
| 2026-02-13 | [FiMI: A Domain-Specific Language Model for Indian Finance Ecosystem](https://arxiv.org/abs/2602.05794v2) | domain / multilingual LLM |
| 2026-02-13 | [RynnBrain: Open Embodied Foundation Models](https://arxiv.org/abs/2602.14979v1) | embodied foundation model / multimodal pretraining and post-training |
| 2026-02-13 | [DeepGen 1.0: A Lightweight Unified Multimodal Model for Advancing Image Generation and Editing](https://arxiv.org/abs/2602.12205v2) | unified multimodal / image generation and editing |
| 2026-02-13 | [Nanbeige4.1-3B: A Small General Model that Reasons, Aligns, and Acts](https://arxiv.org/abs/2602.13367v1) | small general LLM / reasoning, alignment and agentic post-training |
| 2026-02-12 | [LDA-1B: Scaling Latent Dynamics Action Model via Universal Embodied Data Ingestion](https://arxiv.org/abs/2602.12215v1) | embodied action model / latent dynamics pretraining and target-robot fine-tuning |
| 2026-02-12 | [DeepSight: An All-in-One LM Safety Toolkit](https://arxiv.org/abs/2602.12092v1) | LM safety toolkit |
| 2026-02-12 | [HoloBrain-0 Technical Report](https://arxiv.org/abs/2602.12062v1) | robotics / VLA |
| 2026-02-12 | [Scaling Model and Data for Multilingual Machine Translation with Open Large Language Models](https://arxiv.org/abs/2602.11961v1) | multilingual translation LLMs / monolingual and parallel continual pretraining followed by translation SFT |
| 2026-02-12 | [ABot-N0: Technical Report on the VLA Foundation Model for Versatile Embodied Navigation](https://arxiv.org/abs/2602.11598v1) | robotics / VLA |
| 2026-02-12 | [MOSS-Audio-Tokenizer: Scaling Audio Tokenizers for Future Audio Foundation Models](https://arxiv.org/abs/2602.10934v2) | audio tokenizer / foundation-model infrastructure |
| 2026-02-12 | [Singpath-VL Technical Report](https://arxiv.org/abs/2602.09523v2) | multimodal / VLM |
| 2026-02-11 | [Scaling Towards the Information Boundary of Instruction Sets: The Infinity Instruct Subject Technical Report](https://arxiv.org/abs/2507.06968v4) | instruction data / LLM fine-tuning |
| 2026-02-11 | [A.X K1 Technical Report](https://arxiv.org/abs/2601.09200v5) | LLM inference / compression |
| 2026-02-11 | [Scaling Embeddings Outperforms Scaling Experts in Language Models](https://arxiv.org/abs/2601.21204v2) | LongCat-Flash-Lite sparse LLM / n-gram embedding scaling, 11T pretraining, 1.5T mid-training and SFT |
| 2026-02-10 | [MOVA: Towards Scalable and Synchronized Video-Audio Generation](https://arxiv.org/abs/2602.08794v2) | video-audio generation |
| 2026-02-10 | [ALIVE: Animate Your World with Lifelike Audio-Video Generation](https://arxiv.org/abs/2602.08682v2) | audio-video generation |
| 2026-02-10 | [Hunyuan-GameCraft-2: Instruction-following Interactive Game World Model](https://arxiv.org/abs/2511.23429v2) | interactive world model / video generation |
| 2026-02-09 | [iGRPO: Self-Feedback-Driven LLM Reasoning](https://arxiv.org/abs/2602.09000v1) | LLM reasoning |
| 2026-02-09 | [Bolmo: Byteifying the Next Generation of Language Models](https://arxiv.org/abs/2512.15586v2) | byte-level LLM / byteification and distillation |
| 2026-02-06 | [Lemon Agent Technical Report](https://arxiv.org/abs/2602.07092v1) | agent / deep research |
| 2026-02-06 | [MeDocVL: A Visual Language Model for Medical Document Understanding and Parsing](https://arxiv.org/abs/2602.06402v1) | medical VLM / document understanding |
| 2026-02-06 | [AgentCPM-Explore: Realizing Long-Horizon Deep Exploration for Edge-Scale Agents](https://arxiv.org/abs/2602.06485v1) | deep-research agent / SFT, model merging and RL |
| 2026-02-06 | [AgentCPM-Report: Interleaving Drafting and Deepening for Open-Ended Deep Research](https://arxiv.org/abs/2602.06540v1) | deep-research agent / SFT and multi-stage RL |
| 2026-02-06 | [Yunjue Agent Tech Report: A Fully Reproducible, Zero-Start In-Situ Self-Evolving Agent System for Open-Ended Tasks](https://arxiv.org/abs/2601.18226v2) | self-evolving agent |
| 2026-02-06 | [DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949v1) | robot world model / egocentric human-video pretraining, robot post-training and real-time distillation |
| 2026-02-06 | [Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making](https://arxiv.org/abs/2602.06570v1) | medical LLM / task-specialist RL, offline policy fusion and multi-teacher on-policy distillation |
| 2026-02-05 | [Orthogonal Model Merging](https://arxiv.org/abs/2602.05943v1) | model merging |
| 2026-02-05 | [EuroLLM-22B: Technical Report](https://arxiv.org/abs/2602.05879v1) | LLM training / alignment |
| 2026-02-05 | [Bagpiper: Solving Open-Ended Audio Tasks via Rich Captions](https://arxiv.org/abs/2602.05220v1) | audio language model / connector warmup, interleaved pretraining and caption SFT |
| 2026-02-04 | [ARC-AGI-2 Technical Report](https://arxiv.org/abs/2603.06590v1) | symbolic reasoning / transformer system |
| 2026-02-04 | [Locas: Your Models are Principled Initializers of Locally-Supported Parametric Memories](https://arxiv.org/abs/2602.05085v1) | LLM memory / parametric memory |
| 2026-02-04 | [Knowing When to Answer: Adaptive Confidence Refinement for Reliable Audio-Visual Question Answering](https://arxiv.org/abs/2602.04924v1) | audio-visual QA |
| 2026-02-04 | [ERNIE 5.0 Technical Report](https://arxiv.org/abs/2602.04705v1) | multimodal / VLM |
| 2026-02-04 | [OpenOneRec Technical Report](https://arxiv.org/abs/2512.24762v2) | recommendation / generative foundation model |
| 2026-02-04 | [OCRVerse: Towards Holistic OCR in End-to-End Vision-Language Models](https://arxiv.org/abs/2601.21639v2) | OCR / document understanding |
| 2026-02-03 | [Quantization Meets Projection: A Happy Marriage for Approximate k-Nearest Neighbor Search](https://arxiv.org/abs/2411.06158v4) | retrieval / vector search infrastructure |
| 2026-02-03 | [Kimi K2: Open Agentic Intelligence](https://arxiv.org/abs/2507.20534v2) | agentic LLM / MoE |
| 2026-02-03 | [HyperOffload: Graph-Driven Hierarchical Memory Management for Large Language Models on SuperNode Architectures](https://arxiv.org/abs/2602.00748v2) | LLM memory / offload |
| 2026-02-03 | [DuoGen: Towards General Purpose Interleaved Multimodal Generation](https://arxiv.org/abs/2602.00508v2) | multimodal generation |
| 2026-02-02 | [OneMall: One Architecture, More Scenarios -- End-to-End Generative Recommender Family at Kuaishou E-Commerce](https://arxiv.org/abs/2601.21770v2) | generative recommendation MoE / semantic tokenization, autoregressive pretraining and ranking-reward RL |
| 2026-02-02 | [Dicta-LM 3.0: Advancing The Frontier of Hebrew Sovereign LLMs](https://arxiv.org/abs/2602.02104v1) | Hebrew sovereign LLM family / continued pretraining, long-context extension and SFT-DPO-GRPO |
| 2026-02-01 | [ConsensusDrop: Fusing Visual and Cross-Modal Saliency for Efficient Vision Language Models](https://arxiv.org/abs/2602.00946v1) | efficient VLM |
| 2026-02-01 | [LongCat-Flash-Thinking-2601 Technical Report](https://arxiv.org/abs/2601.16725v2) | agent / deep research |
| 2026-01-31 | [ACE-Step 1.5: Pushing the Boundaries of Open-Source Music Generation](https://arxiv.org/abs/2602.00744v1) | music generation / foundation pretraining, omni-task fine-tuning, high-fidelity SFT and distillation |
| 2026-01-31 | [High-Fidelity Generative Audio Compression at 0.275kbps](https://arxiv.org/abs/2602.00648v1) | audio / neural codec |
| 2026-01-30 | [Qwen3-ASR Technical Report](https://arxiv.org/abs/2601.21337v2) | audio / speech model |
| 2026-01-29 | [GeoNorm: Unify Pre-Norm and Post-Norm with Geodesic Optimization](https://arxiv.org/abs/2601.22095v1) | normalization / optimization |
| 2026-01-28 | [Llama-3.1-FoundationAI-SecurityLLM-Reasoning-8B Technical Report](https://arxiv.org/abs/2601.21051v1) | domain / security / legal LLM |
| 2026-01-28 | [Efficient Autoregressive Video Diffusion with Dummy Head](https://arxiv.org/abs/2601.20499v1) | video diffusion |
| 2026-01-28 | [TeleStyle: Content-Preserving Style Transfer in Images and Videos](https://arxiv.org/abs/2601.20175v1) | image/video stylization |
| 2026-01-28 | [Advancing Open-source World Models](https://arxiv.org/abs/2601.20540v1) | interactive world model / video generation |
| 2026-01-27 | [Yunque DeepResearch Technical Report](https://arxiv.org/abs/2601.19578v1) | agent / deep research |
| 2026-01-27 | [Innovator-VL: A Multimodal Large Language Model for Scientific Discovery](https://arxiv.org/abs/2601.19325v1) | scientific-discovery MLLM |
| 2026-01-27 | [Youtu-VL: Unleashing Visual Potential via Unified Vision-Language Supervision](https://arxiv.org/abs/2601.19798v1) | multimodal foundation model / unified vision-language autoregressive training |
| 2026-01-27 | [iFSQ: Improving FSQ for Image Generation with 1 Line of Code](https://arxiv.org/abs/2601.17124v2) | image tokenizer |
| 2026-01-25 | [Masked Depth Modeling for Spatial Perception](https://arxiv.org/abs/2601.17895v1) | visual foundation model / depth perception |
| 2026-01-24 | [C-RADIOv4 (Tech Report)](https://arxiv.org/abs/2601.17237v1) | vision foundation model |
| 2026-01-23 | [Fast, faithful and photorealistic diffusion-based image super-resolution with enhanced Flow Map models](https://arxiv.org/abs/2601.16660v1) | image generation / super-resolution |
| 2026-01-23 | [EvoCUA: Evolving Computer Use Agents via Learning from Scalable Synthetic Experience](https://arxiv.org/abs/2601.15876v2) | computer-use agent / post-training |
| 2026-01-23 | [Stable-DiffCoder: Pushing the Frontier of Code Diffusion Large Language Model](https://arxiv.org/abs/2601.15892v2) | code diffusion LLM / block-diffusion continual pretraining and SFT on the Seed-Coder pipeline |
| 2026-01-22 | [Qwen3-TTS Technical Report](https://arxiv.org/abs/2601.15621v1) | audio / speech model |
| 2026-01-22 | [Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163v1) | robotics / world-action policy post-training |
| 2026-01-22 | [Mecellem Models: Turkish Models Trained from Scratch and Continually Pre-trained for the Legal Domain](https://arxiv.org/abs/2601.16018v1) | Turkish legal-domain encoders and decoders / from-scratch pretraining, retrieval post-training and four-phase CPT |
| 2026-01-21 | [Solving the Unsolvable: Inside Acuvity's Prompt Injection and Jailbreak Detection Model](https://acuvity.ai/wp-content/uploads/2026/01/Whitepaper-Solving-the-Unsolvable-Inside-Acuvitys-Prompt-Injection-and-Jailbreak-Detection-Model.pdf) | LLM safety / prompt-injection detection |
| 2026-01-21 | [Human detectors are surprisingly powerful reward models](https://arxiv.org/abs/2601.14037v2) | video generation / reward modeling |
| 2026-01-20 | [RoboBrain 2.5: Depth in Sight, Time in Mind](https://arxiv.org/abs/2601.14352v1) | robotics / VLA |
| 2026-01-20 | [Fun-Audio-Chat Technical Report](https://arxiv.org/abs/2512.20156v4) | audio / speech model |
| 2026-01-20 | [LightOnOCR: A 1B End-to-End Multilingual Vision-Language Model for State-of-the-Art OCR](https://arxiv.org/abs/2601.14251v1) | document OCR VLM / large-scale page pretraining and GRPO refinement |
| 2026-01-20 | [VoiceSculptor: Your Voice, Designed By You](https://arxiv.org/abs/2601.10629v2) | audio / speech model |
| 2026-01-20 | [Logics-STEM: Empowering LLM Reasoning via Failure-Driven Post-Training and Document Knowledge Enhancement](https://arxiv.org/abs/2601.01562v3) | STEM reasoning LLM / failure-driven post-training |
| 2026-01-19 | [Typhoon ASR Real-time: FastConformer-Transducer for Thai Automatic Speech Recognition](https://arxiv.org/abs/2601.13044v1) | audio / speech model |
| 2026-01-19 | [FRoM-W1: Towards General Humanoid Whole-Body Control with Language Instructions](https://arxiv.org/abs/2601.12799v1) | humanoid control / behavior foundation model |
| 2026-01-19 | [Qwen3-VL-Embedding and Qwen3-VL-Reranker: A Unified Framework for State-of-the-Art Multimodal Retrieval and Ranking](https://arxiv.org/abs/2601.04720v2) | multimodal retrieval / embedding and reranking |
| 2026-01-19 | [TranslateGemma Technical Report](https://arxiv.org/abs/2601.09012v3) | multimodal / VLM |
| 2026-01-18 | [QianfanHuijin Technical Report: A Novel Multi-Stage Training Paradigm for Finance Industrial LLMs](https://arxiv.org/abs/2512.24314v2) | finance domain LLM |
| 2026-01-17 | [SolarGPT-QA: A Domain-Adaptive Large Language Model for Educational Question Answering in Space Weather and Heliophysics](https://arxiv.org/abs/2601.12131v1) | heliophysics LLM / domain-adaptive pretraining and educational QA fine-tuning |
| 2026-01-17 | [MuseAgent-1: Interactive Grounded Multimodal Understanding of Music Scores and Performance Audio](https://arxiv.org/abs/2601.11968v1) | music-score/audio multimodal agent |
| 2026-01-17 | [openPangu-VL-7B: A Multi-Modal Large Language Model Designed and Optimized for Ascend NPUs](https://huggingface.co/FreedomIntelligence/openPangu-VL-7B/blob/1688f96fa70952f5a3d5d57af9410b4f8eca8d0a/doc/technical_report.pdf) | multimodal LLM / pretraining, post-training and Ascend infrastructure |
| 2026-01-15 | [BYOL: Bring Your Own Language Into LLMs](https://arxiv.org/abs/2601.10804v1) | low-resource LLM adaptation / bilingual continual pretraining and two-epoch instruction SFT |
| 2026-01-15 | [STEP3-VL-10B Technical Report](https://arxiv.org/abs/2601.09668v2) | multimodal / VLM |
| 2026-01-15 | [MoST: Mixing Speech and Text with Modality-Aware Mixture of Experts](https://arxiv.org/abs/2601.10272v1) | speech-text MoE LLM / ASR-TTS modality adaptation and speech-text instruction tuning |
| 2026-01-15 | [The Llama 4 Herd: Architecture, Training, Evaluation, and Deployment Notes](https://arxiv.org/abs/2601.11659v1) | multimodal MoE LLM family / pretraining, long-context mid-training, lightweight SFT, online RL and DPO |
| 2026-01-15 | [Kanana-2 개발기 (2): 개선된 post-training recipe를 중심으로](https://tech.kakao.com/posts/808) | multilingual MoE LLM family / 250B-token mid-training, SFT, parallel GRPO and model integration |
| 2026-01-14 | [Higher Satisfaction, Lower Cost: A Technical Report on How LLMs Revolutionize Meituan's Intelligent Interaction Systems](https://arxiv.org/abs/2510.13291v2) | LLM application system / agents |
| 2026-01-14 | [When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748v2) | agent systems |
| 2026-01-14 | [Distribution-Aligned Sequence Distillation for Superior Long-CoT Reasoning](https://arxiv.org/abs/2601.09088v1) | LLM post-training / distribution-aligned long-CoT sequence distillation |
| 2026-01-14 | [GLM-Image: Auto-regressive for Dense-knowledge and High-fidelity Image Generation](https://z.ai/blog/glm-image) | image-generation foundation model / autoregressive visual pretraining, flow-matching decoder training and decoupled GRPO post-training |
| 2026-01-13 | [Ministral 3](https://arxiv.org/abs/2601.08584v1) | small language model / LLM training |
| 2026-01-13 | [Qalb: Largest State-of-the-Art Urdu Large Language Model for 230M Speakers with Systematic Continued Pre-training](https://arxiv.org/abs/2601.08141v1) | Urdu LLM / continued pretraining of LLaMA 3.1 8B and instruction SFT |
| 2026-01-11 | [Solar Open Technical Report](https://arxiv.org/abs/2601.07022v1) | reasoning LM |
| 2026-01-11 | [LongEmotion: Measuring Emotional Intelligence of Large Language Models in Long-Context Interaction](https://arxiv.org/abs/2509.07403v2) | LLM inference system / long-context emotional reasoning with CoEM RAG and multi-agent enrichment |
| 2026-01-10 | [MITRA: A Large-Scale Parallel Corpus and Multilingual Pretrained Language Model for Machine Translation and Semantic Retrieval for Pāli, Sanskrit, Buddhist Chinese, and Tibetan](https://arxiv.org/abs/2601.06400v1) | classical Asian language model / multilingual continued pretraining, translation instruction tuning and retrieval adaptation |
| 2026-01-09 | [GR-Dexter Technical Report](https://arxiv.org/abs/2512.24210v2) | robotics / VLA |
| 2026-01-09 | [K-EXAONE Technical Report](https://arxiv.org/abs/2601.01739v2) | agent / deep research |
| 2026-01-08 | [QwenStyle: Content-Preserving Style Transfer with Qwen-Image-Edit](https://arxiv.org/abs/2601.06202v1) | image generation |
| 2026-01-08 | [GDPO: Group reward-Decoupled Normalization Policy Optimization for Multi-reward RL Optimization](https://arxiv.org/abs/2601.05242v1) | RL optimization |
| 2026-01-08 | [THaLLE-ThaiLLM: Domain-Specialized Small LLMs for Finance and Thai -- Technical Report](https://arxiv.org/abs/2601.04597v1) | domain / multilingual LLM |
| 2026-01-08 | [NorwAI's Large Language Models: Technical Report](https://arxiv.org/abs/2601.03034v2) | LLM training / alignment |
| 2026-01-08 | [MiMo-V2-Flash Technical Report](https://arxiv.org/abs/2601.02780v2) | agent / deep research |
| 2026-01-08 | [AMAP Agentic Planning Technical Report](https://arxiv.org/abs/2512.24957v2) | agentic planning LLM |
| 2026-01-07 | [ResTok: Learning Hierarchical Residuals in 1D Visual Tokenizers for Autoregressive Image Generation](https://arxiv.org/abs/2601.03955v1) | visual tokenizer |
| 2026-01-07 | [Back to Basics: Let Denoising Generative Models Denoise](https://arxiv.org/abs/2511.13720v2) | diffusion / generative model |
| 2026-01-07 | [Beyond Scaling: Measuring and Predicting the Upper Bound of Knowledge Retention in Language Model Pre-Training](https://arxiv.org/abs/2502.04066v7) | LLM pretraining / knowledge retention |
| 2026-01-07 | [HONEYBEE: Efficient Role-based Access Control for Vector Databases via Dynamic Partitioning[Technical Report]](https://arxiv.org/abs/2505.01538v3) | LLM RAG inference infrastructure / RBAC-aware vector-search partitioning |
| 2026-01-06 | [MMFormalizer: Multimodal Autoformalization in the Wild](https://arxiv.org/abs/2601.03017v1) | multimodal formalization |
| 2026-01-06 | [DoPE: Denoising Rotary Position Embedding](https://arxiv.org/abs/2511.09146v2) | LLM architecture / RoPE |
| 2026-01-05 | [MDAgent2: Large Language Model for Code Generation and Knowledge Q&A in Molecular Dynamics](https://arxiv.org/abs/2601.02075v1) | molecular dynamics LLM / domain continued pretraining and instruction tuning for simulation tasks |
| 2026-01-05 | [HyperCLOVA X 8B Omni](https://arxiv.org/abs/2601.01792v1) | multimodal / omni LLM |
| 2026-01-05 | [Context-aware Decoding Reduces Hallucination in Query-focused Summarization](https://arxiv.org/abs/2312.14335v3) | RAG / hallucination reduction |
| 2026-01-05 | [Falcon-H1R: Pushing the Reasoning Frontiers with a Hybrid Model for Efficient Test-Time Scaling](https://arxiv.org/abs/2601.02346v1) | reasoning LLM / SFT and RL |
| 2026-01-03 | [HyperCLOVA X 32B Think](https://arxiv.org/abs/2601.03286v1) | reasoning LLM |
| 2026-01-03 | [SongSage: A Large Musical Language Model with Lyric Generative Pre-training](https://arxiv.org/abs/2601.01153v1) | lyric-centric music LLM / continual pretraining on lyric corpus and instruction SFT |
| 2026-01-02 | [EXAONE 4.0: Unified Large Language Models Integrating Non-reasoning and Reasoning Modes](https://arxiv.org/abs/2507.11407v2) | multilingual LLM / pretraining, long-context extension and reasoning post-training |
| 2026-01-02 | [EXAONE 3.5: Series of Large Language Models for Real-world Use Cases](https://arxiv.org/abs/2412.04862v3) | bilingual LLM / two-stage pretraining and preference-aligned post-training |
| [ReMynd](https://remyndai.com) | Desktop app that gives your computer local photographic memory for you and your AI agents; works with Claude Code, Codex, or any MCP agent. | - |
