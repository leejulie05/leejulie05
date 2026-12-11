# 이승연 | Seungyeon Lee

**Sogang University · B.S. in Artificial Intelligence (in progress)**

Applied AI · LLM Systems · Robotics & Reinforcement Learning

AI 모델을 실제 문제에 적용하고, 정량적 실험을 통해 성능과 한계를 검증하는 데 관심이 있습니다.

[Email :jjulie2005@gmail.com]

---

## Featured Projects

### 01. [Dynamic LIBERO v2 — Frozen VLA Policy Evaluation](https://github.com/reinforcementlearning-project/steer-frozen-vla)

**Robotics · Reinforcement Learning | 2026**

동적 물체 위치 교란 환경에서 고정된 SmolVLA 정책을 강화학습으로 보정하는 2인 팀 프로젝트.

- MuJoCo 기반 교란 환경 구축 및 행동 공간 Residual-SAC 구현 담당
- 3개 학습 시드에서 4cm 교란 시 평균 성공률 **47.0% → 53.8%** 관측
- 무학습 잔차 대조군 1,350 에피소드 평가 및 교란 방향·시점별 일반화, 정책 실패 원인 분석

`PyTorch` `SmolVLA` `SAC` `MuJoCo` `LIBERO`

[Project Report (PDF)](https://github.com/reinforcementlearning-project/steer-frozen-vla/blob/main/docs/ainstein-project-report.pdf) · [Model Checkpoints](https://github.com/reinforcementlearning-project/steer-frozen-vla/releases)

### 02. [KoMED — Counterfactual CoT Filtering](https://github.com/AITEAM444/KoMEDMCQA_CoT)

**LLM Research | KSC 2026 Poster (Accepted) · Co-first Author**

한국어 의료 질의응답을 위한 추론 데이터 정제 및 지식 증류 연구.

- 반사실 정당화 강도 차이(Counterfactual Gap)를 활용한 사후합리화 CoT 탐지
- 범용 LLM Judge 및 크기 통제군을 포함한 비교 실험, Qwen3-8B LoRA 학습·평가

`DeepSeek-R1` `Qwen3-8B` `LoRA` `CoT Distillation` `LLM Evaluation`

### 03. [SquatPT — AI Personal Trainer](https://github.com/leejulie05/SquatPT-LLM-Chatbot)

**Computer Vision · Multimodal AI | Team Project**

영상 기반 스쿼트 자세 평가 및 자연어 피드백 서비스.

- 관절 좌표 기반 시계열 데이터 처리 및 LSTM 자세 평가 모델 설계·구현
- Random Forest, XGBoost, LSTM, ViT 비교 및 GPT-4o 피드백 서비스 통합

`PyTorch` `LSTM` `MediaPipe` `GPT-4o` `Streamlit`

---

## Industry Experience

**STEPI — Recruitment Evaluation System**
[Project Presentation (Google Slides)](https://docs.google.com/presentation/d/1bZjpe9NoG3mnYgVFAgIVYthegs8rxKE5qQbefWeqrQ4/edit?usp=drivesdk)
- 온프레미스 LLM 기반 채용 평가 및 맞춤 면접 질문 생성 워크플로우 개발
- 임베딩, RAG 및 생성 결과 검증 모듈 설계·구현
- 기관 소유 코드 및 데이터는 비공개

**LG CNS — Robot Teleoperation**

- HR-DAgger 기반 실제 로봇 시연 데이터 수집 및 신규 인턴 교육
- 로봇 데이터 수집 자동화 워크플로우 제안 및 LG CNS CTO 대상 발표

## Technical Skills

| Area | Tools & Methods |
| --- | --- |
| Programming | Python, C, Git |
| AI / ML | PyTorch, Transformers, scikit-learn |
| LLM Systems | RAG, Prompt Engineering, LLM Evaluation |
| Robotics / RL | ROS2 |
| Applications | FastAPI, Streamlit |
