# Python Day 7 · 객체지향 프로그래밍 I 요약

> **한 줄 요약:** 클래스는 객체를 만드는 설계도이고, 객체는 데이터(속성)와 기능(메서드)을 함께 가진다. 클래스 하나로 객체를 여러 개 만들 수 있다.

## 목차

1. [객체 복습](#1-객체-복습)
2. [클래스와 필요한 이유](#2-클래스와-필요한-이유)
3. [용어 정리](#3-용어-정리)
4. [클래스 정의와 객체 생성](#4-클래스-정의와-객체-생성)
5. [생성자 `__init__`](#5-생성자-__init__)
6. [`self`](#6-self)
7. [속성의 종류](#7-속성의-종류)
8. [메서드의 종류](#8-메서드의-종류)
9. [자주 하는 실수](#9-자주-하는-실수)

## 1. 객체 복습

- Python에서 다루는 데이터 하나하나가 **객체**이고, 변수는 객체에 붙인 **이름표**다.
- 같은 객체를 가리키는 이름표는 `id()` 값이 같다.
- 객체는 데이터뿐 아니라 기능도 가진다. 숫자, 문자열, 리스트도 Python이 미리 만들어 둔 객체다.

| 구성 | 의미 | 예: 반려견 | 예: 리스트 `[3, 1, 2]` |
|---|---|---|---|
| 속성 | 가진 데이터 | 이름, 나이, 몸무게 | 저장된 값 3, 1, 2 |
| 메서드 | 할 수 있는 기능 | 밥 먹기, 산책하기, 짖기 | `append()`, `sort()` |

## 2. 클래스와 필요한 이유

**클래스**는 객체가 가질 속성과 메서드를 적어 둔 설계도다. 동물병원에 비유하면 다음과 같다.

- 클래스 = 빈 반려동물 등록 양식
- 객체 = 내용을 채운 등록 양식 (`dog1`, `cat1`)
- 객체는 서로 독립적이어서 `dog1.age`를 바꿔도 `cat1.age`는 그대로다.

| 관리 방법 | 특징 |
|---|---|
| ① 변수로 하나씩 | 2마리면 변수 6개, 100마리면 300개가 필요하다 |
| ② 딕셔너리 + 함수 | 데이터와 기능이 떨어져 있고, 매번 `eat(dog1)`처럼 넘겨야 하며, 키 오타를 실행 전에 알 수 없다 |
| ③ 클래스 | 데이터와 기능이 객체 안에 함께 있어 `dog1.eat()`처럼 쓴다 |

**AI 개발에서의 쓸모:** 데이터 처리, 모델, 예측 결과 등 관련 데이터와 기능을 묶어 관리하고 코드를 재사용할 수 있으며, AI 라이브러리를 이해하는 데도 도움이 된다.

## 3. 용어 정리

| 용어 | 뜻 | 예 |
|---|---|---|
| 클래스 (class) | 객체를 만드는 설계도 | `class Animal:` |
| 객체 (object) | 클래스로 만든 실제 대상 | `dog1` |
| 인스턴스 (instance) | 객체와 같은 대상. 어느 클래스에서 만들어졌는지 강조할 때 쓴다 | `dog1`은 `Animal`의 인스턴스 |
| 속성 (attribute) | 객체가 가진 데이터 | `dog1.name` |
| 메서드 (method) | 클래스 안에 정의한 함수 | `dog1.human_age()` |
| 생성자 (constructor) | 객체를 만들 때 자동 실행되는 메서드 | `__init__` |
| `self` | 메서드를 호출한 객체 자신 | `self.name = name` |

> 점 뒤에 값만 있으면 속성(`dog1.age`), 괄호가 있으면 메서드(`dog1.human_age()`)다.

## 4. 클래스 정의와 객체 생성

```python
class Animal:
    pass                 # 아직 내용 없음

dog1 = Animal()          # 클래스 이름 뒤에 괄호를 붙여 객체 생성
cat1 = Animal()

print(type(dog1))        # <class '__main__.Animal'>
print(dog1 is cat1)      # False (서로 다른 객체)
```

- 클래스 이름은 **PascalCase**: `Animal`, `VaccineRecord`
- 함수·변수 이름은 **snake_case**: `human_age`, `add_vaccine`

## 5. 생성자 `__init__`

객체가 생성된 직후 자동으로 실행되어 속성의 초기값을 설정한다.

```python
class Animal:
    def __init__(self, name, age=0, species="강아지"):
        self.name = name
        self.age = age
        self.species = species
        self.vaccines = []       # 매개변수로 받지 않은 속성도 가능

dog1 = Animal("초코")             # age=0, species="강아지"
dog2 = Animal("보리", age=1)      # 키워드 인수 사용
```

**특징**

1. 객체를 만들 때마다 자동으로 한 번 실행되며, 직접 부르지 않는다.
2. `self`를 제외한 필수 인수를 빠뜨리면 `TypeError`가 난다. 덕분에 필수 값이 없는 객체를 막을 수 있다.
3. 매개변수에 기본값을 줄 수 있다. 위치 인수는 순서가 바뀌면 잘못된 값이 들어가므로 주의한다.
4. 모든 객체가 같은 값으로 시작하는 속성은 안에서 바로 정한다.
5. `return`으로 값을 돌려주지 않는다.
6. 생략할 수 있으며, 이때는 속성이 없는 빈 객체가 만들어진다.

## 6. `self`

메서드를 실행하는 **현재 객체 자신**을 가리킨다. `dog1 = Animal("초코")`를 실행하면 `self`에 `dog1`이 전달되어 `dog1.name`에 `"초코"`가 저장된다.

- 인스턴스 메서드의 첫 번째 매개변수이며, 호출할 때는 Python이 자동으로 전달한다.
- `self.name`으로 속성에, `self.메서드이름()`으로 같은 객체의 다른 메서드에 접근한다.
- 예약어는 아니지만 `self`라는 이름을 쓰는 것이 관례다.

## 7. 속성의 종류

| 구분 | 클래스 속성 | 인스턴스 속성 |
|---|---|---|
| 만드는 위치 | 클래스 안, 메서드 바깥 | 메서드 안 (주로 `__init__`) |
| 만드는 방법 | `clinic = "새싹 동물병원"` | `self.name = name` |
| 저장 개수 | 클래스에 1개 (모두 공유) | 객체마다 1개씩 |
| 접근 방법 | `Animal.clinic` 또는 `dog1.clinic` | `dog1.name` |
| 용도 | 공통 값, 전체 개수 세기 | 객체마다 다른 값 |

```python
class Animal:
    clinic = "새싹 동물병원"      # 클래스 속성
    count = 0

    def __init__(self, name):
        self.name = name         # 인스턴스 속성
        Animal.count += 1        # 객체가 생길 때마다 1 증가

dog1 = Animal("초코")
cat1 = Animal("나비")
print(Animal.count)              # 2
```

**⚠️ 클래스 속성은 클래스 이름으로 변경한다**

```python
Animal.clinic = "새싹 24시 동물병원"   # 모든 객체에 반영

dog1.clinic = "행복 동물병원"          # dog1에만 새 인스턴스 속성이 생김
print(cat1.clinic)                    # 새싹 24시 동물병원 (그대로)
print(Animal.clinic)                  # 새싹 24시 동물병원 (그대로)
```

## 8. 메서드의 종류

| 구분 | 인스턴스 메서드 | 클래스 메서드 | 정적 메서드 |
|---|---|---|---|
| 데코레이터 | 없음 | `@classmethod` | `@staticmethod` |
| 첫 번째 매개변수 | `self` (객체) | `cls` (클래스) | 없음 |
| 접근 대상 | 객체 속성, 클래스 속성 | 클래스 속성 | 객체·클래스 데이터를 쓰지 않음 |
| 쓰는 때 | 객체마다 다른 데이터를 쓸 때 | 클래스 전체와 관련된 일을 할 때 | 관련은 있지만 객체 데이터가 필요 없을 때 |

```python
class Animal:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    def human_age(self):             # 인스턴스 메서드
        return self.age * 7

    @classmethod
    def total_count(cls):            # 클래스 메서드
        return cls.count

    @staticmethod
    def is_valid_age(age):           # 정적 메서드
        return isinstance(age, int) and 0 <= age <= 30

dog1 = Animal("초코", 3)
print(dog1.human_age())              # 21
print(Animal.total_count())          # 1
print(Animal.is_valid_age(50))       # False
```

- `isinstance(값, 자료형)`: 값이 해당 자료형이면 `True`, 아니면 `False`
- 정적 메서드는 객체로도 부를 수 있지만 클래스 이름으로 부르는 편이 명확하다.

## 9. 자주 하는 실수

| 실수 | 결과 | 올바른 코드 |
|---|---|---|
| `name = name` | 지역 변수가 되어 사라진다 | `self.name = name` |
| `def __init__(name):` | `self`가 없어 `TypeError` | `def __init__(self, name):` |
| `def _init_(self, name):` | 밑줄이 하나씩이라 자동 실행되지 않는다 | `def __init__(self, name):` |
| `dog1.clinic = "..."` | 클래스 속성이 아니라 `dog1`만 바뀐다 | `Animal.clinic = "..."` |
