# /schedule - 정기적 자동 실행 가이드

/schedule 명령어를 사용하여 지정된 시간에 자동으로 작업을 실행할 수 있습니다. 클라우드 기반 원격 에이전트가 실행되므로 세션을 닫아도 계속 동작합니다.

## 기본 사용법

```bash
/schedule [time] [skill-name]
```

### 지원하는 시간 형식
- `09:00` - 매일 오전 9시
- `18:00` - 매일 오후 6시
- `09:00 MON-FRI` - 평일만 오전 9시
- `09:00 0,7` - 일요일과 토요일 오전 9시

## 실행 예제

### 매일 오전 9시 작업 요약

```bash
/schedule 09:00 daily-log-summary
```

**동작:**
- 매일 오전 9시(Asia/Seoul 기준)에 자동 실행
- 작업 로그를 분석하여 일일 요약 생성
- 클라우드 원격 에이전트에서 실행

**설정 완료 확인:**

첫 실행 시 설정 대화가 나타나며, 이후 자동으로 스케줄됩니다.

```
✅ Routine created successfully!

Configuration:
- Name: daily-log-summary
- Schedule: Daily at 09:00 Asia/Seoul (00:00 UTC)
- Status: Enabled
- Next run: 2026-05-26 at 09:00 Asia/Seoul
```

**스크린샷 위치:**
[schedule-1.png 캡쳐 이미지 삽입 위치: ../image/schedule-1.png]

### 루틴 관리 페이지

설정된 루틴의 상세 정보와 실행 이력을 확인할 수 있습니다.

**스크린샷 위치:**
[schedule-2.png 캡쳐 이미지 삽입 위치: ../image/schedule-2.png]

## 활용 방법

### 매일 아침 리포트 생성
매일 정해진 시간에 전날의 작업을 요약하여 보고서를 생성합니다.

```bash
/schedule 09:00 daily-log-summary     # 매일 아침 9시
/schedule 18:00 daily-report-export   # 매일 오후 6시
```

### 평일 자동화 작업
평일에만 특정 작업을 실행합니다.

```bash
/schedule 09:00 MON-FRI prepare-weekly-tasks
```

### 야간 배치 작업
서버 부하가 적은 야간에 시간이 오래 걸리는 작업을 실행합니다.

```bash
/schedule 02:00 process-large-dataset
/schedule 03:00 backup-database
```

### 주간 리뷰
매주 특정 요일에 정기 검토 작업을 실행합니다.

```bash
/schedule 10:00 MON analyze-week-metrics    # 매주 월요일
/schedule 17:00 FRI generate-week-summary   # 매주 금요일
```

## 주의사항

### 시간대 설정
명령어에 입력한 시간은 **Asia/Seoul 기준**으로 해석됩니다. 다른 시간대에서 실행해도 Seoul 시간으로 변환되어 실행됩니다.

### 클라우드 실행
로컬 환경에 의존적인 작업은 실행이 실패할 수 있습니다. 클라우드 환경에서 접근 가능한 리소스만 사용해야 합니다.

### 루틴 관리
생성된 루틴은 Claude Code 인터페이스에서 관리할 수 있습니다. 불필요한 루틴은 비활성화하거나 삭제할 수 있습니다.

## 루틴 확인 및 수정

설정한 루틴의 상태를 확인하려면 제공된 관리 URL을 방문하세요:
- 루틴 활성화/비활성화
- 실행 이력 조회
- 설정 수정

## 다음 단계

- [/batch 가이드로 이동 - 병렬 파일 처리](04_batch-guide.md)
- [응용 방법 및 고급 활용](05_advanced-usage.md)
