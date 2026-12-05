데이터 및 피드백 루프(Data Flywheel)는 `프론트엔드에서 Trace ID와 함께 피드백 전송` ➔ `실패(👎) 트레이스 필터링 및 데이터셋 추출` ➔ `정답 태깅 후 DeepEval 자동 평가에 편입` 하는 3단계 파이프라인으로 구현한다.
핵심 연결고리는 앞서 다루신 OTel Trace ID 로, 사용자가 👎(싫어요)를 눌렀을 때 "어떤 트레이스에 대한 불만인지" 매칭하려면 백엔드가 답변을 줄 때 trace_id를 프론트엔드에 함께 넘겨줘야 한다.


### 전체 구현 아키텍처 (Data Flywheel 흐름) ###

![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/otel-data-flywheel.png)
