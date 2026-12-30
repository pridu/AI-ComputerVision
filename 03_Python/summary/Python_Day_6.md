# Python Day 6 · 함수 요약

## 목차

- [6.1 함수](#61-함수)
- [6.2 lambda 함수](#62-lambda-함수)
- [6.3 데코레이터](#63-데코레이터)
- [자주 하는 실수](#자주-하는-실수)

---

## 6.1 함수

**함수**는 자주 쓰는 코드를 하나로 묶어 이름을 붙인 것이다. 한 번 만들면 이름으로 몇 번이든 호출할 수 있고, 기준이 바뀌어도 한 곳만 고치면 된다.

### 정의와 호출

```python
def add(a, b):        # a, b: 매개변수
    return a + b      # 결과를 호출한 곳으로 돌려줌

result = add(3, 5)    # 3, 5: 인수
print(result)         # 8
```

- `def`는 함수를 등록만 한다. **괄호를 붙여 호출해야** 실행된다. (`greet`는 함수 자체, `greet()`는 실행)
- 함수는 호출하기 전에 정의되어 있어야 한다.
- 함수 이름은 보통 동사로 시작한다. (`calculate_bmi`)
- 본문을 아직 정하지 못했다면 `pass`로 자리를 채운다.

### print와 return의 차이

| | `print` | `return` |
|---|---|---|
| 역할 | 값을 화면에 보여 줌 | 값을 함수 밖으로 돌려줌 |
| 결과 재사용 | 불가 | 변수 저장, 다른 계산에 사용 가능 |

- `return`이 없는 함수는 `None`을 돌려준다.
- `return`이 실행되면 함수가 끝나고, 나머지 코드는 실행되지 않는다.
- 여러 값을 쉼표로 돌려주면 튜플이 되고, 언패킹으로 받는다.

```python
def min_max(values):
    return min(values), max(values)

low, high = min_max([160, 153, 178, 143, 182])   # 143, 182
```

### 인수를 전달하는 방법

| 방식 | 예시 | 핵심 |
|---|---|---|
| 위치 인수 | `calculate_bmi(70, 1.75)` | 작성된 순서대로 전달 |
| 키워드 인수 | `calculate_bmi(height=1.75, weight=70)` | 순서가 바뀌어도 됨. 위치 인수 뒤에 써야 함 |
| 기본값 | `def greet(name, message="안녕하세요"):` | 생략하면 기본값 사용. 기본값 매개변수는 뒤쪽에 |
| `*args` | `def average(*values):` | 개수 제한 없이 받아 **튜플**로 모음 |
| `**kwargs` | `def make_record(patient_id, **info):` | `이름=값` 인수를 받아 **딕셔너리**로 모음 |

`args`, `kwargs`라는 이름은 관습이고, 중요한 것은 별표(`*`, `**`)이다.

### 타입 힌트

매개변수와 반환값의 타입을 적어 두는 표시다.

```python
def check_temp(temp: float, threshold: float = 38.0) -> str:
    if temp >= threshold:
        return "발열"
    return "정상"
```

- 자주 쓰는 타입: `int`, `float`, `str`, `bool`, `list[int]`, `dict[str, float]`, `tuple[int, int]`, `None`
- 값이 없을 수도 있으면 `str | None`처럼 쓴다.
- **설명일 뿐 강제하지 않는다.** `int`로 적어도 `add("3", "5")`는 에러 없이 `"35"`가 된다.
- 그래도 쓰는 이유: 코드 파악이 쉽고, IDE의 자동 완성과 경고가 좋아지며, 라이브러리 설명서를 읽는 데 도움이 된다.

### Docstring

함수 바로 아래에 `"""설명"""`을 쓰면 함수 설명서가 되고, `help(함수이름)`으로 볼 수 있다. **단위와 사용 조건**을 적어 두면 잘못된 입력을 줄일 수 있다.

```python
def calculate_bmi(weight, height):
    """체질량지수(BMI)를 계산한다.

    weight: 체중 (kg)
    height: 키 (m), cm가 아님에 주의
    반환: BMI (kg/m²)
    """
    return weight / height ** 2
```

### 변수의 범위 (LEGB 규칙)

Python은 변수 이름을 아래 순서로 찾고, 끝까지 없으면 `NameError`가 난다.

| 순서 | 범위 | 뜻 |
|---|---|---|
| 1 | **L**ocal (지역) | 지금 실행 중인 함수 안 |
| 2 | **E**nclosing (감싸는 함수) | 함수가 중첩됐을 때 바깥쪽 함수 안 |
| 3 | **G**lobal (전역) | 파일의 맨 바깥 |
| 4 | **B**uilt-in (내장) | `print`, `len`, `max` 등 |

- 함수 안에서 바깥 변수를 읽을 수는 있지만, 바깥에서 함수 안 변수는 볼 수 없다.
- 함수 안에서 전역 변수에 `count = count + 1`처럼 대입하면 지역 변수로 판단되어 `UnboundLocalError`가 난다.
- `global`로 바꿀 수는 있지만 권장하지 않는다. 값은 인수로 받고 `return`으로 돌려준다.

### 함수 조합

작은 함수를 여러 개 만들어 조합하면 복잡한 작업도 깔끔해진다. 의료 영상 AI의 전처리 파이프라인도 각 단계가 함수 하나다.

```text
load_image → crop → resize → normalize → model
```

---

## 6.2 lambda 함수

`def` 없이 한 줄로 만드는 간단한 함수다. 주로 다른 함수에 잠깐 쓸 함수를 넘겨줄 때 사용한다.

```python
square = lambda x: x ** 2      # lambda 매개변수: 돌려줄 값
add = lambda a, b: a + b
```

`return`은 쓰지 않으며, 콜론 뒤의 값이 자동으로 반환된다. 복잡하면 `def`를 쓴다.

### 정렬과 선택 기준 정하기 (`key=`)

```python
patients = [
    {"name": "김철수", "age": 67},
    {"name": "이영희", "age": 34},
    {"name": "박민수", "age": 52},
]

by_age = sorted(patients, key=lambda p: p["age"])     # 나이 어린 순
youngest = min(patients, key=lambda p: p["age"])      # 이영희

# argmax: 확률이 가장 높은 진단 고르기
probs = {"정상": 0.08, "폐렴": 0.71, "결핵": 0.15, "폐암": 0.06}
prediction = max(probs, key=lambda k: probs[k])       # 폐렴
```

목록의 항목이 하나씩 lambda에 전달되고, 돌려받은 값이 비교 기준이 된다.

### map과 filter

| 기능 | map / filter | 리스트 컴프리헨션 |
|---|---|---|
| 모든 값 변환 | `list(map(lambda n: n * 2, numbers))` | `[n * 2 for n in numbers]` |
| 조건에 맞는 값만 선택 | `list(filter(lambda n: n % 2 == 0, numbers))` | `[n for n in numbers if n % 2 == 0]` |

결과를 보려면 `list()`로 감싸야 한다. Python에서는 보통 리스트 컴프리헨션을 더 많이 쓴다.

---

## 6.3 데코레이터

원래 함수는 그대로 두고 **앞뒤에 기능을 덧붙이는 함수**다. 선물(함수)은 그대로 두고 포장지(추가 기능)만 씌우는 것과 같다. 함수 자체를 다른 함수에 넘길 수 있다는 점이 출발점이다.

```python
import time

def timer(func):                 # 1. 꾸밀 함수를 받는다
    def wrapper():               # 2. 포장지 역할을 할 새 함수
        start = time.time()
        func()                   # 3. 원래 함수 실행
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper               # 4. 포장한 함수를 돌려준다

@timer                           # greet = timer(greet)와 같은 의미
def greet():
    print("안녕하세요!")

greet()
```

앞으로 만날 데코레이터:

| 데코레이터 | 용도 |
|---|---|
| `@property` | 메서드를 괄호 없이 값처럼 읽기 |
| `@staticmethod` | 객체 없이 바로 부르는 메서드 |
| `@classmethod` | 클래스 자체를 전달받는 메서드 |
| `@st.cache_data` | Streamlit: 데이터 처리 결과 캐싱 |
| `@st.cache_resource` | Streamlit: 모델, DB 연결 등 리소스 캐싱 |
| `@torch.no_grad()` | PyTorch: 예측할 때 학습용 계산 끄기 |

지금은 `@`를 보고 "함수에 기능을 덧씌운 것"이라고 읽을 수 있으면 충분하다.

---

## 자주 하는 실수

| 실수 | 결과 | 해결 |
|---|---|---|
| `greet`처럼 괄호를 빠뜨림 | 실행되지 않음 | `greet()` |
| 위치 인수의 순서를 바꿈 | 에러 없이 의미가 달라짐 | 키워드 인수 사용 |
| `def greet(message="안녕", name):` | `SyntaxError` | 기본값 매개변수를 뒤로 |
| `calculate_bmi(weight=70, 1.75)` | `SyntaxError` | 키워드 인수를 뒤로 |
| 함수 밖에서 지역 변수 사용 | `NameError` | `return`으로 값을 돌려받기 |
| 함수 안에서 `count = count + 1` | `UnboundLocalError` | 인수로 받고 `return` |
| `max = 100`처럼 내장 함수 이름 사용 | 이후 `max()` 호출 시 `TypeError` | 다른 이름 사용. 이미 덮어썼다면 `del max` |
| `@timer()`처럼 괄호를 붙임 | 에러 | `@timer` |
