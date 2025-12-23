# 개별프로젝트 최종발표 보고서  
## 📌AI 얼굴 인식 기반 저비용 스마트 출입 관리 시스템 (Raspberry Pi · Node-RED · MariaDB) 

### 📖1. 프로젝트 개요
본 프로젝트는 라즈베리파이에서 얼굴 인식을 통해 출입 가능 여부를 판정하고, 결과를 Node-RED로 전송하여 LED/부저 및 대시보드 UI로 시각화하며, 동시에 MariaDB에 출입 로그를 저장하는 시스템을 구현하였다.  
**출입판정 → 제어(LED/부저) → DB 로그 저장/확인**까지의 핵심 파이프라인 완성에 초점을 맞췄다.

---

### 🎯2. 목표
- 얼굴 인식 기반으로 **승인(granted) / 거절(denied)** 판정
- Node-RED로 판정 결과 전달(HTTP POST)
- 판정 결과에 따라 **LED/부저 제어** 및 **대시보드 출력**
- 판정 결과를 **MariaDB 출입 로그 테이블에 저장**
- HTTP 요청에 대해 Node-RED가 **즉시 200 OK 응답** 반환(연동 안정성)

---

### ⚙️3. 개발 환경
- HW: Raspberry Pi 4B
- OS: Raspberry Pi OS (64-bit) — Debian Bookworm 기반
- 언어/런타임: Python3, Node-RED
- DB: MariaDB 10.11.x
- 주요 라이브러리(Python):
  - `opencv-python` (카메라 프레임 처리)
  - `face_recognition` (얼굴 인식)
  - `requests` (Node-RED로 HTTP POST)

---

###  💻4.시스템 구성 및 데이터 흐름

#### 전체 흐름(요약)
1) **Python(face_auto.py)**: 카메라 입력 → 얼굴 탐지/안정화(HOG) → known_face와 비교/분석(CNN) → `granted/denied` 최종 판정  
2) 판정 결과를 JSON으로 Node-RED `/face_event`로 POST 전송  
3) **Node-RED**:  
   - LED/부저 제어(GPIO)  
   - Dashboard에 “출입 승인/불가” 표시  
   - MariaDB에 로그 INSERT  
   - HTTP Response로 `{status:"ok", result:"..."}` 반환  
4) **MariaDB(access_db.access_log)**: 출입 이벤트 누적 저장

---

### 🛠️5.DB 설계

#### 5.1 DB/테이블
- DB: `access_db`
- Table: `access_log`

#### 5.2 테이블 스키마(요약)
| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT, PK, AUTO_INCREMENT | 로그 ID |
| created_at | DATETIME, DEFAULT CURRENT_TIMESTAMP | DB 저장 시각 |
| result | VARCHAR(16) | `granted` / `denied` |
| event_time | DATETIME | 이벤트 시간(전송 time) |
| device_id | VARCHAR(64) | 장치 식별(예: `pi-4b-01`) |
| extra_json | TEXT | 확장 필드(옵션) |

---

### 🔍6. 구현 내용

#### 6.1 HOG + CNN 조합을 사용한 배경 & 장점(핵심 포인트)

- 본 프로젝트는 라즈베리파이(Pi 4B) 환경에서 **속도(실시간성)** 와 **정확도(출입 판정 안정성)** 를 동시에 확보하기 위해  
**HOG 후보 탐지 + CNN 기반 얼굴 인코딩/비교**를 조합하여 사용하였다.

#### ⚠️HOG + CNN 조합을 사용하게된 배경

- HOG를 단독으로 사용하면 판정 실패, CNN을 단독으로 사용하면 CNN 자체가 PI에서 실행하기엔 무거운 모델이라 CPU점유율이 100%로 치솟아 마비상태에 이르게 됨.

✅ **왜 HOG를 먼저 쓰나? (후보 탐지 단계)**
- **CPU에서 빠르게 동작**하여 Pi에서 “실시간 후보 탐지”에 유리
- 프레임을 축소(RESIZE_FACTOR)한 뒤 HOG로 얼굴 위치 후보를 찾으면 연산량이 크게 줄어듦
- 결과적으로 “얼굴이 들어오면 즉시 판정”이라는 출입통제 요구에 더 적합

✅ **왜 CNN(인코딩/비교)을 붙이나? (판정 안정화 단계)**
- HOG만으로 판정을 끝내면 조명/해상도/각도에 따라 인식 실패가 발생할 수 있어,
  최종 판정은 얼굴 인코딩(128차원 특징 벡터 분석) 기반으로 수행하여 안정성을 높임
- `tolerance` 기준으로 known face와 비교하므로 “등록자/비등록자” 판정이 명확해짐

🎯 **정리**
- HOG = “빠른 얼굴 후보 탐지(속도)”
- CNN 인코딩/비교 = “정확한 승인/거절 판정(정확도)”

→ Pi 환경에서 **속도·정확도 균형을 맞춘 최적의 선택**이었다.

---

#### 6.2 🪪 known_face(등록 얼굴) 등록 과정 (출입 ‘인가자’ 생성)

출입 “인가자(등록자)”는 `known_face(N).jpg` 을 기준으로 등록하며 인가 순번으로 ID(N)를 지정,  
이 이미지에서 추출한 얼굴 인코딩(특징 벡터)을 **기준값(known_encoding)**으로 사용한다.

✅ **Step 1) 등록 얼굴 캡처 → known_face.jpg 생성**
- 카메라 미리보기 실행 후, **스페이스바(SPACE)**를 눌러 현재 프레임을 저장
- 저장 경로 예시: `/home/pi/known_face.jpg`

✅ **Step 2) known_face.jpg에서 얼굴 인코딩 생성**
- `face_recognition.load_image_file()`로 이미지 로드
- `face_recognition.face_encodings()`로 **known_encoding**(기준 얼굴 벡터) 생성

✅ **Step 3) 실시간 판정 시 비교**
- 실시간 카메라 프레임에서 얼굴을 찾고(탐지),
- 해당 얼굴의 인코딩을 만든 뒤,
- `compare_faces([known_encoding], current_encoding, tolerance=0.45)`로 일치 여부 판단

💡 **인가 등록 이미지 품질 팁(성공률↑)**
- 정면 얼굴 / 얼굴이 화면을 충분히 크게 차지 / 조명 균일(역광 X)
- 흐릿한 프레임은 등록용으로 부적합 → 캡처 시 흔들림 최소화

---

#### 6.3 Python: face_auto.py
- 카메라 프레임을 축소(HOG 기반 얼굴 탐지)하여 라즈베리파이에서 동작하도록 처리
- 중앙 영역에 얼굴이 일정 시간(STABILITY_TIME) 유지될 때만 판정(CNN 기반 얼굴 분석)
- 일정 시간(COOLDOWN_TIME) 내 중복 판정 방지
- 판정 결과를 Node-RED에 JSON POST 전송

---

#### 6.4 Node-RED: HTTP In → Function → (LED/부저/UI/DB) → HTTP Response
- HTTP In에서 `/face_event` 요청 수신
- 기존 구성에서 JSON Parse 노드 사용 시 msg.req/msg.res 흐름이 깨져 HTTP Response가 지연/누락되는 사례가 발생하여, JSON Parse 노드를 제거하고 Function 노드에서 직접 JSON 파싱/검증을 수행하도록 개선하였다.
- Function 노드 Output 분기:
  1) LED_GREEN  
  2) LED_RED  
  3) BUZZER  
  4) Dashboard Text  
  5) Dashboard LED  
  6) HTTP Response  
  7) MariaDB INSERT

---

### 🚀7. 테스트 및 시연

#### 7.1 HTTP 통신 정상 확인(curl)
```bash
curl -i -X POST http://127.0.0.1:1880/face_event \
  -H "Content-Type: application/json" \
  -d '{"result":"granted","time":"2025-12-22 01:23:45"}'
```
- 기대 결과: `HTTP/1.1 200 OK` 및 JSON 응답 `{ "status":"ok", "result":"granted" }`

<img width="761" height="26" alt="image" src="https://github.com/user-attachments/assets/18a7f728-ebb1-48c8-8760-3a96d06ad4fb" />

#### 7.2 DB 로그 누적 확인(최근 로그)
```bash
sudo mysql -e "USE access_db; SELECT id, created_at, result, event_time, device_id FROM access_log ORDER BY id DESC LIMIT 20;"
```

<img width="685" height="211" alt="image" src="https://github.com/user-attachments/assets/7c98cbd0-aa53-47df-96d0-8d3429327d1c" />


#### 7.3 “최근 5분 로그” 확인
```bash
sudo mysql -e "USE access_db; SELECT id, created_at, result, event_time, device_id FROM access_log WHERE created_at >= NOW() - INTERVAL 5 MINUTE ORDER BY id DESC;"
```

<img width="686" height="155" alt="image" src="https://github.com/user-attachments/assets/01df7b0c-e5f2-4f4b-80ed-5b2b0b21fbef" />


#### 7.4 승인/거절 집계
```bash
sudo mysql -e "USE access_db; SELECT result, COUNT(*) AS cnt FROM access_log GROUP BY result;"
```
<img width="686" height="131" alt="image" src="https://github.com/user-attachments/assets/8cd925c8-220b-478a-805e-5cff15456a78" />

#### 7.5 전체 출입통제 횟수 집계
```bash
sudo mysql -e "USE access_db; SELECT COUNT(*) AS total FROM access_log;"
```
<img width="686" height="108" alt="image" src="https://github.com/user-attachments/assets/15a31bcf-114f-4bab-bfd3-9bacd33d9cff" />

#### 7.6 최근 5분 집계
```bash
sudo mysql -e "USE access_db; SELECT COUNT(*) AS last_5min FROM access_log WHERE created_at >= NOW() - INTERVAL 5 MINUTE;"
```
<img width="686" height="117" alt="image" src="https://github.com/user-attachments/assets/befb47ef-677f-432d-9787-1e0a62f3b641" />

---

### ✅8. 문제 해결 및 개선 사항

#### Node-RED HTTP Response 타임아웃

<img width="931" height="139" alt="image" src="https://github.com/user-attachments/assets/104a2d52-1286-4833-84a7-df07250d6ac9" />

- 문제: JSON Parse 노드 사용 시 HTTP 응답 누락/지연 문제로 `msg.req/msg.res`가 손실되어 HTTP Response가 반환되지 않아 Python에서 `read timed out` 발생  

<img width="926" height="113" alt="image" src="https://github.com/user-attachments/assets/db75107d-0c5c-43dc-afb4-b15f2d6b6735" />

- 해결: Parse JSON 노드를 제거하고 Function에서 JSON.parse 수행 → 즉시 200 OK 응답 반환

```cpp

let payload = msg.payload;
if (typeof payload === "string") {
  try {
    payload = JSON.parse(payload);
  } catch (e) {
    // JSON 파싱 실패시 바로 400 응답
    msg.statusCode = 400;
    msg.payload = { status: "bad_request", error: "invalid json" };
    return [null, null, null, null, null, msg, null];
  }
}

// payload = { result: "granted"/"denied", time: "YYYY-MM-DD HH:MM:SS" }

// 1) LED
let gpioGreen = { topic: "LED_GREEN", payload: payload.result === "granted" ? 0 : 1 };
let gpioRed   = { topic: "LED_RED",   payload: payload.result === "granted" ? 1 : 0 };

// 2) BUZZER
let buzzer = { topic: "BUZZER", payload: 1 };
buzzer.delay = payload.result === "granted" ? 0.2 : 2;

// 3) UI
let uiTextMsg = {
  payload: payload.result === "granted"
    ? `✔ 출입 승인 (${payload.time})`
    : `❌ 출입 불가 (${payload.time})`
};
let uiLedMsg = { payload: payload.result === "granted" };

// 4) HTTP Response (msg.req/msg.res)
msg.statusCode = 200;
msg.payload = { status: "ok", result: payload.result };

// 5) DB 
let dbMsg = {
  topic: "INSERT INTO access_log (result, event_time, device_id, extra_json) VALUES (?, STR_TO_DATE(?, '%Y-%m-%d %H:%i:%s'), ?, ?)",
  payload: [payload.result, payload.time, "pi-4b-01", "{}"]
};

// outputs
// 1 green, 2 red, 3 buzzer, 4 ui text, 5 ui led, 6 http response(msg), 7 db
return [gpioGreen, gpioRed, buzzer, uiTextMsg, uiLedMsg, msg, dbMsg];


```

---

###🔥 9. 핵심 아키텍처 동작 결과본 

<img width="1137" height="617" alt="image" src="https://github.com/user-attachments/assets/06000270-cbf5-47cb-9c51-23cc9ad4c36b" />

- Node-RED 플로우 구성 화면  

<img width="338" height="174" alt="image" src="https://github.com/user-attachments/assets/e0990ce6-529f-465b-82c5-2fc4c7c7300b" />

- Dashboard 승인 표시 화면

<img width="320" height="417" alt="image" src="https://github.com/user-attachments/assets/9352d828-7715-4e2b-9216-db06488a8891" />

- 출입 승인시 하드웨어(LED, BUZZER, CAMERA) 

<img width="687" height="211" alt="image" src="https://github.com/user-attachments/assets/42c2ec19-b8ed-401c-ad4d-d299cd9c8fef" />

- MariaDB SELECT 결과 화면(로그 누적)

## 💡10. 결론
본 프로젝트는 라즈베리파이에서 얼굴 인식 기반 출입판정을 수행하고, Node-RED로 전송하여 LED/부저/대시보드로 결과를 출력하며 MariaDB에 출입 로그를 저장하는 시스템을 완성하였다. “출입판정 및 로그 관리”의 핵심 기능을 안정적으로 구현하여 실제 출입통제 시스템으로 확장 가능한 구조를 확보하였다.
