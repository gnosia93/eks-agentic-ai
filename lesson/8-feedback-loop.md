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
