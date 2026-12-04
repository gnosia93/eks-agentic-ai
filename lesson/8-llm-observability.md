
![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/llm-observability-arch.jpg)



LangGraph 에이전트가 LiteLLM Gateway를 통해 모델을 호출하면서, 전체 실행 과정(노드 이동, 도구 호출, 사고 루프)을 OTel로 추적해 관측 서버(Langfuse / Arize Phoenix 등)로 보내는 전체 예제이다.


## 트레이싱 하기 ##

```
pip install langgraph langchain-openai \
  openinference-instrumentation-langchain \
  opentelemetry-sdk opentelemetry-exporter-otlp
```
