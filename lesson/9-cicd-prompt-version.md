## 프롬프트 버전 관리 ##
프롬프트는 애플리케이션 코드에 하드코딩하지 않고 별도 파일로 분리하여 관리한다. 이렇게 분리된 프롬프트 파일을 Git으로 버전 관리하면, 누가 언제 왜 변경했는지 추적할 수 있고, 문제가 발생하면 git revert로 즉시 이전 버전으로 롤백할 수 있다. 또한 프롬프트 변경이 포함된 PR이 생성되면 CI 파이프라인에서 promptfoo eval을 자동으로 실행하여, 품질이 기준 이하로 떨어지면 머지를 차단하는 방식으로 프롬프트 품질을 체계적으로 관리할 수 있다.

### Git 브랜치 ###
```
main 브랜치 (프로덕션)         ← 여기에 머지되어야 실제 반영
  │
  └── feature 브랜치         ← 여기에 push한 것 (아직 main에 안 합쳐짐)
        git add
        git commit
        git push           ← Git에는 들어갔지만, feature 브랜치에만 있음
        PR 생성             ← "main에 합쳐주세요" 요청
        자동 평가 실행        ← 여기서 품질 체크
        리뷰 승인
        머지                ← 이때 비로소 main에 반영
```

#### 1. feature 브랜치 푸시 ####
```
git checkout main
git pull origin main
git checkout -b feature/원하는이름
# --- (여기서 코드/프롬프트 수정 작업) ---
git status 
git add .
git commit -m "작업 내용 요약"
git push origin feature/원하는이름
```

#### 2. git 웹 UI 에서 PR(Pull Request) 생성 버튼 킅릭 ####
#### 3. CI 파이프라인 트리거 ####

아래는 PR(또는 MR)을 올렸을 때 자동으로 DeepEval 테스트를 실행하고, 통과해야만 머지할 수 있게 만드는 GitHub과 GitLab 설정 파일이다.

* 프로젝트 구조
```
repo/
├── prompts/
│   ├── system_prompt.txt          # 시스템 프롬프트
│   ├── rag_prompt.txt             # RAG용 프롬프트
│   └── summarize_prompt.txt       # 요약용 프롬프트
├── tests/
│   └── promptfooconfig.yaml       # 프롬프트 평가 설정
├── CHANGELOG.md                   # 프롬프트 변경 이력
└── app/
    └── agent.py                   # 프롬프트를 파일에서 로드
```

* flow
```
1. 프롬프트 수정
   prompts/system_prompt.txt 수정

2. 로컬에서 평가
   npx promptfoo eval

3. PR 생성
   git add prompts/system_prompt.txt
   git commit -m "시스템 프롬프트: 답변 톤 변경 (v2.1)"
   git push → PR(Pull Request) 생성

4. CI에서 자동 평가 실행
   GitHub Actions가 promptfoo eval 실행
   → 기존 대비 품질 비교 결과를 PR 코멘트로 남김

5. 리뷰 & 머지
   평가 통과 + 리뷰 승인 → 머지

6. 문제 발생 시 롤백
   git revert → 이전 프롬프트로 즉시 복원
```
* "Pull Request"는 내가 push한 게 아니라, 메인 브랜치 관리자에게 "내 변경사항을 당겨가(pull) 주세요"라고 요청(request)한다는 의미이다. 내 입장에서는 push했지만, 메인 브랜치 입장에서는 내 코드를 pull해오는 거라서 Pull Request 인거으로 관점이 메인 브랜치 쪽에 있다. 참고로 GitLab에서는 이를 Merge Request(MR)라고 부른다. 

### GitHub 액션 (예시) ###
```
# .github/workflows/prompt-eval.yml
name: Prompt Evaluation

on:
  pull_request:
    paths:
      - 'prompts/**'

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Prompt Eval
        run: npx promptfoo@latest eval --ci
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Post Results to PR
        if: always()
        run: npx promptfoo@latest eval --ci --output-file results.json
```

#### GitHub Actions 설정 (.github/workflows/llm-eval.yml) ####

프로젝트 최상단에 .github/workflows/llm-eval.yml 파일을 생성해 넣어두면, main 브랜치로 향하는 PR이 열릴 때마다 자동 실행된다.

```
name: LLM Quality Gate (DeepEval)

on:
  pull_request:
    branches: [ main ] # main 브랜치로 PR을 보낼 때 자동 실행

jobs:
  evaluate-llm:
    runs-on: ubuntu-latest
    steps:
      - name: 1. 코드 체크아웃
        uses: actions/checkout@v4

      - name: 2. Python 환경 설정
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: 3. 패키지 설치
        run: |
          pip install -r requirements.txt
          pip install deepeval

      - name: 4. DeepEval 자동 평가 실행
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }} # GitHub Secrets에 등록된 키 사용
        run: |
          deepeval test run tests/test_rag_app.py
```

#### GitLab CI/CD 설정 (.gitlab-ci.yml) ####

프로젝트 최상단에 .gitlab-ci.yml 파일을 생성해 넣어두면, GitLab에서 Merge Request(MR)가 생성될 때마다 자동 실행된다.
```
stages:
  - evaluate

deepeval_quality_gate:
  stage: evaluate
  image: python:3.11-slim
  only:
    - merge_requests # MR(PR)이 생성되거나 업데이트될 때만 실행
  before_script:
    - pip install -r requirements.txt
    - pip install deepeval
  script:
    # GitLab CI/CD Variables에 OPENAI_API_KEY 등록 필요
    - deepeval test run tests/test_rag_app.py
```


### 추가 운영팁 ###
1. 프롬프트 템플릿화: .txt 파일 안에 변수가 들어갈 자리를 {{ input }}처럼 플레이스홀더로 관리하고, 파이썬 코드(agent.py)에서 이를 렌더링하는 방식을 사용하면 코드가 더 깔끔해 진다.

2. 데이터셋 분리: promptfooconfig.yaml 내부에 테스트 케이스가 너무 많아지면 관리가 힘들기 때문에 테스트용 데이터(Golden Dataset)도 tests/cases.json 처럼 별도 파일로 분리하는 것이 좋다.

3. 비용 및 속도: CI에서 매번 모든 테스트를 돌리면 비용이 발생할 수 있다. paths 필터를 사용하여 prompts/ 폴더가 변했을 때만 실행되도록 설정하신 것은 매우 효율적이다.

4. Promptfoo 결과 공유: promptfoo share 기능을 활용하거나, CI 결과물로 생성된 HTML 리포트를 팀원들이 웹에서 바로 확인하게 하면 리뷰 프로세스가 훨씬 빨라진다.
