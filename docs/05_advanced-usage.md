# 응용 방법 및 고급 활용

세 가지 자동화 명령어를 조합하고 응용하여 더 복잡한 워크플로우를 구축할 수 있습니다.

## 명령어 조합 사용법

### 1. /loop + /schedule 조합
실시간 모니터링 + 정기 리포트

```
상황: 일일 변화를 추적하되, 매일 아침 요약 리포트도 필요
→ /loop 30s monitor-data        (업무 중 실시간 감시)
→ /schedule 09:00 daily-summary (매일 아침 요약)
```

### 2. /batch + /schedule 조합
대량 처리 자동화

```
상황: 매일 밤 수백 개의 로그 파일을 분석
→ /schedule 02:00 batch-log-analyzer  (밤 2시에 배치 작업 실행)
  (내부적으로 /batch 4 사용)
```

### 3. 세 명령어 전체 워크플로우
완전 자동화 파이프라인

```
1. 개발 중: /loop 1m check-build-status    (1분마다 빌드 상태 확인)
2. 야간 작업: /schedule 03:00 run-tests    (밤 3시 자동 테스트)
3. 데이터 처리: /batch 2 process-results  (테스트 결과 병렬 처리)
4. 리포트: /schedule 09:00 generate-report (아침 리포트 생성)
```

## 실제 활용 시나리오

### 시나리오 1: 전자상거래 플랫폼

**배경:** 실시간 판매량을 추적하고 정기 리포트를 생성해야 함

```bash
# 업무 시간: 판매량 실시간 모니터링
/loop 1m analyze-csv-sales

# 매일 오전 9시: 어제 판매 요약 생성
/schedule 09:00 daily-sales-summary

# 매일 밤 2시: 전체 판매 데이터 분석 및 처리
/schedule 02:00 batch-analyze-sales
```

**기대 효과:**
- 영업 팀: 실시간 판매 현황 파악
- 경영진: 매일 아침 어제 판매 요약 자동 수신
- 분석팀: 야간 배치로 대량 데이터 자동 분석

### 시나리오 2: 소프트웨어 개발 팀

**배경:** CI/CD 자동화, 코드 리뷰, 테스트 리포트 생성

```bash
# 개발 중: 빌드 상태 주기적 확인
/loop 5m check-ci-status

# 평일 오전 10시: 밤 사이 변경사항 코드 리뷰
/schedule 10:00 MON-FRI review-overnight-changes

# 매주 금요일 오후 5시: 주간 테스트 결과 리포트
/schedule 17:00 FRI batch-weekly-test-report
```

**기대 효과:**
- 개발자: 빌드 상태 즉시 파악
- 리더: 매일 아침 자동 코드 리뷰 결과
- 매니저: 주간 테스트 리포트 자동 생성

### 시나리오 3: 데이터 분석 팀

**배경:** 여러 소스에서 데이터를 수집하고 분석

```bash
# 업무 중: 실시간 데이터 수집 확인
/loop 10m monitor-data-sources

# 매일 오전 8시: 어제 수집된 데이터 검증
/schedule 08:00 validate-daily-data

# 매일 오전 9시: 수집된 파일 병렬 처리 및 분석
/schedule 09:00 batch-process-data
  (내부: /batch 4 process-files)

# 매일 오후 4시: 일일 분석 리포트 생성
/schedule 16:00 generate-analysis-report
```

**기대 효과:**
- 실시간 데이터 수집 상태 확인
- 자동 데이터 검증으로 오류 조기 발견
- 병렬 처리로 대량 데이터 빠른 분석
- 정기 리포트로 의사결정 시간 단축

## 고급 패턴

### 패턴 1: 에스컬레이션 (Escalation)

문제 발생 시 단계별 대응

```bash
# 기본: 1분마다 확인
/loop 1m basic-health-check

# 문제 발견 시:
# 1) 즉시 상세 분석
/loop 10s detailed-analysis

# 2) 매시간 리포트 생성
/schedule 00:00 hourly-incident-report

# 3) 수집된 로그 병렬 분석
/schedule 02:00 batch-analyze-logs
```

### 패턴 2: 점진적 처리 (Progressive Processing)

대량 데이터를 안정성 있게 처리

```bash
# 단계 1: 작은 배치로 테스트 (1개씩)
/batch 1 test-batch-process

# 단계 2: 안정성 확인 후 2개씩 처리
/batch 2 production-batch-process

# 단계 3: 완전 병렬 처리로 속도 향상
/batch 4 full-parallel-process
```

### 패턴 3: 피크 시간 회피 (Peak Avoidance)

리소스 효율적 사용

```bash
# 근무 시간: 가볍고 빠른 작업만 /loop
/loop 5m lightweight-tasks

# 점심 시간(한국 12-13시): 중간 크기 배치
/schedule 12:30 KST medium-batch
  (UTC 03:30)

# 밤 시간(한국 22-24시): 무거운 배치
/schedule 22:00 KST heavy-batch
  (UTC 13:00)
```

## 모범 사례

### 1. 적절한 명령어 선택
- **실시간성이 중요**: /loop
- **정기성이 중요**: /schedule
- **대량 처리 필요**: /batch

### 2. 병렬도 결정
```bash
/batch 1  # 매우 무거운 작업
/batch 2  # 일반적인 작업 (권장)
/batch 4  # 가벼운 작업 많음
```

### 3. 스케줄 계획
- 업무 시간: 실시간 모니터링 (/loop)
- 조용한 시간: 배치 처리 (/schedule + /batch)
- 부하 분산: 여러 시간대에 나누어 실행

### 4. 로깅 및 모니터링
각 작업의 결과를 기록하여 나중에 검토할 수 있도록 설정

### 5. 실패 처리
```bash
# 자동 재시도 설정
/schedule 09:00 main-task
/schedule 09:30 retry-task  # 실패 시 30분 후 재시도
```

## 트러블슈팅

### 문제: /loop가 자동으로 중단됨
**원인:** 세션이 종료되거나 시스템이 절전 모드로 진입
**해결:** 중요한 작업은 /schedule 사용

### 문제: /schedule이 예정 시간에 실행되지 않음
**원인:** 시간대 설정 오류
**해결:** 명령어에 명시적으로 시간대 지정

### 문제: /batch 처리가 너무 느림
**원인:** 병렬도가 낮거나 파일이 너무 큼
**해결:** 병렬도 증가 또는 파일 크기 확인

### 문제: /batch 처리 중 일부 파일 오류
**원인:** 특정 파일 형식 호환 불가
**해결:** 오류 파일을 별도로 처리하거나 전처리

## 다음 단계

- 자신의 작업 환경에 맞춰 스크립트 작성
- 작은 규모로 시작하여 점진적으로 확대
- 정기적으로 실행 결과 검토 및 최적화
