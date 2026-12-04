# DeepEval 완벽 정리: 개념, Python 예제, 그리고 RAGAS 비교 및 선택 기준

## 1. DeepEval이란?

**DeepEval**은 LLM(거대 언어 모델) 애플리케이션의 출력 품질과 성능을 자동화하여 검증하는 오픈소스 평가 프레임워크입니다. 일반 소프트웨어 개발의 유닛 테스트 도구인 **Pytest의 LLM 버전**으로 이해할 수 있습니다.

프롬프트를 수정하거나 모델을 교체할 때, *"답변 품질이 예전보다 좋아졌는가?"*, *"환각(Hallucination)은 발생하지 않았는가?"*를 사람이 일일이 확인하지 않고 **0.0 ~ 1.0 사이의 정량적 점수**로 자동 채점합니다.

### 핵심 특징 및 작동 원리
* **LLM-as-a-Judge (심판으로서의 LLM):** 정답이 하나로 고정되지 않는 자연어 답변을 채점하기 위해, 또 다른 고성능 LLM(예: GPT-4o 등)이 채점관(Judge) 역할을 맡아 논리성, 근거 충실도, 환각 여부를 평가하고 채점 이유(`reason`)까지 생성합니다.
* **Pytest 기반 CI/CD 통합:** 일반 코드 테스트(`pytest`)와 동일한 방식으로 테스트 케이스를 작성하며, 배포 파이프라인에서 설정한 임계값(Threshold)을 통과하지 못하면 빌드를 차단하는 품질 게이트(Quality Gate) 역할을 수행합니다.
* **합성 데이터셋 생성 (`Synthesizer`):** 초기 평가용 질문-정답 세트가 없어도 보유한 문서(PDF, 텍스트 등)만 입력하면 가상의 테스트 데이터셋(Golden Dataset)을 자동으로 생성해 줍니다.

### LLMOps 파이프라인에서의 위치
> **개발 (프롬프트/RAG/에이전트 구축)** ➔ **평가 (`DeepEval` 자동 채점 및 회귀 테스트)** ➔ **배포 (`LLM Gateway` + `Semantic Cache` 서빙)**

---

## 2. 주요 평가 지표 (Metrics)

DeepEval은 RAG, 일반 챗봇, AI 에이전트 등 서비스 목적에 맞춰 **50가지 이상의 내장 지표**를 제공합니다.

| 평가 영역 | 대표 지표 | 측정 내용 |
| :--- | :--- | :--- |
| **RAG (검색 증강 생성)** | `FaithfulnessMetric` (충실도)<br>`AnswerRelevancyMetric` (답변 관련성)<br>`ContextualPrecisionMetric` (맥락 정밀도)<br>`ContextualRecallMetric` (맥락 재현율) | • 검색된 문서 내용에만 근거해 답했는지 (환각 방지)<br>• 사용자 질문의 의도에 부합하는 답변을 했는지<br>• 검색기(Retriever)가 필요한 문서를 상위권에 정확히 찾아왔는지 |
| **일반 / 안전성** | `HallucinationMetric` (환각)<br>`ToxicityMetric` (유해성)<br>`BiasMetric` (편향성)<br>`PIILeakageMetric` (개인정보 유출) | • 사실과 다른 지어낸 내용이 포함되었는지<br>• 공격적·유해하거나 편향된 표현이 있는지<br>• 민감한 개인정보가 노출되었는지 |
| **AI 에이전트 / 대화** | `TaskCompletionMetric` (작업 완료)<br>`ToolCorrectnessMetric` (도구 호출 정확도) | • 에이전트가 주어진 목표를 끝까지 완수했는지<br>• 외부 API나 함수(Tool)를 올바른 인자로 호출했는지 |
| **커스텀 평가** | `GEval` (G-Eval) | • *"초등학생도 이해할 수 있는 친절한 말투인가?"*처럼 개발자가 자연어로 정의한 기준을 바탕으로 채점 |

---

## 3. Python 실전 코드 예제

### ① 사전 준비 및 설치
```bash
pip install deepeval
export OPENAI_API_KEY="your-openai-api-key"
```

### ② Pytest 스타일 단위 테스트 예제 (`test_rag_app.py`)
RAG 파이프라인의 환각 여부(`Faithfulness`)와 답변 관련성(`AnswerRelevancy`)을 검증하는 기본 코드입니다.

```python
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import FaithfulnessMetric, AnswerRelevancyMetric

def test_customer_support_rag():
    # 1. 평가할 데이터 케이스 정의
    test_case = LLMTestCase(
        input="환불 신청은 구매 후 며칠 이내에 가능한가요?",
        actual_output="제품 수령일로부터 7일 이내에 미개봉 상태일 경우 환불 신청이 가능합니다.",
        retrieval_context=[
            "당사 환불 정책: 모든 상품은 고객이 제품을 수령한 날로부터 7일 이내에 환불을 요청할 수 있습니다. 단, 포장이 훼손되지 않은 미개봉 상태여야 합니다."
        ]
    )

    # 2. 평가 지표 및 통과 기준(Threshold) 설정
    faithfulness_metric = FaithfulnessMetric(
        threshold=0.8,
        model="gpt-4o",
        include_reason=True
    )
    relevancy_metric = AnswerRelevancyMetric(
        threshold=0.8,
        model="gpt-4o",
        include_reason=True
    )

    # 3. 검증 실행 (점수가 0.8 미만이면 AssertionError 발생)
    assert_test(test_case, [faithfulness_metric, relevancy_metric])
```

**터미널 실행 명령어:**
```bash
deepeval test run test_rag_app.py
```

### ③ 자연어 기반 커스텀 지표 (`GEval`) 및 일괄 평가 (`evaluate`) 예제
Pytest 없이 일반 Python 스크립트나 Jupyter Notebook에서 여러 테스트 케이스를 한 번에 채점할 때 사용합니다.

```python
from deepeval import evaluate
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval.metrics import GEval

# 1. 커스텀 평가 기준 정의 (G-Eval)
tone_and_clarity_metric = GEval(
    name="친절함 및 명확성",
    criteria="답변이 고객에게 공손하고 친절한 어조를 유지하면서, 핵심 안내 사항을 3문장 이내로 명확하게 전달하는지 평가하세요.",
    evaluation_params=[
        LLMTestCaseParams.INPUT,
        LLMTestCaseParams.ACTUAL_OUTPUT
    ],
    threshold=0.75
)

# 2. 테스트 케이스 목록 구성
test_cases = [
    LLMTestCase(
        input="비밀번호를 잊어버렸어요.",
        actual_output="로그인 화면 하단의 '비밀번호 찾기' 버튼을 클릭하신 후, 가입하신 이메일 인증을 통해 재설정하실 수 있습니다. 도움이 더 필요하시면 언제든 말씀해 주세요!"
    ),
    LLMTestCase(
        input="배송 조회는 어디서 해요?",
        actual_output="마이페이지 주문내역에서 확인하세요."
    )
]

# 3. 일괄 평가 실행
evaluate(test_cases=test_cases, metrics=[tone_and_clarity_metric])
```

---

## 4. DeepEval vs RAGAS 심층 비교

**RAGAS**와 **DeepEval**은 오픈소스 LLM 평가 분야에서 가장 널리 쓰이는 양대 프레임워크입니다. 두 도구 모두 `LLM-as-a-Judge` 방식을 사용하지만, 태생적 목적과 강점이 다릅니다.

| 비교 항목 | DeepEval | RAGAS |
| :--- | :--- | :--- |
| **핵심 지향점** | **범용 LLM 테스트 프레임워크** (Pytest 스타일 CI/CD 통합) | **RAG 파이프라인 특화 진단 라이브러리** (검색·생성 정밀 분석) |
| **평가 범위** | RAG + 일반 챗봇 + AI 에이전트(Tool 사용) + 안전성(유해성/편향/PII) | RAG 시스템의 검색기(Retriever)와 생성기(Generator) 품질 평가에 집중 |
| **커스텀 지표** | **매우 강력 (`G-Eval`)** — 자연어 프롬프트만으로 비즈니스 로직/말투 평가 가능 | 상대적으로 제한적 (수식 및 프롬프트 템플릿 커스터마이징 필요) |
| **개발자 경험 (DX)** | 소프트웨어 엔지니어 / QA 친화적 (`assert_test`, CLI 실행, 명확한 Pass/Fail) | 데이터 사이언티스트 / AI 연구자 친화적 (데이터셋 배치 채점 및 점수 테이블 분석) |
| **에이전트 / 멀티턴** | 기본 내장 (`TaskCompletion`, `ToolCorrectness`, 대화 시뮬레이터) | RAG 단일 턴 평가 중심 (에이전트 기능은 부수적) |
| **대시보드 연동** | 자체 클라우드 대시보드(**Confident AI**)와 즉시 연동 및 시각화 지원 | 별도 시각화 도구 없음 (CSV/DataFrame 추출 후 직접 분석 또는 외부 툴 연동) |

---

## 5. 실무 선택 기준 (어떤 도구를 써야 할까?)

팀의 현재 상황과 프로젝트 성격에 따라 아래와 같이 선택하는 것을 권장합니다.

### ✅ DeepEval을 선택해야 하는 경우
1. **CI/CD 품질 게이트 구축이 목표일 때:** 프롬프트나 모델이 바뀔 때마다 GitHub Actions 등에서 `deepeval test run`을 돌려 기준 미달 시 배포를 자동으로 막고 싶을 때 가장 적합합니다.
2. **RAG 외에 에이전트, 챗봇, 안전성 평가가 필요할 때:** 도구 호출 정확도(`ToolCorrectness`), 말투/형식 검증(`GEval`), 욕설 및 개인정보 유출 여부까지 하나의 프레임워크로 통합 관리하고 싶을 때 유리합니다.
3. **비즈니스 맞춤형 평가 기준이 중요할 때:** *"우리 브랜드 톤앤매너에 맞는가?"* 같은 정성적 기준을 `G-Eval`로 빠르게 코드화해야 하는 경우입니다.

### ✅ RAGAS를 선택해야 하는 경우
1. **순수 RAG 파이프라인의 검색(Retrieval) 고도화가 핵심일 때:** 청킹(Chunking) 전략, 임베딩 모델, 리랭커(Reranker)를 변경해 가며 `Context Precision`과 `Context Recall` 수치를 정밀하게 튜닝할 때 가장 직관적입니다.
2. **대규모 데이터셋 배치(Batch) 실험 위주일 때:** 수백~수천 개의 데이터셋에 대해 일괄 점수를 산출하고 Pandas DataFrame으로 실험 결과를 비교·분석하는 연구/데이터 사이언스 워크플로우에 최적화되어 있습니다.

### 💡 실무 베스트 프랙티스 (하이브리드 활용)
두 프레임워크는 모두 Python 기반의 오픈소스이며 상호 배타적이지 않습니다.
* **초기 RAG 검색 품질 실험 단계:** **RAGAS**로 리트리버(청킹·임베딩) 성능을 최적화합니다.
* **서비스 운영 및 배포 자동화 단계:** **DeepEval** 테스트 스위트(`pytest`)에 핵심 시나리오와 `G-Eval` 기준을 등록하여 회귀 테스트(Regression Test) 및 CI/CD 게이트로 운영합니다.
