<h1 align="center">RunnersHigh</h1>

<p align="center"><strong>러닝 실력과 참여 목적에 맞는 소규모 크루 모집 서비스</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-A84618?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/NestJS-10-A84618?style=flat-square&amp;logo=nestjs&amp;logoColor=white" alt="NestJS 10" />
  <img src="https://img.shields.io/badge/MariaDB-A84618?style=flat-square&amp;logo=mariadb&amp;logoColor=white" alt="MariaDB" />
  <img src="https://img.shields.io/badge/Docker-A84618?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker" />
</p>

<p align="center">
  <img width="654" alt="RunnersHigh 프로젝트 소개" src="https://github.com/user-attachments/assets/72b83ff6-0341-4bd8-93b9-96cc2bbb0d16" />
</p>

> 회원 인증과 크루 모집·참여 API를 구현하고, 앱 개발자와 요청·응답 형식을 맞췄습니다.

## 목차

- **프로젝트** · [서비스 소개](#서비스-소개) · [기획 배경](#기획-배경) · [담당 역할](#담당-역할)
- **백엔드 구현** · [앱 연동과 배포](#앱-연동과-배포) · [대표 API](#대표-api) · [기술 스택](#기술-스택)
- **실행과 자료** · [로컬 실행](#로컬-실행) · [프로젝트 자료](#프로젝트-자료)

## 서비스 소개

RunnersHigh는 함께 달릴 동료를 **운동 수준과 참여 목적**에 맞춰 찾는 소규모 러닝 크루 모집 프로젝트입니다. 사용자는 모집 글을 쓰거나 기존 글을 찾아 크루에 참여할 수 있습니다.

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2024.09 ~ 2025.02 |
| 팀 구성 | 4명 · 프론트엔드 2명, 백엔드 2명 |
| 팀 수상 | 동의대학교 캡스톤디자인 경진대회 최우수상 · 국립부경대학교 지역현안 캡스톤디자인 경진대회 은상 |

### 앱 화면 설계

![로그인, 회원가입, 커뮤니티, 러닝 화면 설계](docs/images/app-design.png)

## 기획 배경

대규모 러닝 모임의 소음과 보행 불편 사례를 살펴보고, 참가 전에 모임의 목적과 다른 참가자의 운동 수준을 알기 어렵다는 점에 주목했습니다. 팀은 **한 번의 러닝을 위해 모이는 4명 규모의 크루**를 기준으로 두 가지 모집 유형을 기획했습니다.

| 모집 유형 | 참여 목적 | 기획한 구성 |
| --- | --- | --- |
| **스텝업** | 경험이 더 많은 러너와 달리며 실력을 높입니다. | 서로 다른 레벨의 러너를 1:3 또는 2:2로 구성합니다. |
| **러닝커넥트** | 비슷한 수준의 동료와 달리며 동기를 얻습니다. | 비슷한 레벨의 러너 4명으로 구성합니다. |

**구현 범위**는 모집 글 등록·조회, 크루 참여, 미션 목록 조회, 러닝 거리 기준 순위 조회입니다. 4명 기준과 모집 유형별 자동 매칭은 기획 범위입니다.

### 추가로 검토한 기능과 확장 구상

- 심박수 범위, 시간당 걸음 수, 케이던스(분당 걸음 수)를 참고한 레벨 산정
- 사용자 수준에 맞는 개인·팀 미션 생성과 혼자 달리는 사용자를 위한 코스 추천
- 4명 규모의 모집 방식을 자전거·등산 모임에 적용

## 담당 역할

**김영진 · 백엔드 팀장 · [GitHub](https://github.com/oxoxoxoxox)**

백엔드 팀장으로서 **NestJS 서버 개발, 회원·모집 글·팀의 데이터 모델링, Docker 실행 환경 구성**을 담당했습니다. 회원 인증과 크루 모집·참여 API를 구현했고, 앱 개발자와 요청·응답 형식을 조율해 클라이언트를 연동했습니다.

| 담당 영역 | 구현 내용 | 근거 |
| --- | --- | --- |
| 회원·인증 | 회원가입, 로그인 토큰 발급, 액세스 토큰 검증 후 게시판 요청에 사용자 정보 전달 | [회원가입](https://github.com/oxoxoxoxox/runnershigh_back/commit/7884bf9) · [토큰 발급](https://github.com/oxoxoxoxox/runnershigh_back/commit/896fb9d) · [AccessGuard](src/jwtGuard/access.guard.ts) |
| 모집 글·팀 | 모집 글과 팀 연결, 게시글 목록·단건 조회, 사용자와 팀을 연결하는 참여 로직 | [팀과 회원 연결](https://github.com/oxoxoxoxox/runnershigh_back/commit/bfb4681) · [목록·단건 조회](https://github.com/oxoxoxoxox/runnershigh_back/commit/c6f0d17) · [BoardService](src/board/board.service.ts) |
| 데이터 모델 | 모집 글 엔티티를 재구성하고, 팀 엔티티를 추가해 모집 글과 참여 회원을 연결 | [모집 글 모델 변경](https://github.com/oxoxoxoxox/runnershigh_back/commit/64f38cb) · [팀 엔티티 추가](https://github.com/oxoxoxoxox/runnershigh_back/commit/01297df) · [회원과 팀 연결](https://github.com/oxoxoxoxox/runnershigh_back/commit/bfb4681) |
| 이미지 업로드 | 게시판 컨트롤러에 multipart 파일을 디스크에 저장하는 경로 추가 | [업로드 구현](https://github.com/oxoxoxoxox/runnershigh_back/commit/3671fda) |
| DB·실행 환경 | TypeORM의 MariaDB 연결을 환경 변수로 구성하고 NestJS 앱을 Docker 이미지로 빌드 | [DB 설정](https://github.com/oxoxoxoxox/runnershigh_back/commit/d0d9022) · [Dockerfile 수정](https://github.com/oxoxoxoxox/runnershigh_back/commit/5b702ee) |

## 앱 연동과 배포

### iOS 앱의 서버 접속 문제

- **문제** · 배포 후 iOS 앱에서 서버에 정상적으로 접속하지 못했습니다.
- **점검** · API 코드와 요청 형식을 먼저 확인한 뒤 서버의 접속 주소와 통신 환경으로 점검 범위를 넓혔습니다.
- **조치** · Cloudtype에서 제공하는 SSL 인증을 적용해 앱이 HTTPS 주소로 서버에 접속하도록 구성했습니다.
- **확인** · 프로젝트 당시 HTTPS 환경에서 앱과 서버가 통신하고 운동 기록이 연동되는 것을 확인했습니다. 이 과정에서 앱 연동 문제를 조사할 때 API 코드와 서버 접속 환경을 함께 확인해야 한다는 점을 배웠습니다.

현재 저장소의 배포 관련 설정은 아래 파일에서 확인할 수 있습니다. [앱 시작 설정](src/main.ts) · [Dockerfile](Dockerfile)

### 운동 기록 연동 범위

프로젝트 당시에는 Apple Watch에서 수집한 운동 기록을 iPhone 앱을 거쳐 서버에 전달하고, 앱 개발자와 JSON 형식을 맞췄습니다. 현재 개인·팀 저장소의 `master`에서는 운동 기록 엔티티를 확인할 수 있지만, `/running` 컨트롤러에 저장·조회 메서드가 없습니다. 그래서 아래 API 표는 현재 코드에 매핑된 경로만 담았습니다. [운동 기록 엔티티](src/Entitiy/running.entity.ts) · [RunningController](src/running/running.controller.ts)

## 대표 API

| 메서드 | 경로 | 동작 |
| --- | --- | --- |
| POST | `/user/create` | 회원가입 |
| POST | `/user/login` | 로그인 후 액세스·리프레시 토큰 발급 |
| POST | `/board/create` | 크루 모집 글 등록 |
| GET | `/board/searchAll` | 모집 글 목록 조회 |
| POST | `/board/search` | 모집 글 단건 조회 |
| POST | `/board/join` | 크루 참여 |
| POST | `/board/upload` | multipart 이미지 파일 업로드 |
| GET | `/mission/list` | 미션 목록 조회 |
| GET | `/ranking/top` | 러닝 거리 기준 순위 조회 |

`/board` API에는 액세스 토큰 검증을 적용합니다. [회원 Controller](src/user/user.controller.ts) · [게시판 Controller](src/board/board.controller.ts)

### 팀 기능의 서비스 코드

[모집·참여 구현](src/board/board.service.ts) · [미션 목록](src/mission/mission.service.ts) · [순위 조회](src/ranking/ranking.service.ts)

## 기술 스택

<h3 align="center">백엔드 API</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-A84618?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-A84618?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-10-A84618?style=for-the-badge&amp;logo=nestjs&amp;logoColor=white" alt="NestJS 10" />
</p>

<h3 align="center">데이터와 인증</h3>

<p align="center">
  <img src="https://img.shields.io/badge/MariaDB-A84618?style=for-the-badge&amp;logo=mariadb&amp;logoColor=white" alt="MariaDB" />
  <img src="https://img.shields.io/badge/TypeORM-A84618?style=for-the-badge" alt="TypeORM" />
  <img src="https://img.shields.io/badge/JWT%20Guard-A84618?style=for-the-badge" alt="JWT Guard" />
</p>

<h3 align="center">API 문서와 배포</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Swagger-A84618?style=for-the-badge&amp;logo=swagger&amp;logoColor=white" alt="Swagger" />
  <img src="https://img.shields.io/badge/Docker-A84618?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker%20Compose-A84618?style=for-the-badge" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Cloudtype-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EB%8B%B9%EC%8B%9C-A84618?style=for-the-badge" alt="Cloudtype (프로젝트 당시)" />
</p>

## 로컬 실행

개발용 MariaDB 데이터베이스를 준비합니다. 로컬 Compose 파일은 앱 서비스를 정의하므로 DB는 별도로 실행합니다. [Compose 파일](docker-compose.yml)

저장소 루트의 `.env`에 아래 항목을 개발 환경에 맞게 설정합니다. TypeORM의 `synchronize`가 켜져 있어 앱이 접속한 DB의 스키마를 갱신하므로 개발 전용 DB를 사용합니다. [설정 코드](src/app.module.ts)

| 환경 변수 | 용도 |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | MariaDB 연결 |
| `access_Key`, `refresh_Key` | JWT 서명 키 |

의존성을 설치하고 개발 서버를 실행합니다.

```bash
npm ci
npm run start:dev
```

서버가 시작되면 [Swagger UI](http://localhost:3000/run)에서 API를 확인할 수 있습니다.

## 프로젝트 자료

- [팀 백엔드 저장소](https://github.com/Time-to-run/Runnershigh_bakc)
- [프로젝트 포트폴리오](https://innovative-cake-808.notion.site/2eed6df1c80d807d92bdf230f728daaa)
- [팀 기획 자료에서 참고한 연구 링크 (RISS)](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=318f677b0be62202ffe0bdc3ef48d419&outLink=K)
