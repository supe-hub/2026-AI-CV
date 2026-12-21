# Git·GitHub 기초 및 협업

## Day 01. 주제

### 오늘 배운 내용

-Git 과 git 허브의 개념을 공부하고, 허브에 서버 연동 및 파일을 저장하고 내려 받는법

### 핵심 개념

-### 한눈에 보는 올리기·내리기 명령
| 방향 | 명령 | 언제 쓰나 | 결과 |
|---|---|---|---|
| ⬆️ 올리기 | `git push origin main` | 내 컴퓨터에서 커밋한 뒤 | 로컬 `main`의 새 커밋이 GitHub에 올라감 |
| ⬇️ 처음 받기 | `git clone 주소` | GitHub 저장소를 처음 내 컴퓨터로 가져올 때 (한 번) | 파일 + 전체 기록(`.git`) + `origin` 연결까지 통째로 복사 |
| ⬇️ 정보만 받기 | `git fetch origin main` | GitHub에 무엇이 새로 생겼는지 확인만 할 때 | 최신 커밋 정보만 가져옴, **내 파일은 그대로** |
| ⬇️ 받아서 반영 | `git pull origin main` | 이미 있는 저장소를 최신으로 맞출 때 | 최신 커밋을 가져와 **내 파일에 반영** (fetch + 합치기) |
| 🔗 연결 | `git remote add origin 주소` | `git init`으로 만든 저장소를 GitHub와 처음 이을 때 (한 번) | 원격 주소를 `origin`이라는 별명으로 등록 |
| 🔗 확인 | `git remote -v` | 연결이 제대로 됐는지 볼 때 | 등록된 원격 주소 표시 |

> 시작 방식에 따라 필요한 단계가 다르다.
> - **로컬에서 시작**(`git init`): GitHub에 빈 저장소 만들기 → `git remote add origin` → `git push`
> - **GitHub에서 시작**(`git clone`): clone만 하면 연결까지 끝 → 바로 `add → commit → push`

---

### ⬆️ 1. 로컬 저장소를 GitHub에 올리기 (push)

**① GitHub에 빈 원격 저장소 만들기**
1. GitHub 오른쪽 위 `+` → **New repository**
2. 입력: Repository name `git-practice`, Description `Git 기초 실습 저장소`, 공개 범위 **Public**
3. **Add README / .gitignore / license는 모두 체크하지 않음** ⚠️ (이미 로컬에 기록이 있으므로 GitHub 쪽은 비어 있어야 첫 push가 깔끔하다)
4. **Create repository**

| 공개 범위 | 누가 볼 수 있나 | 용도 |
|---|---|---|
| Public | 전 세계 누구나 | 포트폴리오처럼 공개해도 되는 프로젝트 |
| Private | 나와 초대한 사람만 | 기업 프로젝트 등 공개하면 안 되는 것 |

**② 로컬과 원격 연결하기**
- 원격 주소는 길어서 매번 칠 수 없으니 **별명**을 붙인다. 관례적인 별명이 **`origin`**.
  `https://github.com/hong-gildong/git-practice.git` = `origin`
```bash
git remote add origin https://github.com/사용자이름/git-practice.git   # "origin이라는 별명으로 이 주소를 등록해"
git remote -v                                                         # "연결된 원격 주소를 보여 줘"
```

**③ 올리기**
```bash
git push origin main
```
| 부분 | 뜻 |
|---|---|
| `git push` | 내 컴퓨터의 커밋을 올려라 |
| `origin` | 어디로? → GitHub 저장소의 별명 |
| `main` | 무엇을? → 커밋을 쌓아 온 `main` 브랜치 |

- **브랜치(branch)** = 커밋이 쌓이는 기본 작업 줄기. 초기 설정의 `init.defaultBranch main` 덕분에 기본 줄기 이름이 `main`이고, `git status`의 `On branch main`도 이 뜻이다.

**④ 처음 push할 때 GitHub 로그인 (한 번만)**
- "이 컴퓨터가 내 계정을 써도 된다"고 허락하는 과정. 터미널에 비밀번호를 치는 방식은 막혀 있다.
- **브라우저 로그인(기본)**: 로그인 창 또는 VS Code 알림 → *Sign in with your browser* → 브라우저에서 GitHub 로그인 → **Authorize** → 터미널로 돌아오면 push가 이어짐. 이후로는 묻지 않음.
- **비밀번호 입력 창이 뜨면 → PAT(Personal Access Token) 발급**
  1. 프로필 → Settings → Developer Settings
  2. Personal access tokens → Tokens (classic) → Generate new token
  3. Note(이름)와 Expiration(유효기간) 설정
  4. **`repo` 권한 필수 체크**
  5. Generate token → 발급된 토큰을 비밀번호 대신 입력
  - ⚠️ 토큰은 다시 확인할 수 없으므로 나만 볼 수 있는 곳에 복사해 둔다. (토큰은 비밀번호와 같으니 코드·채팅에 붙여 넣지 않기)

**⑤ GitHub 웹에서 확인**
- 저장소 페이지 새로고침 → `about-me.md`, `.gitignore`는 **보임** / `private-memo.txt`, `data/`는 **안 보임** (`.gitignore`로 제외됐기 때문)
- 오른쪽 위 🕒 **N Commits** → 커밋 목록 → 커밋을 누르면 바뀐 줄이 초록(추가)·빨강(삭제)으로 표시

---

### ⬇️ 2. GitHub 저장소를 내 컴퓨터로 가져오기 (clone)

**clone이란?**
- GitHub 저장소를 **기록(`.git`) + `origin` 연결까지 통째로** 내 컴퓨터에 복사하는 명령.
- 그래서 clone한 저장소는 `git init`, `git remote add` 없이 **바로 push 가능**.

**포트폴리오 저장소 만들기 흐름**
```
포트폴리오 템플릿(GitHub) ─① Use this template→ 내 저장소(GitHub) ─② git clone→ 내 컴퓨터 ─③ 수정·commit ─④ git push→ 내 저장소(GitHub)
```

1. **템플릿으로 내 저장소 만들기**: 템플릿 주소 접속 → **Use this template → Create a new repository** → 이름 `portfolio`, **Public** → Create repository
2. **주소 복사**: 내 저장소에서 **`<> Code` → HTTPS** 주소 📋 복사
3. **clone**:
```bash
cd ~/sesac            # ⚠️ 반드시 sesac 폴더에서!
git clone 복사한주소
cd portfolio          # clone하면 저장소 이름의 폴더가 생김
```
- ⚠️ `git-practice` 같은 **다른 저장소 안에서 clone하면 저장소 안에 저장소**가 생겨 꼬인다.

4. **수정 → 커밋 → 올리기**: `README.md`의 Growth Log **Before**를 채운다 (미리보기 `Ctrl/⌘ + Shift + V`). 항목 하나를 채울 때마다:
```bash
git add README.md
git commit -m "docs: Growth Log Before 작성"
git push origin main
```
5. 브라우저에서 저장소를 새로고침해 반영됐는지 확인 🎉

---

### ⬇️ 3. GitHub의 변경을 내 컴퓨터에 맞추기 (fetch / pull)

**왜 필요한가?**
- 이제 GitHub와 내 컴퓨터 **두 곳에 같은 저장소**가 있다. 한쪽만 바뀌면 둘이 달라진다.
- 예: GitHub 웹에서 직접 파일을 고친 경우
  1. 브라우저에서 `README.md` 클릭 → 오른쪽 위 ✏️ **Edit this file**
  2. 한 줄 수정 → **Commit changes...** → 메시지 입력 → **Commit changes**
  3. → GitHub에는 있고 **내 컴퓨터에는 없는 커밋**이 생김

**내려받기**
```bash
git fetch origin main   # GitHub의 최신 커밋 정보만 가져옴 (내 파일은 안 바뀜)
git pull origin main    # 최신 커밋을 가져오면서 내 파일에도 반영
```
| | `git fetch` | `git pull` |
|---|---|---|
| 최신 커밋 정보 가져오기 | ✅ | ✅ |
| 내 파일에 반영 | ❌ | ✅ |
| 쓰임 | "뭐가 바뀌었는지 먼저 보고 싶다" | "바로 최신 상태로 맞추고 싶다" |

- pull 후 VS Code에서 `README.md`를 열면 웹에서 고친 내용이 들어와 있다.

---

### ⚠️ 4. push 전에는 반드시 pull — 거절(rejected) 막기
- GitHub에 **내가 아직 받지 않은 커밋**이 있는 상태에서 push하면 **push가 거절**된다. (GitHub 기록을 덮어쓰지 않도록 막는 것)
- 해결 습관: **작업 시작 전 pull, push 전에도 pull**
```
pull → 작업 시작 → 수정 → add → commit → … → pull → push
```
- 양쪽에서 같은 부분을 고쳐 생기는 **충돌(conflict)** 해결법은 「Git·GitHub 협업 및 버전 관리 실무(심화)」에서 배운다. 지금은 **pull을 먼저 하는 습관**만으로 충분하다.

### 자주 하는 실수 정리
| 증상 | 원인 | 해결 |
|---|---|---|
| 수정했는데 GitHub에 안 올라감 | 커밋하지 않음 (push는 커밋 단위) | `add → commit` 후 push |
| `.gitignore`에 적은 파일이 GitHub에 있음 | 이미 커밋된 뒤에 추가함 | `git rm --cached 파일` 후 커밋·push |
| push가 거절됨 | GitHub에 받지 않은 커밋이 있음 | `git pull origin main` 후 다시 push |
| 비밀번호를 넣었는데 push 실패 | 터미널 비밀번호 방식은 막혀 있음 | 브라우저 로그인 또는 PAT 사용 |
| 폴더 구조가 이상하게 꼬임 | 다른 저장소 안에서 clone함 | `~/sesac`처럼 저장소 밖에서 clone |
| GitHub 잔디가 안 채워짐 | `user.email`이 GitHub 가입 이메일과 다름 | `git config --global user.email` 수정 |


### 실습 내용

-add ./ origin 

### 새롭게 알게 된 점

- git code push 와 pull을 하는 방법, 내용을 수정하고 업로드 하는 방법. 
매번 데이터 변경 후 저장이 필요하다는 점
 
### 어려웠던 점

- git code를 이용해서 내용을 수정하고 업로드 하는 방법 
add .  file을 지정하고, git commit -m:"" 을 통해 내용을 수정하고 
origin push 를 통해 hurb에 올리는 것 까지가 어려 웠다 
저장을 매번 까먹는다. 

### 추가로 공부할 내용

- code의 숙달, 어렵다 생각하지 말고 우선 적용해ㅐ 볼것, code에 따른 사용법  
매 수식 수정 후 저장을 해야 한다.