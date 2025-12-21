# 🎧 AI + 센서 융합 기반 소음 패턴 분석형 집중 공간 어시스턴트
> 사용 부품(확정): Raspberry Pi + Sound Sensor(Yurobot v1.5) + DHT11 + (부저/LED) + Node-RED + MariaDB

---

## 1. 프로젝트 개요
본 프로젝트는 **마이크(소음) 센서 + DHT11(온/습도)** 데이터를 라즈베리파이에서 수집하고,
실시간으로 **집중 환경 상태(조용/보통/시끄러움)** 및 **환경 상태(쾌적/주의/불쾌)** 를 판단하여
**부저/LED 알림 + Node-RED 대시보드 시각화 + (선택) DB 로그 저장**까지 수행하는 “집중 공간 어시스턴트” 시스템을 구현한다.

---

## 2. 핵심 컨셉(왜 DHT11이 필요한가?)
- **소음(Noise)**: 집중을 방해하는 1차 요인 → 일정 수준 이상이면 즉시 알림
- **습도(Humidity)**: 집중/쾌적도에 영향을 주는 환경 요인 → 너무 건조/습하면 불쾌·피로 유발 가능  
- 결론: “집중 공간”은 소음만이 아니라 **환경(습도/온도)까지 같이 관리**하면 설득력 있는 시스템이 됨

---

## 3. 목표 및 요구사항
### 3.1 필수 목표
- Sound Sensor로 소음 이벤트를 감지하고(임계값 기반), 상태를 분류한다.
- DHT11으로 온도/습도를 주기적으로 읽고 상태를 분류한다.
- 특정 조건(소음 과다 등)에서 **부저 경고** 및 LED 피드백을 제공한다.
- Node-RED Dashboard에서 실시간 상태를 확인할 수 있다.

### 3.2 권장 목표(가점/완성도)
- 이벤트/상태 변화를 로그로 저장(MariaDB)하고 “최근 기록/집계”를 보여준다.
- “패턴 분석”을 위해 시간대별로 소음 빈도/지속시간을 누적한다.

---

## 4. 시스템 구성(아키텍처)
### 4.1 구성 요소
- Raspberry Pi: 센서 데이터 수집, 상태 판단, 알림 트리거, Node-RED로 전송
- Sound Sensor(Yurobot v1.5): 소음 감지(디지털 D0 기반 구현 권장)
- DHT11: 온도/습도 측정(GPIO)
- 부저/LED: 알림 및 상태 표시
- Node-RED: 대시보드(게이지/텍스트/차트), DB INSERT(선택)

### 4.2 데이터 흐름(예시)
1) Pi가 Sound Sensor/DHT11 주기적으로 읽음  
2) 로직에서 **NoiseState + ComfortState** 계산  
3) 상태/이벤트를 Node-RED로 POST(`/sound_event`, `/env_event`)  
4) Node-RED가 Dashboard 업데이트 + (선택) MariaDB 로그 저장  
5) 소음 과다 시 Pi 또는 Node-RED에서 부저/LED 트리거

---

## 5. 센서/알림 설계

### 5.1 Sound Sensor — “데시벨(dB)” 관련 주의사항(중요)
- 일반적인 Sound Sensor 모듈(D0/A0)은 **정확한 dB를 직접 제공하지 않음**  
- 따라서 본 프로젝트에서는:
  - 기본: **임계값(Threshold) 기반의 “상대적 소음 레벨”**로 처리  
  - 확장: “조용한 상태를 기준으로 보정한 가상 dB(추정값)” 방식으로 표현 가능(옵션)

> 발표에서는 “정확한 dB 측정”보다 **‘환경에 맞춘 임계값 캘리브레이션’**을 강조하는 게 더 안전함.

### 5.2 DHT11 상태 분류(예시 기준)
- 습도(H) 기준(예시):
  - 쾌적: 40~60%
  - 주의: 30~40% 또는 60~70%
  - 불쾌: <30% 또는 >70%
- 온도(T) 기준(예시):
  - 쾌적: 20~26℃
  - 주의/불쾌: 범위 밖(환경에 맞게 조정)

### 5.3 부저 알림 정책(예시)
- “소음 과다” 조건:
  - 일정 시간 동안(예: 3초) 임계값을 넘는 이벤트가 N회 이상 발생하거나
  - “연속 소음 상태”가 M초 이상 유지될 때
- 부저 패턴:
  - 경고: 짧게 0.2초 x 3회
  - 심각: 길게 1초

---

## 6. 상태 판단 로직(권장 알고리즘)
### 6.1 NoiseState(소음 상태)
- 입력: D0 이벤트(또는 A0가 가능하면 샘플 값)
- 처리:
  - 디바운스: 연속 이벤트 방지(예: 300~800ms)
  - 윈도우 집계: 최근 10초 동안 이벤트 횟수 count
- 분류(예시):
  - QUIET: 10초 동안 이벤트 < 2
  - NORMAL: 2~6
  - LOUD: >= 7

### 6.2 ComfortState(쾌적 상태)
- 입력: DHT11의 T/H
- 분류(예시):
  - COMFORT / CAUTION / UNCOMFORT

### 6.3 Assistant 최종 출력(예시)
- 집중 가능: QUIET + COMFORT
- 주의: NORMAL + (CAUTION 이상)
- 경고: LOUD 또는 UNCOMFORT

---

## 7. Node-RED 설계(권장)
### 7.1 HTTP 엔드포인트
- `/sound_event` : 소음 상태/이벤트 수신
- `/env_event` : 온/습도 상태 수신

### 7.2 Dashboard 구성(예시)
- 소음 상태(텍스트/LED)
- 이벤트 카운트(차트)
- 습도/온도 게이지
- “집중 추천 상태” 표시(최종 판단)

### 7.3 DB 저장(선택)
- Node-RED에서 MariaDB로 INSERT 수행
- 장점: 첫 프로젝트와 동일한 “Node-RED → DB” 구조 재사용 가능

---

## 8. DB 로그 설계(권장)
### 8.1 테이블 예시: `focus_log`
| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK AUTO_INCREMENT | 로그 ID |
| created_at | DATETIME DEFAULT CURRENT_TIMESTAMP | 저장 시각 |
| noise_state | VARCHAR(16) | QUIET/NORMAL/LOUD |
| noise_count | INT | 최근 윈도우 이벤트 수 |
| temp_c | FLOAT | 온도 |
| humidity | FLOAT | 습도 |
| comfort_state | VARCHAR(16) | COMFORT/CAUTION/UNCOMFORT |
| assistant_state | VARCHAR(16) | OK/CAUTION/WARN |
| device_id | VARCHAR(64) | pi-4b-01 |
| extra_json | TEXT | 확장 필드 |

---

## 9. 구현 계획(단계별)
### 1단계: 센서 동작 확인
- DHT11 값 정상 수신(T/H)
- Sound Sensor D0 입력 변화 확인 + 임계값 조정

### 2단계: 소음 이벤트 로직 구현
- 디바운스 + 10초 윈도우 카운트
- QUIET/NORMAL/LOUD 상태 분류

### 3단계: 환경(온/습도) 로직 구현
- comfort_state 분류(쾌적/주의/불쾌)

### 4단계: 어시스턴트 통합 출력 + 알림
- assistant_state 계산
- LOUD 또는 UNCOMFORT 시 부저 울림/LED 표시

### 5단계: Node-RED 대시보드 + (선택) DB 로그
- HTTP POST 연동
- Dashboard 표시
- MariaDB INSERT 및 로그 조회/집계

---

## 10. 테스트/시연 시나리오(발표용)
1) 조용한 환경에서 QUIET + 정상 습도 확인(대시보드 상태 OK)
2) 박수/큰소리로 이벤트 발생 → LOUD 상태 전환 + 부저 경고
3) 습도 변화(가습기/마른 환경) 시 comfort_state 변화 확인(주의/불쾌)
4) DB 로그가 누적되며 상태 변화가 기록되는지 확인(선택)

---

## 11. 기대 효과 및 확장
- “소음 + 습도” 기반의 집중환경 관리 시스템(설득력 있는 융합 프로젝트)
- 확장 아이디어:
  - 시간대별 집중 점수 통계(그래프)
  - 사용자 맞춤 임계값 자동 캘리브레이션
  - 간단 패턴(박수 2번 = 타이머 시작 등)

---
