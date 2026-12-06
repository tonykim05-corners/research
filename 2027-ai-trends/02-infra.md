# 컴퓨팅 인프라·하드웨어: 2027 AI 트렌드

> 작성일: 2026-12-06 · 담당: infra-scout
> **조사 방법 메모**: 이번 세션에서는 WebFetch로 원문을 열 수 없었습니다(nvidianews.nvidia.com, developer.nvidia.com, idc.com, trendforce.com, eweek.com 모두 네트워크 차단으로 접속 실패). 그래서 아래 근거는 모두 **WebSearch 결과 요약**에 기대고 있으며, 원문과 대조하지 않았습니다. 확인된 출처는 25개 이상입니다. 발행일을 검색 결과로 확인하지 못한 출처는 "날짜 미확인"으로 표시했습니다. "사실"은 기업 발표나 실적, 보도된 수치를 말하고, "전망"은 기관이나 기업의 예측을 말합니다.

## 핵심 요약
1. 2027년 AI 인프라의 병목은 칩 자체보다 **메모리(HBM·DRAM), 전력, 전력 장비** 쪽으로 옮겨갑니다. 삼성은 2027년 HBM 물량이 이미 완판됐다고 밝혔고, IDC는 메모리 공급 해소 시점을 빨라야 2028년 하반기로 봅니다.
2. 하이퍼스케일러 설비투자(capex)는 2027년에 약 1.1조~1.6조 달러에 이를 것으로 전망됩니다. 수요는 Nvidia Vera Rubin의 대량 출하로 시작해 Rubin Ultra·Kyber(1MW 랙, 800VDC)로 넘어가고, 그 사이 TPU·Trainium·MTIA·AMD MI450 같은 대안 칩이 함께 늘어납니다.
3. 추론 특화 하드웨어(Nvidia Groq 3 LPX, Cerebras)와 현장 자가발전(가스터빈)이 2027년의 핵심 변화로 꼽힙니다. 반면 원자력(SMR), 1MW 랙, CPO 일정은 공급사가 내건 목표 단계여서 지연될 위험이 큽니다.

## 트렌드

### 1. Nvidia 세대 교체: Vera Rubin 대량 램프에서 Rubin Ultra·Kyber로
- **설명**: Nvidia는 Vera Rubin이 "full production"에 들어갔다고 발표했습니다. 보도에 따르면 2026년 하반기에 VR200 NVL72 랙의 첫 매출 출하가 시작됐고, 2026년 4분기부터 2027년 상반기까지 물량이 늘어납니다. 그다음 세대인 Rubin Ultra와 Kyber 랙(최대 576 GPU)은 2027년 출시가 목표였습니다. 다만 Rubin Ultra의 지연이나 설계 변경(4칩렛에서 2칩렛으로) 보도가 있었고, Nvidia는 "로드맵은 그대로"라고만 답했습니다.
- **근거**:
  - NVIDIA Newsroom/IR, "NVIDIA Vera Rubin Ramps Into Full Production…", 2026(정확한 날짜 미확인), https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Vera-Rubin-Ramps-Into-Full-Production-to-Power-Agentic-AI-Factories-Worldwide
  - Tom's Hardware, "Nvidia expects to sell $20 billion worth of Vera Rubin hardware this quarter…", 2026(날짜 미확인), https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-expects-to-sell-usd20-billion-worth-of-vera-rubin-hardware-this-quarter-would-account-for-20-percent-of-data-center-revenue-its-fastest-ramp-in-company-history
  - Tom's Hardware, "Nvidia's Huang vows to deliver 'giant amounts' of Vera Rubin — 'our roadmap is intact'", 2026, https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-huang-vows-to-deliver-giant-amounts-of-vera-rubin-company-says-that-our-roadmap-is-intact
- **2027 전망**: 2027년 상반기에는 Vera Rubin이 신규 배치의 주력이 됩니다. 2027년 하반기 Rubin Ultra·Kyber 출하는 일정과 사양이 모두 불확실합니다. Vera Rubin 매출이 한 분기 약 200억 달러(데이터센터 매출의 약 20%)라는 수치는 2차 보도에 나온 전망입니다.
- **확신도**: 상(Vera Rubin 램프) / 중(Rubin Ultra 2027년 출하). Rubin Ultra는 지연 보도가 있지만 공식 확인은 없습니다.
- **관찰할 신호**: Nvidia 분기 실적에서 Rubin이 차지하는 비중, GTC 2027(3월)에서 발표할 Rubin Ultra·Kyber 사양과 일정, ODM(Foxconn·Quanta)의 Kyber 랙 시생산 보도.

### 2. HBM4·DRAM과 첨단 패키징 공급 병목: 2027년에 정점
- **설명**: 삼성은 2026년 10월 29일 실적 발표에서 2027년 HBM(HBM4 포함) 공급이 이미 완판됐고 공급 부족이 2028년까지 이어질 수 있다고 밝혔습니다. 삼성은 2027년에 HBM이 업계 DRAM 웨이퍼의 약 30%를 차지할 것으로 봅니다. SK하이닉스는 장기계약이 2027~2028년 계획 물량의 절반 이상을 덮고 있으며, 2027년에 전례 없는 부족이 올 수 있다고 경고했습니다. DigiTimes는 메모리 3사가 2027년 DRAM·HBM 물량을 모두 배정했다고 보도했는데, 업계 관계자를 인용했을 뿐 Micron의 직접 확인은 없습니다. 패키징 쪽에서는 TSMC CoWoS 생산능력이 2026년 말 약 13만 웨이퍼/월에서 2028년 말 26만으로 두 배가 될 것이라는 보도(Economic Daily News 인용)가 있습니다. TrendForce는 2.5D 패키징 부족이 2027년부터 완화되기 시작할 것으로 봅니다.
- **근거**:
  - eWeek, "Samsung Warns AI Memory Shortage Could Worsen in 2027", 2026-10~11(날짜 미확인), https://www.eweek.com/news/samsung-ai-memory-chip-shortage-2027-apac/
  - Wccftech, "Samsung: memory shortages worse in 2027, supply constraints persist into 2028", 2026, https://wccftech.com/samsung-memory-shortages-worse-in-2027-supply-constraints-persist-into-2028/
  - TweakTown(DigiTimes 인용), "Memory capacity for all of 2027 has reportedly been booked and sold", 2026, https://www.tweaktown.com/news/113004/memory-capacity-for-all-of-2027-has-reportedly-been-booked-and-sold-with-no-more-dram-or-hbm-available/
  - TrendForce, "TSMC reportedly targets … capacity boost by mid-2027, CoWoS to double by 2028", 2026-09-14, https://trendforce.com/news/2026/09/14/news-tsmc-reportedly-targets-22-2nm-16-3nm-capacity-boost-by-mid-2027-cowos-to-double-by-2028
  - TrendForce, "TSMC CoWoS supply-demand gap reportedly seen narrowing from 20% to 10% by end-2026", 2026-06-15, https://www.trendforce.com/news/2026/06/15/news-tsmc-cowos-supply-demand-gap-reportedly-seen-narrowing-from-20-to-10-by-end-2026-as-capacity-expands
- **2027 전망**: 2027년의 주된 병목은 패키징에서 메모리로 넘어갑니다. HBM4는 같은 용량을 만드는 데 웨이퍼를 더 많이 쓰기 때문에 범용 DRAM 공급을 더 줄입니다(트렌드 8로 이어짐). CoWoS 부족은 2027년에 완화되기 시작하지만, 2027년 말 생산능력 추정치가 11.2만~20만 웨이퍼/월로 크게 갈립니다. Amkor·ASE 등 외주 패키징(OSAT)과 Intel EMIB-T로 물량이 넘어가는 흐름도 커집니다. Intel EMIB-T의 2027년 생산능력 1.5만~2만은 애널리스트 추정입니다. TSMC CoPoS(패널 기반 패키징)는 2027년 중반 파일럿이 목표입니다.
- **확신도**: 상(메모리 부족). 삼성의 공식 실적 발표와 SK하이닉스 경영진 발언으로 확인됩니다. CoWoS 완화 속도는 중입니다. 수치가 사실상 단일 보도에서 나왔습니다.
- **관찰할 신호**: HBM4 12단·16단 수율과 Nvidia 인증 결과, 메모리 3사의 2027년 장기계약 가격, CXMT의 HBM 양산 소식, TSMC 분기 실적에서 언급하는 CoWoS 수치.

### 3. 가속기 공급처 다변화: 커스텀 ASIC과 AMD의 본격 확산
- **설명**: Google TPU, AWS Trainium(설계 파트너 Marvell), Meta MTIA(2027년까지 300~500 세대 배치 계획)가 기가와트 단위 계약으로 커지고 있습니다. Broadcom은 2027년 AI 칩 매출이 1,000억 달러를 넘을 것이라는 가시성을 언급했습니다. Counterpoint는 2027년 AI 서버용 ASIC 설계 시장에서 Broadcom의 점유율을 약 60%로 봅니다. AMD는 OpenAI와 6GW 계약을 맺었고 첫 1GW는 MI450·Helios로 2026년 하반기에 시작합니다. 2027년에는 MI500·Helios 500을 예고했습니다. Anthropic의 TPU 수요가 2026년 1GW에서 2027년 3GW 이상으로 늘 수 있다는 언급(Broadcom CEO)도 있습니다. 중국에서는 Huawei가 Ascend 950 계열과 Atlas 950 SuperPoD(2026년 4분기)를 내놓았고, 960 계열을 2027년으로 앞당겼다는 보도가 있어 별도 생태계가 형성되고 있습니다. 다만 Huawei는 HBM과 생산능력이 핵심 제약입니다(Epoch AI).
- **근거**:
  - Tom's Hardware, "The custom AI ASIC state of play (May 2026)", 2026-05, https://www.tomshardware.com/tech-industry/semiconductors/custom-ai-asics-examined-from-broadcom-to-mtia
  - TrendForce, "Broadcom reportedly eyes $100B AI chip revenue in 2027 backed by six key clients", 2026-03-05, https://www.trendforce.com/news/2026/03/05/news-broadcom-reportedly-eyes-100b-ai-chip-revenue-in-2027-backed-by-six-key-clients-including-google-meta/
  - OpenAI, "OpenAI and AMD strategic partnership", 2025-10, https://openai.com/index/openai-amd-strategic-partnership
  - DatacenterDynamics, "AMD unveils full MI400 product lineup, claims MI500 …", 2026(날짜 미확인), https://www.datacenterdynamics.com/en/news/amd-unveils-full-mi400-product-lineup-claims-mi500-chips-will-deliver-1000x-increase-in-ai-performance/
  - Tom's Hardware, "Huawei details AI accelerator roadmap, pulls in next-generation Ascend NPUs by quarters", 2026, https://www.tomshardware.com/tech-industry/artificial-intelligence/huawei-details-ai-accelerator-roadmap-pulls-in-next-generation-ascend-npus-by-quarters-fp4-performance-of-the-ascend-960pr-doubles-expectations
  - Epoch AI, "Huawei's roadmap to 2031", 날짜 미확인, https://epoch.ai/publications/huaweis-roadmap-to-2031
- **2027 전망**: 2027년에는 Nvidia 외 가속기의 비중이 눈에 띄게 커집니다. TrendForce는 2026년 ASIC 기반 AI 서버 비중을 27.8%로 전망했습니다. Anthropic이 MI450 첫 1GW를 2027년 상반기에 배치할 예정이어서 AMD의 첫 대규모 검증 무대가 됩니다. 단 "최대 GW" 계약은 상한선일 뿐 확정 물량이 아닙니다.
- **확신도**: 중상. 계약은 공식 발표로 확인되지만, 실제 배치 물량과 시점은 마일스톤에 달려 있습니다.
- **관찰할 신호**: AMD 워런트 1차 베스팅(1GW 배치 완료) 공시, TPU v7·v8과 Trainium3의 외부 고객 확대, Meta MTIA 400·500 양산, Huawei Atlas 950 SuperPoD 최대 구성의 실제 가동 여부.

### 4. 추론 특화 하드웨어와 이종(분리) 아키텍처
- **설명**: 추론 수요가 커지면서 프리필(prefill)과 디코드(decode)를 서로 다른 칩에 나눠 맡기는 구성이 상용화되고 있습니다. Nvidia는 Groq IP를 200억 달러에 라이선스해 Groq 3 LPU(SRAM 500MB, 2026년 3분기, Samsung 4nm)와 LPX 랙을 내놓았습니다. 보도에 따르면 Vera Rubin과 짝을 이루는 대신 Rubin CPX는 로드맵에서 빠졌습니다. 후속 제품 LP35(Rubin Ultra 세대)와 LP40(Feynman 세대)도 예고됐습니다. Cerebras는 AMD Helios(프리필), AWS Trainium3와 각각 분리 구성으로 협력합니다.
- **근거**:
  - IEEE Spectrum, "Nvidia Groq 3", 2026, https://spectrum.ieee.org/nvidia-groq-3
  - Tom's Hardware, "Nvidia's $20 billion Groq deal produces its first chip", 2026, https://www.tomshardware.com/tech-industry/semiconductors/nvidias-20-billion-groq-deal-produces-its-first-chip
  - The Register, "Nvidia LPX deep dive", 2026-03-19, https://www.theregister.com/2026/03/19/nvidia_lpx_deep_dive/
  - Data Center Knowledge, "Inference Becomes the Next AI Chip Battleground", 날짜 미확인, https://datacenterknowledge.com/data-center-chips/inference-becomes-the-next-ai-chip-battleground
- **2027 전망**: 2027년에는 추론 클러스터를 GPU와 SRAM 기반 디코드 가속기의 혼합 구성으로 설계하는 방식이 일반화될 것으로 보입니다. Nvidia가 발표한 LPX 성능 3~5배 향상은 자사 측정치입니다.
- **확신도**: 중. 제품 출하는 확인됐지만, 대규모 배치 비중이나 경제성을 보여주는 독립 데이터가 없습니다.
- **관찰할 신호**: LPX의 첫 고객 배치 규모, Cerebras·Groq 계열 칩의 클라우드 상품 출시, MLPerf Inference에서 분리 구성의 결과.

### 5. 설비투자 1조 달러 시대와 클라우드 용량 부족의 지속
- **설명**: 2027년 하이퍼스케일러 설비투자 전망치는 기관마다 다르지만 모두 1조 달러 안팎이거나 그 이상입니다. 집계 범위가 서로 달라 단순 비교는 할 수 없습니다. 구체적으로 Moody's는 1조 달러에 근접(2026년은 7,850억 달러)으로, S&P Global은 6개사 1.3조 달러(2026년 8,700억 달러)로, Goldman Sachs는 AI 인프라 1.2조 달러로, JPMorgan은 미국 5대사 1.27조 달러(전년 대비 +58%, 2차 보도)로, Morgan Stanley는 1.6조 달러(2차 보도, 미검증)로 봅니다. 공급 쪽에서는 클라우드 3사가 용량 부족으로 매출을 놓쳤다고 언급했고, CoreWeave는 2026년 2분기 백로그가 1,042억 달러이며 "단기 용량은 사실상 매진"이라고 밝혔습니다.
- **근거**:
  - DatacenterDynamics, "Moody's hyperscaler capex forecasts marked up by $85bn to close in on $1trn by 2027", 2026, https://datacenterdynamics.com/en/news/moodys-hyperscaler-capex-forecasts-marked-up-by-85bn-to-close-in-on-1trn-by-2027/
  - The Motley Fool(S&P Global 인용), "Hyperscalers driving AI capex", 2026-09-06, https://fool.com/investing/2026/09/06/hyperscalers-driving-ai-capex-cash-flow
  - FourWeekMBA(JPMorgan 보도 인용), "JPMorgan Sees Big Tech Capex Up 58% to $1.27T in 2027", 2026-11-29, https://fourweekmba.com/ai-jpmorgan-sees-big-tech-capex-up-58-to-1-27t-in-2027/
  - Fortune, "CoreWeave CEO cites sold out capacity … backlog swells to $104 billion", 2026-08-11, https://fortune.com/2026/08/11/coreweave-ceo-michael-intrator-cites-sold-out-capacity-as-revenue-more-than-doubles-and-backlog-swells-to-104-billion/
  - Epoch AI, "OpenAI Stargate: where the US sites stand", 2026-04, https://epoch.ai/publications/openai-stargate-where-the-us-sites-stand
- **2027 전망**: 2027년에도 GPU 클라우드 용량은 공급이 부족한 상태가 이어질 가능성이 큽니다. 다만 실제 가동 용량은 전력과 건설 일정에 묶여 있습니다. Abilene에서 1.2GW를 넘는 확장이 무산됐고 Epoch AI는 완공 일정을 몇 달 늦춰 잡았습니다. 이런 사례처럼 발표된 GW와 실제 가동 GW의 차이가 커질 것입니다.
- **확신도**: 중상. 투자 방향은 모든 기관이 같지만, 금액은 기관에 따라 0.5조 달러 가까이 벌어집니다.
- **관찰할 신호**: 2027년 1월 하이퍼스케일러들이 내놓는 연간 설비투자 가이던스, "용량 제약" 문구가 계속되는지, Epoch AI 데이터센터 트래커의 가동 일정 수정, 2027년에 계약이 끝나는 GPU의 재임대 가격.

### 6. 전력이 1차 제약: 계통 연계 지연, 현장 가스 발전, 전력 장비 부족
- **설명**: S&P Global(451 Research)은 미국 데이터센터 수요가 2025~2030년 사이 약 3배인 183GW로 늘어날 것으로 봅니다. BNEF는 2035년 미국 수요를 106GW로 전망합니다(두 기관은 기준이 다릅니다). IEA는 2025년 전 세계 데이터센터 전력 수요가 17% 늘었고 그중 AI 전용은 50% 늘었다고 보고했습니다. 계통 연계 대기가 길어지자 현장 자가발전(behind-the-meter)이 급증하고 있습니다. 약 46개 시설, 56GW가 현장 발전을 계획 중이며 대부분 가스입니다. 사례로는 VoltaGrid가 Oracle에 2.3GW를 공급하는 계약, Microsoft와 Chevron의 2.7GW 계약이 있습니다. GE Vernova는 대형 가스터빈이 2028년까지 매진이라고 밝혔고, 대형 변압기 리드타임은 2~4년(Wood Mackenzie, Reuters)입니다. 원자력과 SMR은 대부분 2030년대 중반이 목표인 의향서(MOU) 단계입니다.
- **근거**:
  - S&P Global Market Intelligence, "Surging US data center power demand tests sustainability targets", 2026-05-06, https://www.spglobal.com/market-intelligence/en/news-insights/articles/2026/5/surging-us-data-center-power-demand-tests-sustainability-targets-101100707
  - BloombergNEF, "AI and the Power Grid: Where the Rubber Meets the Road", 2026(날짜 미확인), https://about.bnef.com/insights/clean-energy/ai-and-the-power-grid-where-the-rubber-meets-the-road/
  - Lawrence Berkeley National Laboratory, "Integrating AI data centers with the power grid", 2026-07, https://eta-publications.lbl.gov/sites/default/files/2026-07/integrading_ai_data_centers_with_the_power_grid.pdf
  - E&E News, "Data centers increasingly turn to off-grid gas", 날짜 미확인, https://www.eenews.net/articles/data-centers-increasingly-turn-to-off-grid-gas/
  - pv magazine USA, "U.S. transformer market faces severe supply constraints as lead times extend to four years", 2026-05-11, https://pv-magazine-usa.com/2026/05/11/u-s-transformer-market/
  - Kitco/Reuters, "US power companies scramble to secure equipment…", 2026-07-09, https://www.kitco.com/news/off-the-wire/2026-07-09/us-power-companies-scramble-secure-equipment-surging-data-center
- **2027 전망**: 2027년 데이터센터 입지는 "전력을 언제 받을 수 있느냐"로 결정됩니다. 현장 가스 발전과 연료전지, 이동식 발전기가 임시 해법으로 확산될 것입니다. Eaton과 Siemens Energy의 미국 변압기·개폐기 신규 공장이 2027년에 가동되면 장비 부족은 일부 풀리지만 근본적인 해소는 어렵습니다. 2027년에 원자력이 실질적으로 기여하는 부분은 기존 원전과의 PPA나 재가동 정도로 제한됩니다(전망). 2027년만 따로 떼어 낸 전력 수요 수치는 찾지 못했습니다.
- **확신도**: 상. 여러 독립 기관과 장비 업체의 공식 발언이 같은 방향을 가리킵니다.
- **관찰할 신호**: PJM·ERCOT의 대형 부하 연계 대기 규모, 가스터빈 신규 수주 리드타임, Eaton·Siemens Energy 공장 가동 시점, 하이퍼스케일러 원전 PPA와 SMR의 최종투자결정(FID) 여부.

### 7. 1MW 랙 시대: 800VDC 배전, 액체냉각 의무화, 광 인터커넥트(CPO)
- **설명**: Nvidia는 Kyber 세대에 맞춰 2027년부터 1MW 이상 랙을 위한 800VDC 배전으로 넘어가겠다고 밝혔고, 총소유비용(TCO) 최대 30% 절감을 내세웁니다. Vera Rubin NVL72는 랙당 약 180~220kW이고 45°C 온수 액체냉각을 씁니다. 1MW 밀도에서는 액체냉각이 필수라는 데 업계 의견이 모입니다. 네트워크 쪽에서는 Nvidia의 CPO 스위치가 출시됐습니다. Quantum-X는 2026년 초, Spectrum-X Photonics는 2026년 하반기이며, 포트당 전력이 25W에서 5W로 줄어든다는 것은 공급사 주장입니다.
- **근거**:
  - NVIDIA Technical Blog, "NVIDIA 800 V HVDC Architecture Will Power the Next Generation of AI Factories", 2025-05(HPCwire 재게재 2026-06), https://developer.nvidia.com/blog/nvidia-800-v-hvdc-architecture-will-power-the-next-generation-of-ai-factories
  - Schneider Electric Blog, "800 VDC data center cooling: implications…", 2026-04-15, https://blog.se.com/datacenter/2026/04/15/800-vdc-data-center-cooling-infrastructure-evolution-operational-impact/
  - The Next Platform, "Not so fast on that charge for 800 volt datacenter power", 2026-05-27, https://www.nextplatform.com/compute/2026/05/27/not-so-fast-on-that-charge-for-800-volt-datacenter-power/5246760
  - NVIDIA Technical Blog, "Scaling AI Factories with Co-Packaged Optics for Better Power Efficiency", 날짜 미확인, https://developer.nvidia.com/blog/scaling-ai-factories-with-co-packaged-optics-for-better-power-efficiency
- **2027 전망**: 2027년에는 800VDC와 랙 단위 액체냉각을 전제로 한 신규 데이터센터 설계가 표준이 되어 갑니다. 실제 1MW 랙 가동은 Kyber 출하 일정에 따라 2027년 말이나 그 이후가 될 수 있습니다. The Next Platform 등은 800VDC 전환 속도를 신중하게 봅니다. CPO는 스케일아웃 스위치부터 확산되고, GPU 간 스케일업 링크에 광을 적용하는 것은 2027년 이후 과제로 남습니다(전망).
- **확신도**: 중. 방향은 분명하지만 일정의 상당 부분이 공급사(Nvidia, 전력·냉각 장비 업체) 발표에 의존합니다.
- **관찰할 신호**: OCP 800VDC 표준 확정, Vertiv·Schneider·Eaton의 800VDC 제품 매출, CPO 스위치의 대규모 고객 배치 공개, Kyber 시제품 공개.

### 8. 엣지·소비자 기기: AI 메모리 수요에 밀린 "역풍"
- **설명**: IDC는 AI 데이터센터가 DRAM·NAND를 흡수하는 것을 주원인으로 꼽으며 2027년 전망을 다음과 같이 내놨습니다(2026년 11~12월 발표). 스마트폰 출하는 12.6% 줄어 9.53억 대로 2012년 이후 처음 10억 대 아래로 내려가고, 평균판매가는 16.5% 오른 682달러가 됩니다. PC 출하는 11.2% 줄어 2.27억 대가 되고 가격은 15.7% 오릅니다. IDC는 메모리 공급 해소 시점을 빨라야 2028년 하반기로 봅니다. 그동안 AI PC의 기준으로 여겨지던 16GB RAM이 오히려 후퇴할 가능성도 언급됐습니다.
- **근거**:
  - IDC Blog, (기기 시장 전망), 2026-12-02, https://www.idc.com/?p=124305
  - gHacks, "IDC Says PC and Phone Prices Will Keep Rising Until at Least Late 2028 as AI Eats Memory Supply", 2026-12-04, https://ghacks.net/2026/12/04/idc-says-pc-and-phone-prices-will-keep-rising-until-at-least-late-2028-as-ai-eats-memory-supply/
  - SCMP, "AI's hunger for memory chips making smartphones even pricier in 2027", 2026, https://scmp.com/tech/tech-trends/article/3376695/ais-hunger-memory-chips-making-smartphones-even-pricier-2027
  - IDC Blog, "Higher ASPs, Lower Unit Volumes: How the Memory Crisis Is Reshaping the PC and Smartphone Outlook", 2026-02-26, https://www.idc.com/resource-center/blog/higher-asps-lower-unit-volumes-how-the-memory-crisis-is-reshaping-the-pc-and-smartphone-outlook
- **2027 전망**: 2027년 온디바이스 AI는 하드웨어 보급이 아니라 **메모리 효율(작은 모델, 양자화)** 쪽에서 경쟁하게 될 가능성이 큽니다. NPU 탑재 PC의 대수를 따로 집계한 2027년 전망치는 찾지 못했습니다.
- **확신도**: 중상. IDC 전망이 일관되게 나오지만 원문을 직접 확인하지는 못했습니다.
- **관찰할 신호**: 2027년 플래그십 스마트폰과 AI PC의 기본 RAM 용량, 모바일 DRAM 계약 가격, IDC·Counterpoint의 분기 출하 실적.

## 불확실성·반론
- **수요 과대추정과 금융 리스크**: 발표된 GW 계약은 상당수가 "최대(up to)" 계약이거나 마일스톤 조건부입니다. 공급사가 고객에 자금을 대는 구조(AMD 워런트 등)도 지적됩니다. 금융 조달이 실패하면 Abilene 확장 무산처럼 계획 용량이 줄어들 수 있습니다.
- **병목 완화가 빨라질 가능성**: CoWoS가 60~100% 늘어나고 메모리 3사가 증설에 나서면, 2028년 이후 공급 과잉으로 돌아설 수 있습니다. 메모리 산업은 원래 주기적으로 호황과 불황을 오갑니다.
- **공급사 주도 일정의 신뢰성**: 800VDC, 1MW 랙, CPO 효율, MI500 "1,000배" 같은 수치는 공급사의 목표치이자 주장입니다. Rubin Ultra 지연과 설계 변경 보도는 확인되지 않았습니다.
- **전력 대안의 현실성**: 현장 가스 발전 프로젝트 중 상당수는 의향서 단계라는 지적이 있습니다(EPC 업계 보고서). 가스터빈 공급도 2028년까지 매진입니다.
- **수치 간 불일치**: Broadcom의 2027년 AI 매출 전망(1,000억 달러 vs 1,150억 달러), CoWoS 2027년 말 생산능력(11.2만~20만 웨이퍼/월), 설비투자 전망(1.1조~1.6조 달러)이 출처마다 다릅니다.
- **검증 한계**: 이번 조사는 WebFetch가 막혀 원문을 확인하지 못했고 검색 요약에만 의존했습니다. Morgan Stanley와 JPMorgan의 수치는 2차 보도라 특히 주의해야 합니다.

## 타 팀 전달
- (industry) Broadcom의 FY2027 AI 매출 가이던스(1,000억 달러 vs 1,150억 달러)와 CoreWeave 백로그·순손실, JPMorgan이 추정한 2027~2028년 자금 부족액 5,950억 달러는 밸류에이션·투자 관점의 후속 확인이 필요합니다.
- (industry) AMD가 OpenAI에 준 워런트(최대 1.6억 주)와 Anthropic의 AMD 계약에 얽힌 공급사 금융 구조는 순환 투자 리스크 분석 대상입니다.
- (policy) Huawei Ascend의 생산능력과 HBM 제약은 대중국 수출 통제(HBM, 장비)의 효과를 평가하는 근거로 연결됩니다.
- (policy) 대형 부하의 계통 연계 규칙(PJM·ERCOT)과 현장 가스 발전의 환경 인허가는 규제 측면에서 검토가 필요합니다.
- (models) 메모리 부족 때문에 온디바이스 모델의 경량화와 양자화 수요가 커질 가능성이 있습니다.
- (agents) Nvidia가 Vera Rubin을 "agentic AI factory"로 마케팅하고 있습니다. 에이전트 워크로드가 긴 컨텍스트 추론 수요를 끌어올리는지 확인이 필요합니다.

## 참고 문헌
1. NVIDIA Vera Rubin Ramps Into Full Production to Power Agentic AI Factories Worldwide — NVIDIA IR, 2026, https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Vera-Rubin-Ramps-Into-Full-Production-to-Power-Agentic-AI-Factories-Worldwide
2. Nvidia expects to sell $20 billion worth of Vera Rubin hardware this quarter — Tom's Hardware, 2026, https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-expects-to-sell-usd20-billion-worth-of-vera-rubin-hardware-this-quarter-would-account-for-20-percent-of-data-center-revenue-its-fastest-ramp-in-company-history
3. Nvidia's Huang vows to deliver 'giant amounts' of Vera Rubin — Tom's Hardware, 2026, https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-huang-vows-to-deliver-giant-amounts-of-vera-rubin-company-says-that-our-roadmap-is-intact
4. Samsung Warns AI Memory Shortage Could Worsen in 2027 — eWeek, 2026, https://www.eweek.com/news/samsung-ai-memory-chip-shortage-2027-apac/
5. Samsung: memory shortages worse in 2027, supply constraints persist into 2028 — Wccftech, 2026, https://wccftech.com/samsung-memory-shortages-worse-in-2027-supply-constraints-persist-into-2028/
6. Memory capacity for all of 2027 has reportedly been booked and sold — TweakTown(DigiTimes 인용), 2026, https://www.tweaktown.com/news/113004/memory-capacity-for-all-of-2027-has-reportedly-been-booked-and-sold-with-no-more-dram-or-hbm-available/
7. TSMC reportedly targets … capacity boost by mid-2027, CoWoS to double by 2028 — TrendForce, 2026-09-14, https://trendforce.com/news/2026/09/14/news-tsmc-reportedly-targets-22-2nm-16-3nm-capacity-boost-by-mid-2027-cowos-to-double-by-2028
8. TSMC CoWoS supply-demand gap reportedly seen narrowing from 20% to 10% by end-2026 — TrendForce, 2026-06-15, https://www.trendforce.com/news/2026/06/15/news-tsmc-cowos-supply-demand-gap-reportedly-seen-narrowing-from-20-to-10-by-end-2026-as-capacity-expands
9. Report: TSMC to double CoWoS capacity by 2028 — Wccftech, 2026, https://wccftech.com/report-tsmc-to-double-cowos-capacity-by-2028-as-ai-chip-shortage-spills-over-to-rivals/
10. The custom AI ASIC state of play (May 2026) — Tom's Hardware, 2026-05, https://www.tomshardware.com/tech-industry/semiconductors/custom-ai-asics-examined-from-broadcom-to-mtia
11. Broadcom reportedly eyes $100B AI chip revenue in 2027 — TrendForce, 2026-03-05, https://www.trendforce.com/news/2026/03/05/news-broadcom-reportedly-eyes-100b-ai-chip-revenue-in-2027-backed-by-six-key-clients-including-google-meta/
12. Prediction: custom silicon will be the next boom — The Motley Fool, 2026-10-07, https://fool.com/investing/2026/10/07/prediction-custom-silicon-will-be-the-next-boom/
13. OpenAI and AMD strategic partnership — OpenAI, 2025-10, https://openai.com/index/openai-amd-strategic-partnership
14. AMD unveils full MI400 product lineup, claims MI500 … — DatacenterDynamics, 2026, https://www.datacenterdynamics.com/en/news/amd-unveils-full-mi400-product-lineup-claims-mi500-chips-will-deliver-1000x-increase-in-ai-performance/
15. Huawei details AI accelerator roadmap, pulls in next-generation Ascend NPUs — Tom's Hardware, 2026, https://www.tomshardware.com/tech-industry/artificial-intelligence/huawei-details-ai-accelerator-roadmap-pulls-in-next-generation-ascend-npus-by-quarters-fp4-performance-of-the-ascend-960pr-doubles-expectations
16. Huawei's roadmap to 2031 — Epoch AI, 날짜 미확인, https://epoch.ai/publications/huaweis-roadmap-to-2031
17. Nvidia Groq 3 — IEEE Spectrum, 2026, https://spectrum.ieee.org/nvidia-groq-3
18. Nvidia's $20 billion Groq deal produces its first chip — Tom's Hardware, 2026, https://www.tomshardware.com/tech-industry/semiconductors/nvidias-20-billion-groq-deal-produces-its-first-chip
19. Nvidia LPX deep dive — The Register, 2026-03-19, https://www.theregister.com/2026/03/19/nvidia_lpx_deep_dive/
20. Inference Becomes the Next AI Chip Battleground — Data Center Knowledge, 날짜 미확인, https://datacenterknowledge.com/data-center-chips/inference-becomes-the-next-ai-chip-battleground
21. Moody's hyperscaler capex forecasts marked up by $85bn to close in on $1trn by 2027 — DatacenterDynamics, 2026, https://datacenterdynamics.com/en/news/moodys-hyperscaler-capex-forecasts-marked-up-by-85bn-to-close-in-on-1trn-by-2027/
22. Hyperscalers driving AI capex — The Motley Fool(S&P Global 인용), 2026-09-06, https://fool.com/investing/2026/09/06/hyperscalers-driving-ai-capex-cash-flow
23. JPMorgan Sees Big Tech Capex Up 58% to $1.27T in 2027 — FourWeekMBA, 2026-11-29, https://fourweekmba.com/ai-jpmorgan-sees-big-tech-capex-up-58-to-1-27t-in-2027/
24. Goldman Sachs projects $1.2T in AI infrastructure capex by 2027 — Crypto Briefing, 2026, https://cryptobriefing.com/goldman-sachs-ai-infrastructure-capex-2027/
25. CoreWeave CEO cites sold out capacity … backlog swells to $104 billion — Fortune, 2026-08-11, https://fortune.com/2026/08/11/coreweave-ceo-michael-intrator-cites-sold-out-capacity-as-revenue-more-than-doubles-and-backlog-swells-to-104-billion/
26. OpenAI Stargate: where the US sites stand — Epoch AI, 2026-04, https://epoch.ai/publications/openai-stargate-where-the-us-sites-stand
27. Oracle and OpenAI scrap planned 600MW Abilene expansion — Tom's Hardware, 2026, https://www.tomshardware.com/tech-industry/oracle-and-openai-scrap-planned-600mw-abilene-expansion
28. Surging US data center power demand tests sustainability targets — S&P Global Market Intelligence, 2026-05-06, https://www.spglobal.com/market-intelligence/en/news-insights/articles/2026/5/surging-us-data-center-power-demand-tests-sustainability-targets-101100707
29. AI and the Power Grid: Where the Rubber Meets the Road — BloombergNEF, 2026, https://about.bnef.com/insights/clean-energy/ai-and-the-power-grid-where-the-rubber-meets-the-road/
30. Integrating AI data centers with the power grid — Lawrence Berkeley National Laboratory, 2026-07, https://eta-publications.lbl.gov/sites/default/files/2026-07/integrading_ai_data_centers_with_the_power_grid.pdf
31. Data centers increasingly turn to off-grid gas — E&E News, 날짜 미확인, https://www.eenews.net/articles/data-centers-increasingly-turn-to-off-grid-gas/
32. Behind-the-meter AI projects surge in U.S. — National Association of Manufacturers, 날짜 미확인, https://nam.org/behind-the-meter-ai-projects-surge-in-u-s/
33. U.S. transformer market faces severe supply constraints as lead times extend to four years — pv magazine USA, 2026-05-11, https://pv-magazine-usa.com/2026/05/11/u-s-transformer-market/
34. US power companies scramble to secure equipment as surging data center demand strains supplies — Kitco/Reuters, 2026-07-09, https://www.kitco.com/news/off-the-wire/2026-07-09/us-power-companies-scramble-secure-equipment-surging-data-center
35. NVIDIA 800 V HVDC Architecture Will Power the Next Generation of AI Factories — NVIDIA Technical Blog, 2025(HPCwire 재게재 2026-06), https://developer.nvidia.com/blog/nvidia-800-v-hvdc-architecture-will-power-the-next-generation-of-ai-factories
36. 800 VDC data center cooling: implications, infrastructure evolution & operational impact — Schneider Electric, 2026-04-15, https://blog.se.com/datacenter/2026/04/15/800-vdc-data-center-cooling-infrastructure-evolution-operational-impact/
37. Not so fast on that charge for 800 volt datacenter power — The Next Platform, 2026-05-27, https://www.nextplatform.com/compute/2026/05/27/not-so-fast-on-that-charge-for-800-volt-datacenter-power/5246760
38. Scaling AI Factories with Co-Packaged Optics for Better Power Efficiency — NVIDIA Technical Blog, 날짜 미확인, https://developer.nvidia.com/blog/scaling-ai-factories-with-co-packaged-optics-for-better-power-efficiency
39. IDC 기기 시장 전망 블로그 — IDC, 2026-12-02, https://www.idc.com/?p=124305
40. IDC Says PC and Phone Prices Will Keep Rising Until at Least Late 2028 — gHacks, 2026-12-04, https://ghacks.net/2026/12/04/idc-says-pc-and-phone-prices-will-keep-rising-until-at-least-late-2028-as-ai-eats-memory-supply/
41. AI's hunger for memory chips making smartphones even pricier in 2027 — SCMP, 2026, https://scmp.com/tech/tech-trends/article/3376695/ais-hunger-memory-chips-making-smartphones-even-pricier-2027
42. Higher ASPs, Lower Unit Volumes: How the Memory Crisis Is Reshaping the PC and Smartphone Outlook — IDC, 2026-02-26, https://www.idc.com/resource-center/blog/higher-asps-lower-unit-volumes-how-the-memory-crisis-is-reshaping-the-pc-and-smartphone-outlook
