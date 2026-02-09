# 업무일지 공통 참조

## 현재 날짜 정보

- 오늘: !`date "+%Y-%m-%d %A"`
- YY.MM.DD: !`date "+%y.%m.%d"`
- 요일번호(1=월~7=일): !`date "+%u"`

## 파일 경로 규칙

개인 설정 파일(`references/config.md`)에서 `base_path`를 읽어 사용합니다.
설정 파일이 없으면 아래 순서로 자동 탐색합니다:

```bash
# config.md에서 경로 읽기, 없으면 자동 탐색
config_file="$(dirname "$0")/../references/config.md"
if [ -f "$HOME/.claude/skills/dl/references/config.md" ]; then
  base=$(grep 'base_path:' "$HOME/.claude/skills/dl/references/config.md" | sed 's/.*base_path: *//')
else
  for candidate in "/Users/ms/Documents/obsidian_personal" "/Users/ms/obsidian_personal" "$HOME/Documents/obsidian"; do
    if [ -d "$candidate" ]; then base="$candidate"; break; fi
  done
fi
```

경로 패턴:
```
{base_path}/개인용/00. 🏢 회사/{YYYY}/00_업무일지/{MM}월.md
```

## 파일 구조

```markdown
# Memo
## 링크
(고정 링크들)

## ✅ TODO
(월간 TODO 항목들)

---

# {N}주차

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

**핵심 규칙:**
- 최신 항목이 위에 위치 (역순)
- `---` 구분선 아래부터 주차/날짜 항목 시작
- 각 날짜 아래에 회사 정책 템플릿 4개 섹션 필수
- 항목은 `+ ` 형태 사용
- 하위 항목은 4칸 들여쓰기

## 주차 계산

```bash
year=$(date "+%Y")
month=$(date "+%m")
today=$(date "+%d" | sed 's/^0//')

first_dow=$(date -j -f "%Y-%m-%d" "${year}-${month}-01" "+%u")

if [ "$first_dow" -eq 1 ]; then
  first_monday=1
else
  first_monday=$((1 + (8 - first_dow)))
fi

if [ "$today" -lt "$first_monday" ]; then
  week_num=1
else
  week_num=$(( (today - first_monday) / 7 + 1 ))
fi

echo "${week_num}주차"
```

## 섹션 업데이트 절차

오늘 날짜 항목의 특정 섹션에 내용을 추가할 때:

1. **파일 경로 결정**: config.md의 base_path 또는 자동 탐색
2. **파일 읽기**: 전체 내용 읽기
3. **오늘 날짜 항목 찾기**: `## YY.MM.DD` (예: `## 26.02.09`) 패턴 검색
   - 없으면: "오늘 업무일지가 아직 없습니다. `/dl`로 먼저 생성해주세요" 안내
4. **대상 섹션 찾기**: 오늘 날짜 항목 내에서 `### 섹션명` 헤더 찾기
5. **기존 내용 확인**: 해당 섹션의 `+` 항목들 확인
6. **내용 추가**: 섹션의 마지막 `+` 항목 아래에 새 `+ 내용` 추가
   - 섹션에 빈 `+` 만 있으면 → 그 줄을 `+ 내용`으로 교체
   - 이미 항목이 있으면 → 마지막 항목 아래에 새 줄 추가
7. **결과 안내**: 간단히 어떤 섹션에 무엇을 추가했는지 알림
