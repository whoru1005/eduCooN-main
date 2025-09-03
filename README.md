# 사이버 스터디룸 서비스: eduCooN (education Co-On) (에듀콘)

> 문서 버전: v1.0  
> 작성일: 2025년 9월 3일  
> 작성자: 강순우, 정세진  

---

## 1. 프로젝트 개요 (Project Overview)

| 항목 | 내용 |
| --- | --- |
| **프로젝트명** | 사이버 스터디룸 서비스: **eduCooN (education Co-On) (에듀콘)** |
| **프로젝트 목표** | 온라인 학습 환경에서의 고립감을 해소하고, 실시간 상호작용을 통해 학습 효율과 동기를 증진시키는 웹 서비스 개발 |
| **핵심 기능 요약** | - 소셜 로그인을 통한 간편한 접근 <br> - 스터디룸 관리 및 참여 (CRUD) <br> - 스터디 내용 기록 및 정리 <br> - WebSocket 기반 실시간 채팅 및 상태 공유 <br> - Docker를 이용한 서비스 배포 및 관리 |
| **개발 기간** | 2025년 9월 ~ 2025년 12월 (최대 2026년 2월) (4~6개월) |
| **팀 구성 및 역할** | **공통:** Backend (API, DB, Cloud) <br> **정세진:** Backend (WebSocket, DevOps) <br> **강순우:** Backend/Security (보안, 인증) |

---

## 2. 문제 정의 및 필요성 (Problem Definition & Necessity)

- **문제 정의**
  - 기존 온라인 스터디 플랫폼은 단순한 시간 기록 위주로, 실제 오프라인 스터디의 장점인 *함께하는 느낌*과 *즉각적인 소통*이 부족.
  - 이로 인해 사용자들은 쉽게 지치고 학습 동기를 유지하기 어려움.

- **기대 효과**
  - 실시간 채팅과 상태 공유를 통해 학습 공동체 의식 형성 및 동기 부여.
  - 간편한 스터디룸 생성 및 참여로 온라인 스터디 접근성 향상.
  - 체계적인 프로젝트 경험을 통해 실무에 가까운 백엔드 개발 역량 확보.

---

## 3. 프로젝트 범위 정의 (Scope Definition)

- **주요 기능 (In-Scope)**  
  - **Phase 1: MVP (핵심 기능)**  
    - 사용자 관리: OAuth 2.0 (Google, Kakao) 및 JWT 기반 회원가입/로그인  
    - 스터디룸 관리: 생성, 목록 조회, 상세 조회, 수정, 삭제 (CRUD)  
    - 스터디 내용 관리: 내용 정리 및 저장, 파일 업로드 및 공유  

  - **Phase 2: Advanced (심화 기능)**  
    - 상태 관리: 스터디룸 내 사용자 상태 및 시간 관리 실시간 동기화 (공부 중, 휴식 중)  
    - 배포: Docker 컨테이너화 및 AWS EC2를 통한 수동 배포  
    - 실시간 통신: WebSocket 기반 다중 사용자 채팅 기능 *(선택)*  
    - 자동화: GitHub Actions를 이용한 CI/CD 파이프라인 구축 *(선택)*  
    - 보안: API 취약점 테스트 *(선택)*  

- **제외 기능 (Out-of-Scope)**  
  - 화상 채팅 및 음성 통화 기능  
  - 관리자(Admin) 페이지 및 권한 관리  

---

## 4. 개발 계획 및 마일스톤 (Development Plan & Milestones)

| 기간 | 목표 | 주요 산출물 |
| --- | --- | --- |
| **2025. 9월** | 계획 및 설계, 핵심 기능 구현 (사용자) | - 문서화 완료 (계획서, 요구사항, ERD, API 명세서)<br>- 개발 환경 구축 및 Git 전략 수립<br>- OAuth 2.0 & JWT 인증/인가 기능 구현 완료<br>- 단위 테스트 코드 작성 |
| **2025. 10월** | 핵심 기능 구현 (스터디룸) | - 스터디룸 CRUD API 구현 완료<br>- *(목표)* MVP 버전 수동 배포 성공 |
| **2025. 11월** | Cloud 환경 구축 및 배포 | - Cloud 플랫폼 환경 설정 및 배포 |
| **2025. 12월** | 실시간 기능 구현 [정세진], 웹 취약점 분석 [강순우] | - WebSocket 기반 채팅 기능 구현 완료<br>- 실시간 사용자 상태 동기화 기능 구현<br>- 웹 취약점 발견 및 분석 |
| **2026. 1월** | DevOps 및 고도화 [정세진], 취약점 분석 보고서 작성 [강순우] | - Dockerfile 작성 및 Docker 이미지 빌드<br>- GitHub Actions를 이용한 CI/CD 파이프라인 구축<br>- 발견된 취약점 기반 보고서 작성 |
| **2026. 2월** | 최종 리팩토링 및 테스트 | - 전체 코드 리팩토링 및 주석 처리<br>- 테스트 코드 보강 및 최종 문서 정리 (README 등) |

---

## 5. 기술 스택 (Technology Stack)

- **강순우**
  - **Backend:** Python 3.x, Django 5.2.x, DRF 3.16.x  
  - **Database:** MySQL 8.0  
  - **Collaboration:** Git, GitHub  

- **정세진**
  - **Backend:** Java 17, Spring Boot 3.x, Spring Security, Spring Data JPA  
  - **Database:** MySQL 8.0  
  - **Real-time:** Spring WebSocket  
  - **DevOps:** Docker, AWS EC2, GitHub Actions  
  - **Collaboration:** Git, GitHub  

---
