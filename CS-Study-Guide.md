## 학습 방식
- 공통 큰 주제에 대해서 각자 자율 학습
- 이론보다는 문제 상황 위주로 학습 (질문 계속 던지기)

## CS Study Note 템플릿
```
1. 내가 학습한 주제 / 작업
- 학습 주제:

2. 핵심 개념 / 문제
- 핵심 문제 정의 및 설명

3. 탐구 내용

(예시)
📌 문제 상황
- 어떤 문제가 발생하는가?
- 왜 문제가 되는가?

📌 동작 원리 / 메커니즘
- 내부 동작 구조
- 핵심 흐름 설명

📌 비용 / 성능 영향 
- 왜 느려지는가?
- 병목 발생 지점
- 시스템 관점 영향

4. 실무 / iOS 연결 지점 
- 실제 개발에서의 적용 사례
- 성능 / 아키텍처 / UX 영향
- 관련 기술 스택 연결

5. 의문 / 논점 
- 이해가 애매했던 부분
- 토론하고 싶은 질문
- 관점 차이가 발생할 수 있는 부분
```

## 6주 CS 학습 커리큘럼 (OS + Network)

### WEEK 1 — 운영체제 큰 그림 + 실행 구조

1. 운영체제 역할 & 구조
   * 커널 vs 유저 공간
   * 시스템 콜
   * 인터럽트
2. 프로그램 vs 프로세스
   * 실행 단위 개념
   * 프로세스 상태
3. PCB & 컨텍스트 스위칭
   * 왜 필요한가
   * 비용 & 성능 영향

### WEEK 2 — 스레드 & CPU 자원 분배

1. 스레드 vs 프로세스
   * 주소 공간 공유
   * 생성 비용 차이
2. CPU 스케줄링 핵심
   * FCFS
   * SJF
   * Round Robin
3. 성능 관점 사고
   * Throughput vs Latency
   * Response Time

### WEEK 3 — 동기화 & 경쟁 상태

1. Race Condition
   * 발생 조건
   * 위험성
2. Critical Section
   * Mutual Exclusion
   * 기본 조건
3. 동기화 도구
   * Mutex
   * Semaphore

### WEEK 4 — Deadlock + Blocking & I/O 사고

1. Deadlock 조건
2. Deadlock 해결 전략
3. Blocking vs Non-Blocking
   * I/O Blocking
   * 왜 스레드가 묶이는가
   * 네트워크 호출과 Blocking
   * 비동기 모델 필요성

### WEEK 5 — 메모리 관리 + 네트워크 기초

#### **메모리 관리**
1. Logical vs Physical Address
2. Paging 개념
   * Page / Frame
   * 등장 배경
3. Virtual Memory
   * 필요성
   * Page Fault 개념

#### **네트워크 기초**
1. 네트워크 큰 그림
   * Client / Server 모델
   * Protocol 개념
   * Packet 개념
   * Layer 개념 (OSI / TCP-IP)
2. IP & Port
   * IP 주소 역할
   * Port 역할
   * NAT 개념
   * DHCP 개념

### WEEK 6 — 전송 계층 + HTTP + 실무 관점

#### **전송 계층**
1. TCP vs UDP
   * 연결 지향 vs 비연결
   * 신뢰성 vs 지연
   * Handshake 개념
   * Latency 관점
   * 재전송 존재 개념

#### **네트워크 실무 필수**
1. DNS
   * 도메인 → IP 변환 역할
2. HTTP 핵심
   * HTTP 특성
   * Stateless
   * 메시지 구조
   * 메서드
   * 상태 코드
   * 캐시 / 쿠키

#### **실무 연결 사고**
1. 성능 & 비용 관점
   * 왜 네트워크가 느려지는가
   * 네트워크 비용 vs CPU 비용
   * 왜 비동기가 기본 전략인지
   * 타임아웃 / 재시도 감각