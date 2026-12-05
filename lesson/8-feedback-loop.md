데이터 및 피드백 루프(Data Flywheel)는 `프론트엔드에서 Trace ID와 함께 피드백 전송` ➔ `실패(👎) 트레이스 필터링 및 데이터셋 추출` ➔ `정답 태깅 후 DeepEval 자동 평가에 편입` 하는 3단계 파이프라인으로 구현한다.
핵심 연결고리는 앞서 다루신 OTel Trace ID 로, 사용자가 👎(싫어요)를 눌렀을 때 "어떤 트레이스에 대한 불만인지" 매칭하려면 백엔드가 답변을 줄 때 trace_id를 프론트엔드에 함께 넘겨줘야 한다.


### 전체 구현 아키텍처 (Data Flywheel 흐름) ###

![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/otel-data-flywheel.png)


### 1단계: 백엔드에서 답변과 함께 trace_id 반환 & 피드백 수신 API (FastAPI) ###


```
from fastapi import FastAPI
from pydantic import BaseModel
from opentelemetry import trace
from langfuse import Langfuse # (Arize Phoenix 사용 시 phoenix.Client()로 동일하게 구현 가능)

app = FastAPI()
langfuse = Langfuse()

class FeedbackRequest(BaseModel):
    trace_id: str      # 어떤 답변에 대한 피드백인지 식별하는 키
    score: int         # 1 (👍 좋아요) 또는 0 (👎 싫어요)
    comment: str = ""  # 사용자가 남긴 불만 사유 (예: "환불 규정이 틀렸어요")

# 1) 채팅 API: 답변을 줄 때 현재 실행 중인 OTel trace_id를 함께 내려줌
@app.post("/chat")
def chat_endpoint(user_query: str):
    # 현재 OTel 컨텍스트에서 32자리 16진수 Trace ID 추출
    current_span = trace.get_current_span()
    trace_id = format(current_span.get_span_context().trace_id, "032x")
    
    answer = "여기에 LangGraph 에이전트 실행 결과..."
    
    return {
        "answer": answer,
        "trace_id": trace_id  # 프론트엔드는 이 ID를 state에 들고 있다가 👎 클릭 시 사용
    }

# 2) 피드백 수집 API: UI에서 👍/👎 클릭 시 호출됨
@app.post("/feedback")
def collect_feedback(req: FeedbackRequest):
    # 관측 플랫폼의 해당 Trace에 사용자 피드백 점수 태깅
    langfuse.score(
        trace_id=req.trace_id,
        name="user-feedback",
        value=req.score,
        comment=req.comment
    )
    return {"status": "feedback recorded"}
```


### 2단계: 실패 사례(👎) 자동 추출 및 Golden Dataset 변환 스크립트 ###

주 1회(또는 매일 밤) 배치 작업으로 돌려 사용자가 👎를 누른 트레이스만 뽑아내어 DeepEval용 평가 데이터셋(golden_dataset.json) 초안을 생성합니다.

```
import json
from langfuse import Langfuse

langfuse = Langfuse()

def extract_failed_traces_to_dataset():
    # 1. 관측 서버에서 점수가 0(👎)인 피드백 로그 조회
    bad_scores = langfuse.fetch_scores(name="user-feedback", value=0).data
    
    new_test_cases = []
    for item in bad_scores:
        # 해당 피드백이 달린 원본 Trace 상세 내역(질문, 검색된 문서, 오답) 가져오기
        trace_data = langfuse.fetch_trace(item.trace_id).data
        
        new_test_cases.append({
            "trace_id": item.trace_id,
            "input": trace_data.input,                  # 사용자 실제 질문
            "actual_bad_output": trace_data.output,     # 에이전트가 내뱉은 오답 (참고용)
            "user_complaint": item.comment,             # 사용자 불만 사유
            "expected_output": "TODO: 담당자가 여기에 모범 답안을 작성하세요" # 사람이 채울 칸
        })

    # 2. 리뷰 대기용 JSON 파일로 저장
    with open("review_pending_cases.json", "w", encoding="utf-8") as f:
        json.dump(new_test_cases, f, ensure_ascii=False, indent=2)
    
    print(f"✅ 총 {len(new_test_cases)}건의 실패 사례가 추출되었습니다.")

if __name__ == "__main__":
    extract_failed_traces_to_dataset()
```


### 3단계: DeepEval 회귀 테스트에 자동 반영 ###

기획자나 AI 엔지니어가 review_pending_cases.json의 TODO 칸에 모범 답안(expected_output)을 채워 golden_dataset.json에 합치면, PR 시 돌아가는 DeepEval 테스트가 이 파일을 자동으로 읽어 평가합니다.

```
import json
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric

# 업데이트된 Golden Dataset 로드
with open("golden_dataset.json", "r", encoding="utf-8") as f:
    GOLDEN_DATA = json.load(f)

@pytest.mark.parametrize("case", GOLDEN_DATA)
def test_agent_regression(case):
    # 현재 수정된 에이전트로 과거 실패했던 질문을 다시 실행
    new_actual_output, retrieved_docs = run_my_agent(case["input"])
    
    test_case = LLMTestCase(
        input=case["input"],
        actual_output=new_actual_output,
        expected_output=case["expected_output"], # 새로 태깅된 모범 답안
        retrieval_context=retrieved_docs
    )
    
    # 기준 점수(0.8)를 통과해야만 PR 머지 허용
    assert_test(test_case, [AnswerRelevancyMetric(threshold=0.8), FaithfulnessMetric(threshold=0.8)])
```


> [!TIP]
>
> 사용자가 👎 버튼을 안 누르고 그냥 창을 닫거나 화를 내는 암묵적 피드백(Implicit Feedback)은 별도의 버튼 없이 배치 평가(Online Evaluation)로 잡습니다.
> 매일 밤 그날 쌓인 전체 트레이스 중 ① 같은 세션(session_id)에서 사용자가 3번 이상 비슷한 질문을 반복한 케이스나 ② gpt-4o-mini 심판관이 백그라운드에서 채점했을 때 환각 점수가 높게 나온 케이스를 자동으로 추출해 review_pending_cases.json에 함께 넣어주면 버튼을 누르지 않은 불만 사례까지 놓치지 않고 데이터셋화할 수 있습니다.

