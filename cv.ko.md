# 성민규
**AI Research Engineer — 효율적 생성모델 추론 (양자화 · 캐싱 · 가속)**
Nota AI, Platform팀 (Quantizer) · 대한민국 · mingyu.sung@nota.ai
[github](https://github.com/Bluear7878) · [homepage](https://bluear7878.github.io) · [scholar](https://scholar.google.co.kr/citations?user=TZw2NQgAAAAJ) · [linkedin](https://www.linkedin.com/in/mingyu-sung-83040b192/)

- **관심 분야**: LLM·VLM·VLA·디퓨전 등 모델 종류에 관계없이 효율적 추론 — 양자화, KV-cache 압축, 캐시 가속, speculative decoding, 커널 최적화
- **학력**: 경북대학교 인공지능학 박사 (2026)
- **오픈소스**: Nunchaku CUDA 가속 엔진 (ICLR 2025 Spotlight) 핵심 기여자; Nunchaku, Hugging Face Transformers, ByteDance DreamO 등에 총 16개 PR 머지

Citations 60 · h-index 4 · i10-index 2 (as of 2026-12-21)

## Experience
- **AI Research Engineer — Platform팀 Quantizer 파트**, Nota AI (2026-02–present)
  - FuriosaAI 고객사 담당 Technical Lead (2026-04 ~ 현재): 고객사 기술 대응, 직접 개발한 양자화 툴 납품.
  - Nota LLM/VLM 양자화 플랫폼 개발: PTQ 알고리즘(GPTQ, AWQ, SmoothQuant, 회전 기반), KV-cache 양자화, 저비트 export(NVFP4, GGUF).
  - LLM·VLM·MoE·임베딩·비디오 디퓨전 모델의 지원 및 평가 범위 확장.
  - Intel Panther Lake AI PC 온디바이스 Qwen3.8-27B 추론 엔진 리드: llama.cpp 엔진 수정 (Vulkan kernel, speculative decoding)으로 stock llama.cpp 대비 decode 5.9배.
  - KV-cache eviction 연구 (RECAP-KV, ICLR 2027, 공동 제1저자): 128K 토큰에서 가장 강한 baseline 대비 prefill·scoring 시간 37–46% 단축, paged KV 저장 구조의 vLLM 시제품에서 검증.

## Education
- **박사 (Ph.D.)** in 인공지능학과, 경북대학교 (KNU) (2021-08–2026-02)
- **석사 (M.S.)** in 컴퓨터학부, 경북대학교 (KNU) (2019-09–2021-08)
- **학사 (B.S.)** in 컴퓨터학부, 경북대학교 (KNU) (2013-03–2019-08)

## Publications
- RECAP-KV: Single-Prefill Approximation of Reconstruction Importance for Reusable KV Cache Eviction. *International Conference on Learning Representations (ICLR)*, 2027. (게재 승인, 공동 제1저자)
- A Bi-Objective Framework for Scene Text Super-Resolution: Balancing Legibility and Fidelity. *Transactions on Machine Learning Research (TMLR)*, 2026. (게재 승인)
- Pose-Agnostic and Instance-Aware Test-Time Adaptation for Monocular Depth Estimation in IoT. *IEEE Internet of Things Journal*, 2026. (게재 승인)
- Memory- and Latency-Constrained Inference of Large Language Models via Adaptive Split Computing. *IEEE Transactions on Cloud Computing*, 2026. (Early Access 게재)
- H2-Cache: A Novel Hierarchical Dual-Stage Cache for High-Performance Acceleration of Generative Diffusion Models. *IEEE Open Journal of the Computer Society*, 2025.
- A Novel VLM-Guided Diffusion Model for Remote Sensing Image Super-Resolution. *IEEE Geoscience and Remote Sensing Letters*, 2025. (Best Paper Award, KNU-EE Research Congress)
- DeCo-MeSC: Deep Compression-Based Memory-Constrained Split Computing Framework for Cooperative Inference of Neural Network. *IEEE Transactions on Vehicular Technology*, 2025.
- Generative Diffusion Model-Based Deep Learning Framework for Remaining Useful Life Prediction. *IEEE Internet of Things Journal*, 2025. (공동 제1저자)
- Entropy-based sampling for efficient training of deep learning on CNC machining dataset. *Electronics Letters*, 2024.
- Probabilistic Classification Method of Spiking Neural Network Based on Multi-Labeling of Neurons. *Mathematics*, 2023.
- Training and Inference using Approximate Floating-Point Arithmetic for Energy Efficient Spiking Neural Network Processors. *ICEIC*, 2021.
- Training spiking neural networks with an adaptive leaky integrate-and-fire neuron. *IEEE ICCE-Asia*, 2020.

## Preprints
- Why Should the Server Do It All?: A Scalable, Versatile, and Model-Agnostic Framework for Server-Light DNN Inference over Massively Distributed Clients via Training-Free Intermediate Feature Compression. [arXiv:2511.11608](https://arxiv.org/abs/2511.11608), 2025.
- Range Asymmetric Numeral Systems-Based Lightweight Intermediate Feature Compression for Split Computing of Deep Neural Networks. [arXiv:2511.11664](https://arxiv.org/abs/2511.11664), 2025.

## Patents
- 무손실 압축 기법을 이용한 딥러닝 경량화 시스템 및 그 방법. *대한민국 특허 제10-3063258호* (2026-12-10 등록, 2022-04-29 출원). J.-M. Kang, M. Sung — 경북대학교 산학협력단

## Open Source
- **Nunchaku** (`nunchux-ai/nunchaku`) — Core Contributor · 2025 – 2026-02 · 9 merged PRs
  *4-bit 신경망용 CUDA 가속 엔진 (ICLR 2025 Spotlight, 3.9k+ stars)*
  - 캐시 최적화 설계·구현 — V2 FBCaching (#621), double FB cache, TeaCache 배치 처리 (#601) — 추가 2–5배 가속
  - IP-Adapter (XLabs flux-ip-adapter-v2) 지원 (#418)
  - 수정: LoRA 키 불일치 (#557), ControlNet (#360, #452), Sana (#380), offload segfault (#440)
  - forward-pass 텐서 연산 정리 (#491)
- **ComfyUI-nunchaku** (`nunchux-ai/ComfyUI-nunchaku`) — Contributor · 2025 · 2 merged PRs
  *Nunchaku 엔진의 ComfyUI 연동*
  - ComfyUI용 IP-Adapter 지원 (#305)
  - 캐시 메커니즘 파일 분리 (#474)
- **DreamO** (`bytedance/DreamO`) — Contributor · 2025 · 1 merged PRs
  *ByteDance의 통합 이미지 커스터마이제이션 프레임워크*
  - Nunchaku 엔진 연동을 위한 동적 FBCache / DoubleFBCache 지원 (#104)
- **Transformers** (`huggingface/transformers`) — Contributor · 2026 · 3 merged PRs
  *Hugging Face Transformers 라이브러리*
  - Gemma4 vision pooler의 float16 오버플로 수정 (#46277)
  - config 저장/로드마다 Gemma `sliding_window`가 반감되던 결함 수정 — EmbeddingGemma의 무증상 정확도 회귀 (#47940)
  - 양자화된 자식 모듈의 `weight`를 읽던 `_init_weights` 수정 — CLIP 계열 양자화 체크포인트 로드 실패 (#47921)
- **LoopQuant** (`Kishon-zzx/LoopQuant`) — Contributor · 2026 · 1 merged PRs
  *반복 블록 언어모델(looped LM, Ouro)용 사후 양자화 (PTQ)*
  - LCTC teacher 로드가 ILPA의 loop별 activation 비트 배정을 재설정해 W4A6 설정이 모든 loop를 A4로 실행하던 결함 수정 — 수정 후 Ouro-2.6B W4A6 WikiText-2 perplexity 8.10 → 7.85 (#1)

## Projects
- **[RECAP-KV: 재사용 가능한 KV cache 압축 (Nota AI)](https://n.news.naver.com/article/008/0005461244?sid=101)** (2026), 공동 제1저자 — KV cache 저장량 70% 감축으로 같은 메모리에 문서를 3배 이상 저장(추산), 모델 6종의 12개 과제 평균 점수 하락은 최대 4.1점. ICLR 2027 채택, 머니투데이 보도(2026-12-29).
- **[Intel Panther Lake AI PC 온디바이스 Qwen3.8-27B (Nota AI)](https://www.linkedin.com/posts/neurips2026-intel-notaai-ugcPost-7536293078056304640-Xjch/)** (2026), Inference Engine Lead — 약 3bit 양자화, speculative decoding, Vulkan kernel 최적화 — stock llama.cpp 대비 decode 5.9배, prefill 2.9배, 에너지 0.40배. NeurIPS 2026 Intel AI Rooftop(시드니)에서 시연.
- **[K-EXAONE 236B MoE 최적화 (Nota AI × LG AI Research × FuriosaAI)](https://blog.nota.ai/newsroom/k-exaone-moe-optimization)** (2026), Quantization Engineer — 성능 저하 구간 정밀 분석 기반 타깃 최적화로 236B MoE 모델을 FuriosaAI 데이터센터 NPU용으로 최적화 — 모델 크기 약 71% 감축, 정확도 약 99.2% 유지 (GPQA 79.80 / IFBench 68.98 / AIME25 88.57).

## Awards
- Best Paper Award, KNU-EE Research Congress (2025) — A Novel VLM-Guided Diffusion Model for Remote Sensing Image Super-Resolution

## Skills
- **연구**: 모델 양자화, KV-cache 압축, 디퓨전/LLM 추론 가속, split computing, 초해상도, 롱컨텍스트 평가
- **프로그래밍**: Python, C++, CUDA C, MATLAB
- **프레임워크·도구**: PyTorch, HuggingFace Transformers, vLLM, llama.cpp, Vulkan, TensorRT, Triton, flash-attn, Docker, Git, LaTeX
- **방법론**: 사전등록, claims ledger, freeze 규율

## Languages
- 한국어: native
- 영어: 비즈니스 회화 가능
