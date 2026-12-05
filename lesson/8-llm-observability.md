
![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/llm-observability-arch.jpg)



LangGraph 에이전트가 LiteLLM Gateway를 통해 모델을 호출하면서, 전체 실행 과정(노드 이동, 도구 호출, 사고 루프)을 OTel로 추적해 관측 서버(Langfuse / Arize Phoenix 등)로 보내는 전체 예제이다.


### 1. 패키지 설치 ###

```
pip install langgraph langchain-openai \
  openinference-instrumentation-langchain \
  opentelemetry-sdk opentelemetry-exporter-otlp
```

### 2. Langgraph 예제 코드 ###
```
import os
import base64

# ==============================================================================
# [1단계] OpenTelemetry(OTel) 초기화 및 자동 계측 활성화
# ⚠️ 주의: 반드시 LangChain / LangGraph 모듈을 import 하기 전에 실행해야 합니다!
# ==============================================================================
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from openinference.instrumentation.langchain import LangChainInstrumentor

# 1. 서비스 이름 정의 (대시보드에 표시될 프로젝트명)
resource = Resource.create(attributes={
    "service.name": "langgraph-customer-agent"
})
tracer_provider = TracerProvider(resource=resource)

# 2-A. [로컬 테스트용] Arize Phoenix로 OTel 트레이스 전송할 때
# (도커로 Phoenix 실행 시 기본 주소: http://localhost:6006/v1/traces)
otlp_exporter = OTLPSpanExporter(
    endpoint="http://localhost:6006/v1/traces"
)

# 2-B. [Langfuse 사용 시] 위 2-A 대신 아래 주석을 풀고 사용하세요.
# LANGFUSE_PUBLIC_KEY = "pk-lf-..."
# LANGFUSE_SECRET_KEY = "sk-lf-..."
# auth_header = base64.b64encode(f"{LANGFUSE_PUBLIC_KEY}:{LANGFUSE_SECRET_KEY}".encode()).decode()
# otlp_exporter = OTLPSpanExporter(
#     endpoint="https://langfuse.com", # 셀프호스팅 시 http://localhost:3000/api/public/otel/v1/traces
#     headers={"Authorization": f"Basic {auth_header}"}
# )

# 3. 백그라운드 배치 전송기 등록 (서버가 없어도 터미널에서 바로 확인하려면 ConsoleSpanExporter 추가 가능)
tracer_provider.add_span_processor(BatchSpanProcessor(otlp_exporter))
# tracer_provider.add_span_processor(BatchSpanProcessor(ConsoleSpanExporter())) # 터미널에 JSON 로그 직접 출력 시 주석 해제
trace.set_tracer_provider(tracer_provider)

# 4. LangChain 및 LangGraph 내부 동작 가로채기(Monkey Patching) 시작!
LangChainInstrumentor().instrument(tracer_provider=tracer_provider)


# ==============================================================================
# [2단계] LangGraph 에이전트 및 LiteLLM Gateway 연결
# ==============================================================================
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent

# 1. 에이전트가 사용할 외부 도구(Tool) 정의
@tool
def get_order_status(order_id: str) -> str:
    """주문 번호로 현재 배송 상태를 조회합니다."""
    # 실제로는 DB나 외부 API를 호출하는 로직
    mock_db = {
        "ORD-101": "배송 완료 (2026-12-04 도착)",
        "ORD-202": "상품 준비 중 (오늘 오후 출고 예정)"
    }
    return mock_db.get(order_id, "해당 주문 번호를 찾을 수 없습니다.")

tools = [get_order_status]

# 2. LLM 모델을 LiteLLM Gateway Endpoint로 연결
llm = ChatOpenAI(
    model="gpt-4o",                          # LiteLLM config.yaml에 등록된 모델명
    base_url="http://localhost:4000/v1",     # LiteLLM Gateway 주소 (반드시 /v1 포함)
    api_key="sk-litellm-virtual-key-1234",   # LiteLLM에서 발급한 가상 키 (또는 아무 문자열)
    temperature=0
)

# 3. LangGraph ReAct 에이전트 생성
agent = create_react_agent(model=llm, tools=tools)


# ==============================================================================
# [3단계] 에이전트 실행 및 트레이스 전송 완료 대기
# ==============================================================================
if __name__ == "__main__":
    user_query = "주문번호 ORD-202 상품 언제 오나요?"
    print(f"👤 사용자 질문: {user_query}\n")

    # 에이전트 실행 (이 과정 전체가 OTel Trace 1개로 자동 기록됨)
    result = agent.invoke({
        "messages": [("user", user_query)]
    })

    # 최종 답변 출력
    final_answer = result["messages"][-1].content
    print(f"🤖 에이전트 답변: {final_answer}\n")

    # 스크립트 종료 전, 백그라운드 큐에 남은 OTel 스팬을 서버로 완전히 밀어내기 (단발성 스크립트 필수)
    tracer_provider.force_flush()
```

### 3. 관측 서버 띄우기 & 대시보드에서 트리 구조 보는 방법 ###


#### ① 관측 서버 실행 (새 터미널 창에서 실행) ####

```bash
pip install arize-phoenix
phoenix serve
```
실행 후 브라우저에서 http://localhost:6006 로 접속한다.


#### ② 대시보드에 찍히는 실제 Trace 트리 구조 ####

웹 화면에서 langgraph-customer-agent 프로젝트를 클릭하고 방금 실행된 Trace 1건을 누르면, 아래와 같이 에이전트의 사고 과정과 도구 호출이 계층 트리(Waterfall)로 펼쳐진다.

![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/otel-trace-span.png)


#### ③ 대시보드에서 확인할 수 있는 핵심 포인트 ####

* 병목 구간 파악: 전체 2.35초 중 DB 조회(0.02초)는 순식간에 끝났고, LiteLLM을 통한 1차·2차 모델 호출에 각각 1.10초, 1.23초가 걸렸음을 한눈에 알 수 있습니다.
* 에이전트 디버깅: 만약 에이전트가 엉뚱한 답을 했다면 Span 1-1(도구 인자를 잘못 뽑았는지), Span 2-1(DB가 엉뚱한 값을 줬는지), Span 3-1(LLM이 결과를 잘못 요약했는지) 중 어느 단계에서 고장 났는지 즉시 찾을 수 있습니다.

