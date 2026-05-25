# CLAUDE.md

이 파일은 Claude Code에서 작업할 때 필요한 프로젝트 정보를 제공합니다.

---

## 📚 프로젝트 개요

**목적:** Claude Code의 `/loop`, `/schedule`, `/batch` 명령어 사용 예제 및 블로그 포스트 작성

**규모:** 3개의 스킬 + 예제 데이터 + 블로그 가이드

---

## 🎯 3개 핵심 스킬

### 1. analyze-csv-sales

**위치:** `.claude/skills/analyze-csv-sales/SKILL.md`

**사용 명령어:**
```bash
/loop 30s analyze-csv-sales
```

**기능:**
- `examples/sales_data_2024_Q1.csv` 파일을 분석합니다
- 전체 판매액, 상품별 판매, 지역별 판매를 계산하고 표시합니다
- 30초마다 반복 실행됩니다

**용도:**
- /loop 명령어의 기본 예제
- 실시간 데이터 모니터링 시연

---

### 2. daily-log-summary

**위치:** `.claude/skills/daily-log-summary/SKILL.md`

**사용 명령어:**
```bash
/schedule 09:00 daily-log-summary
```

**기능:**
- `examples/task_log.txt` 파일을 분석합니다
- 작업 목록을 정리하고 통계를 제공합니다
- 매일 지정된 시간(예: 09:00)에 자동으로 실행됩니다

**용도:**
- /schedule 명령어의 기본 예제
- 정기적인 자동화 시연

---

### 3. batch-file-processor

**위치:** `.claude/skills/batch-file-processor/SKILL.md`

**사용 명령어:**
```bash
/batch 2 batch-file-processor
```

**기능:**
- `examples` 폴더의 모든 파일을 스캔합니다
- 각 파일의 메타데이터(크기, 수정일)를 읽습니다
- 지정된 수만큼 병렬로 처리합니다 (2 = 2개씩)
- 처리 결과와 통계를 표시합니다

**용도:**
- /batch 명령어의 기본 예제
- 병렬 처리 능력 시연

---

## 📂 폴더 구조

```
claude_code_sllm_skill_package/
├── .claude/
│   └── skills/
│       ├── analyze-csv-sales/
│       │   └── SKILL.md
│       ├── daily-log-summary/
│       │   └── SKILL.md
│       └── batch-file-processor/
│           └── SKILL.md
├── examples/
│   ├── sales_data_2024_Q1.csv
│   └── task_log.txt
├── docs/
│   └── 00_quick-start.md
├── CLAUDE.md (이 파일)
└── [기타 프로젝트 파일들]
```

---

## 📝 블로그 작성 가이드

### 메인 가이드 문서
- **`docs/00_quick-start.md`** - 3개 명령어의 빠른 시작 가이드 및 캡쳐 방법

### 블로그 포스트 작성 순서

#### 1단계: /loop 포스트
```bash
/loop 30s analyze-csv-sales
```
- 명령어 설명: "30초마다 판매 데이터를 실시간으로 분석합니다"
- 명령어 코드블록
- 실행 결과 스크린샷
- 응용 예시 (다른 시간 간격: 1m, 5m 등)

#### 2단계: /schedule 포스트
```bash
/schedule 09:00 daily-log-summary
```
- 명령어 설명: "매일 오전 9시에 자동으로 작업을 요약합니다"
- 설정 대화 설명 (기본값으로 진행)
- 명령어 코드블록
- 실행 결과 스크린샷
- 응용 예시 (다른 시간: 18:00, 월요일만 등)

#### 3단계: /batch 포스트
```bash
/batch 2 batch-file-processor
```
- 명령어 설명: "여러 파일을 병렬로 빠르게 처리합니다"
- 병렬 옵션 설명 (/batch 1, 2, 4)
- 명령어 코드블록
- 실행 결과 스크린샷
- 병렬 처리 성능 비교 (optional)

---

## ⚠️ 스킬 실행 시 주의사항

### /schedule 설정 대화

처음 실행하면 설정을 묻습니다:
```
1. 로그 플러시는 어디인가요?
2. 요약을 어떻게 처리할까요?
3. 어떤 GitHub 저장소를 연결해야 하나요?
4. 에이전트가 사용할 모델
5. 시간 확인
```

**이것은 정상입니다!** Claude Code의 정상 동작입니다.
- 기본값으로 진행하면 됩니다
- 설정이 완료되면 "예약 완료" 메시지가 나타납니다
- 그 뒤부터 자동으로 실행됩니다

### /loop 시간 간격

`/loop 30s` 입력 시:
- 정확히 30초 간격이 아닐 수 있습니다
- Claude Code가 자동으로 조정하여 1분 등으로 변경될 수 있습니다
- **이것도 정상입니다!** 정상 동작이므로 그대로 캡쳐하면 됩니다

### /batch 병렬 처리

`/batch 2` 입력 시:
- 2개 파일을 동시에 처리합니다
- 안정성과 속도의 균형이 좋습니다
- 파일이 많을 때는 `/batch 4` 등으로 조정 가능합니다

---

## 📊 예제 데이터 상세

### sales_data_2024_Q1.csv
```csv
date,product,sales,region
2024-01-05,노트북,150000,서울
2024-01-06,마우스,25000,부산
...
```
- 12개 행의 판매 데이터
- 4개 상품: 노트북, 마우스, 키보드, 모니터
- 4개 지역: 서울, 부산, 대구, 인천 등
- analyze-csv-sales에서 사용

### task_log.txt
```
[2024-01-15 09:00] 프로젝트 킥오프 미팅 완료
[2024-01-15 14:30] 개발 환경 설정
...
```
- 8개의 작업 로그 항목
- 날짜와 시간, 작업 내용 포함
- daily-log-summary에서 사용

---

## 🚀 테스트 순서 (약 10분)

```
1. /loop 30s analyze-csv-sales
   → 2-3회 반복 확인 후 Ctrl+C 중단
   → 결과 스크린샷

2. /schedule 09:00 daily-log-summary
   → 설정 완료 확인
   → 설정 화면 스크린샷 (optional)

3. /batch 2 batch-file-processor
   → 처리 완료 확인
   → 결과 스크린샷

4. 각 스크린샷을 블로그 포스트에 삽입
```

---

## 📌 체크리스트

- [ ] 각 스킬 SKILL.md 파일 확인
- [ ] 예제 데이터 파일 확인 (2개 파일)
- [ ] 각 명령어 실행 및 결과 캡쳐
- [ ] 블로그 포스트 작성 (3개)
- [ ] 이미지 첨부 및 최종 검토

---

## 💡 팁

- 각 스킬의 결과는 일관된 형식으로 표시됩니다
- 이모지를 포함하면 블로그에서 시각적으로 돋보입니다
- 명령어와 결과를 함께 표시하면 독자가 쉽게 따라 할 수 있습니다
- 선택적으로 다양한 옵션(/batch 1, 4 등)으로 비교 실행도 가능합니다

---

**이제 준비가 완료되었습니다!** 🎯
