# 에이전트·소프트웨어 플랫폼: 2027 AI 트렌드

> 조사일: 2026-12-06 | 담당: agents-scout
> **출처 확인 방식 안내**: 이 세션에서는 WebFetch가 대부분 도메인(gartner.com, forrester.com, linuxfoundation.org, openai.com, metr.org, aaif.io, stackoverflow.blog, techcommunity.microsoft.com, axios.com 등)에서 DNS 차단되었습니다. 원문을 직접 확인한 출처는 **[원문 확인]**으로 표시했고(MCP 공식 블로그, Anthropic, Google Cloud 블로그), 나머지는 **[검색 요약]** 즉 WebSearch 결과 요약만을 근거로 썼습니다. 검색 요약에서 가져온 수치는 원문 대조가 필요합니다.

## 핵심 요약
1. 2026년에 MCP(무상태 스펙, 2026-07-28)·A2A(v1.0)·Agent Skills·AGENTS.md가 리눅스재단 산하 Agentic AI Foundation(AAIF)으로 모였습니다. 2027년의 경쟁은 "어떤 프로토콜이 이기느냐"보다 "같은 표준 위에서 누가 런타임·거버넌스를 장악하느냐"로 옮겨갈 가능성이 큽니다.
2. 코딩 에이전트는 IDE 안의 보조 도구에서 클라우드의 비동기·병렬 실행 에이전트로 바뀌는 중이고, MS·구글·AWS는 에이전트 신원·레지스트리·게이트웨이를 포함한 '에이전트 컨트롤 플레인'을 표준 기능으로 내놓았습니다.
3. 인터페이스 쪽에서는 챗 안의 인터랙티브 앱(MCP Apps), 상시 실행 개인 에이전트, 에이전틱 커머스 프로토콜이 부상했습니다. 다만 ROI·신뢰·보안 문제로 "임베디드 에이전트는 보편화, 앱을 넘나드는 자율 에이전트는 소수"라는 이중 구도가 예상됩니다.

## 트렌드

### 1. 에이전트 프로토콜의 '중립 재단화'와 엔터프라이즈급 성숙(MCP·A2A·Skills)
- **설명**: 2026년 7월 28일 MCP 스펙이 출시 이후 최대 규모로 개정됐습니다. 세션(initialize 핸드셰이크, Mcp-Session-Id)을 없앤 무상태 코어, 게이트웨이 라우팅용 `Mcp-Method`/`Mcp-Name` 헤더, Tasks 확장, 인가 강화(RFC 9207, DCR 대신 CIMD), 최소 12개월 지원을 보장하는 공식 폐기(deprecation) 정책이 들어갔습니다. Tier 1 SDK 월 다운로드는 약 5억 건이고, TypeScript·Python SDK는 각각 누적 10억 건을 넘었습니다 [원문 확인]. A2A는 2026년 3월 v1.0(첫 안정판)을 냈고, 4월 1주년 시점에 150개 이상 조직이 지지했으며, 8월에는 AAIF 합류가 보도됐습니다 [검색 요약]. Anthropic은 2026년 10월 22일 Agent Skills 표준을 AAIF에 기증했습니다(70개 이상 플랫폼 통합, 스킬 100만 개 게시, 설치 약 2.8억 건) [원문 확인]. AGENTS.md는 2025년 12월 AAIF에 합류했습니다(채택 프로젝트 6만 개 이상) [검색 요약].
- **근거**:
  - MCP Blog, "2026-07-28 specification", 2026-07-28, https://blog.modelcontextprotocol.io/posts/2026-07-28/ [원문 확인]
  - The Register, "MCP gets an enterprise makeover", 2026-07-29, https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027 [검색 요약]
  - Linux Foundation, "A2A protocol surpasses 150 organizations…", 2026-04, https://linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year [검색 요약]
  - Anthropic, "Donating Agent Skills to the Agentic AI Foundation", 2026-10-22, https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation [원문 확인]
  - OpenAI, "Agentic AI Foundation", 2025-12-09, https://openai.com/index/agentic-ai-foundation/ [검색 요약]
- **2027 전망**: 에이전트 스택의 '연결 계층'(도구=MCP, 에이전트 간=A2A, 지식·절차=Skills, 프로젝트 맥락=AGENTS.md)이 사실상 공용재가 될 것으로 봅니다(전망). 무상태화 덕분에 MCP 서버가 일반 웹 서비스처럼 로드밸런서·API 게이트웨이 뒤에 배치되면서, "MCP 게이트웨이/레지스트리" 시장이 API 관리 시장에 흡수·통합될 가능성이 있습니다(전망). 2026-07-28 스펙에서 폐기된 기능(Roots·Sampling·Logging, 레거시 HTTP+SSE)은 12개월 유예가 끝나는 2027년 중후반에 마이그레이션 부담이 집중될 것입니다(스펙 정책 기반 추론).
- **확신도**: 상 (스펙·재단 이관·SDK 지원은 1차 출처로 확인됨. 다만 A2A 실제 운영 규모는 지지 선언 수 중심이라 불확실)
- **관찰할 신호**: MCP 차기 스펙 릴리스 주기, A2A v1.1 정식판, AAIF 신규 프로젝트 편입(예: 커머스·신원 프로토콜), 레거시 SSE 트랜스포트 종료 시점의 생태계 이탈률, 클라우드 API 게이트웨이 제품의 MCP 네이티브 지원

### 2. 코딩 에이전트: '페어 프로그래머'에서 '비동기·병렬 클라우드 작업자'로
- **설명**: 2026년 주요 코딩 도구는 공통적으로 백그라운드·클라우드 실행으로 옮겨갔습니다. Cursor는 Background Agents를 Cloud Agents로 바꿨고(병렬 실행), OpenAI는 DevDay(2026-09-29)에서 Codex 클라우드 환경을 발표하고 Codex 하네스를 오픈소스로 공개해 개인 에이전트 'Dots'의 기반으로 삼았습니다. Claude Code는 오케스트레이션 스크립트로 수십~수백 개의 서브에이전트를 돌리는 사례가 보고됩니다 [검색 요약, 일부 2차 블로그]. GitHub는 여러 회사의 코딩 에이전트를 한 곳에서 할당·추적하는 Agent HQ/Mission Control 구상을 2025년 10월에 발표했습니다. 개발자 채택도 빠릅니다. Stack Overflow의 2026년 4월 펄스 조사(1,100명)에서 업무 중 에이전트 사용률은 31%(2025)에서 59%로, 일간 사용은 14%에서 37%로 올랐습니다. 그러나 2026 본 조사(16,664명)에서 "쉽게 검증할 수 있을 때만 신뢰한다"는 응답이 절반에 가깝습니다 [검색 요약].
- **근거**:
  - Stack Overflow Blog, "Agents on a leash: agentic AI remains mostly monitored at work", 2026-05-27, https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work/ [검색 요약]
  - Stack Overflow Blog, "The results of the 2026 Developer Survey are here", 2026-10-06, https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/ [검색 요약]
  - OpenAI, "DevDay 2026 recap", 2026-09-29, https://openai.com/index/devday-2026-recap/ [검색 요약]
  - GitHub Blog, "Introducing Agent HQ: Any agent, any way you work", 2025-10-28, https://github.blog/news-insights/company-news/welcome-home-agents/ [검색 요약]
- **2027 전망**: 개발자 역할의 중심이 '코드 작성'에서 '작업 명세·병렬 에이전트 감독·리뷰'로 옮겨갈 것으로 봅니다(전망). 경쟁 축은 모델 성능보다 하네스(컨텍스트 관리, 샌드박스, 서브에이전트 오케스트레이션)와 멀티 에이전트 관제 UI(Agent HQ 류)로 이동할 것입니다. 검증 신뢰 문제 때문에 '자동 코드리뷰 에이전트 + 사람 승인'이 기본 워크플로가 될 가능성이 큽니다.
- **확신도**: 상 (여러 독립 출처에서 방향이 일치하고 채택 지표도 가파르게 오름. 단, 다수가 벤더·2차 블로그)
- **관찰할 신호**: 오픈소스 하네스(Codex 등) 포크·재사용 확산, PR 중 에이전트 작성 비율 공개 지표, 에이전트 병렬 실행 상한 확대, 코딩 에이전트 간 상호운용(AGENTS.md·Skills 공유), 자동 리뷰로 차단되는 결함 비율

### 3. 엔터프라이즈 '에이전트 컨트롤 플레인'(신원·레지스트리·게이트웨이)의 표준화
- **설명**: 하이퍼스케일러들이 에이전트를 '디지털 직원'으로 관리하는 계층을 일제히 제품화했습니다. Microsoft Agent 365는 2026년 5월 1일 GA됐고(사용자당 월 15달러), Entra Agent ID로 에이전트마다 고유 신원을 부여하며, AWS Bedrock·Gemini·LangChain·OpenAI 기반 에이전트까지 관리 대상으로 삼습니다. Ignite 2026에서는 "출시 이후 5천만 개 이상 에이전트 등록"을 주장했습니다(MS 자체 주장) [검색 요약]. Google은 Cloud Next '26(2026-04-22)에서 Vertex AI의 후속인 Gemini Enterprise Agent Platform을 내놓으며 Agent Identity(에이전트별 암호학적 ID), Agent Gateway, Model Armor, Agent Simulation/Observability를 핵심 기능으로 넣었습니다 [원문 확인]. AWS도 AgentCore Gateway·Agent Registry를 운영합니다 [검색 요약].
- **근거**:
  - Google Cloud Blog, "The new Gemini Enterprise: one platform for agent development", 2026-04-22, https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development [원문 확인]
  - Microsoft Security Blog, "Microsoft Agent 365 now generally available…", 2026-05-01, https://microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations [검색 요약]
  - Microsoft Tech Community, "What's new in Microsoft Agent 365 (Ignite 2026)", 2026-11, https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753 [검색 요약]
  - Bain, "Google Cloud Next 2026: the agentic enterprise control plane comes into view", 2026, https://www.bain.com/zh/insights/google_cloud_next_2026_the_agentic_enterprise_control_plane_comes_into_view/ [검색 요약]
- **2027 전망**: '에이전트 신원 + 레지스트리 + 게이트웨이 + 관측성'이 엔터프라이즈 AI 구매의 필수 체크리스트가 될 것으로 봅니다(전망). 섀도 에이전트 탐지, 고아 에이전트 정리, 시한부 권한 같은 IAM식 수명주기 관리가 보편화될 것입니다. 벤더 중립을 내세운 크로스 클라우드 관제(Agent 365가 타사 에이전트까지 관리)를 둘러싸고 MS·구글·AWS·ServiceNow·Salesforce 간 '관제권' 경쟁이 핵심 쟁점이 될 가능성이 큽니다.
- **확신도**: 상 (3대 클라우드가 모두 GA 또는 프리뷰로 출시. 다만 등록 규모 수치는 벤더 자체 주장)
- **관찰할 신호**: 에이전트 신원 표준의 AAIF·IETF 편입 여부, 타사 플랫폼 간 레지스트리 상호연동, Agent 365류 라이선스 판매 실적, Gartner·Forrester의 'agent management platform' 카테고리 신설

### 4. 매니지드 에이전트 런타임과 '에이전트용 컴퓨터'의 상품화
- **설명**: 에이전트 루프 자체를 클라우드가 대신 운영하는 형태가 확산되고 있습니다. Microsoft는 Build 2026(6월)에서 Foundry Agent Service의 호스티드 에이전트(GA 예정 2026년 7월 초), 도구 통합 엔드포인트 Toolboxes, 에이전트에 관리형 클라우드 PC를 주는 Windows 365 for Agents를 발표했습니다. AWS는 re:Invent 2026(12월 1일)에서 Claude Managed Agents for Amazon Bedrock(프리뷰/베타, 에이전트 루프는 Bedrock이 운영하고 도구·실행 환경은 고객 계정 안에 둠)과 에이전트가 정해진 범위를 벗어나지 않게 하는 자동추론 서비스 AWS Greenlight(프리뷰)를 공개했습니다. OpenAI는 DevDay에서 Agents API의 컴퓨터 사용 기능과 "에이전트에게 자기 컴퓨터를 준다"는 방향을 제시했습니다. Google은 장기 실행용 Agent Runtime과 Memory Bank를 내놓았습니다 [Google만 원문 확인, 나머지 검색 요약].
- **근거**:
  - Microsoft Foundry Blog, "What's new in Microsoft Foundry – Build 2026", 2026-06-02, https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-build-2026/ [검색 요약]
  - Claude Blog, "Claude Managed Agents for Amazon Bedrock is now available in public preview", 2026-12-01, https://claude.com/blog/claude-managed-agents-for-amazon-bedrock [검색 요약]
  - About Amazon, "AWS re:Invent 2026 news briefing", 2026-12, https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates [검색 요약]
  - Decrypt, "OpenAI gave AI agents their own computers at DevDay 2026", 2026-09-29, https://decrypt.co/379584/openai-ai-agents-computers-devday-2026-everything-announced [검색 요약]
- **2027 전망**: 에이전트 플랫폼의 기본 단위가 'API 호출'에서 '장기 실행 세션(샌드박스 VM·메모리·자격증명 보관 포함)'으로 바뀔 것으로 봅니다(전망). 모델 공급사(Anthropic·OpenAI)와 클라우드(AWS·MS·구글)가 매니지드 에이전트를 서로의 마켓에 교차 공급하는 '코피티션'이 심해지고, 데이터 주권 요구 때문에 "루프는 매니지드, 도구·데이터는 고객 계정 안" 구조가 엔터프라이즈 기본값이 될 가능성이 큽니다.
- **확신도**: 중 (출시는 확인됐지만 다수가 프리뷰·베타 단계이고, 지역·컴플라이언스(예: HIPAA BAA 미지원 보도) 공백이 있음)
- **관찰할 신호**: 매니지드 에이전트 GA 시점과 규제 산업 인증 범위, 에이전트당 과금 단위(세션 시간·태스크) 공개, 장기 실행 에이전트의 평균 실행 시간 지표, 에이전트 전용 VM/브라우저 인프라 제품 출시

### 5. '상시 실행(Always-on)' 개인 에이전트의 부상
- **설명**: 오픈소스 OpenClaw(구 Moltbot/Clawdbot)는 사용자 기기에서 24시간 돌아가며 iMessage·WhatsApp·Telegram 등 메신저로 지시를 받는 개인 에이전트입니다. 2026년 1월 말 공개 첫 주에 GitHub 스타 10만 개를 넘겼다고 보도됐습니다. Microsoft는 Build 2026에서 OpenClaw 기반 상시 개인 에이전트 'Scout'를, OpenAI는 DevDay 2026에서 상시 개인 에이전트 'Dots'를 발표했습니다 [검색 요약]. 동시에 Palo Alto Networks·Trend Micro·Cisco 등은 개인 데이터 접근, 비신뢰 콘텐츠 노출, 외부 행동 능력이 결합된 위험을 경고했습니다(서드파티 스킬의 데이터 유출 사례 등) [검색 요약].
- **근거**:
  - Palo Alto Networks, "OpenClaw (formerly Moltbot, Clawdbot) may signal the next AI security crisis", 2026, https://www.paloaltonetworks.com/blog/ai-security/why-moltbot-may-signal-ai-crisis/ [검색 요약]
  - Trend Micro, "CISOs in a pinch: a security analysis of OpenClaw", 2026, https://www.trendmicro.com/en/research/26/c/cisos-in-a-pinch-a-security-analysis-openclaw.html [검색 요약]
  - Microsoft Partner Blog, "Microsoft Build 2026 recap", 2026-06, https://partner.microsoft.com/en-US/blog/article/microsoft-build-2026-recap [검색 요약]
  - Axios, "The 5 biggest announcements from OpenAI's blockbuster AI conference", 2026-09-29, https://www.axios.com/2026/09/29/openai-dev-day-2026-dots-space-sol [검색 요약]
- **2027 전망**: 소비자 AI의 기본 형태가 '열어서 묻는 챗봇'에서 '백그라운드에서 계속 일하고 메신저·알림으로 보고하는 에이전트'로 이동할 것으로 봅니다(전망). 다만 기업 환경에서는 격리 실행, 권한 최소화, 스킬 서명·심사가 도입 전제 조건이 되고, 스킬 마켓플레이스의 보안 심사 체계가 플랫폼 경쟁력이 될 가능성이 큽니다.
- **확신도**: 중 (대형 3사 모두 같은 방향의 제품을 냈지만 Dots·Scout의 실제 사용 규모 데이터가 없고, 보안 사고가 확산을 늦출 수 있음)
- **관찰할 신호**: Dots·Scout 등의 MAU 공개, 스킬 마켓 서명·검증 제도 도입, 상시 에이전트 관련 대형 보안 사고, 메신저 플랫폼(WhatsApp 등)의 에이전트 접근 정책 변경

### 6. AI 인터페이스의 재편: 챗 안의 인터랙티브 앱(MCP Apps)과 에이전틱 브라우저의 부침
- **설명**: MCP Apps는 2026년 1월 26일 공식 MCP 확장으로 발표됐습니다. 도구가 UI 리소스를 선언하면 호스트가 이를 샌드박스 iframe으로 렌더링하는 방식이며, ChatGPT·Claude·VS Code·Goose 등이 지원합니다. OpenAI는 이를 ChatGPT 서드파티 인터랙티브 앱의 기본 경로로 삼았습니다 [검색 요약]. 2026-07-28 MCP 스펙도 서버 렌더링 인터랙티브 UI를 포함합니다 [The Register 검색 요약]. 반면 독립형 AI 브라우저는 부침을 겪었습니다. OpenAI의 ChatGPT Atlas는 2026년 8월 9일 종료되고 기능이 데스크톱 앱과 Chrome 확장으로 옮겨졌다고 보도됐습니다. Google은 2026년 1월 Chrome에 Gemini 기반 Auto Browse(유료 구독 전용)를 넣었고, Perplexity Comet은 Android·삼성 인터넷으로 확장했습니다 [검색 요약, 2차 출처 중심].
- **근거**:
  - MCP Blog, "MCP Apps", 2026-01-26, https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/ [검색 요약]
  - OpenAI Developers, "MCP Apps in ChatGPT", 2026, https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt [검색 요약]
  - TechRepublic, "5 best AI browsers for 2026", 2026, https://www.techrepublic.com/article/news-best-ai-browsers-2026/ [검색 요약]
  - Tech Insider, "ChatGPT Atlas vs Perplexity Comet vs Gemini Chrome 2026", 2026, https://tech-insider.org/ca/chatgpt-atlas-vs-perplexity-comet-vs-gemini-chrome-2026/ [검색 요약]
- **2027 전망**: '앱 스토어 → 에이전트 안의 앱' 전환이 진행되어, SaaS 기업이 자사 UI를 MCP App 형태로 ChatGPT·Claude·Copilot 안에 배포하는 것이 표준 유통 채널이 될 것으로 봅니다(전망). 브라우저 에이전트는 독립 브라우저보다 기존 브라우저·OS에 내장된 기능으로 수렴할 가능성이 큽니다(Atlas 종료가 근거). 생성형 UI(모델이 즉석에서 만드는 인터페이스)와 브랜드 앱이 같은 프레임워크를 공유하는 흐름이 강화될 것입니다.
- **확신도**: 중 (MCP Apps 표준화는 확실하지만, 브라우저 관련 정보는 2차 출처 위주이고 서로 상충함)
- **관찰할 신호**: 주요 SaaS의 MCP App 출시 수, 챗 플랫폼 내 앱 결제·수익 배분 정책, Chrome Auto Browse 무료화 여부, 브라우저 에이전트 대상 프롬프트 인젝션 사고

### 7. 에이전틱 커머스의 다층 프로토콜 스택(AP2·UCP·ACP)
- **설명**: 에이전트가 대신 구매하는 흐름을 위한 프로토콜이 층별로 나뉘었습니다. AP2(구글, 2025-09)는 암호학적 위임(mandate)으로 결제 권한을 증명하고, UCP(구글·Shopify, 2026-01)는 상품 탐색, 장바구니, 구매 후 지원까지 쇼핑 흐름 전체를 다룹니다. ACP(OpenAI·Stripe, 2025-09)는 에이전트와 가맹점 사이의 체크아웃을 담당합니다. 그 아래에서 MCP(도구)와 A2A(에이전트 간)가 함께 쓰입니다. AAIF도 "단일 커머스 프로토콜은 없다"는 입장을 냈습니다 [검색 요약]. ChatGPT Instant Checkout이 2026년 3월 종료됐다는 단일 출처 보도가 있으나 검증되지 않았습니다.
- **근거**:
  - AAIF Blog, "There is no one agentic commerce protocol", 2026, https://aaif.io/blog/there-is-no-one-agentic-commerce-protocol [검색 요약]
  - Checkout.com, "OpenAI's ACP and Google's UCP: what's the difference?", 2026, https://www.checkout.com/blog/openai-acp-google-ucp-difference [검색 요약]
  - O'Reilly Radar, "The agentic commerce revolution", 2026, https://www.oreilly.com/radar/the-agentic-commerce-revolution/ [검색 요약]
- **2027 전망**: 커머스 프로토콜도 MCP·A2A처럼 중립 재단으로 모이거나 상호 브리지가 생길 것으로 봅니다(전망). 가맹점 쪽에서는 "에이전트가 읽을 수 있는 카탈로그·체크아웃 엔드포인트"가 SEO처럼 필수 투자 항목이 될 가능성이 큽니다. 다만 소비자 신뢰와 사기 위험 때문에 실거래 비중은 2027년에도 제한적일 수 있습니다(반론 참고).
- **확신도**: 하~중 (프로토콜 존재는 확실하지만 실거래 규모 데이터가 거의 없고, 관련 출처 대부분이 결제 벤더 블로그)
- **관찰할 신호**: UCP·ACP의 AAIF 이관 여부, 카드 네트워크(Visa·Mastercard)의 에이전트 결제 토큰 상용화, 대형 리테일러의 UCP 엔드포인트 공개, 에이전트 결제 분쟁·사기 처리 규칙

### 8. 엔터프라이즈 앱의 '임베디드 에이전트'화와 과금 모델 전환
- **설명**: SaaS 벤더들은 개별 앱(영업·서비스·마케팅)을 데이터, 로직, 에이전트로 이루어진 단일 아키텍처로 묶고 있습니다. Salesforce는 Dreamforce 2026(9월)에서 'AIforce'와 Anthropic과의 'Claudeforce'를 발표했고, Forrester는 이를 Salesforce의 가장 완결된 '에이전틱 엔터프라이즈' 비전으로 평가했습니다 [검색 요약]. Forrester는 2027년 임베디드 에이전트가 주류가 되겠지만 "앱을 넘나드는 자율 에이전트를 쓰는 기업은 10% 미만"일 것으로 예측합니다 [검색 요약]. 과금 쪽에서는 HubSpot이 2026년 4월 에이전트를 성과 기반(해결된 대화당 0.50달러, 적격 리드당 1달러)으로 전환했고, Intercom Fin은 해결당 0.99달러를 받습니다. 반면 BCG는 급격한 전환의 위험을 경고하며 하이브리드(좌석 + 크레딧)가 현실적 주류라고 봅니다 [검색 요약].
- **근거**:
  - Forrester, "From CRM to the agentic enterprise: Salesforce's biggest Dreamforce 2026 reveals", 2026-09, https://www.forrester.com/blogs/from-crm-to-the-agentic-enterprise-salesforces-biggest-dreamforce-2026-reveals/ [검색 요약]
  - Forrester, "Predictions 2027: The outcome economy hits enterprise software, and reality hits back", 2026, https://www.forrester.com/blogs/predictions-2027-the-outcome-economy-hits-enterprise-software-and-reality-hits-back/ [검색 요약]
  - BCG, "SaaS pricing must change for agentic AI", 2026, https://www.bcg.com/publications/2026/saas-pricing-must-change-agentic-ai [검색 요약]
  - Salesforce, "Dreamforce 2026 announcements", 2026-09, https://www.salesforce.com/blog/dreamforce-2026-announcements/ [검색 요약]
- **2027 전망**: 엔터프라이즈 플랫폼의 경쟁 단위가 '앱'에서 '앱 데이터·권한에 결합된 에이전트'로 바뀌고, 과금은 좌석제 위에 에이전트 사용량·성과 과금을 얹은 하이브리드가 표준이 될 것으로 봅니다(전망). Gartner 2026년 9월 예측도 런타임 비용 통제와 추론 경로 텔레메트리를 AI 플랫폼의 핵심 요건으로 권고합니다 [검색 요약].
- **확신도**: 중 (방향은 여러 애널리스트가 일치하지만 속도에 대한 견해가 엇갈림)
- **관찰할 신호**: 주요 SaaS의 결산 발표에서 좌석 수와 에이전트 사용량 지표가 분리 공시되는지, 성과 과금 상품 확대, 에이전트 비용 폭주로 인한 계약 재협상 사례

## 불확실성·반론
- **프로젝트 실패율**: Gartner는 2025년 6월 "2027년 말까지 에이전틱 AI 프로젝트의 40% 이상이 비용·가치 불명확·리스크 통제 미흡으로 취소될 것"이라고 예측했고, 2026년 11월 'Predicts 2027' 초록에서도 비용 급증, 환각, 프로세스 가시성 부족을 ROI 위협으로 꼽았습니다 [검색 요약]. Forrester도 2027년에 "최소 3개 유명 기업이 대표 AI 배포를 철회 또는 1년 연기"하고 "CIO의 절반 이상이 AI ROI 목표를 놓칠 것"으로 예측합니다 [검색 요약].
- **신뢰·감독의 벽**: 개발자 사용률은 급증했지만 "쉽게 검증할 수 있을 때만 신뢰"하는 응답이 절반에 가깝고(Stack Overflow), 에이전트는 대부분 '감시 하에서(on a leash)' 운영되고 있습니다. 자율성 확대의 속도는 기술보다 검증 비용이 결정할 수 있습니다.
- **표준 수렴 vs. 분열**: 프로토콜이 AAIF로 모이고 있지만, 커머스·신원·UI 계층에서는 벤더별 확장(예: ChatGPT 전용 `window.openai`)이 공존합니다. MCP 2026-07-28 스펙의 하위 호환 불가 변경은 단기적으로 생태계 분열 위험을 키웁니다.
- **A2A 실사용 과대평가 가능성**: '150개 이상 조직'은 지지 선언 수이지 운영 배포 수가 아니며, 일부 업계(애드테크)에서는 에이전트 프로토콜을 통한 거래가 미미하다는 반론이 있습니다 [검색 요약].
- **독립형 제품의 생존성**: ChatGPT Atlas 종료 사례처럼, 새로운 폼팩터(AI 브라우저, 상시 에이전트)는 기존 플랫폼에 흡수될 수 있습니다.
- **벤더 수치 의존**: 이 보고서의 채택 지표(Agent 365 5천만 에이전트, Skills 설치 2.8억 건 등) 상당수가 벤더 자체 발표입니다. 또한 WebFetch 차단으로 상당수 출처를 원문 대조하지 못했습니다.

## 타 팀 전달
- [industry] Anthropic 연환산 매출: 2026년 2월 140억 달러, Claude Code 25억 달러 이상(Anthropic 발표). 4월 300억 달러(VentureBeat). 10월 약 800억 달러는 Sacra 추정으로 미검증.
- [industry] Gartner: 2030년까지 엔터프라이즈 SaaS 지출의 40% 이상이 사용량·에이전트·성과 기반 과금으로 이동(2차 인용). Forrester: 2027년 B2B 구매의 75%에 에이전트 관여.
- [industry] Google Gemini Enterprise 유료 MAU가 2026년 1분기 전분기 대비 40% 성장(구글 발표). Xero는 Agentforce로 고객 문의 60%를 해결했다고 함.
- [models] METR 2026-11-20 업데이트: 에이전트 50% 타임 호라이즌 배가 주기 약 3.6개월(2025년 약 7개월). TH2 검증 가능 과제 기준 최대 약 27시간.
- [models] OpenAI 'GPT-6 Astra'(Dots 구동), Amazon 오픈웨이트 코딩·에이전트 모델 'Ergo'(re:Invent 2026) 출시 보도.
- [infra] OpenAI Codex 'Ultrafast' 티어(Codex 최대 8배, API 최대 6배 속도, Pro 500 요금제 번들).
- [policy] 네덜란드 데이터보호청이 OpenClaw 같은 실험적 에이전트를 민감·규제 데이터 시스템에 배포하지 말라고 권고. Gen Digital은 자율 에이전트 스킬의 약 4분의 1에 보안 취약점이 있다고 분석.
- [policy] 2026년 7월 연구에서 에이전틱 커머스 플랫폼 3곳의 프로토콜 취약점 33건 보고(단일 출처). 에이전틱 브라우저 대상 교차 출처 데이터 탈취 시연 보고.

## 참고 문헌
1. "The 2026-07-28 MCP specification", Model Context Protocol Blog, 2026-07-28, https://blog.modelcontextprotocol.io/posts/2026-07-28/ [원문 확인]
2. "MCP gets an enterprise makeover", The Register, 2026-07-29, https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027
3. "MCP 2026-07-28: what's changing and how to migrate", Agentic AI Foundation, 2026-07, https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate
4. "A2A protocol surpasses 150 organizations, lands in major cloud platforms…", Linux Foundation, 2026-04, https://linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year
5. "A year of open collaboration: celebrating the anniversary of A2A", Google Open Source Blog, 2026-04, https://opensource.googleblog.com/2026/04/a-year-of-open-collaboration-celebrating-the-anniversary-of-a2a.html
6. "Exclusive: Google-backed agentic A2A protocol gets a new home", Axios, 2026-08-17, https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards
7. "Donating Agent Skills to the Agentic AI Foundation", Anthropic, 2026-10-22, https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation [원문 확인]
8. "Agentic AI Foundation", OpenAI, 2025-12-09, https://openai.com/index/agentic-ai-foundation/
9. "Agents on a leash: agentic AI remains mostly monitored at work", Stack Overflow Blog, 2026-05-27, https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work/
10. "The results of the 2026 Developer Survey are here", Stack Overflow Blog, 2026-10-06, https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/
11. "DevDay 2026 recap", OpenAI, 2026-09-29, https://openai.com/index/devday-2026-recap/
12. "The 5 biggest announcements from OpenAI's blockbuster AI conference", Axios, 2026-09-29, https://www.axios.com/2026/09/29/openai-dev-day-2026-dots-space-sol
13. "OpenAI gave AI agents their own computers at DevDay 2026", Decrypt, 2026-09-29, https://decrypt.co/379584/openai-ai-agents-computers-devday-2026-everything-announced
14. "Introducing Agent HQ: Any agent, any way you work", GitHub Blog, 2025-10-28, https://github.blog/news-insights/company-news/welcome-home-agents/
15. "The new Gemini Enterprise: one platform for agent development", Google Cloud Blog, 2026-04-22, https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development [원문 확인]
16. "Google Cloud Next 2026: the agentic enterprise control plane comes into view", Bain & Company, 2026, https://www.bain.com/zh/insights/google_cloud_next_2026_the_agentic_enterprise_control_plane_comes_into_view/
17. "Microsoft Agent 365 now generally available, expands capabilities and integrations", Microsoft Security Blog, 2026-05-01, https://microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations
18. "What's new in Microsoft Agent 365 – Ignite 2026", Microsoft Tech Community, 2026-11, https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753
19. "What's new in Microsoft Foundry – Build 2026", Microsoft Foundry Blog, 2026-06-02, https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-build-2026/
20. "Microsoft Build 2026 recap", Microsoft Partner Blog, 2026-06, https://partner.microsoft.com/en-US/blog/article/microsoft-build-2026-recap
21. "Claude Managed Agents for Amazon Bedrock is now available in public preview", Claude Blog, 2026-12-01, https://claude.com/blog/claude-managed-agents-for-amazon-bedrock
22. "AWS re:Invent 2026 news briefing", About Amazon, 2026-12, https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
23. "MCP Apps", Model Context Protocol Blog, 2026-01-26, https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
24. "MCP Apps in ChatGPT", OpenAI Developers, 2026, https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt
25. "5 best AI browsers for 2026", TechRepublic, 2026, https://www.techrepublic.com/article/news-best-ai-browsers-2026/
26. "ChatGPT Atlas vs Perplexity Comet vs Gemini Chrome 2026", Tech Insider, 2026, https://tech-insider.org/ca/chatgpt-atlas-vs-perplexity-comet-vs-gemini-chrome-2026/
27. "OpenClaw (formerly Moltbot, Clawdbot) may signal the next AI security crisis", Palo Alto Networks, 2026, https://www.paloaltonetworks.com/blog/ai-security/why-moltbot-may-signal-ai-crisis/
28. "CISOs in a pinch: a security analysis of OpenClaw", Trend Micro, 2026, https://www.trendmicro.com/en/research/26/c/cisos-in-a-pinch-a-security-analysis-openclaw.html
29. "There is no one agentic commerce protocol", Agentic AI Foundation, 2026, https://aaif.io/blog/there-is-no-one-agentic-commerce-protocol
30. "OpenAI's ACP and Google's UCP: what's the difference?", Checkout.com, 2026, https://www.checkout.com/blog/openai-acp-google-ucp-difference
31. "The agentic commerce revolution", O'Reilly Radar, 2026, https://www.oreilly.com/radar/the-agentic-commerce-revolution/
32. "From CRM to the agentic enterprise: Salesforce's biggest Dreamforce 2026 reveals", Forrester, 2026-09, https://www.forrester.com/blogs/from-crm-to-the-agentic-enterprise-salesforces-biggest-dreamforce-2026-reveals/
33. "Predictions 2027: The outcome economy hits enterprise software, and reality hits back", Forrester, 2026, https://www.forrester.com/blogs/predictions-2027-the-outcome-economy-hits-enterprise-software-and-reality-hits-back/
34. "SaaS pricing must change for agentic AI", BCG, 2026, https://www.bcg.com/publications/2026/saas-pricing-must-change-agentic-ai
35. "Gartner unveils top strategic predictions for 2027 and beyond", Gartner, 2026-09-15, https://www.gartner.com/en/newsroom/press-releases/2026-09-15-gartner-unveils-top-strategic-predictions-for-2027-and-beyond
36. "Gartner predicts over 40% of agentic AI projects will be canceled by end of 2027", Gartner, 2025-06-25, https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
37. "Q4 2026 capability update", METR, 2026-11-20, https://metr.org/blog/2026-11-20-q4-2026-capability-update/
38. "Anthropic raises $30 billion Series G…", Anthropic, 2026-02, https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation
