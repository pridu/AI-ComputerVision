# Python Day 5 · 반복문 요약

> 반복문을 쓰면 같은 일을 몇 번이든 짧은 코드로 반복할 수 있다.
> **대상이나 횟수가 정해져 있으면 `for`, 조건을 만족할 때까지면 `while`.**

## 목차

1. [while문](#1-while문)
2. [for문](#2-for문)
3. [반복을 돕는 함수](#3-반복을-돕는-함수)
4. [중첩 for문](#4-중첩-for문)
5. [컴프리헨션](#5-컴프리헨션)
6. [for와 while 비교](#6-for와-while-비교)
7. [자주 하는 실수](#7-자주-하는-실수)

---

## 1. while문

조건이 참인 동안 블록을 반복하고, 거짓이 되면 멈춘다.

```python
count = 1                 # ① 시작값
while count <= 3:         # ② 조건
    print(f"스쿼트 {count}세트 완료")
    count += 1            # ③ 변화 (없으면 무한 루프)
```

### break와 continue

| 키워드 | 동작 |
|---|---|
| `break` | 조건과 상관없이 반복문을 즉시 빠져나온다 |
| `continue` | 아래 코드를 건너뛰고 다음 반복으로 넘어간다 |

`while`에서 `continue`를 쓸 때는 `i += 1`을 **`continue`보다 위에** 둔다.

```python
numbers = [1, 2, 3, 4, 5]
i = 0
while i < len(numbers):
    num = numbers[i]
    i += 1                # continue보다 먼저
    if num % 2 == 0:
        continue
    print(num)            # 1, 3, 5
```

### 무한 루프

- 조건이 절대 거짓이 되지 않으면 반복이 끝나지 않는다.
- 정지 방법: Colab은 ■ 버튼, 터미널은 `Ctrl + C`
- 언제 끝날지 모를 때는 `while True` + `break`를 일부러 쓰기도 한다.

**올바른 값이 들어올 때까지 다시 묻기**

```python
while True:
    temp = float(input("체온을 입력하세요 (30~45): "))
    if 30 <= temp <= 45:
        break
    print("범위를 벗어났습니다. 다시 입력하세요.")
```

`input()`의 결과는 항상 문자열이므로 `int()`나 `float()`로 변환한다. 입력 단계에서 오류를 걸러야 잘못된 데이터가 쌓이지 않는다.

**최대 3번까지만 묻기**: 시도 횟수(`tries`)와 성공 여부(`success`)를 함께 기록한다.

```python
tries = 0
success = False
while tries < 3:
    sbp = int(input("수축기 혈압: "))
    tries += 1
    if 50 <= sbp <= 250:
        success = True
        break
    print(f"잘못된 값입니다. ({tries}/3)")

if success:
    print(f"기록된 혈압: {sbp}")
else:
    print("직원에게 문의하세요.")
```

---

## 2. for문

목록에서 값을 하나씩 꺼내 변수에 담고 블록을 실행한다. 값이 다 떨어지면 끝난다.

```python
temps = [36.5, 38.2, 37.0, 38.9]
count = 0
for temp in temps:
    if temp >= 38.0:
        count += 1
print("발열 환자 수:", count)   # 2
```

- `i = 0`, `i += 1`, `temps[i]`가 필요 없고 무한 루프 걱정도 없다.
- 이름 관습: 목록은 복수형(`temps`), 꺼낸 값은 단수형(`temp`)
- `break`와 `continue`는 `while`에서와 똑같이 동작한다.

### 누적 패턴 4가지

| 패턴 | 시작값 | 반복할 코드 |
|---|---|---|
| 합계 | `total = 0` | `total += v` |
| 개수 | `count = 0` | `if 조건: count += 1` |
| 최댓값 | `highest = values[0]` | `if v > highest: highest = v` |
| 리스트에 모으기 | `result = []` | `result.append(값)` |

합계와 최댓값은 `sum()`, `max()`로도 되지만, 내장함수로 바로 풀리지 않는 문제에는 이 패턴이 필요하다.

### 이터러블(iterable)

값을 하나씩 차례대로 꺼내 줄 수 있는 객체. `for ... in` 뒤에 올 수 있다.

| 타입 | 꺼내면 나오는 것 | 순서 |
|---|---|---|
| `list`, `tuple` | 요소 하나씩 | 있음 |
| `str` | 글자 하나씩 | 있음 |
| `dict` | 키 하나씩 | 넣은 순서 |
| `set` | 요소 하나씩 | 없음 |

- `range()`, `enumerate()`, `zip()`의 결과, 제너레이터, 파일 객체도 이터러블이다.
- `int`, `float`, `bool`은 이터러블이 아니다. `for i in 5:`는 `TypeError`가 나므로 `range(5)`를 쓴다.

```python
# 튜플이 담긴 리스트: 꺼내면서 언패킹
for name, temp in [("철수", 38.2), ("영희", 36.9)]:
    print(f"{name}님의 체온: {temp}℃")

# 딕셔너리: 키와 값을 함께 꺼내려면 .items()
patient = {"name": "김철수", "age": 45}
for key, value in patient.items():
    print(f"{key}: {value}")
```

---

## 3. 반복을 돕는 함수

### range(시작, 끝, 간격): 숫자 만들기

**끝 값은 포함되지 않는다.**

| 사용법 | 결과 |
|---|---|
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(1, 6)` | 1, 2, 3, 4, 5 |
| `range(0, 24, 6)` | 0, 6, 12, 18 |
| `range(10, 0, -2)` | 10, 8, 6, 4, 2 |

### enumerate(): 인덱스와 값을 함께

```python
patients = ["김철수", "이영희", "박민수"]
for no, name in enumerate(patients, start=1):   # start 생략 시 0부터
    print(f"대기 {no}번: {name}")
```

### zip(): 여러 자료를 같은 위치끼리 짝짓기

```python
names = ["김철수", "이영희", "박민수"]
temps = [38.2, 36.9, 37.8]
for name, temp in zip(names, temps):
    print(f"{name}: {temp}℃")
```

`enumerate()`와 `zip()`의 결과는 그대로 출력하면 내용이 보이지 않는다. `list()`로 바꿔서 확인한다.

---

## 4. 중첩 for문

바깥 for가 한 번 도는 동안 안쪽 for는 처음부터 끝까지 모두 돈다.
**전체 반복 횟수 = 바깥 횟수 × 안쪽 횟수**

```python
# 흑백 영상(중첩 리스트)의 픽셀 밝기 합계
image = [
    [10, 20, 30],
    [40, 200, 50],
    [60, 70, 80],
]
total = 0
for row in image:         # 행
    for pixel in row:     # 픽셀
        total += pixel
print(total)              # 560 (3 × 3 = 9번 반복)
```

---

## 5. 컴프리헨션

for문으로 자료를 만드는 과정을 한 줄로 줄여 쓰는 방법.

```python
temps = [36.5, 38.2, 37.0, 38.9, 36.8, 39.1]
fevers = [temp for temp in temps if temp >= 38.0]
# [38.2, 38.9, 39.1]
```

### 리스트 컴프리헨션 모양

| 하고 싶은 일 | 코드 |
|---|---|
| 모두 변환 | `[x * 2 for x in a]` |
| 조건에 맞는 값만 | `[x for x in a if x > 0]` |
| 조건에 맞는 값만 변환 | `[x * 2 for x in a if x > 0]` |
| 조건에 따라 다르게 변환 | `[x if x > 0 else 0 for x in a]` |
| 문자열 정리 | `[s.strip().lower() for s in names]` |
| 특정 파일 골라내기 | `[f for f in files if f.endswith(".dcm")]` |

### 종류

| 종류 | 형태 | 특징 |
|---|---|---|
| 리스트 | `[식 for x in a]` | 순서 유지, 중복 허용 |
| 집합 | `{식 for x in a}` | 중복 자동 제거, 순서 없음 |
| 딕셔너리 | `{키: 값 for x in a}` | 키와 값의 쌍 |
| 제너레이터 | `(식 for x in a)` | **튜플이 아님**. 필요할 때 하나씩 만들어 메모리를 아끼며, 한 번만 쓸 수 있다 |

### Pythonic 코드

파이썬의 문법과 기능을 살려 파이썬답게 쓴 코드. 핵심은 "짧게"가 아니라 **"읽기 쉽게"**이다. 컴프리헨션이 복잡해지면 일반 for문을 쓴다.

---

## 6. for와 while 비교

| | `for` | `while` |
|---|---|---|
| 언제 쓰나 | 횟수나 대상이 정해져 있을 때 | 언제 끝날지 모를 때 |
| 예 | 환자 명단 전체 확인, 모든 픽셀, 10회 반복 | 올바른 값이 입력될 때까지, 약물 농도가 떨어질 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 (변화 코드를 빠뜨리면) |

---

## 7. 자주 하는 실수

- [ ] `while`에서 `count += 1`을 빠뜨려 무한 루프에 빠진다
- [ ] `i += 1`을 `continue` 아래에 두어 무한 루프에 빠진다
- [ ] `result = []`를 for문 안에 써서 마지막 값만 남는다
- [ ] `range(1, 5)`에 5가 포함된다고 생각한다
- [ ] `for i in 5:`처럼 숫자를 바로 반복하려 한다
- [ ] 다 쓴 제너레이터를 다시 쓰려 한다 (결과가 비어 있음)
