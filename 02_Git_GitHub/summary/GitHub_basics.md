# Git·GitHub 기초 및 버전 관리 — 요약

## 1. 버전 관리와 Git·GitHub 이해

### 왜 버전 관리가 필요한가
- `보고서_최종_진짜최종(1).docx` 같은 파일이 쌓이면 최신본, 바뀐 내용, 작성자를 알 수 없게 된다.
- 코드는 하루에도 수십 번 고치므로 **"언제, 무엇을, 왜 바꿨는지"** 기록하고 필요하면 되돌릴 수 있어야 한다.
- **버전 관리(Version Control)**: 파일 변경 과정을 시점별로 기록하고 언제든 그 시점으로 돌아갈 수 있게 하는 것 (휴대폰 사진첩에 비유).
- 버전 관리를 쓰면 폴더에는 파일 하나만 남고 지난 버전은 기록 안에 보관된다.

| 할 수 있는 일 | 효과 |
|---|---|
| ⏪ 되돌리기 | 잘 되던 시점으로 바로 복귀 |
| 🔍 비교하기 | 시점 간 바뀐 줄을 한눈에 확인 |
| 🙋 이력 추적 | 누가·언제·왜 고쳤는지 기록 |
| 🔀 협업 | 동시에 작업하고 나중에 합치기 |
| 🧪 안전한 실험 | 원본 유지한 채 새 시도 |
| ☁️ 백업 | 원격에 올려 두면 새 컴퓨터에서 이어서 작업 |

### Git vs GitHub
- **Git**: 내 컴퓨터에 설치하는 무료 버전 관리 프로그램. 인터넷 없이 동작. 2005년 리누스 토르발스가 리눅스 개발을 위해 제작 (빠르고, 모두가 전체 기록을 가지며, 무료).
- **GitHub**: Git 기록을 인터넷에 올려 공유·협업하는 웹사이트. 2008년 시작, 2018년 마이크로소프트 인수, 1억 명 이상 사용.

| | Git (카메라) | GitHub (클라우드 앨범) |
|---|---|---|
| 정체 | 프로그램 | 웹사이트(서비스) |
| 위치 | 내 컴퓨터 | 인터넷 (github.com) |
| 인터넷 | 불필요 | 필요 |
| 역할 | 변경 기록·되돌리기 | 백업·공유·포트폴리오 |

### AI 개발자에게 필요한 이유
- AI는 실험의 연속 → "제일 잘 됐던 그때"로 복귀
- 최신 AI 기술·코드가 대부분 GitHub에 공개됨
- AI 서비스는 팀으로 만듦
- AI가 잘못 고친 코드도 한 번에 되돌림
- **GitHub가 곧 이력서/포트폴리오** — 채용 시 GitHub 주소를 자주 요구

> 오늘 만든 저장소 → 매일 수업 기록 → 미니프로젝트 → 협업 실무(PR, Issues) → 최종 프로젝트 → 취업 포트폴리오로 이어진다.

---

## 2. 개발 환경 준비

### Git 설치
- 설치 확인: `git --version`
- **Windows**: https://git-scm.com/install/windows 에서 Standalone Installer 설치
  - 주요 권장 설정: 기본 에디터 = VS Code, 초기 브랜치 이름 = `main`, Credential Manager = Git Credential Manager, 나머지는 대체로 기본값
- **macOS**: Homebrew 설치 후 `brew install git`

### GitHub 가입
- https://github.com → Sign up
- **사용자 이름 = 내 GitHub 주소(`github.com/사용자이름`)이므로 신중하게** (이력서에 들어감)
- **2단계 인증(2FA)** 필수: 프로필 → Settings → Password and authentication → Enable two-factor authentication

### VS Code
- Microsoft의 무료 개발용 에디터. 파일 편집·터미널·Git·Markdown 미리보기를 한 화면에서.
- **Markdown(.md)**: `#`(제목), `-`(목록), `**`(굵게) 기호로 쓰는 글쓰기 형식. GitHub의 `README.md`도 Markdown.
- 터미널 열기: `Ctrl + `` ` ``
- Windows는 기본 터미널을 **Git Bash**로 바꾸면 macOS와 같은 명령어 사용 가능
  (`Ctrl+Shift+P` → Select Default Profile → Git Bash)

### 터미널 기본 명령

| 명령 | 뜻 |
|---|---|
| `pwd` | 현재 위치 확인 |
| `ls` / `ls -a` | 폴더 내용 보기 (숨김 파일 포함) |
| `cd 폴더` / `cd ..` / `cd ~` | 이동 / 상위 폴더 / 홈 폴더 |
| `mkdir 폴더` | 폴더 만들기 |
| `clear` | 화면 정리 |
| `code .` | 현재 폴더를 VS Code로 열기 |

- 팁: ↑ 키로 이전 명령, 멈추면 `Ctrl + C`, `:`/`(END)`가 보이면 `q`
- ⚠️ 폴더 이름에 **한글·띄어쓰기 금지** → 영문 소문자와 `-` 사용

**실습**: `~/sesac/git-practice` 폴더 만들기

### Git 초기 설정 (컴퓨터마다 한 번)
```bash
git config --global user.name "Hong Gildong"
git config --global user.email "hong@example.com"   # GitHub 가입 이메일과 같아야 잔디가 채워짐
git config --global init.defaultBranch main
git config --global pull.rebase false               # pull 시 merge 방식
git config --global --list                          # 설정 확인
```

---

## 3. 내 컴퓨터에서 Git 사용하기

### 저장소(Repository) 만들기
- 저장소 = Git이 변경 이력을 기록하는 폴더
- `git init` → 숨김 폴더 `.git` 생성 (모든 기록이 보관되는 "앨범")

### Git의 3개 영역

```
작업 폴더 (Working Directory) --git add--> 스테이징 영역 (Staging Area) --git commit--> 저장소 (Repository)
   과제를 쓰는 책상                     제출할 과제를 골라 둔 곳                    제출 이력 보관
```

| 상태 | 의미 | VS Code 표시 |
|---|---|---|
| Untracked | 아직 추적하지 않는 새 파일 | U |
| Modified | 마지막 커밋 이후 변경됨 | M |
| Staged | 다음 커밋에 포함하도록 선택됨 | 스테이징된 변경 사항 |
| Unmodified | 마지막 커밋과 같음 | 표시 없음 |
| Deleted | 추적하던 파일이 삭제됨 | D |

### 첫 커밋 흐름
```bash
git status                       # 현재 상태 확인
git add test.md                  # 특정 파일 스테이징 (git add . → 전체)
git commit -m "테스트 파일 추가"   # 버전으로 저장
```
- 커밋 후 파일을 다시 고치면 **Modified** → 다시 `add` → `commit`
- **커밋** = 그 순간 저장소 전체의 스냅샷. 파일 내용, 작성자, 시간, 메시지, 이전 커밋, **고유 해시**(40자리, 보통 앞 7자리 사용)를 담는다.

### 이력 살펴보기
```bash
git log                 # 커밋 기록 상세
git log --oneline       # 한 줄로 요약 (주로 사용)
git diff                # 마지막 커밋 이후 변경 내용 (+ 초록 = 추가 줄)
git diff 커밋A 커밋B     # 두 커밋 비교
```
- VS Code 확장 **Git Graph**(mhutchie)로 커밋 기록을 그래프로 볼 수 있음

### 좋은 커밋 습관
- 커밋 단위: **"한 문장으로 설명할 수 있는 의미 있는 변경 하나"** (하루치 몰아서 X, 글자 하나마다 X)
- 메시지 형식: `유형: 변경 내용`

| 유형 | 의미 | 예시 |
|---|---|---|
| feat | 새 기능 | feat: 회원가입 기능 추가 |
| fix | 오류 수정 | fix: 로그인 오류 수정 |
| docs | 문서 | docs: 자기소개 파일 작성 |
| style | 서식 변경 | style: 코드 들여쓰기 정리 |
| refactor | 구조 개선 | refactor: 중복 코드 정리 |
| test | 테스트 | test: 로그인 테스트 추가 |
| chore | 설정·빌드 등 | chore: 개발 환경 설정 |

- 규칙: ① 무엇을 했는지 구체적으로 ② 짧게 한 줄(50자 안쪽) ③ 6개월 뒤의 나·처음 보는 팀원도 이해하게

---

## 4. 되돌리기와 .gitignore

### 되돌리기 명령

| 하고 싶은 일 | 명령어 |
|---|---|
| 파일 수정 취소 | `git restore 파일명` / `git restore .` |
| `git add` 취소 | `git restore --staged 파일명` / `git restore --staged .` |
| 마지막 커밋 메시지 수정 | `git commit --amend -m "새 메시지"` |
| 마지막 커밋 취소, 변경 유지 | `git reset --soft HEAD~1` |
| 마지막 커밋 취소, 스테이징도 취소 | `git reset HEAD~1` |
| 마지막 커밋과 변경 사항까지 삭제 | `git reset --hard HEAD~1` |
| 특정 커밋 취소 | `git revert 커밋번호` |

### .gitignore — 올리면 안 되는 파일
| 종류 | 예 | 이유 |
|---|---|---|
| 🔒 비밀값 | API 키, `.env`, 비밀번호 메모 | 공개 저장소는 전 세계에 공개 |
| 🏥 민감 데이터 | 환자 데이터, 기업 제공 데이터 | 법적·윤리적 문제 |
| 📦 대용량 파일 | 데이터셋, 학습된 모델 | 저장소 비대화, 느려짐, diff 불가 |
| 🗑 자동 생성 파일 | `.DS_Store`, `Thumbs.db` | 쓸모없는 OS 파일 |

- **원칙**: 코드·문서는 GitHub에, 데이터·모델은 `data/`, `models/`에 두고 `.gitignore`로 제외. README에 데이터 받는 방법을 안내.
- 작성법 (저장소 최상위에 `.gitignore`, 한 줄에 하나):
  ```
  test.md      # 특정 파일
  *.csv        # 확장자 패턴
  data/        # 폴더 전체
  ```
- ⚠️ `.gitignore`는 **아직 추적하지 않은 파일에만** 적용. 이미 커밋한 파일은:
  ```bash
  git rm --cached test.md
  git commit -m "개인 메모 파일을 추적 대상에서 제외"
  ```
  단, 과거 커밋에는 남으므로 **비밀값은 처음부터 커밋하지 않는 것이 유일한 확실한 방법** → 저장소를 만들자마자 `.gitignore`부터!

---

## 5. GitHub 원격 저장소와 포트폴리오

### 로컬 vs 원격
| | 💻 로컬 저장소 | ☁️ 원격 저장소 |
|---|---|---|
| 비유 | 휴대폰 갤러리 | 클라우드 앨범 |
| 위치 | 내 컴퓨터 | GitHub |
| 주고받기 | `push`(올리기) → | ← `pull` / `clone`(내려받기) |

- 주고받는 단위는 **커밋** → 커밋하지 않은 변경은 올라가지 않음

### push — 내 저장소를 GitHub에 올리기
1. GitHub `+` → New repository → 이름 `git-practice`, Public, **README/.gitignore/license 모두 체크 해제**
2. 연결 및 업로드:
   ```bash
   git remote add origin https://github.com/사용자이름/git-practice.git   # origin = 원격 주소의 별명
   git remote -v                                                         # 연결 확인
   git push origin main                                                  # main 브랜치를 origin에 올리기
   ```
- **브랜치(branch)**: 커밋이 쌓이는 작업 줄기. 기본은 `main`.
- 첫 push 시 브라우저 로그인으로 인증. 비밀번호 입력창이 뜨면 **PAT(Personal Access Token)** 발급:
  Settings → Developer Settings → Personal access tokens → Tokens (classic) → Generate new token → `repo` 체크 (토큰은 다시 볼 수 없으니 안전한 곳에 보관)
- GitHub 웹에서 `.gitignore`로 제외한 파일은 보이지 않는 것을 확인

### clone — 원격 저장소 가져오기
- `git clone`은 기록(`.git`)과 origin 연결까지 통째로 복사 → `init`, `remote add` 없이 바로 push 가능
- 포트폴리오 실습: 템플릿에서 **Use this template** → `portfolio` 저장소 생성 → clone
  ```bash
  cd ~/sesac            # ⚠️ 반드시 git-practice 밖에서 (저장소 안의 저장소 방지)
  git clone 복사한주소
  cd portfolio
  # README.md의 Growth Log Before 작성 후
  git add README.md
  git commit -m "docs: Growth Log Before 작성"
  git push origin main
  ```

### pull — GitHub와 내 컴퓨터 맞추기
- GitHub 웹에서 연필 아이콘으로 직접 수정·커밋 가능
```bash
git fetch origin main   # 최신 커밋 정보만 가져옴 (파일엔 반영 X)
git pull origin main    # 가져와서 파일에 반영
```
- ⚠️ 받지 않은 원격 커밋이 있는데 push하면 **거절됨**
- 습관: **작업 시작 전 pull → 작업 → push 전에도 pull → push**
- 충돌 해결은 이후 심화 과정에서 학습

---

## 6. 마무리 — 오늘 배운 명령어 총정리

| 하고 싶은 일 | 명령어 |
|---|---|
| 사용자 설정 (1회) | `git config --global user.name/user.email` |
| 저장소 만들기 | `git init` |
| GitHub 저장소 내려받기 | `git clone 주소` |
| 상태 보기 | `git status` |
| 바뀐 내용 보기 | `git diff` |
| 커밋할 파일 고르기 | `git add 파일` / `git add .` |
| 기록 남기기 | `git commit -m "메시지"` |
| 기록 보기 | `git log --oneline` |
| 수정 되돌리기 (커밋 전) | `git restore 파일` / `git restore .` |
| add 취소 | `git restore --staged 파일` / `.` |
| 방금 커밋 고치기 (push 전) | `git commit --amend -m "메시지"` |
| 커밋 취소 | `git reset --soft / (기본) / --hard HEAD~1` |
| 예전 커밋 취소 | `git revert 커밋번호` |
| GitHub 주소 등록 | `git remote add origin 주소` |
| GitHub에 올리기 | `git push origin main` |
| GitHub에서 받기 | `git pull` |

### 매일의 루틴
**수업 → 학습 내용 정리 → 파일 수정 → `add` → `commit` → `push`**

> 새로 알게 된 것, 직접 실습한 것, 어려웠던 것을 간단하게라도 매일 기록하자. 쌓인 기록이 곧 성장 과정을 보여 주는 포트폴리오가 된다.