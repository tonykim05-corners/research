# 기반 모델·연구: 2027 AI 트렌드

> 작성일: 2026-12-06 · 담당: models-scout
> **조사 방법 주의**: 이 세션에서는 WebFetch가 네트워크 정책으로 막혀 metr.org, arxiv.org, epoch.ai, technologyreview.com 등의 원문을 열지 못했습니다. 아래 근거는 모두 **WebSearch 결과 요약에만 의존**하며, 원문 대조는 하지 않았습니다. 수치는 검색 요약에 나온 값만 옮겼고, 출처끼리 엇갈리는 곳은 본문에 따로 표시했습니다.

## 핵심 요약
1. 2026년 프런티어 모델은 '세대 번호 + 능력 등급 패밀리' 형태로 더 자주 출시되었고(GPT-5.6 Sol/Terra/Luna, Claude Fable 5/Mythos 5, Gemini 4 Argon), 성능 향상의 중심은 사전학습 규모에서 RL 사후학습과 추론 시 연산으로 옮겨가고 있습니다.
2. 기존 벤치마크가 빠르게 포화되면서(METR 시간 지평, 60개 중 29개 벤치마크 고포화) 2027년에는 미해결 연구 문제, 개방형 과제, 장기 과제를 쓰는 평가가 주류가 될 가능성이 큽니다.
3. 중국 주도의 초대형 오픈웨이트 모델(Kimi K3 2.8T), 휴대폰에서 돌아가는 소형 모델(Gemma 4 E2B), 월드모델·네이티브 옴니모달·지속학습이 2027년 연구 축을 넓힐 것으로 보입니다. 다만 장기 일관성과 망각 문제는 아직 풀리지 않았습니다.

## 트렌드

### 1. 프런티어 모델의 '능력 등급 패밀리'화와 출시 주기 가속
- **설명**: 주요 연구소가 단일 플래그십 대신 한 세대를 여러 능력·속도 등급으로 나눠 내놓고, 같은 모델을 안전장치 수준만 달리해 두 가지로 배포하는 방식이 2026년에 자리 잡았습니다. [사실] OpenAI GPT-5.6은 Sol(최고 성능), Terra(균형), Luna(속도) 3종으로 2026-07-09 정식 출시되었고, OpenAI는 이 이름을 각자 따로 개선되는 '지속적 능력 등급'이라고 설명했습니다. Anthropic은 2026-06-09 일반 공개용 Claude Fable 5와 제한 배포용 Claude Mythos 5를 함께 발표했는데, 보도에 따르면 두 모델은 같은 모델이며 사이버·생물 관련 안전장치 수준만 다릅니다. Google은 2026-09-30(지역판에 따라 10-01) Gemini 4 패밀리의 첫 모델로 Gemini 4 Argon을 공개했습니다. Fast Company는 2026년 Anthropic의 프런티어 모델 출시 주기가 약 두 배로 빨라졌다고 보도했습니다. Epoch AI는 프런티어 언어모델 학습 연산량이 2020년 이후 연 약 5배(90% 신뢰구간 4~6배)씩 늘었다고 추정합니다.
- **근거**:
  - TechCrunch, 2026-07-09, https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/
  - Axios, 2026-06-09, https://axios.com/2026/06/09/anthropic-mythos-class-safeguards
  - Google 블로그 "Gemini 4 Argon: our next era of frontier intelligence", 2026-09-30, https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/
  - Fast Company, 2026, https://fastcompany.com/91611158/why-ai-model-releases-feel-nonstop
  - Epoch AI Trends, 2026, https://epoch.ai/trends
- **2027 전망**: [전망] 세대 사이 간격은 더 짧아지고, 등급별 모델이 서로 다른 시점에 갱신될 것입니다. '무엇이 최신 모델인가'라는 질문 자체가 흐려지고, 단일 모델 이름보다 등급·안전 체계 단위로 비교하는 일이 늘어날 것으로 봅니다.
- **확신도**: 상 (OpenAI, Anthropic, Google 세 곳 모두 2026년에 같은 구조를 채택했다는 보도가 여러 매체에서 일치합니다)
- **관찰할 신호**: Gemini 4 후속 모델의 공개 여부, GPT-5.6 등급별 개별 갱신, Anthropic 다음 플래그십의 사전학습 일정, 제한 배포 모델이 일반 공개로 전환되기까지의 기간

### 2. 벤치마크 포화와 평가 패러다임 전환
- **설명**: [사실] METR의 '작업 시간 지평(time horizon)' 지표가 포화에 가까워지고 있습니다. 2026년 초 LessWrong 분석에 따르면 Claude Opus 4.6의 50% 시간 지평은 12시간이지만 95% 상한은 60시간이어서 상한을 특정하기 어렵습니다. METR는 2026-11-20 Q4 업데이트에서 과제별 다중 점수 임계값과 새 개방형 과제를 도입했다고 밝혔습니다. MIT Technology Review는 같은 날 기사에서 모델이 여전히 빠르게 나아지고 있지만 판단력이 필요한 과제에서는 약점을 보인다고 정리했습니다. EvalEval Coalition의 ICML 2026 연구는 LLM 벤치마크 60개 가운데 29개가 '높음' 또는 '매우 높음' 수준으로 포화되었고, 비공개 테스트셋으로도 포화를 막지 못한다고 보고했습니다. 이 때문에 평가가 미해결 연구 문제로 옮겨가고 있습니다. Epoch AI는 AI가 Lean으로 증명해야 하는 미해결 문제 68개로 구성된 FrontierMath Erdős를 내놓았고, Quanta Magazine은 2025년 10월 이후 AI 도구가 Erdős 문제 약 100개를 '해결' 상태로 옮기는 데 기여했다고 보도했습니다. 다만 Gemini 사례 연구에 따르면 이 중 상당수는 문제가 어려워서가 아니라 잘 알려지지 않아서 미해결로 남아 있던 것입니다.
- **근거**:
  - METR, "Q4 2026 capability update", 2026-11-20, https://metr.org/blog/2026-11-20-q4-2026-capability-update/
  - MIT Technology Review, 2026-11-20, https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/
  - "When AI Benchmarks Plateau: A Systematic Study of Benchmark Saturation" (arXiv 2602.16763, ICML 2026), https://arxiv.org/html/2602.16763
  - LessWrong, "We're actually running out of benchmarks to upper bound AI", 2026, https://lesswrong.com/posts/gfkJp8Mr9sBm83Rcz/we-re-actually-running-out-of-benchmarks-to-upper-bound-ai
  - Quanta Magazine, 2026-08-03, https://www.quantamagazine.org/how-ai-tore-through-a-mathematical-community-20260803/
  - Epoch AI, FrontierMath Erdős, 2026, https://epoch.ai/files/frontiermath-erdos.pdf
- **2027 전망**: [전망] 정적 문답형 벤치마크는 마케팅용으로만 남고, 장기·개방형 과제, 미해결 수학·과학 문제, 실제 작업 기반 평가가 능력 측정의 주 지표가 될 것입니다. Understanding AI의 Timothy Lee는 Humanity's Last Exam도 1~2년 안에 포화될 수 있다고 내다봤지만, 이번 검색에서 2026년 HLE 점수 데이터는 확인하지 못했습니다.
- **확신도**: 상 (METR 자체 발표, 동료 심사 학회 논문, 주요 매체가 같은 방향을 가리킵니다)
- **관찰할 신호**: METR 새 지표의 첫 시계열, FrontierMath Erdős 해결 수, AI 보조 수학 결과의 주요 학술지 게재, HLE 점수 추이

### 3. RL 사후학습과 추론 시 연산이 성능 향상의 주 엔진으로
- **설명**: [사실] 성능 향상이 사전학습 규모 확대보다 강화학습(RL) 사후학습과 추론 시 연산(test-time compute)에서 더 많이 나오고 있습니다. ACL 2026 논문은 0.5B~32B 모델로 RL 사후학습 스케일링 법칙(모델 크기, 연산, 데이터와 테스트 손실의 멱법칙)을 맞추고 72B 모델의 동작을 예측했습니다. 2026년 2월 arXiv 논문은 RL 학습 연산을 늘리면 문맥 안 탐색 능력이 생긴다고 주장했습니다. Epoch AI는 다양하고 질 좋은 RL 환경이 없으면 RL에 연산을 더 투입해도 상당 부분이 낭비될 수 있다고 지적했고, 성공한 RL 궤적이 중간학습(midtraining)용 합성 데이터로 재사용된다고 설명했습니다. IEEE Spectrum 기고는 병목이 데이터가 아니라 풍부하고 현실적인 RL 환경 구축에 있다고 봅니다. 다만 이 기고는 데이터 라벨링 기업이 쓴 의견문입니다.
- **근거**:
  - ACL 2026 long paper 1444 (RL 사후학습 스케일링), 2026, https://aclanthology.org/2026.acl-long.1444.pdf
  - "Think Longer to Explore Deeper" (arXiv 2602.11748), 2026-02, https://arxiv.org/pdf/2602.11748
  - Epoch AI, "State of RL environments", https://epoch.ai/gradient-updates/state-of-rl-envs
  - IEEE Spectrum, "The Next Frontier in AI Isn't Just More Data", 2026, https://spectrum.ieee.org/amp/reinforcement-learning-environments-2674295890
- **2027 전망**: [전망] RL 환경의 양과 다양성, 그리고 검증 가능한 보상 설계가 연구소 간 격차를 만드는 핵심 요인이 될 것입니다. RL 스케일링 법칙 연구는 수학 밖의 영역으로 넓어질 가능성이 큽니다. 반면 검증하기 어려운 영역(판단, 글쓰기 등)에서는 RL 효과가 제한적일 수 있습니다.
- **확신도**: 중 (방향에는 이견이 적지만, 2026년 연구소 차원의 '데이터 장벽' 전환을 보여주는 1차 자료는 찾지 못했습니다)
- **관찰할 신호**: 수학·코드 밖 영역의 RL 스케일링 법칙 논문, 합성 환경(예: Snowflake Agent World Model) 규모, 모델 카드에 공개되는 RL 연산 비중

### 4. 월드모델의 부상: 비디오 생성에서 상호작용형 시뮬레이션으로
- **설명**: [사실] Google의 Genie 계열이 연구 단계를 넘어 실제 활용으로 이어지고 있습니다. Project Genie는 미국 AI Ultra 구독자에게 실험 버전으로 제공되고 있으며, Google I/O 2026에서 Street View를 연동한 실제 장소 시뮬레이션 기능이 추가되었습니다. 위키백과에 따르면 Waymo는 2026년 2월 Genie 3를 도입해 자율주행용 월드모델을 만들었습니다(2차 출처). NVIDIA는 2026년 5월 60초 비디오와 카메라 제어를 지원하는 2.6B 오픈 월드모델 SANA-WM을 공개했고, 로봇 조작용 비디오 월드모델 Genie Envisioner는 ICLR 2026에 실렸습니다. LeCun의 AMI Labs는 2026-03-10 JEPA 기반 월드모델 개발을 위해 약 10.3억 달러를 유치했습니다. 반면 "WorldProbe" 논문은 장거리 공간 탐색에서 비디오 월드모델이 일관성을 잃는다고 보고합니다.
- **근거**:
  - Google 블로그 "Ask a Techspert: What's a world model?", 2026, https://blog.google/company-news/inside-google/googlers/ask-a-techspert/what-is-a-world-model-project-genie/
  - SiliconANGLE, 2026-03-10, https://siliconangle.com/2026/03/10/yann-lecuns-new-startup-ami-labs-raises-1-03b-train-world-models/
  - "WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration" (arXiv 2610.39721), https://arxiv.org/pdf/2610.39721
  - Genie Envisioner (ICLR 2026, arXiv 2508.05635), https://arxiv.org/html/2508.05635v2
  - Wikipedia, "World model (artificial intelligence)", https://en.wikipedia.org/wiki/World_model_(artificial_intelligence)
- **2027 전망**: [전망] 월드모델은 로봇·자율주행 학습용 시뮬레이터와 에이전트용 RL 환경 생성기로 쓰임새가 넓어질 것입니다. 생성형(픽셀 예측) 방식과 JEPA형(잠재 표현 예측) 방식의 경쟁도 본격화될 것입니다. 다만 장기 일관성과 물리적 정확성 문제가 해결되지 않으면 실제 쓰임은 짧은 구간 시뮬레이션에 머물 수 있습니다.
- **확신도**: 중 (투자와 연구 활동은 분명하지만, 실사용 성능을 보여주는 독립 검증은 부족합니다)
- **관찰할 신호**: AMI Labs의 첫 모델·논문 공개, 장기 일관성 벤치마크(WorldProbe 등) 점수, 월드모델로 학습한 로봇 정책의 실제 성공률, Genie 후속 버전

### 5. 오픈웨이트 모델: 중국 주도의 초대형화, 다시 벌어진 폐쇄형과의 격차
- **설명**: [사실] Stanford AI Index 2026에 따르면 2026년 3월 기준 최상위 미국 모델과 최상위 중국 모델의 Arena 점수 차이는 2.7%(1,503 대 1,464)로 사실상 사라졌습니다. 반면 폐쇄형과 오픈웨이트 최상위 모델의 격차는 3.3%로, 2024년 8월의 0.5%보다 다시 커졌습니다. 오픈웨이트 쪽은 중국 연구소가 주도하고 있습니다. Moonshot은 2026-07-16 2.8조 파라미터 Kimi K3를 공개하고 2026-07-27 가중치를 풀었습니다. 896개 전문가 중 토큰당 16개만 활성화하는 희소 MoE 구조이며, 베이징시 정부는 이를 세계 최대 오픈소스 LLM이라고 소개했습니다. DeepSeek V4 Pro(최대 1.6T), GLM-5.2(2026-06-13), Qwen 3.5/3.6도 같은 해에 공개되었습니다. 오픈웨이트 순위는 출처마다 다릅니다. 2026년 5월에는 DeepSeek V4 Pro, 6월 OpenRouter 정리에서는 GLM 5.2가 1위로 집계되었습니다.
- **근거**:
  - Stanford HAI, 2026 AI Index Report 2장, 2026-04, https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_2_technical.pdf
  - Beijing 시정부 영문 뉴스, 2026-07-18, https://english.beijing.gov.cn/latest/news/202607/t20260718_4769700.html
  - The Decoder, 2026-07, https://the-decoder.com/moonshot-ai-releases-kimi-k3-open-weights-and-infrastructure-after-shaking-up-the-frontier-model-race/
  - OpenRouter, "The Open Weight Models that Matter: June 2026", https://openrouter.ai/blog/insights/the-open-weight-models-that-matter-june-2026/
  - MIT Technology Review, "What's next for Chinese open-source AI", 2026-02-12, https://www.technologyreview.com/2026/02/12/1132811/whats-next-for-chinese-open-source-ai/amp/
- **2027 전망**: [전망] 오픈웨이트 모델은 파라미터 규모로는 폐쇄형에 가까워지거나 앞서겠지만, 성능 격차는 수 % 안팎으로 유지될 가능성이 큽니다. 초대형 오픈 모델은 직접 운영하기 어렵기 때문에(K3 가중치는 약 1.4~1.56TB) 증류 모델과 소형 파생 모델이 실제 확산의 주력이 될 것입니다.
- **확신도**: 중 (출시 사실은 확실하지만, 순위와 격차 수치는 출처와 측정 시점에 따라 달라집니다)
- **관찰할 신호**: AI Index 2027의 폐쇄형·오픈 격차, Qwen Max 가중치 공개 여부, 미국 연구소의 오픈웨이트 대응, K3급 모델의 증류 파생 모델

### 6. 소형·온디바이스 모델과 비자기회귀 아키텍처
- **설명**: [사실] Google은 2026-04-02 Gemma 4를 Apache 2.0 라이선스로 공개했습니다. E2B·E4B 엣지 모델은 휴대폰, Raspberry Pi, Jetson Nano에서 돌아가고, E2B는 일부 기기에서 1.5GB 미만 메모리로 실행됩니다. 이 두 모델은 Android용 차세대 온디바이스 모델 Gemini Nano 4의 기반이 됩니다. 31B 모델은 Arena 텍스트 리더보드에서 오픈 모델 3위에 올랐습니다. Meta Reality Labs의 MobileLLM-Pro(1B)는 위치 정보 증류와 4비트 양자화 인식 학습을 썼습니다. 추론 속도를 높이려는 비자기회귀 아키텍처도 실용화되고 있습니다. Google은 2026년 6월 Gemma 4 기반 확산(diffusion) 언어모델 DiffusionGemma(26B MoE, 활성 3.8B, 최대 4배 빠른 추론)를 공개했지만, 품질은 표준 Gemma 4보다 낮다고 밝혔습니다. Inception은 2026-02-24 추론 기능을 갖춘 확산 LLM Mercury 2를 출시했습니다.
- **근거**:
  - Google 블로그 "Gemma 4: Byte for byte, the most capable open models", 2026-04-02, https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
  - Google Developers 블로그 "Bring state-of-the-art agentic skills to the edge with Gemma 4", 2026, https://developers.googleblog.com/en/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/
  - Google 블로그 "DiffusionGemma: 4x faster text generation", 2026-06, https://blog.google/innovation-and-ai/technology/developers-tools/diffusion-gemma-faster-text-generation/
  - MobileLLM-Pro (arXiv 2511.06719), https://arxiv.org/html/2511.06719v1
  - NYU Shanghai RITS, Mercury 2 출시 요약, 2026-02, https://rits.shanghai.nyu.edu/ai/inception-launches-mercury-2-diffusion-powered-reasoning-at-1000-tokens-per-second/
- **2027 전망**: [전망] 2027년에는 OS 기본 탑재 온디바이스 모델(예: Gemini Nano 4)이 널리 쓰이고, 2~4B급 모델이 1~2세대 전 중형 모델 수준의 성능을 내는 흐름이 이어질 것입니다. 확산 LLM은 품질 격차를 좁히는 만큼 지연에 민감한 용도부터 채택될 것으로 봅니다.
- **확신도**: 중 (Google 1차 발표로 사실은 확인되지만, 품질과 성능은 대부분 회사 자체 주장입니다)
- **관찰할 신호**: Gemini Nano 4 탑재 기기 출시, 확산 LLM과 자기회귀 모델의 품질 격차 독립 평가, Microsoft Phi 후속 모델(2026년 9월 기준 미출시 보도)

### 7. 네이티브 옴니모달: 모든 입출력을 한 백본에서
- **설명**: [사실] 텍스트, 이미지, 음성, 비디오를 하나의 트랜스포머 공간에서 이해하고 생성하려는 '네이티브 멀티모달' 연구가 활발합니다. 2026년 5월 로드맵 논문은 모든 모달리티를 대칭적으로 이해·생성하는 단계적 경로를 제시했습니다. Qwen3.5-Omni(2026년 4월)는 도구 호출까지 하는 옴니 에이전트 모델이며, 개발사는 Plus 변형이 Gemini 3.1 Pro 수준의 시청각 이해를 보인다고 주장합니다. NVIDIA Nemotron 3 Nano Omni는 오디오·비디오 입력을 기본으로 지원합니다. Dynin-Omni(8B, 마스크 확산)와 Ōmni는 이미지·비디오 생성까지 하나의 아키텍처에 통합했습니다. 현재 연구는 출력이 텍스트·음성에 그치는 모델과 이미지·비디오까지 생성하는 완전 통합형으로 나뉘어 있습니다. 상업 모델 쪽에서는 Claude Fable 5가 시각·메모리 기능 개선을 내세웠습니다(2차 보도).
- **근거**:
  - "Toward Native Multimodal Modeling: A Roadmap" (arXiv 2605.25343), 2026-05, https://arxiv.org/html/2605.25343
  - "Nemotron 3 Nano Omni: Efficient and Open Multimodal Intelligence" (arXiv 2604.24954), 2026-04, https://arxiv.org/pdf/2604.24954
  - "OmniVChat: Synthesizing, Benchmarking, and Training for Native Audio-Visual Dialogue" (arXiv 2609.21465), 2026, https://arxiv.org/pdf/2609.21465
  - FoneArena, Claude Fable 5/Mythos 5 기능 정리, 2026-06, https://www.fonearena.com/blog/484689/anthropic-claude-fable-5-claude-mythos-5-features.html
- **2027 전망**: [전망] 오픈 진영에서 완전 통합형(입출력 모두 다중 모달) 모델이 주류 아키텍처 후보로 떠오르고, 실시간 시청각 대화가 프런티어 모델의 기본 기능이 될 것입니다. 통합 모델이 개별 전문 모델보다 성능을 손해 보는지가 핵심 쟁점입니다.
- **확신도**: 중 (논문은 많지만 대부분 프리프린트이고 성능 주장이 개발사 자체 수치입니다)
- **관찰할 신호**: 프런티어 연구소의 단일 백본 이미지·비디오 생성 통합 발표, 옴니 모델의 독립 벤치마크, 오픈 완전 통합형 대형 모델의 출현

### 8. 지속학습(continual learning)과 장기 메모리: '고정 모델' 가정의 붕괴
- **설명**: [사실] 배포 후에도 계속 배우는 모델을 향한 연구가 2026년에 크게 늘었습니다. 2026년 3월 포지션 논문은 가중치 학습(IWL)과 문맥 내 학습(ICL)을 모듈형 메모리로 결합하자고 제안했습니다. 다른 논문은 컨텍스트 창을 계속 늘리는 공학적 접근만으로는 장기 과제에서 한계에 부딪히며 선택적 망각이 필요하다고 주장합니다. 2026년 9월 논문은 평가한 단일 지속학습 기법 가운데 장기 구간에서 기억을 잘 유지하는 것은 없었지만, 여러 기법을 결합하면 기억 수명이 늘어난다고 보고했습니다. NVIDIA 블로그는 읽은 문맥을 다음 토큰 예측으로 가중치에 압축하는 TTT-E2E를 소개했습니다. Snorkel은 Continual Learning Bench라는 평가를 내놓았습니다.
- **근거**:
  - arXiv 2603.01761 (IWL·ICL 결합 포지션 논문), 2026-03, https://arxiv.org/html/2603.01761v1
  - "Continual Learning Mechanisms Compose for Long-Horizon Memorization" (arXiv 2609.06986), 2026-09, https://huggingface.co/papers/2609.06986.md
  - "Memory-Centric Continual Learning for AI Agents" (arXiv 2610.29357), 2026-10, https://arxiv.org/pdf/2610.29357
  - NVIDIA Developer 블로그 (TTT-E2E), 2026, https://developer.nvidia.com/blog/?p=111460
  - Snorkel AI, "BenchTalks: Continual Learning Bench", 2026, https://snorkel.ai/blog/benchtalks-parth-asawa-continual-learning-bench/
- **2027 전망**: [전망] 2027년에는 프런티어 연구소가 제한된 형태(사용자·조직 단위 적응, 시험 시 학습)의 지속학습을 제품 모델에 처음 적용할 가능성이 있습니다. 다만 기존 능력의 저하(파국적 망각) 문제 때문에 전면적인 온라인 가중치 갱신은 2027년 안에 일반화되기 어렵다고 봅니다. Anthropic 연구자가 "2026년에 지속학습이 만족스럽게 풀릴 것"이라고 예측했다는 주장은 2차 커뮤니티 글로만 확인되어 근거로 쓰지 않았습니다.
- **확신도**: 하 (연구 관심은 높지만 연구소의 1차 발표가 없고, 해결 시점에 대한 견해 차이가 큽니다)
- **관찰할 신호**: 모델 카드에서 '배포 후 학습' 언급 여부, Continual Learning Bench 점수 공개, 시험 시 학습(TTT) 기반 장문맥 모델 출시

## 불확실성·반론
- **출처 신뢰도**: WebFetch가 막혀 모든 근거를 검색 요약으로만 확인했습니다. 특히 2026년 11월 출시 정보(Claude Fable 5.2, Gemini 4 Carbon/Hydrogen, Kimi K3.1 Pro 등)는 블로그와 뉴스레터에만 나오고 1차 발표로 확인되지 않아 본문에서 뺐습니다. 한 뉴스레터는 주요 출시 추적 사이트 세 곳이 '마지막으로 나온 모델'조차 일치하지 않는다고 지적했습니다.
- **벤치마크 수치의 자기 보고 문제**: GPT-5.6 Sol의 Artificial Analysis 코딩 에이전트 지수 80점, Gemini 4 Argon의 CWE-bench 향상, Qwen3.5-Omni의 Gemini 3.1 Pro 동급 주장 등은 모두 개발사 자체 수치이며 독립 검증되지 않았습니다.
- **스케일링 둔화론**: Stanford AI Index 2026은 자원 투입은 계속 늘었지만 2025년에 나온 주목할 만한 모델 수는 전년보다 적었다고 보고합니다. 사전학습 확대의 수익 체감, 그리고 RL 환경 확장의 어려움에 대한 회의론(TechCrunch 인용)이 있습니다. 한 추적 사이트는 Anthropic 다음 플래그십의 사전학습 시작이 2027년 1월로 밀렸다고 주장하지만 확인되지 않았습니다.
- **수학 성과 해석**: Erdős 문제 해결 상당수는 문제가 어렵기보다 잘 알려지지 않았던 것이고, 기존 문헌을 출처 없이 재현하는 '무의식적 표절' 위험도 지적되었습니다. Scientific American은 AI가 주요 미해결 수학 문제를 풀 수준에는 아직 한참 못 미친다고 평가합니다.
- **월드모델 과대평가 가능성**: 10억 달러대 투자와 데모에 비해 장기 일관성 실패(WorldProbe)가 계속 보고되고 있어, 2027년 안에 실용적 돌파가 나올지는 불확실합니다.
- **오픈·폐쇄 격차 측정**: Arena 점수 기반 격차(3.3%)는 측정 시점과 지표에 크게 좌우되며, 출처에 따라 그 시점을 2025년으로 보기도 하고 2026년 3월로 보기도 합니다.

## 타 팀 전달
- (policy) Claude Mythos 5는 미국 정부와 함께하는 Project Glasswing을 통해 제한 배포되었고(파트너 약 200개 기관, 15개국이라는 보도도 있음), 발표 당일 제3자 벤더 환경을 통한 무단 접근 사고가 보도되었습니다.
- (policy) GPT-5.6은 미국 정부 안전 검토에 맞춰 신뢰 파트너에게 먼저 프리뷰를 제공한 뒤(2026-06-26) 정식 출시되었습니다.
- (policy) Kimi K3 공개 이후 실리콘밸리에서 중국 오픈소스 모델 사용 금지 논쟁이 일었습니다(SCMP).
- (industry) Gemini 4 Argon API 가격 인상(입력·출력 100만 토큰당 $2/$10에서 2026-11-30부터 $4/$20, 2차 요약), GPT-5.6 Luna 80%·Terra 20% 가격 인하(2026-07-30), Fable 5 가격 $10/$50.
- (industry) AMI Labs 시드 10.3억 달러(사전 가치 35억 달러), Anthropic의 RL 환경 지출 10억 달러 이상 논의 보도(The Information, 2025-09).
- (infra) Epoch AI 추정: Anthropic 연산 지출 연 4배·OpenAI 연 3배 증가, 기가와트급 데이터센터 구축 기간 약 2년.
- (agents) Gemma 4가 Android AICore로 시스템 전역에 제공되고, Gemini 4 Argon이 Google Antigravity에 통합되었으며, Nemotron 3 Nano Omni는 에이전트형 컴퓨터 사용을 겨냥합니다.

## 참고 문헌
1. "OpenAI launches its new family of models with GPT-5.6", TechCrunch, 2026-07-09, https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/
2. "OpenAI releases GPT-5.6 and ChatGPT Work tool", Axios, 2026-07-09, https://axios.com/2026/07/09/ai-openai-gpt-release
3. "GPT-5.6" (한국어 공식 페이지), OpenAI, 2026, https://openai.com/ko-KR/index/gpt-5-6/
4. "Anthropic releases Mythos-level model for general use", Axios, 2026-06-09, https://axios.com/2026/06/09/anthropic-mythos-class-safeguards
5. "Behold Mythos!", DeepLearning.AI The Batch, 2026-06, https://www.deeplearning.ai/the-batch/behold-mythos
6. "Anthropic rolls out Claude Fable 5 and Claude Mythos 5…", FoneArena, 2026-06, https://www.fonearena.com/blog/484689/anthropic-claude-fable-5-claude-mythos-5-features.html
7. "Gemini 4 Argon: our next era of frontier intelligence", Google, 2026-09-30, https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/
8. "Google unveils long-awaited Gemini 4", Axios, 2026-09-30, https://axios.com/2026/09/30/google-gemini-4
9. "Why AI model releases feel nonstop", Fast Company, 2026, https://fastcompany.com/91611158/why-ai-model-releases-feel-nonstop
10. "Trends in AI", Epoch AI, 2026-11-05 갱신, https://epoch.ai/trends
11. "Q4 2026 capability update", METR, 2026-11-20, https://metr.org/blog/2026-11-20-q4-2026-capability-update/
12. "The most misunderstood graph in AI just got a major update", MIT Technology Review, 2026-11-20, https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/
13. "When AI Benchmarks Plateau: A Systematic Study of Benchmark Saturation", arXiv 2602.16763 (ICML 2026), 2026-02, https://arxiv.org/html/2602.16763
14. "We're actually running out of benchmarks to upper bound AI", LessWrong, 2026, https://lesswrong.com/posts/gfkJp8Mr9sBm83Rcz/we-re-actually-running-out-of-benchmarks-to-upper-bound-ai
15. "Why it's getting harder to measure AI progress", Understanding AI, 2026, https://www.understandingai.org/p/why-its-getting-harder-to-measure
16. "How AI tore through a mathematical community", Quanta Magazine, 2026-08-03, https://www.quantamagazine.org/how-ai-tore-through-a-mathematical-community-20260803/
17. "FrontierMath Erdős", Epoch AI, 2026, https://epoch.ai/files/frontiermath-erdos.pdf
18. "AI uncovers solutions to Erdős problems…", Scientific American, 2026-02, https://www.scientificamerican.com/article/ai-uncovers-solutions-to-erdos-problems-moving-closer-to-transforming-math/
19. ACL 2026 long paper 1444 (RL 사후학습 스케일링 법칙), ACL Anthology, 2026, https://aclanthology.org/2026.acl-long.1444.pdf
20. "Think Longer to Explore Deeper: Learn to Explore In-Context via Length-Incentivized Reinforcement Learning", arXiv 2602.11748, 2026-02, https://arxiv.org/pdf/2602.11748
21. "State of RL environments", Epoch AI Gradient Updates, https://epoch.ai/gradient-updates/state-of-rl-envs
22. "The Next Frontier in AI Isn't Just More Data", IEEE Spectrum, 2026, https://spectrum.ieee.org/amp/reinforcement-learning-environments-2674295890
23. "Ask a Techspert: What's a world model?", Google, 2026, https://blog.google/company-news/inside-google/googlers/ask-a-techspert/what-is-a-world-model-project-genie/
24. "Yann LeCun's new startup AMI Labs raises $1.03B to train world models", SiliconANGLE, 2026-03-10, https://siliconangle.com/2026/03/10/yann-lecuns-new-startup-ami-labs-raises-1-03b-train-world-models/
25. "WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration", arXiv 2610.39721, 2026-10, https://arxiv.org/pdf/2610.39721
26. "Genie Envisioner: A Unified World Foundation Platform for Robotic Manipulation", arXiv 2508.05635 (ICLR 2026), https://arxiv.org/html/2508.05635v2
27. "World model (artificial intelligence)", Wikipedia, https://en.wikipedia.org/wiki/World_model_(artificial_intelligence)
28. "The 2026 AI Index Report, Chapter 2: Technical Performance", Stanford HAI, 2026-04, https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_2_technical.pdf
29. "Beijing-Based Enterprise Releases World's Largest Open-Source LLM: Kimi K3", Beijing 시정부, 2026-07-18, https://english.beijing.gov.cn/latest/news/202607/t20260718_4769700.html
30. "Moonshot AI releases Kimi K3 open weights and infrastructure…", The Decoder, 2026-07, https://the-decoder.com/moonshot-ai-releases-kimi-k3-open-weights-and-infrastructure-after-shaking-up-the-frontier-model-race/
31. "Moonshot AI releases weights for Kimi K3…", Tom's Hardware, 2026-07, https://www.tomshardware.com/tech-industry/artificial-intelligence/moonshot-ai-releases-weights-for-kimi-k3-firing-a-shot-across-the-bow-of-openai-and-anthropic-open-weight-model-performs-almost-as-well-as-frontier-models-while-being-2-3x-easier-to-run
32. "The Open Weight Models that Matter: June 2026", OpenRouter, 2026-06, https://openrouter.ai/blog/insights/the-open-weight-models-that-matter-june-2026/
33. "What's next for Chinese open-source AI", MIT Technology Review, 2026-02-12, https://www.technologyreview.com/2026/02/12/1132811/whats-next-for-chinese-open-source-ai/amp/
34. "Gemma 4: Byte for byte, the most capable open models", Google, 2026-04-02, https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
35. "Bring state-of-the-art agentic skills to the edge with Gemma 4", Google Developers Blog, 2026, https://developers.googleblog.com/en/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/
36. "DiffusionGemma: 4x faster text generation", Google, 2026-06, https://blog.google/innovation-and-ai/technology/developers-tools/diffusion-gemma-faster-text-generation/
37. "Gemini Diffusion", Google DeepMind, https://deepmind.google/models/gemini-diffusion/
38. "Inception Launches Mercury 2…", NYU Shanghai RITS, 2026-02, https://rits.shanghai.nyu.edu/ai/inception-launches-mercury-2-diffusion-powered-reasoning-at-1000-tokens-per-second/
39. "MobileLLM-Pro" (Meta Reality Labs), arXiv 2511.06719, https://arxiv.org/html/2511.06719v1
40. "Toward Native Multimodal Modeling: A Roadmap", arXiv 2605.25343, 2026-05, https://arxiv.org/html/2605.25343
41. "Nemotron 3 Nano Omni: Efficient and Open Multimodal Intelligence", arXiv 2604.24954, 2026-04, https://arxiv.org/pdf/2604.24954
42. "OmniVChat: Synthesizing, Benchmarking, and Training for Native Audio-Visual Dialogue", arXiv 2609.21465, 2026, https://arxiv.org/pdf/2609.21465
43. 모듈형 메모리 기반 지속 적응 포지션 논문, arXiv 2603.01761, 2026-03, https://arxiv.org/html/2603.01761v1
44. "Continual Learning Mechanisms Compose for Long-Horizon Memorization", arXiv 2609.06986, 2026-09, https://huggingface.co/papers/2609.06986.md
45. "Memory-Centric Continual Learning for AI Agents", arXiv 2610.29357, 2026-10, https://arxiv.org/pdf/2610.29357
46. NVIDIA Developer Blog, TTT-E2E 소개, 2026, https://developer.nvidia.com/blog/?p=111460
47. "BenchTalks: Parth Asawa on Continual Learning Bench", Snorkel AI, 2026, https://snorkel.ai/blog/benchtalks-parth-asawa-continual-learning-bench/
