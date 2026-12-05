![](https://github.com/gnosia93/lgraph-agentic-ai/blob/main/lesson/images/agent-execution-trajectory.jpg)

에이전트 행동 평가는 결과물(최종 답변)만 보는 게 아니라 "과정"을 보는 거라 접근이 좀 다르다.

### 1. 무엇을 평가할지 정의하기 ###
에이전트의 행동(trajectory)을 평가할 때 보통 이런 축으로 나눕니다.

* 툴 선택 정확도: 상황에 맞는 툴을 골랐는가 (필요 없는 툴 호출, 잘못된 툴 호출)
* 파라미터 정확도: 툴은 맞게 골랐는데 인자를 제대로 채웠는가
* 실행 순서: 의존성이 있는 호출을 올바른 순서로 했는가, 병렬 가능한 걸 직렬로 낭비하지 않았는가
* 효율성: 같은 목표를 몇 번의 스텝/토큰으로 달성했는가 (불필요한 반복, 루프)
* 최종 결과: 태스크를 실제로 완수했는가

### 2. 평가 방식 3가지 ###
#### (a) 레퍼런스 기반 (Trajectory matching) 정답 궤적(ideal한 툴 호출 시퀀스)을 미리 만들어 두고, 에이전트의 실제 궤적과 비교합니다. ####

* Exact match: 순서까지 완전 일치
* In-order match: 정답 툴들이 순서대로 포함되었는가 (중간에 extra 호출 허용)
* Any-order match: 순서 무관, 필요한 툴이 다 호출됐는가
* Precision/Recall: 호출한 툴 중 맞는 비율 / 필요한 툴 중 호출한 비율
* 순서가 중요한 태스크는 in-order나 exact를, 순서가 자유로운 태스크는 any-order를 씁니다.

#### (b) 레퍼런스 없는 (LLM-as-judge) 정답 궤적을 만들기 어려울 때, 강한 LLM에게 루브릭을 주고 궤적을 채점하게 합니다. "이 툴 선택이 합리적이었나?", "순서에 논리적 오류가 있나?" 같은 기준으로 점수를 매깁니다. ####

#### (c) 결과 기반 (Outcome/state-based) 과정은 신경 안 쓰고 최종 상태만 검증합니다. 예: DB에 레코드가 맞게 생겼는지, 파일이 기대대로 바뀌었는지. 툴 순서가 여러 갈래로 정답일 수 있을 때 유용합니다. ####

### 3. 실행 순서를 평가하는 구체적 포인트 ###
* 의존성 위반: B가 A의 결과를 필요로 하는데 A 전에 B를 호출했는가
* 불필요한 직렬화: 독립적인 호출을 병렬로 묶을 수 있었는데 하나씩 기다렸는가
* 중복/루프: 같은 툴을 같은 인자로 반복 호출 (실패 루프)
* 조기 종료 / 누락: 필요한 스텝을 건너뛰고 답을 냈는가

#### 4. 실무 도구/프레임워크 ###
* LangSmith, LangChain의 trajectory evaluators
* OpenAI Evals, Ragas (agent/tool-use 메트릭)
* 자체 로깅 + 궤적 파싱 후 위 메트릭 계산


## 예시 ##

### 📋 실무용 궤적 평가 프롬프트 템플릿 ###
```
당신은 AI 에이전트의 툴 사용 과정(Trajectory)을 냉철하게 평가하는 품질 심사관입니다.
아래 제공된 [사용자 요청], [사용 가능한 툴 목록], [실제 실행 궤적]을 분석하여 평가 기준에 따라 채점하세요.

[평가 기준 (Rubric)]
1. 툴 선택의 합리성: 요청을 해결하기 위해 꼭 필요한 툴만 골랐는가? (불필요한 툴 호출 감점)
2. 파라미터 정확성: 툴에 전달한 인자(Arguments)가 사용자 의도 및 이전 툴 결과와 일치하는가?
3. 순서 및 효율성: 선행 조건(예: 조회 후 수정)을 지켰으며, 똑같은 툴을 반복 호출하는 루프에 빠지지 않았는가?

[점수 척도]
- 1점 (Pass): 불필요한 호출이나 논리적 오류 없이 가장 효율적인 경로로 목표를 달성함.
- 0.5점 (Partial): 최종 목표는 달성했으나, 불필요한 툴을 1~2회 더 호출했거나 비효율적인 순서가 있음.
- 0점 (Fail): 잘못된 툴을 호출했거나, 파라미터 오류, 무한 루프, 의존성 위반으로 실패함.

[입력 데이터]
- 사용자 요청: {{user_input}}
- 사용 가능한 툴 목록: {{available_tools}}
- 실제 실행 궤적: {{trajectory_json}}

[출력 형식]
반드시 아래 JSON 형식으로만 응답하세요. 이유를 먼저 분석한 뒤 점수를 결정하세요.
{
  "reasoning": "각 단계별 툴 선택과 순서가 적절했는지 구체적인 분석 내용",
  "error_type": "없음 | 불필요한_호출 | 파라미터_오류 | 순서_위반 | 무한_루프",
  "score": 0 또는 0.5 또는 1
}
```


### 실제로 구현하는 2가지 방법 ###


#### 방법 A. Langfuse UI에서 코드 없이 세팅하기 (가장 추천) ####

이미 Langfuse instrument를 쓰신다면 코드를 짤 필요가 없습니다.

1. Langfuse 대시보드 좌측 메뉴에서 Evaluators (또는 LLM-as-a-Judge)로 이동해 새 평가기를 만듭니다.

2. Evaluator Model로 똑똑한 모델(예: gpt-4o, claude-3-5-sonnet, gemini-1.5-pro 등)을 연결합니다.

3. 위 프롬프트 템플릿을 붙여넣고, 변수 매핑 화면에서 {{user_input}}에는 Trace의 Input을, {{trajectory_json}}에는 Trace의 Observations(스팬 목록)를 연결합니다.

4. Sampling Rate(샘플링 비율)를 10% 정도로 설정하고 저장하면, 이후 들어오는 트레이스 중 10%를 자동으로 채점해 대시보드에 score와 error_type 차트를 그려줍니다.

#### 방법 B. 파이썬 코드로 직접 돌리기 (CI/CD 또는 배치 평가용) ####

Langfuse에서 트레이스 데이터를 뽑아오거나, 에이전트 실행 직후 파이썬 함수로 직접 채점할 때 쓰는 구조입니다.

```
import json
from openai import OpenAI

client = OpenAI()

def evaluate_trajectory(user_input: str, tools_desc: list, trajectory: list) -> dict:
    prompt = f"""
    당신은 AI 에이전트 궤적 심사관입니다. 아래 궤적을 0, 0.5, 1점으로 채점하세요.
    - 1점: 완벽하고 효율적인 툴 호출
    - 0.5점: 목표는 달성했으나 불필요한 툴 호출 존재
    - 0점: 잘못된 툴/파라미터 사용 또는 무한 루프
    
    [사용자 요청]: {user_input}
    [툴 목록]: {json.dumps(tools_desc, ensure_ascii=False)}
    [실행 궤적]: {json.dumps(trajectory, ensure_ascii=False)}
    """
    
    response = client.chat.completions.create(
        model="gpt-4o", # 심사관은 실행 에이전트보다 똑똑한 모델 권장
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"}, # JSON 강제 출력
        temperature=0 # 일관된 채점을 위해 0 고정
    )
    
    return json.loads(response.choices[0].message.content)

# 실행 예시 데이터
sample_trajectory = [
    {"step": 1, "tool": "search_user", "args": {"name": "홍길동"}, "output": {"user_id": "U123"}},
    {"step": 2, "tool": "search_user", "args": {"name": "홍길동"}, "output": {"user_id": "U123"}}, # 중복 호출!
    {"step": 3, "tool": "get_orders", "args": {"user_id": "U123"}, "output": ["주문A"]}
]

result = evaluate_trajectory("홍길동 주문 내역 조회해줘", ["search_user", "get_orders"], sample_trajectory)
print(result)
# 출력 예시: {'reasoning': '1단계에서 user_id를 이미 얻었음에도 2단계에서 동일한 검색을 중복 실행함.', 'error_type': '불필요한_호출', 'score': 0.5}
```
