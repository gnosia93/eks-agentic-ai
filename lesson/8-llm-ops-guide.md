## LLMOps 실무 아키텍처 및 운영 가이드 ##

프로덕션 환경에서 LLM 및 AI 에이전트 애플리케이션을 안정적으로 개발, 검증, 배포, 운영하기 위한 **LLMOps(Large Language Model Operations) 핵심 파이프라인** 정리 문서입니다.


### 전체 LLMOps 라이프사이클 ###

![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/llmops-lifecycle.jpg)


### 1. LLMOps의 개념 (기존 MLOps와의 차이점 및 전체 라이프사이클) ###

**LLMOps**는 초거대 언어 모델(LLM) 기반 애플리케이션의 프롬프트 설계, 파인튜닝, 평가, 배포, 모니터링 전 과정을 자동화하고 표준화하는 운영 방법론입니다.

### 기존 MLOps vs LLMOps 핵심 차이점

| 비교 항목 | 기존 MLOps | LLMOps |
| :--- | :--- | :--- |
| **핵심 관리 대상** | 모델 가중치(Weights), 학습 데이터, 피처(Feature) | **프롬프트(Prompt)**, 컨텍스트(RAG 데이터), 에이전트 워크플로우 |
| **모델 구축 방식** | 자체 데이터로 모델 직접 학습(Training) | 파운데이션 모델 API 호출 및 프롬프트 엔지니어링 / RAG 중심 |
| **테스트 및 평가** | 정확도(Accuracy), F1-Score 등 명확한 수치 비교 | 비결정적(Non-deterministic) 자연어 출력에 대한 **LLM-as-a-Judge** 정량 평가 |
| **운영 병목 및 비용** | GPU 학습 인프라 관리 | **API 토큰 비용**, 높은 응답 지연 시간(Latency), **환각(Hallucination)** 제어 |


### 2. 프롬프트 버전 관리 (코드와 프롬프트의 분리, Git 기반 관리) ###

프롬프트는 LLM 애플리케이션의 핵심 비즈니스 로직이므로, 일반 소스 코드처럼 체계적인 버전 관리가 필수입니다.

#### 핵심 원칙 ####
1. **코드와 프롬프트의 분리 (Decoupling):** Python/JS 코드 내부에 프롬프트 문자열을 하드코딩하지 않고, 별도의 템플릿 파일(`.yaml`, `.json`, `.jinja2`)이나 프롬프트 관리 레지스트리(Langfuse, LangSmith 등)로 분리합니다.
2. **Git 기반 변경 이력 추적:**
   * `feature/prompt-*` 브랜치에서 프롬프트 수정 후 **PR(Pull Request)** 생성
   * `CODEOWNERS` 설정을 통해 프롬프트 폴더(`/prompts/`) 수정 시 AI 담당자의 리뷰 승인 강제
3. **시맨틱 버저닝 및 롤백:** 프롬프트 수정 시 버전 태그(`v1.0.0`, `v1.1.0`)를 부여하여 품질 저하 발생 시 즉시 이전 버전으로 롤백할 수 있도록 구성합니다.


### 3. LLM 애플리케이션(또는 RAG/에이전트) 로직 테스트 자동화 ###

프롬프트나 검색 로직을 수정했을 때 기존 기능이 망가지지 않았는지(회귀 테스트) 배포 전 자동으로 검증하는 **품질 게이트(Quality Gate)** 단계입니다.

> [!TIP]
>
> 검색 로직 수정'의 구체적인 예시
> 
> 개발자가 검색 품질을 높이기 위해 다음과 같은 코드를 바꿀 때를 말합니다.
> * 청킹(Chunking) 전략 변경: 문서를 자르는 크기(chunk_size)를 500자에서 1000자로 늘리거나, 문맥이 끊기지 않게 겹치는 구간(overlap)을 수정하는 경우
> * 검색 개수(Top-K) 조정: LLM에게 참고하라고 넘겨주는 문서 개수를 상위 3개(k=3)에서 5개(k=5)로 바꾸는 경우
> * 검색 방식(Search Type) 변경: 의미만 비교하는 '벡터 검색'만 쓰다가, 정확한 단어 일치를 함께 보는 '하이브리드 검색(Vector + 키워드 BM25)'으로 알고리즘을 바꾸는 경우
> * 임베딩 모델 또는 리랭커(Reranker) 교체: 문서를 숫자로 바꾸는 임베딩 모델을 바꾸거나, 찾아온 문서의 순위를 다시 매기는 Reranker 모델을 추가/수정하는 경우


#### 주요 평가 도구 및 역할 ####
* **DeepEval:** Pytest 기반의 Python 평가 프레임워크. RAG 파이프라인(`Faithfulness`, `AnswerRelevancy`) 및 에이전트 작업 완료도(`TaskCompletion`)를 정량화합니다.
* **Promptfoo:** CLI 및 YAML 설정 기반의 초고속 프롬프트 비교·평가 도구. 여러 프롬프트 버전과 모델 조합을 매트릭스 형태로 비교하고 CI/CD에 연동하기 용이합니다.

#### PR 기반 CI/CD 품질 게이트 흐름 ####
1. 개발자가 `feature` 브랜치 수정 후 `main` 브랜치로 **PR(Pull Request)** 생성
2. GitHub Actions / GitLab CI가 트리거되어 평가 스크립트 자동 실행 (`deepeval test run` 또는 `npx promptfoo eval --ci --fail-on-error`)
3. **종료 코드(Exit Code) 판별:**
   * 기준 점수 통과 시 `Exit Code 0` 반환 ➔ PR 체크 통과(`✅`) ➔ **Merge 가능**
   * 기준 미달 시 `Exit Code 1` 반환 ➔ PR 블록(`❌`) ➔ **Merge 차단**

### 4. 배포 및 서빙 아키텍처 (Gateway 통합 라우팅 및 Semantic Caching 최적화) ###
 
운영 환경에서 다수의 LLM API를 안정적으로 호출하고, 토큰 비용과 응답 속도(Latency)를 최적화하는 인프라 계층입니다.

#### ① LLM Gateway (통합 게이트웨이) ####
* **단일 인터페이스:** OpenAI, Anthropic, AWS Bedrock, Google Vertex AI 등 서로 다른 API 규격을 표준 포맷(OpenAI API 규격)으로 통합합니다.
* **폴백(Fallback) 및 라우팅:** 주력 모델 장애 시 백업 모델로 자동 우회하고, 작업 난이도에 따라 고성능 모델과 경량 모델로 트래픽을 분배합니다.
* **대표 도구:** LiteLLM, Portkey, Kong AI Gateway

#### ② Caching (LLM 캐싱 전략) ####
* **2단계 하이브리드 캐싱:**
  1. **Exact Match Caching:** 100% 동일한 질문은 인메모리 DB에서 즉시 반환
  2. **Semantic Caching (시맨틱 캐싱):** 질문을 임베딩 벡터로 변환해 의미 유사도(코사인 유사도 `0.95` 이상 등)가 높은 기존 답변을 재사용
* **주의사항 및 안전장치:** 키워드 치환 오류(*"삼성전자 주가"* vs *"SK하이닉스 주가"*)를 막기 위해 **메타데이터 필터링(Pre-filtering)**을 병행하고, 실시간성 데이터나 개인화 답변에는 캐싱을 제외합니다.
* **대표 도구:** Redis (Redis Vector Search), GPTCache

### 5. 보안 및 가드레일 (입·출력 필터링 및 PII 보호) ###

실제 서비스 운영 중 악의적인 사용자 입력이나 부적절한 모델 출력이 외부로 노출되는 것을 실시간으로 차단하는 방어막입니다.

#### 핵심 방어 영역 ####
* **입력 가드레일 (Input Guardrails):**
  * **프롬프트 인젝션(Prompt Injection) & 탈옥(Jailbreak) 탐지:** 시스템 프롬프트 탈취 시도 및 악의적 명령어 차단
  * **개인정보(PII) 마스킹:** 이름, 주민등록번호, 전화번호, 카드번호 등이 외부 LLM API로 전송되기 전 비식별화 처리
* **출력 가드레일 (Output Guardrails):**
  * **유해성 및 편향 필터링:** 비속어, 혐오 표현, 경쟁사 비방 등 브랜드 가이드라인에 어긋나는 답변 차단
  * **환각(Hallucination) 실시간 검증:** 근거 문서와 모순되는 답변이 생성될 경우 안전한 기본 응답(Fallback Message)으로 대체
* **대표 도구:** NVIDIA NeMo Guardrails, Guardrails AI, Llama Guard

### 6. 관찰 가능성(Observability)과 피드백 루프 (운영 모니터링 및 데이터 기반 지속 개선) ###

배포 이후 실제 사용자 트래픽에서 발생하는 모든 실행 과정을 추적하고, 운영 데이터를 다시 학습과 평가 자산으로 환원하는 단계입니다.

#### ① 관찰 가능성 및 트레이싱 (Observability & Tracing) ####
* **End-to-End 트레이싱:** 사용자 질문이 들어온 시점부터 에이전트의 사고 과정(Reasoning), 외부 도구(Tool) 호출, RAG 검색 결과, 최종 답변까지의 전체 흐름(**Trace & Span**)을 기록합니다.
* **핵심 모니터링 지표:**
  * 요청당 토큰 사용량 및 일일 비용 추이
  * 단계별 지연 시간(TTFT: 첫 토큰 생성 시간, 전체 응답 시간)
  * 에러율 및 가드레일 차단 빈도
* **대표 도구:** LangSmith, Langfuse, Arize Phoenix

```
1. OpenAI 외에 직접 만든 커스텀 함수(예: 나만의 전처리 로직)도 OTel 트리에 함께 끼워 넣는 방법
2. Arize Phoenix나 Langfuse를 로컬(Docker)로 띄워서 OTel 데이터를 실제로 받아보는 연동 예제
```


#### ② 데이터 및 피드백 루프 (Data Flywheel) ####
1. **피드백 수집:** UI 상의 명시적 피드백(👍/👎)과 암묵적 피드백(대화 이탈, 재질문 패턴)을 트레이스 로그와 함께 저장합니다.
2. **엣지 케이스 추출:** 환각이 발생했거나 낮은 점수를 받은 실패 사례를 선별합니다.
3. **Golden Dataset 업데이트:** 선별된 실패 사례에 정답(Expected Output)을 태깅하여 **3단계(자동 테스트)의 평가 데이터셋에 추가**함으로써, 시스템이 운영될수록 품질이 지속적으로 향상되는 선순환 구조를 완성합니다.
