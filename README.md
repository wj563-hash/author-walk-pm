# 작가의 산책 · AI 표지 생성 창작 플랫폼 (PM 포트폴리오)

> 초기 창작자의 작품 등록·표지 제작 부담을 줄이는 AI 창작 플랫폼.  
> v1.0 React 프로토타입의 한계를 정리하고, v2.0에서 **Spring Boot 서비스 구조 전환과 클라우드 배포**까지 진행

`PROJECT-03` · `KT AIVLE School 10기 4·5차 미니프로젝트` · `v1.0 → v2.0` · `6인 팀` · `PM·기획`

> v1.0 = 4차 미니프로젝트(React 프로토타입), v2.0 = 5차 미니프로젝트(Spring Boot 전환·배포)

| 구분 | 내용 |
| --- | --- |
| 내 역할 | 요구사항·기능 명세 · IA · ERD · API 정의 · README · 발표 · 통합 이슈 추적 · Vercel/Cloudflare/Railway 배포 |
| 기술 | Figma · React 19 · Vite · Spring Boot · JPA · PostgreSQL · OpenAI GPT Image · Vercel · Cloudflare · Railway |
| 기획 문서 | [기획.md](./기획.md) · [ERD](./docs/Book_ERD.md) · [API 명세](./docs/Book_API_Spec.md) · [배포 가이드](./docs/deployment-guide.md) |
| 팀 저장소 | [J4BEZ/author-walk](https://github.com/J4BEZ/author-walk) (원본, 커밋·PR 이력) · [팀 README](./TEAM_README.md) |

<br>

## 1. 요구사항과 해결

- **요구사항**: 텍스트 중심 도서 관리는 직관성이 떨어지고, 표지 이미지를 직접 찾아 등록하는 작업이 번거로움
- **해결**: 도서 CRUD와 내용 기반 AI 표지 자동 생성 구현, v2.0에서 Spring Boot 백엔드로 전환 후 배포
- **문제 가설**: 초기 창작자의 작품 등록·표지 제작 부담과 독자의 작품 탐색 어려움
- **PM 포인트**: 요구사항·연동 기준을 문서화하고, 통합 이슈 추적 및 클라우드 배포를 직접 수행

## 2. 결과

| IA·사용자 흐름 설계 | 데이터·API 명세 작성 | 개발 협업·이슈 추적 | 클라우드 직접 배포 |
| :---: | :---: | :---: | :---: |
| 독립 화면 5개 · 흐름 5개 정의<br>화면 ID와 기능 범위 정리 | DB 테이블 4개 · API 16개 정의<br>구현 코드와 명세 대조 | 6인 병렬 개발 연동 기준<br>팀 완료 PR 62건 (MVP 구현) | Vercel: React 웹<br>Railway: Spring Boot · PostgreSQL |

## 3. PM 진행 흐름과 산출물

| v1.0 · 정의 | v1.0 · 구조 | v1.0 MVP 구현·배포 | v2.0 · 설계 | v2.0 · 배포 |
| --- | --- | --- | --- | --- |
| 요구사항 정의<br>기능 명세서<br>UI/UX 디자인 (Figma) | IA 기획서 설계<br>화면 ID 체계 정의 (예: WS-BK-001)<br>서비스 플로우 | React · json-server<br>Image 표지 생성<br>Vercel · Cloudflare 배포 | DB 테이블 4개<br>API 16개 정의<br>연동 가이드 | Vercel · Railway<br>배포 가이드<br>README · 발표 |

**기존 서비스 진단 → 개선 원칙**: API 중심 문서에 없던 사용자 화면 기준을 정의
1. 메뉴 홈·작품 2개, 작품 안에서 탐색/관리 분리
2. 검색·삭제·오류는 별도 페이지가 아닌 화면 내 기능
3. 확정 화면과 제안 기능을 구분 표기

**기능 범위·우선순위 정리**: 팀 협의 항목 6개를 우선순위·담당으로 정리

| 우선순위 | 항목 | 담당 |
| --- | --- | --- |
| P0 | 작품 용어·화면 ID·메뉴 구조 확정 | PM·디자인 |
| P0 | 검색 필드·정렬·삭제 동선 확정 | PM·FE |
| P0 | 권한 모델·본인 확인 방식 검토 | PM·BE |
| P1 | AI 표지 범위·화면·API 정의 | PM·AI·FE |

## 4. 서비스 플로우 (v1.0 · IA 기준 AS-IS)

![service flow](./assets/service_flow.png)

## 5. ERD · API 정의서 (v2.0)

![ERD](./assets/erd.png)

| 작품 API 8개 + 좋아요 1개 | 회원·인증 API 7개 | 공통 오류 코드 9종 |
| --- | --- | --- |
| 작품 조회·등록·수정·삭제·내 작품·AI 요약·표지 + 좋아요 | 가입·로그인·내 정보·중복 확인·비밀번호·탈퇴·로그아웃 | 오류 응답을 공통 명세로 정의해 프론트·백엔드 연동 기준 마련 |

## 6. 협업 워크플로우와 서비스 구조 (v2.0)

![workflow](./assets/workflow_architecture.png)

## 7. v1.0 → v2.0 Before → After

| 항목 | v1.0 (Before) | v2.0 (After) |
| --- | --- | --- |
| 좋아요 | 누를 때마다 증가, 사용자별 제한·취소 없음 | 회원별 토글·중복 제한으로 데이터 정합성 확보 |
| AI 호출 | 사용자가 OpenAI 키 입력·요금 부담 | 서버 키로 호출하고 로그인·생성 권한 확인 |
| 인증 | 브라우저 해시 비교 → JWT (만료 전 무효화 제한) | 서버 세션 토큰, 로그아웃·탈퇴 시 즉시 무효화 |
| 저장 방식 | db.json + 로컬 PC 표지 폴더 | PostgreSQL + Railway Volume으로 저장 구조 전환 |
| 배포 주소 | Cloudflare Quick Tunnel 재실행 시 주소 변경 | Vercel(웹)·Railway(서버) 분리 배포, 고정 도메인 운영 |
| AI 생성 정책 | 생성 권한 기준 미확정 | 구독 정책 확정 전 관리자만 허용 (SaaS 구독형) |

## 8. 서비스 화면

![screens](./assets/screens.png)

왼쪽: 메인 · 이번 주 신작 &nbsp;/&nbsp; 오른쪽: 수정 화면에서 작품 분석 → 표지 생성 → 미리보기 → 저장

| 회원·인증 | 작품 관리 | 좋아요 | AI 분석·표지 생성 |
| --- | --- | --- | --- |
| 회원가입(아이디 중복 확인) · 로그인 · 로그아웃 · 내 정보 · 비밀번호 변경 · 회원 탈퇴 | 작품 목록 · 제목/작가명 검색 · 상세 조회 · 등록 · 수정 · 삭제 · 내 작품 모아보기 | 회원별 토글로 중복 없이 누르고 취소 | 작품 내용 분석 → 표지 생성 → 미리보기 → 저장(PNG 원본 · WebP 썸네일). 서버 키로 호출하고 생성 권한 확인 |

## 9. 회고

- Railway에서 JAR를 찾지 못해 기동 실패 → 시작 명령 지정 후 배포 성공
- CORS · 204 응답 · PATCH · AI 타임아웃 등 통합 이슈 6건을 README에 기록
- **후속 KPI 제안**: 표지 제작 시간 · 등록 완료율 · AI 생성 이용률 · CTR · 좋아요 참여율 · 재방문율 (아직 실측하지 않은 지표)

## 폴더 구조

```
backend/    Spring Boot API (팀 구현)
frontend/   React 19 + Vite 웹 (팀 구현)
docs/       ERD · API 명세 · 배포 가이드 · TO-BE 기획
assets/     포트폴리오 이미지
```

<sub>코드는 팀 저장소 J4BEZ/author-walk의 main 브랜치 스냅샷입니다. 팀 결과(완료 PR 62건, 백엔드 테스트 메서드 152개)와 개인 역할을 구분해 적었습니다.</sub>
