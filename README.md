<div align="center">

<img src="frontend/public/icons/icon-192.png" alt="찜콩 로고" width="96" />

# 찜콩 (Pickong)

**당신의 마침표. 누군가의 "따옴표"가 됩니다**

가 본 곳과 가고 싶은 곳을 지도에 모으고, 믿을 만한 사람의 취향을 따라 다음 장소를 찾는 위치 기반 소셜 지도

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](frontend/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](frontend/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](frontend/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](frontend/)
<br/>
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?logo=springboot&logoColor=white)](backend/)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](backend/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white)](backend/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](backend/)

[**🌐 서비스 바로가기**](https://pickong.newlecture.com), [원본 팀 저장소](https://github.com/likelion-backendschool-9th/pickong)

</div>

> 이 저장소는 팀 저장소 [likelion-backendschool-9th/pickong](https://github.com/likelion-backendschool-9th/pickong)의 복제본입니다. 이슈, PR, 코드 리뷰 기록은 원본 저장소에서 볼 수 있습니다.

<div align="center">

<img src="docs/readme/feed.gif" width="240" alt="feed" /> <img src="docs/readme/map.gif" width="240" alt="map" /> <img src="docs/readme/import.gif" width="240" alt="import" />

</div>

> 화면은 개발용 mock 데이터로 촬영했습니다. 실제 회원 정보는 들어 있지 않습니다.

## 목차

- [프로젝트 소개](#프로젝트-소개)
    - [기획 배경](#기획-배경)
    - [주요 타깃 사용자](#주요-타깃-사용자)
- [핵심 이용 흐름](#핵심-이용-흐름)
- [주요 기능](#주요-기능)
- [유료 컬렉션과 정산](#유료-컬렉션과-정산)
- [시스템 설계](#시스템-설계)
- [협업 방식](#협업-방식)
- [기술 스택](#기술-스택)
- [실행 방법](#실행-방법)
- [문서](#문서)
- [만든 사람들](#만든-사람들)

## 프로젝트 소개

<div align="center">

| 항목 | 내용 |
| --- | --- |
| 서비스 주소 | https://pickong.newlecture.com |
| 개발 기간 | 2026-11-15 ~ 2026-12-10 |
| 팀 규모 | 4명 |
| 목표 | 장소를 발견하고 저장해 실제 방문하기까지의 과정을 한 서비스에서 잇기 |
| 핵심 기능 | 위치 기반 피드, 나만의 지도, 장소 컬렉션 |
| 연결 기능 | AI 링크 가져오기, 일정과 동선, DM, 알림 |

</div>

### 기획 배경

> "가고 싶은 장소는 많지만, 믿을 만한 장소를 발견하고 저장해 실제 방문하기까지의 과정이 번거롭다."

| 문제 | 내용 | 찜콩의 접근 |
| --- | --- | --- |
| 신뢰하기 어려운 정보 | 광고, 협찬 콘텐츠와 실제 경험을 구분하기 어렵습니다. | 익명 후기 대신 팔로우한 사람의 경험을 따라 탐색합니다. |
| 발견과 저장의 단절 | SNS에서 본 장소를 지도 앱에서 다시 검색해 저장해야 합니다. | 게시물에서 바로 찜해 내 지도에 저장합니다. |
| 표현하기 어려운 장소 | "노을이 예쁜 골목"처럼 기존 분류에 없는 장소가 있습니다. | 사진과 한마디를 담은 게시물, 직접 등록 장소, 테마별 컬렉션을 제공합니다. |
| 계획으로 이어지지 않는 저장 | 저장한 뒤 이동 시간과 방문 순서를 다시 확인해야 합니다. | 저장한 장소로 일정을 만들고 도보 경로와 소요 시간을 보여 줍니다. |
| 번거로운 외부 정보 수집 | "맛집 모음" 글의 장소를 하나씩 검색해야 합니다. | 링크 하나로 여러 장소를 추출해 한 번에 저장합니다. |

### 주요 타깃 사용자

- SNS에서 본 장소를 자주 저장하고 지역, 취향별로 정리하는 사람
- 사진을 찍은 장소와 경험을 기록하고, 다른 사람의 사진을 보고 같은 곳을 찾아가는 사람
- 데이트, 여행처럼 하루에 여러 장소를 도는 일정을 자주 만드는 사람

## 핵심 이용 흐름

```
  발견  →  저장  →  계획  →  방문  →  공유
```

1. **발견 (피드):** 팔로우한 사람의 게시물이나 공개 컬렉션에서 가 보고 싶은 장소를 찾습니다.
2. **저장 (나만의 지도):** 게시물의 찜 버튼을 누르면 장소가 내 지도에 저장되고, 어디서 저장했는지도 함께 남습니다.
3. **계획 (일정):** 저장한 장소를 골라 하루 일정을 만들고, 도보 동선과 소요 시간을 확인합니다.
4. **방문:** 다녀온 장소를 방문 완료로 표시하면 방문 지도에 쌓입니다.
5. **공유 (게시물, 컬렉션):** 다녀온 경험을 게시물로 남기거나, 장소를 테마별 컬렉션으로 묶어 공개, 판매합니다.

## 주요 기능

### 위치 기반 소셜 피드

| 기능 | 내용 |
| --- | --- |
| 게시물 | 사진과 한마디에 장소를 붙이고, 사진, 텍스트 항목을 자유롭게 구성합니다. |
| 반응 | 좋아요, 북마크, 댓글과 답글(수정, 삭제, 정렬, @멘션), 팔로우 |
| 공개 범위 | 전체 공개, 팔로워 공개, 나만 보기. 단건, 목록, 검색, 신고에 같은 기준을 적용합니다. |
| 추천 | 팔로잉 피드, 지역 필터, 가입 때 고른 관심사로 취향에 맞는 글과 새로운 글을 섞어 보여 줍니다. |
| 개인정보 | 사진은 올리기 전에 촬영 위치(GPS)와 기기 정보(EXIF)를 지우고, 비공개 저장소에 보관합니다. |

### 나만의 지도

| 기능 | 내용 |
| --- | --- |
| 저장 | 게시물, 검색, 컬렉션에서 찜한 장소를 저장하고 저장 출처를 남깁니다. |
| 지도 표시 | 카테고리별 핀 색, 줌 단계별 핀 묶음, 한 건물의 여러 장소를 시트로 고르기 |
| 장소 관리 | 방문 예정, 완료, 개인 메모와 사진 |
| 직접 등록 | 지도에 없는 장소는 좌표를 지정해 만들고, 공개 지도에는 관리자 승인 후 노출됩니다. |
| 검색 | 이름, 초성, 입력 중 받침 처리, 주소 검색. 지도 중심에서 가까운 순으로 정렬합니다. |

### 컬렉션과 AI 링크 가져오기

<div align="center">

<img src="docs/readme/collection.gif" width="260" alt="collection" />

</div>

| 기능 | 내용 |
| --- | --- |
| 컬렉션 | 테마별로 장소를 묶고 공개 범위와 순서를 정합니다. |
| 유료 판매 | 크리에이터가 컬렉션에 가격을 붙여 판매합니다 ([유료 컬렉션과 정산](#유료-컬렉션과-정산)). |
| AI 링크 가져오기 | 블로그 링크나 붙여넣은 글에서 Gemini로 장소를 추출하고, 지도 검색으로 위치를 확인한 뒤 사용자가 골라 한 번에 저장합니다. |

### 일정과 소통

<div align="center">

<img src="docs/readme/plan.gif" width="260" alt="plan" /> <img src="docs/readme/dm.gif" width="260" alt="dm" />

</div>

| 기능 | 내용 |
| --- | --- |
| 일정 | 저장한 장소로 날짜별 일정을 만들고, 끝난 일정은 장소만 복사해 다시 씁니다. |
| 동선 추천 | 카카오맵 도보 경로로 실제 걷는 시간과 길을 보여 줍니다 (회원별 하루 5회). |
| DM, 그룹 채팅 | 실시간 1:1, 그룹 채팅, 메시지별 안 읽은 사람 수, 사진, 장소, 게시물 공유 |
| 알림 | 앱 안 알림과 웹 푸시, 항목별 알림 설정, 일정 하루 전, 당일 알림 |
| 차단, 신고 | 차단한 회원의 콘텐츠는 서로 보이지 않습니다. 신고하면 당시의 글과 사진을 스냅샷으로 남깁니다. |

### 관리자

| 대시보드 | 매출 현황 |
| --- | --- |
| <img src="docs/readme/admin_dashboard.gif" width="420" alt="admin_dashboard" /> | <img src="docs/readme/admin_sales.gif" width="420" alt="admin_sales" /> |
| **분석 (유입, 재방문, VOC)** | **신고 처리 (신고 당시 본문 보기)** |
| <img src="docs/readme/admin_analytics.gif" width="420" alt="admin_analytics" /> | <img src="docs/readme/admin_reports.gif" width="420" alt="admin_reports" /> |


| 영역 | 내용 |
| --- | --- |
| 권한 | 최고 관리자, 관리자, 스태프 3단계 역할, 접속 기록과 IP 차단 |
| 회원, 콘텐츠 | 회원 제재(이용 정지 7일, 30일), 게시물, 댓글, 컬렉션, 지도 장소 관리, 신고 처리, 장소 제보 심사 |
| 크리에이터 | 판매 자격 심사, 등급별 수수료율, 정산 계좌 |
| 매출, 정산 | 매출 현황, 회사 매출표, 월 정산 마감, 환불 처리 |
| 분석 | 방문자, 유입, 재방문, 기간별 추이, 인기 순위, 지역 지도, GA4 페이지별 참여 시간 |
| 운영 | 서버 상태, 오류율, 정기 작업, 유료 API 사용량, 약관 동의 현황 |
| 고객 대응 | 회원 문의 처리, VOC 분석(문제 종류, 원인 분류), 개선 과제와 문의 연결 |

## 유료 컬렉션과 정산

> 결제는 Toss Payments 테스트 환경으로 동작합니다. 수수료율은 정책 확정 전의 임시값입니다.

| 항목 | 내용 |
| --- | --- |
| 판매 자격 | 크리에이터 신청 후 관리자 심사를 통과한 회원만 판매합니다. |
| 구매 내용 보존 | 구매 시점의 컬렉션을 버전으로 보존해, 판매자가 내용을 고쳐도 구매자가 산 내용은 그대로 남습니다. |
| 수수료 | 크리에이터 등급별 수수료율을 적용하고, 구매 시점의 수수료율을 기록합니다 (기본 등급 30%). |
| 환불 | 열어 보지 않은 구매만, 구매 후 168시간 안에, 정산 전까지 신청할 수 있습니다. |
| 정산 | 월 단위로 마감합니다. 수수료를 뺀 금액이 10만 원 이상이면 정산하고, 미만이면 다음 달로 넘깁니다. |

## 시스템 설계

### 전체 구조

```
호스트 프록시(443) → nginx ─┬─ /api/v1/ws (채팅 WebSocket) → backend(Spring Boot)
                            └─ 화면, /api/*              → frontend(Next.js) → backend
backend → PostgreSQL(PostGIS), Redis, Supabase Storage, 외부 API
```

| 구성 요소 | 역할 |
| --- | --- |
| nginx | 요청을 화면과 WebSocket으로 나누고, 바깥에 여는 포트는 nginx 하나뿐입니다. |
| Next.js | 화면을 렌더링하고 API 요청을 백엔드로 전달합니다. |
| Spring Boot | 인증, 비즈니스 로직, 결제, 정산, 실시간 채팅을 처리하는 REST API 서버입니다. |
| PostgreSQL + PostGIS | 서비스 데이터와 장소 좌표를 저장하고, 거리 기반 조회를 처리합니다. |
| Redis | 채팅 메시지를 Pub/Sub으로 전달합니다. |
| Supabase Storage | 사진을 비공개 버킷에 저장하고, 서명된 주소로만 제공합니다. |

### 백엔드 구조

도메인 모듈 22개로 나눈 **모듈러 모놀리스**이고, 각 모듈 안은 **헥사고날(포트, 어댑터) 구조**입니다.

```
adapter/in (Controller)  →  application (UseCase, Service)  →  domain
                                     ↓
                           port/out  ←  adapter/out (JPA, 외부 API)
```

- 테이블마다 쓰기 권한을 가진 소유 모듈은 하나뿐이고, 다른 모듈은 공개 인터페이스(in-port)로만 접근합니다.
- 여러 모듈의 테이블을 함께 읽는 조회는 정해진 조회 어댑터에서만 합니다.

| 영역 | 패키지 |
| --- | --- |
| 회원, 인증 | `auth`, `user`, `terms`, `social` |
| 피드 | `feed`, `media` |
| 장소, 지도 | `place`, `savedplace`, `collection`, `placeimport`(AI 링크 가져오기) |
| 일정 | `plan`, `route` |
| 소통 | `conversation`, `notification`, `moderation`(신고), `inquiry` |
| 결제, 판매 | `payment`, `creator`, `settlement` |
| 관리자 | `admin`, `analytics`, `monitoring` |

### 주요 설계 결정

| 주제 | 결정 |
| --- | --- |
| 인증 | 카카오, Google 로그인 후 JWT를 HttpOnly 쿠키로 주고받습니다. Refresh Token은 매번 새로 발급하고, 이미 쓴 토큰이 다시 오면 탈취로 보고 막습니다. |
| 사용자 식별 | 사용자 ID를 요청 값으로 받지 않고 로그인 토큰에서 꺼냅니다. 수정, 삭제는 서비스 계층에서 소유자를 확인합니다. |
| 외부 노출 ID | 내부 숫자 ID 대신 공개 UUID를 씁니다. 목록 커서도 같습니다. |
| 사진 업로드 | 서버를 거치지 않고 브라우저가 Presigned URL로 저장소에 바로 올립니다. 업로드 확인 때 파일 형식과 크기를 검사하고, 외부 저장소 요청은 DB 잠금 밖에서 처리합니다. |
| 사진 공개 | 사진은 비공개 버킷에 두고 1시간짜리 서명된 주소로만 보여 줍니다. 연결 없이 남은 사진은 정기 작업으로 지웁니다. |
| 신고 증거 | 신고 당시의 글과 사진을 스냅샷으로 남겨, 작성자가 지우거나 고쳐도 관리자가 판단 근거를 볼 수 있습니다. |
| 구매 내용 | 유료 컬렉션은 판매 버전을 따로 저장해, 구매 후 원본이 바뀌어도 구매한 내용이 유지됩니다. |
| AI 추출 | Gemini가 뽑은 장소를 그대로 저장하지 않고, 지도 검색으로 위치와 중복을 확인한 뒤 사용자가 고릅니다. 유료 API는 월 한도와 호출 수를 관리합니다. |
| 스키마 | Flyway 마이그레이션으로 관리합니다. 마이그레이션은 되돌리지 않고, 문제가 있으면 고친 마이그레이션을 새로 추가합니다. |

### 배포

```mermaid
flowchart LR
    Work[작업 브랜치] -->|"PR, 리뷰 승인"| DevB[dev]
    DevB -->|"PR, Merge commit"| Main[main]
    Main -->|"push"| GA[GitHub Actions]
    GA -->|"테스트, 이미지 빌드"| GHCR[(GitHub Container Registry)]
    GA -->|"SSH"| Srv[서비스 서버]
    GHCR -->|"docker compose pull"| Srv
```

`main`에 병합되면 GitHub Actions가 백엔드 테스트를 돌리고 프론트엔드, 백엔드 이미지를 빌드해 GHCR에 올립니다. 그다음 서버에 접속해 새 이미지로 컨테이너를 다시 띄우고 상태를 확인합니다.

## 협업 방식

| 항목 | 내용 |
| --- | --- |
| 작업 단위 | 모든 작업은 GitHub 이슈를 먼저 만들고, 브랜치 이름에 이슈 번호를 넣습니다 (`feature/80-social-follow`). |
| 코드 리뷰 | PR 템플릿(변경 내용, DB/API 영향, 테스트 결과)을 채우고 1명 이상 승인 후 병합합니다. |
| CI | PR마다 백엔드 `./gradlew build`, 프론트 lint, typecheck, test, build를 실행합니다. |
| 설계 문서 | 공통, 프론트, 백엔드 설계 문서로 API 계약과 계층 규칙을 정하고, 구조를 바꾸면 같은 PR에서 문서도 고칩니다. |
| AI 활용 | 팀 규칙 문서(`AGENT.md`)를 AI 코딩 에이전트도 함께 따르도록 두고, 에이전트가 만든 코드도 같은 리뷰 기준으로 확인합니다. |

| 규모 | 수치 |
| --- | --- |
| 병합 PR | 314건, 운영 릴리스 8회 |
| 백엔드 | 컨트롤러 84개, 엔드포인트 249개, 테이블 77개 |
| 프론트엔드 | 페이지 라우트 97개 |
| 테스트 | 백엔드 `@Test` 2,509개 (Testcontainers 통합 테스트 포함), 프론트 테스트 파일 253개 |

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 프론트엔드 | Next.js 16 (App Router), React 19, TypeScript strict, Tailwind CSS 4, TanStack Query, Vitest |
| 백엔드 | Java 21, Spring Boot 4.1, Spring Security, Spring Data JPA, Gradle |
| 데이터 | PostgreSQL 16 + PostGIS, Flyway, Redis 7 |
| 실시간 | WebSocket + STOMP, Redis Pub/Sub |
| 외부 연동 | 카카오, Google 로그인, 네이버 지도, 카카오맵 도보 경로, Supabase Storage, Gemini API, Firebase Cloud Messaging, Toss Payments(테스트), GA4 |
| 인프라 | Docker Compose, nginx, GitHub Actions, GHCR |
| 테스트 | JUnit 5, Testcontainers, Vitest |

## 실행 방법

**필요한 도구:** Node.js 24 이상, JDK 21

| 대상 | 명령 | 주소 |
| --- | --- | --- |
| 프론트 + mock API | `cd frontend && npm ci && npm run dev` | http://localhost:3000 (mock: 4000) |
| 백엔드 | `cd backend && ./gradlew bootRun` | http://localhost:8080 |

기본 프론트 모드는 mock API입니다. 실제 백엔드 연결과 환경 설정은 [frontend/README.md](frontend/README.md)와 [backend/README.md](backend/README.md)를 참고하세요.

## 문서

| 문서 | 내용 |
| --- | --- |
| [AGENT.md](AGENT.md) | 공통 개발 규칙 (브랜치, 커밋, PR, 리뷰, 릴리스) |
| [common_blueprint.md](common_blueprint.md) | 프론트, 백엔드 공통 설계 (API 계약, 용어, 기능 정리) |
| [frontend_blueprint.md](frontend_blueprint.md) | 프론트엔드 설계 (폴더 구조, 계층 규칙, 라우트 맵) |
| [backend_blueprint.md](backend_blueprint.md) | 백엔드 설계 (헥사고날 구조, 모듈, 영속성, 보안) |
| [frontend/README.md](frontend/README.md) | 프론트 실행, mock 전환 |
| [backend/README.md](backend/README.md) | 백엔드 실행, API 계약 |

## 만든 사람들

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/torong2">
        <img src="https://github.com/torong2.png" width="100" alt="차재인" /><br />
        <b>차재인</b>
      </a><br />
      피드, 사진 보안, 관리자<br />분석, VOC, 추천
    </td>
    <td align="center">
      <a href="https://github.com/afterfrost999">
        <img src="https://github.com/afterfrost999.png" width="100" alt="김승조" /><br />
        <b>김승조</b>
      </a><br />
      로그인, 채팅, 일정, 동선<br />AI 링크, 알림
    </td>
    <td align="center">
      <a href="https://github.com/ChungGyeon">
        <img src="https://github.com/ChungGyeon.png" width="100" alt="ChungGyeon" /><br />
        <b>ChungGyeon</b>
      </a><br />
      지도, 저장 장소<br />컬렉션, 검색
    </td>
    <td align="center">
      <a href="https://github.com/OMS-cc">
        <img src="https://github.com/OMS-cc.png" width="100" alt="OMS-cc" /><br />
        <b>OMS-cc</b>
      </a><br />
      결제, 유료 판매, 정산<br />신고, 제재, 장소 제보
    </td>
  </tr>
</table>
</div>

### 내가 맡은 부분 (차재인)

PR 103건, 커밋 526개, 팀원 PR 리뷰 80건

| 영역 | 한 일 |
| --- | --- |
| 피드 백엔드 | 게시물, 댓글, 좋아요, 북마크, 팔로우 API, 공개 범위, 차단, 공개 UUID 전환 |
| 권한 검증 | 사용자 ID를 요청 값에서 로그인 토큰 기준으로 바꾸고 소유자 검증 추가 |
| 사진과 개인정보 | Presigned URL 업로드, EXIF 제거, 비공개 버킷과 서명 주소, 업로드 검사와 발급 횟수 제한, 남은 사진 정리 |
| 신고 증거 보존 | 신고 당시 글, 사진 스냅샷, 숨김 처리 |
| 관리자 | 대시보드, 매출 현황, 유입, 재방문, 콘텐츠 분석, GA4 연동, 약관 현황, 운영 상태 (프론트, 백엔드) |
| 고객 대응 | 회원 문의, VOC 분류, 개선 과제와 문의 연결 |
| 추천 | 가입 관심사 태그, 관심사 기반 추천 탭, 지역 필터 |
