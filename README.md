# 📒 Claude와 함께 쓰는 추억 기록장

> 옵시디언 vault + GitHub 동기화로, 맥북을 열지 않고도 폰에서 Claude가 추억과 인연을 정리해 주는 저장소 템플릿

주변 사람들의 이야기, 함께한 추억, 취향과 선물 기록을 모아 두는 옵시디언 vault 템플릿입니다. 맥 옵시디언, 폰 옵시디언, 폰 Claude 앱 어디서든 편집할 수 있고 GitHub로 동기화됩니다. **대화가 끝난 자리에서 폰으로 한 줄 보내면, 분류와 정리는 Claude가 합니다.**

이 저장소의 사람 노트는 모두 **가명 샘플**입니다.

## 💡 설계 동기

> **대화 속 작은 기억이 관계를 더 단단하게 만든다고 생각합니다.**

친구가 지나가듯 말한 취향, 가족의 건강 이야기, 함께 보낸 날의 에피소드처럼 **잊어버리기 쉽지만 잊어서는 안 되는 기억**이 있습니다. 이런 기억을 잘 남겨 두고, 주변 사람들과의 관계를 더 돈독하게 만들고 싶었습니다.

### 🔄 이렇게 바뀌어 왔습니다

| | 방식 | 좋았던 점 | 불편했던 점 |
|:-:|---|---|---|
| 1 | 노션 · 아이폰 메모 | 아무 데서나 바로 적을 수 있음 | 메모가 쌓일수록 **분류하고 업데이트하는 일이 귀찮아짐** |
| 2 | 옵시디언 + 맥북 Claude Code | 정리는 **Claude가 자동으로**, 관계는 **그래프 뷰로 한눈에** | **맥북을 열어야만** 정리할 수 있음 |
| 3 | 폰에 먼저 적고 → 나중에 맥북에서 정리 | 대화 직후의 **선명한 기억**을 놓치지 않음 | 같은 내용을 **두 번 다루는** 셈이라 번거로움 |
| **4** | **폰 Claude 앱에서 바로 정리 (지금)** | **대화가 끝난 그 자리에서 말로 던지면 끝.** 맥북 없이도 정리되고 바로 동기화 | — |

**한 줄로 정리하면:** 기억이 가장 선명한 순간(대화 직후, 폰)에 바로 남기고, **분류와 정리는 Claude에게 맡기는 구조**입니다.

## ✨ 이렇게 쓰입니다

### 📝 정리 전 → 후

**보내는 말** (폰 Claude 앱, 한 줄)

> 금일 정보 업데이트: 도윤이 요즘 테니스 배움, 주 2회 레슨. 지민이 11월부터 허리 디스크로 물리치료 다님. 서아는 겨울 머플러 갖고 싶다고 함

**Claude가 정리한 결과** (사람별 노트의 알맞은 섹션에 날짜와 함께)

| 노트 | 섹션 | 들어간 내용 |
|---|---|---|
| `People/한도윤.md` | 취향 | `- [2026.12] 요즘 테니스 배우는 중 (주 2회 레슨)` |
| `People/오지민.md` | 건강 | `- [2026.11] 허리 디스크로 물리치료 다니는 중 → 안부 물어보기` |
| `People/윤서아.md` | 선물 기록 | `- 아이디어: 겨울용 머플러 (회색 계열)` |

- 세 사람의 `최근업데이트`도 오늘 날짜로 바뀌고, GitHub에 바로 올라갑니다.
- 건강·고민처럼 진행 중인 일에는 `→ 안부 물어보기`가 붙어서 아래 대시보드에 모입니다.

### 📋 챙길 사람 대시보드

![챙길 사람 대시보드](.github/images/dashboard.jpg)

`챙길 사람.md`를 열면 `People/` 노트를 읽어서 자동으로 만들어집니다. 직접 고칠 필요가 없습니다.

| 영역 | 보여 주는 것 |
|---|---|
| 🎂 다가오는 생일·기념일 | 60일 안에 다가오는 생일·기념일을 D-day 순으로 |
| 🌙 음력 생일 | 음력 생일을 **올해 양력 날짜로 변환** (인터넷 없이 기기 달력으로 계산) |
| 💬 안부 물어볼 것 | 노트에 `→ 안부 물어보기`가 붙은 줄 모음 |
| ⏳ 오래 소식이 없는 사람 | 90일 넘게 소식이 없는 사람. **체크하면 목록에서 빠지고 90일 뒤에 다시 표시** |

> Dataview 플러그인이 필요합니다 (초기 구성 2단계). 폰 옵시디언에서도 똑같이 보입니다.

### 💬 이렇게 말해 보세요

| 말 | Claude가 하는 일 |
|---|---|
| `금일 정보 업데이트: …` | 사람별 노트에 나눠 넣고 GitHub에 올림 |
| `도윤이 내일 만나, 브리핑해 줘` | 근황 · 지난번 고민 후속 · 취향 · 가까운 생일 · 대화 거리 3가지를 짧게 정리 (노트는 안 고침) |
| `서아 선물 뭐 주면 좋을까?` | 취향과 선물 기록을 보고 추천 |
| `이번 달 생일인 사람?` | 프론트매터의 생일을 모아서 답변 |

## 🔗 연동 방식

![동기화 구조도](.github/images/sync-structure.svg)

- GitHub가 가운데에서 원본 역할을 합니다. 세 곳은 서로 직접 연결되지 않고 모두 GitHub하고만 주고받습니다.
- 그래서 맥이 꺼져 있어도 폰 Claude → GitHub → 폰 옵시디언으로 바로 반영됩니다.
- GitHub는 내용이 바뀌어도 먼저 알려 주지 않습니다. 각 옵시디언의 Obsidian Git 플러그인이 타이머에 맞춰 직접 확인하러 갑니다.

### 🔁 흐름

![받아오기·올리기 흐름도](.github/images/sync-flow.svg)

### 🎬 시나리오 (눌러서 펼쳐 보세요)

<details>
<summary><b>시나리오 1 · 폰 Claude로 정리할 때 (5단계)</b></summary>

![1단계](.github/images/scenario-claude-1.svg)

![2단계](.github/images/scenario-claude-2.svg)

![3단계](.github/images/scenario-claude-3.svg)

![4단계](.github/images/scenario-claude-4.svg)

![5단계](.github/images/scenario-claude-5.svg)

</details>

<details>
<summary><b>시나리오 2 · 폰 옵시디언에서 직접 고칠 때 (5단계)</b></summary>

![1단계](.github/images/scenario-phone-edit-1.svg)

![2단계](.github/images/scenario-phone-edit-2.svg)

![3단계](.github/images/scenario-phone-edit-3.svg)

![4단계](.github/images/scenario-phone-edit-4.svg)

![5단계](.github/images/scenario-phone-edit-5.svg)

</details>

## 🗂️ 폴더 구조

```
.
├── CLAUDE.md            # AI 비서 규칙 (노트 형식, 정리 방법, 동기화 규칙)
├── AGENTS.md · GEMINI.md  # Codex · Gemini CLI용 안내 (CLAUDE.md를 따르라고 안내)
├── People/              # 사람 노트 + 그룹 허브 노트
│   ├── 한도윤.md
│   └── 한도윤/추억/2026-08-15 속초 여행.md   # 긴 에피소드는 따로 분리
├── Daily/               # 날짜 노트
├── Memo/                # 주제별 메모
├── 원본/                # 정리 전 원본 메모 (지우지 않음)
├── Templates/사람.md    # 사람 노트 템플릿
├── 챙길 사람.md         # 생일 · 안부 · 오래 연락 못 한 사람 대시보드 (Dataview)
├── Private/             # 민감정보 전용 (Git 제외, 직접 만들어 사용)
└── .obsidian/           # Obsidian Git 설정, 그래프 색상, 폰 당겨 내리기 설정 포함
```

`People/` 안의 노트는 모두 **가명으로 만든 샘플**입니다. 구조를 확인한 뒤 지우고 쓰면 됩니다.

## 🛠️ 초기 구성 방법

**준비물:** GitHub 계정 · 맥 (처음 한 번만) · 아이폰 · Obsidian (맥·아이폰) · Claude 앱 (Claude Code를 쓸 수 있는 요금제)

| 단계 | 어디서 | 할 일 |
|:-:|---|---|
| 1 | GitHub | 이 템플릿으로 **내 비공개 저장소** 만들기 |
| 2 | 맥 | 저장소를 받아 옵시디언으로 열고 **Git 플러그인** 켜기 |
| 3 | GitHub | 폰 옵시디언용 **토큰** 만들기 |
| 4 | 아이폰 | 폰 옵시디언에 저장소 받기 |
| 5 | Claude 앱 | 저장소 연결하고 **테스트** |

<details>
<summary><b>1단계 · 내 비공개 저장소 만들기</b></summary>

1. 이 저장소 오른쪽 위 **Use this template → Create a new repository**
2. 이름을 정하고 **Private** 선택

> 사람들 이야기가 들어가므로 **절대 Public으로 만들지 않습니다.**

</details>

<details>
<summary><b>2단계 · 맥 옵시디언 연결</b></summary>

1. 터미널에서 받기 (`내아이디/내저장소`는 바꿔서)
   ```bash
   git clone https://github.com/내아이디/내저장소.git ~/memory-vault
   ```
2. 옵시디언 → **폴더를 보관함으로 열기** → `~/memory-vault`
3. 설정 → 커뮤니티 플러그인 → 제한 모드 끄기 → **Git** (Vinzent03) 설치 · 활성화
   - 대시보드를 쓰려면 **Dataview**도 설치 · 활성화 (JavaScript 쿼리 설정은 이미 켜져 있음)
4. `CLAUDE.md`의 "나는 누구인가"와 `People/나.md`를 내 정보로 바꾸고, 샘플 노트 삭제

> 동기화 설정(5분마다 받기 · 고친 뒤 2분 올리기)은 이미 들어 있습니다.
> Git 오류가 나면 설정 → Git → Advanced → Custom Git binary path에 `/opt/homebrew/bin/git`을 넣습니다.

</details>

<details>
<summary><b>3단계 · 폰용 GitHub 토큰 만들기</b></summary>

1. GitHub → Settings → Developer settings → **Fine-grained tokens → Generate new token**
2. Repository access → **Only select repositories** → 내 저장소 하나만
3. Repository permissions → **Contents: Read and write**

> 토큰은 다음 단계에서 한 번만 입력합니다. 메신저나 메모에 남기지 않습니다.

</details>

<details>
<summary><b>4단계 · 폰 옵시디언 연결</b></summary>

1. 옵시디언 → 새 보관함 만들기 (**iCloud 저장 끄기**)
2. 설정 → 커뮤니티 플러그인 → 제한 모드 끄기 → **Git** 설치 · 활성화
3. 화면을 아래로 당겨 명령 팔레트 → **Git: Clone an existing remote repo** → 저장소 주소, 아이디, 토큰 입력
4. 받기가 끝나면 앱을 완전히 껐다가 다시 켜기

> 로그인이 풀리면 설정 → Git → **Identity**에서 아이디와 토큰을 다시 넣습니다.
> 이후로는 노트 화면을 **아래로 당기면** 바로 동기화됩니다.

</details>

<details>
<summary><b>5단계 · Claude 앱 연결하고 테스트</b></summary>

1. claude.ai 설정에서 **GitHub 연결** → 내 저장소만 허용
2. Claude 앱 → **Code** → 새 세션 → 내 저장소 (`main`) 선택
3. `금일 정보 업데이트: 도윤이 요즘 테니스 배움` 보내기
4. 폰 옵시디언에서 당겨 내렸을 때 노트가 바뀌어 있으면 완료

> Claude가 브랜치·PR 없이 `main`에 바로 올리는 건 `CLAUDE.md`의 동기화 규칙 덕분입니다.

</details>

## 📱 사용 방법

| 이럴 때 | 어디서 | 이렇게 |
|---|---|---|
| 대화 내용을 남기고 싶을 때 | 폰 Claude 앱 | 한 줄로 보내면 **Claude가 정리하고 바로 올림** |
| 노트를 직접 고칠 때 | 폰 옵시디언 | 고친 뒤 **화면을 아래로 당기기** |
| 새 내용을 보고 싶을 때 | 폰 옵시디언 | **화면을 아래로 당기기** (앱을 열 때도 자동) |
| 맥에서 작업할 때 | 맥 옵시디언 | 그냥 편집 (받기·올리기 자동) |

<details>
<summary><b>폰 Claude로 정리하기 (맥북 없이)</b></summary>

1. Claude 앱 → **Code** → 새 세션 (기존 세션을 이어 써도 됩니다)
2. 평소처럼 보내기. 예: `금일 정보 업데이트: 지민이 11월부터 허리 물리치료 다님`
3. Claude가 사람별 노트에 날짜와 함께 넣고 GitHub에 올립니다
4. 폰 옵시디언에서 화면을 당겨 내리면 바로 보입니다

> 이런 것도 물어볼 수 있습니다: "도윤이 내일 만나, 브리핑해 줘", "서아 선물 뭐 주면 좋을까?", "이번 달 생일인 사람?"
> 비밀번호 같은 민감정보는 보내지 않습니다.

</details>

<details>
<summary><b>폰 옵시디언에서 직접 고치기</b></summary>

1. 노트를 고칩니다
2. 화면을 **아래로 당겨 내립니다** → 저장(commit) · 받기(pull) · 올리기(push)가 한 번에
3. `Pushed N files to remote` 알림이 뜨면 완료

> 안 당겨도 마지막으로 고친 뒤 2분이 지나면 자동으로 올라갑니다. 단, 아이폰은 화면에 없는 앱을 멈추기 때문에 **옵시디언이 화면에 떠 있을 때만** 동작하고, 다른 앱으로 넘어가면 다음에 열 때 올라갑니다.
> 새 내용은 앱을 열 때와 켜 둔 동안 5분마다 자동으로 받아옵니다.

</details>

<details>
<summary><b>맥에서</b></summary>

1. 옵시디언에서 그냥 편집합니다 (받기 5분마다 · 올리기 고친 뒤 2분, 자동)
2. 바로 동기화하려면 명령 팔레트 → **Git: Commit-and-sync**
3. Claude Code로 정리할 때는 vault 폴더에서 `claude`를 실행합니다

</details>

## 🤖 Claude Code 말고 GPT, Gemini로도 될까?

이 vault는 **마크다운 파일 + GitHub 저장소**일 뿐이라, GitHub 저장소를 직접 고칠 수 있는 AI 코딩 에이전트라면 같은 방식으로 쓸 수 있습니다. 다만 일반 채팅 앱(ChatGPT·Gemini 대화창)만으로는 저장소에 바로 쓰기 어렵고, 각 회사의 **코딩 에이전트**를 써야 합니다.

| | Claude Code | OpenAI Codex | Google Gemini |
|---|---|---|---|
| 폰에서 쓰기 | Claude 앱 Code 탭 | ChatGPT 앱의 Codex | Jules (웹) |
| 맥에서 쓰기 | Claude Code (터미널) | Codex CLI | Gemini CLI |
| 규칙 파일 | `CLAUDE.md` | `AGENTS.md` | `GEMINI.md` (Jules는 `AGENTS.md`) |
| 반영 방식 | `main`에 바로 push 가능 | 보통 **PR**로 올림 → GitHub 앱에서 합치기 | 보통 **PR·브랜치**로 올림 → 합치기 |

- 이 저장소에는 `AGENTS.md`, `GEMINI.md`도 들어 있어서, 어떤 에이전트든 `CLAUDE.md`의 같은 규칙을 따르게 했습니다.
- 차이는 **반영 단계**입니다. Codex·Jules는 보통 PR을 만들기 때문에, 폰 GitHub 앱에서 **Merge**를 한 번 더 눌러야 옵시디언에 들어옵니다.
- 각 서비스의 기능과 요금제는 자주 바뀌니 쓰기 전에 공식 문서를 확인하세요. 이 저장소는 Claude Code로만 테스트했습니다.

## ⚠️ 주의
- **내 저장소는 반드시 Private으로 만듭니다.** 주변 사람들의 개인정보가 들어갑니다.
- 비밀번호 같은 민감정보는 `Private/` 폴더에만 둡니다. 이 폴더는 `.gitignore`에 들어 있어 GitHub에 올라가지 않고, 그 기기에만 남습니다.
- 같은 노트를 폰과 맥에서 동시에 고치면 충돌이 날 수 있습니다. 고친 뒤 당겨 내려서 바로 올리는 습관을 들이면 줄어듭니다.
- GitHub 토큰은 이 저장소 전용으로 만들고, 유출되면 바로 재발급합니다.
