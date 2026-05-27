# FocusPot Server ☕

> 친구들과 함께하는 데스크탑 오버레이 타이머 — 백엔드

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-brightgreen)](https://stomp.github.io/)
[![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=flat&logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)

---

## 📌 프로젝트 소개

FocusPot 서버는 클라이언트 간의 **방 관리**와 **실시간 동기화**를 담당합니다.  
REST API로 방 생성/참여를 처리하고, WebSocket(STOMP)으로 타이머·말풍선·이미지를 실시간 브로드캐스트합니다.  
DB 없이 In-Memory로 동작하며, 세션이 종료되면 방 데이터는 초기화됩니다.

---

## 🛠️ 기술 스택

| 기술 | 역할 |
|------|------|
| Java 17 + Spring Boot 3 | REST API 서버 |
| Spring WebSocket + STOMP | 실시간 타이머·말풍선·이미지 동기화 |
| In-Memory Store | 방/참여자 데이터 (DB 없음) |
| AWS EC2 | 서버 배포 |

---

## 🚀 시작하기

### 사전 요구사항
- Java 17+
- Gradle

### 실행

```bash
# 빌드
./gradlew build

# 실행
./gradlew bootRun

# 또는 jar 실행
java -jar build/libs/focuspot-server.jar
```

서버는 기본적으로 `http://localhost:8080` 에서 실행됩니다.

---

## 📡 API 명세

### REST API

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/rooms` | 방 생성 (6자리 코드 반환) |
| POST | `/api/rooms/{code}/join` | 방 참여 |
| GET | `/api/rooms/{code}` | 방 상태 조회 |

### WebSocket (STOMP)

**클라이언트 → 서버 발행**

| Destination | 설명 |
|-------------|------|
| `/app/room/{code}/timer` | 타이머 정지/재개 |
| `/app/room/{code}/bubble` | 말풍선 업데이트 |
| `/app/room/{code}/image` | 이미지 공유 |
| `/app/room/{code}/leave` | 방 퇴장 |

**서버 → 클라이언트 브로드캐스트**

| Topic | 설명 |
|-------|------|
| `/topic/room/{code}/presence` | 입퇴장 이벤트 |
| `/topic/room/{code}/timer` | 타이머 동기화 |
| `/topic/room/{code}/bubble` | 말풍선 반영 |
| `/topic/room/{code}/image` | 이미지 렌더링 |

---

## 📁 프로젝트 구조

```
focuspot-server/
└── src/main/java/com/focuspot/
    ├── controller/     # RoomController (REST)
    ├── handler/        # RoomMessageHandler (STOMP)
    ├── model/          # Room, Participant, TimerState
    ├── store/          # RoomStore (In-Memory)
    └── config/         # WebSocketConfig
```

---

## 🔗 관련 레포지토리

- 프론트엔드: [focuspot-client](https://github.com/wjd15sheep/focuspot-client)
