# dl - 업무일지(데일리로그) 스킬

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) 스킬로, Obsidian 업무일지를 CLI에서 바로 관리합니다.

## 설치

```bash
# 스킬 디렉토리에 클론
git clone {repo-url} ~/.claude/skills/dl

# 개인 설정 파일 생성
cp ~/.claude/skills/dl/references/config.example.md ~/.claude/skills/dl/references/config.md
```

`config.md`에서 Obsidian vault 경로를 본인 환경에 맞게 수정하세요:

```markdown
- base_path: /Users/{username}/Documents/obsidian_personal
```

## 사용법

| 커맨드 | 설명 |
|---|---|
| `/dl` | 오늘 업무일지 항목 생성 |
| `/dl done <내용>` | 일일 진행 업무에 추가 |
| `/dl issue <내용>` | 이슈 및 지원 필요 사항에 추가 |
| `/dl plan <내용>` | 주간 업무 계획에 추가 |
| `/dl retro <내용>` | 회고에 추가 |

쉼표로 구분하면 여러 항목을 한번에 추가할 수 있습니다:

```
/dl done API 리팩토링, 코드리뷰, 배포
```

자연어도 인식합니다:

```
"방금 코드리뷰 했어"       → 일일 진행 업무에 추가
"DB 커넥션 이슈 있어"      → 이슈 섹션에 추가
"이번주 배포 예정"          → 주간 계획에 추가
```

## 파일 구조

```
dl/
├── SKILL.md                      # 스킬 정의 (메인 로직)
├── README.md                     # 이 문서
└── references/
    ├── common.md                 # 공통 로직 (경로, 날짜, 주차 계산)
    ├── config.md                 # 개인 설정 (.gitignore 대상)
    └── config.example.md         # 설정 템플릿
```

## 업무일지 템플릿

각 날짜 항목은 아래 4개 섹션으로 구성됩니다:

```markdown
## YY.MM.DD
### 일일 진행 업무
+

### 이슈 및 지원 필요 사항
+

### 주간 업무 계획
+

### 회고
+
```

## 업데이트

`config.md`를 백업한 후 pull 받으세요:

```bash
cd ~/.claude/skills/dl
git pull
```

`config.md`는 `.gitignore`에 포함되어 있으므로 pull 시 덮어쓰이지 않습니다.
