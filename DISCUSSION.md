# Python 계산기 프로젝트 — 논의 기록

이 문서는 calculator.html 개발 과정의 모든 논의와 결정 사항을 시간순으로 정리한 기록입니다.

---

## 1. 프로젝트 목표

- 단일 HTML 파일로 되는 계산기 웹사이트
- 더블클릭으로 Google Chrome이 열면서 **로컬에서** 계산 동작 (서버 없음, 외부 의존성 없음)
- 버튼 기반 계산기가 아니라 **Python 문법** 그대로 입력해 계산

---

## 2. 요구사항 변화 (메시지 순)

### ① 초기 요구
- Python 문법 계산기, 단일 HTML, file://로 더블클릭 실행, 로컬 계산

### ② REPL_like 동작
- **실행 버튼 제거** — Enter로 계속 실행 (실제 Python처럼)
- **지우기 버튼 제거**
- `1.` 리터럴 수정 (`1.`이 float 1.0으로 동작해야 함 — `.1`, `1.1`은 이미 동작)
- 출력물에 **정수 부분의 hex** 추가: 예) `10.1 + 5` → `15.1 (0xf)`

### ③ 통합 터미널 창
- 입력 창과 결과 창을 **하나의 창으로 통합** (Python 콘솔처럼)
- 이전 계산 내용이 계속 남아 있고 **스크롤** 가능
- 화면 기록은 **최대 1000줄** 유지

### ④ 입력 히스토리
- **↑/↓ 화살표**로 과거 입력 호출, **최대 100개** 기억

### ⑤ int/float 나눗셈 규칙 (커스텀 규칙)
- `5 / 2` → int ÷ int이므로 **`2`** (floor division처럼)
- `5.` 또는 `2.`처럼 **명시적 float**가 섞이면 float 계산 (`5. / 2` → `2.5`)
- **`(int)` 접두 캐스트**로 int 변환 (`(int)3.9` → `3`)

### ⑥ 시스템 Python 위임 (방향 전환)
- JS로 만든 계산 엔진 **전부 삭제**
- 입력 내용을 **system에 설치된 Python에 전달**하고 결과를 받아 출력하는 방식으로 변경

### ⑦ Git 리셋
- `f72a6d3c`("web version") 커밋을 초기 버전(`754d8de`)으로 리셋

---

## 3. 구현 내용 — 1단계: JS 내장 평가기 (초기 ~ ⑤)

단일 `calculator.html` 안에 미니 Python 인터프리터 구현:

```
tokenize() → parse() (recursive descent) → AST → evaluate() (tree-walking)
```

### 핵심 기능
- **BigInt 자동 승격**: `2 ** 64` 등 안전 정수 범위 초과 시 정확한.bigint 연산
- **Python 시맨틱**: floor division(`//`), 제수 방향 modulo(`%`), 우결합 `**`,
  short-circuit `and`/`or`, 삼항 `A if C else B`, Python repr
  (`True`/`False`/`None`, `'문자열'`, float는 `12.0` 표시)
- **float 표시 추적**: JS는 `5.0`과 `5`를 구분할 수 없으므로 평가 중
  `lastFloat` 플래그로 float 여부 추적 → `pyRepr(v, isFloat)`가 `.0` 추가
- **변수 float 추적**: `floatNames` Set — 변수 재할당 시 float 여부 갱신
  (`f = 5.0` 후 `f / 2` → `2.5`, `f = 5`로 바꾸면 `f / 2` → `2`)
- **hex 출력**: `hexOfIntPart()` — 결과값의 정수 부분 hex를 ` (0x...)`로 추가
- **지속 환경(ENV)**: 변수가 실행 간 유지됨
- **UI**: 어두운 GitHub 스타일 터미널, `>>>` 프롬프트, 자동 크기조절 textarea,
  1000줄 트림, 100개 입력 히스토리(↑/↓), Tab 들여쓰기, Shift+Enter 줄바꿈

### ⑤의 int/float 나눗셈 구현
- `pyDiv(a, b, asFloat)`: 양쪽 다 int면 `pyFloorDiv`, float 플래그 있으면 실제 나눗셈
- `(int)`/`(float)` 캐스트: 파서의 unary 단계에서 C스타일 캐스트 인식
  - `(int)3.9` → `3`, `(int)True` → `1`, `(int)"42"` → `42`,
    변환 불가 시 `ValueError`

---

## 4. 테스트 방법 (Node.js 없이)

- macOS 기본 **JavaScriptCore**(`osascript -l JavaScript`)로 테스트
- DOM 스텁(`document`/`window`)을 만들고 HTML에서 `<script>`를 추출해 eval
- JXA strict 모드 때문에 스크립트 꼬리에
  `globalThis.__run = run; ...` 주입으로 함수 노출
- 기대값은 `python3 -c`로 교차 검증 (테스트 expectation 오류 2회 발견 — 엔진은 맞았음)

### 수정했던 버그
| 버그 | 원인 | 해결 |
|---|---|---|
| `2 ** 64` 정밀도 손실 | `Math.pow`의 비안전 정수 | BigInt 승격 |
| float `12` vs `12.0` | JS 원시값에 속성 부착 불가 | `lastFloat` 플래그 |
| `round(3.14159, 2)` → 3 | JS `Math.round`은 인자 무시 | 커스텀 round |
| 캐스트가 항상 float 처리 | `kind` 토큰capture 순서 오류 | `next()` 순서 재배열 |
| `5. / 2` → 2 | `Number.isInteger(5.0)`이 true | `asFloat` 플래그 전달 |
| `f = 5.0; f / 2` → 2 | 변수 float 정보 소실 | `floatNames` Set |

---

## 5. 구현 내용 — 2단계: 시스템 Python 위임 (⑥)

### 구조 변경 (2파일)
- **`calculator.html`**: JS 평가기 ~550줄 전부 삭제, UI만 유지.
  입력을 `POST /run`(JSON)으로 보내고 받은 텍스트를 렌더링
- **`server.py`** (신규, 163줄): 로컬 HTTP 서버
  - `python3 server.py` → 브라우저가 `http://127.0.0.1:8765`로 자동 열림
  - `127.0.0.1`만 바인딩 (로컬 전용)
  - 변수 유지: `ast.parse`로 문장 단위 실행 (실제 REPL과 동일)
  - `sys.displayhook` 오버라이드로 식 출력 캡처 + hex 접미사 추가
    (`None`/`Ellipsis` 출력은 실제 REPL처럼 조용히 무시)
  - 에러는 REPL처럼: `File "<console>", line 1` + 트레이스백,
    서버 자체 프레임은 필터링, 구문 에러는 헤더 없이 위치+메시지만
  - `math` 자동 임포트 (`math.sqrt(...)` 바로 사용 가능)

### Python 3.14 특이사항 (디버깅 중 발견)
- `compile(..., "single")`은 **여러 문장 불가** → 문장마다
  `ast.Interactive(body=[stmt])`노드로 컴파일해야 함
  (3.14에서는 `Module`노드를 주면 `TypeError: expected Interactive node`)

### 동작 차이 (실제 Python이므로)
- `5 / 2` → `2.5` (진짜 나눗셈 — ⑤의 커스텀 규칙은 폐지), 정수 나눗셈은 `//`
- `(int)3.9`는 문법 오류 → `int(3.9)` 사용
- `def`, `for`등 여러 줄 블록 실행 가능

---

## 6. Git 이력과 리셋 (⑦)

| 커밋 | 내용 |
|---|---|
| `754d8de` | initial version — JS 내장 평가기 버전 |
| `f72a6d3c` | web version — 서버 방식(system Python 위임) 버전 |

- 사용자의 요청으로 **`f72a6d3c`를 리셋**: `git reset --hard 754d8de`
- 현재 `main`은 `754d8de`(초기 버전) — calculator.html은 JS 평가기 버전으로 복원,
  server.py는 삭제됨
- `f72a6d3c`는 reflog에 남아 있어 `git reset --hard f72a6d3c`로 언제든 복구 가능

---

## 7. 현재 상태

- **저장소**: `/Users/jwchoi/src/homepage`, 브랜치 `main` @ `754d8de`, 클린
- **calculator.html**: JS 내장 Python 평가기 버전 (더블클릭으로 Chrome에서 바로 실행,
  서버 불필요) — ①~⑤ 요구사항 모두 반영된 최종 형태
- **DISCUSSION.md**: 이 문서 (커밋되지 않은 새 파일)

## 8. 남은 참고 사항

- 서버 방식(⑥)을 다시 쓰게 되면 `f72a6d3c`에서 복구하면 됨
  (서버 테스트는 전부 통과한 상태였음)
- 초기 버전의 `5 / 2`는 ⑤ 규칙대로 `2` (0x2)를 반환함