# 작가의 산책 · AI 표지 생성 창작 플랫폼 (PM 포트폴리오)

> 초기 창작자의 작품 등록·표지 제작 부담을 줄이는 AI 창작 플랫폼.  
> 4차 React 프로토타입의 한계를 정리하고, 5차에 **Spring Boot 서비스 구조 전환과 클라우드 배포**까지 진행

`PROJECT-03` · `KT AIVLE School 10기 4·5차 미니프로젝트` · `6인 팀` · `PM·기획`

| 구분 | 내용 |
| --- | --- |
| 내 역할 | 요구사항·기능 명세 · IA · ERD · API 정의 · README · 발표 · 통합 이슈 추적 · Vercel/Railway 배포 |
| 기술 | React 19 · Vite · Spring Boot · JPA · PostgreSQL · OpenAI GPT Image · Vercel · Railway |
| 기획 문서 | [기획.md](./기획.md) · [ERD](./docs/Book_ERD.md) · [API 명세](./docs/Book_API_Spec.md) · [배포 가이드](./docs/deployment-guide.md) |
| 팀 저장소 | [J4BEZ/author-walk](https://github.com/J4BEZ/author-walk) (원본, 커밋·PR 이력) · [팀 README](./TEAM_README.md) |

<br>

## 1. 문제와 PM 포인트

초기 창작자의 작품 등록·표지 제작 부담과 독자의 작품 탐색 어려움을 문제 가설로 설정했습니다.  
**PM 포인트**: 요구사항·연동 기준을 문서화하고, 통합 이슈 추적 및 클라우드 배포를 직접 수행

## 2. 결과

| IA·사용자 흐름 설계 | 데이터·API 명세 작성 | 개발 협업·이슈 추적 | 클라우드 직접 배포 |
| :---: | :---: | :---: | :---: |
| 독립 화면 5개 · 흐름 5개 정의<br>화면 ID와 기능 범위 정리 | DB 테이블 4개 · API 16개 정의<br>구현 코드와 명세 대조 | 6인 병렬 개발 연동 기준<br>팀 완료 PR 62건 (발표 기준) | Vercel: React 웹<br>Railway: Spring Boot · PostgreSQL |

## 3. PM 진행 흐름과 산출물

| 4차 · 정의 | 4차 · 구조 | 4차 · 구현·배포 | 5차 · 설계 | 5차 · 배포 |
| --- | --- | --- | --- | --- |
| 요구사항 정의<br>기능 명세서 | IA 기획서 v0.1<br>화면 ID WS-*<br>서비스 플로우 | React · json-server<br>GPT Image 표지<br>Vercel 배포 | DB 테이블 4개<br>API 16개 정의<br>연동 가이드 | Vercel · Railway<br>배포 가이드<br>README · 발표 |

- **기존 서비스 진단 → 개선 원칙**: 화면 ID 부재·용어 혼재·권한 검증 등 6개 쟁점을 진단. 홈·작품 중심 메뉴와 사용자 용어 "작품"을 제안
- **기능 범위·우선순위 정리**: 용어·화면 ID, 검색·삭제 동선, 권한 검토 등 우선 결정 4개와 AI 표지 범위 등 후순위 2개를 정리

## 4. 서비스 플로우 (4차 IA 기준 AS-IS)

![service flow](./assets/service_flow.png)

## 5. ERD · API 정의서 (5차)

![ERD](./assets/erd.png)

| 작품 API 8개 + 좋아요 1개 | 회원·인증 API 7개 | 공통 오류 코드 9종 |
| --- | --- | --- |
| 작품 조회·등록·수정·삭제·내 작품·AI 요약·표지 + 좋아요 | 가입·로그인·내 정보·중복 확인·비밀번호·탈퇴·로그아웃 | 오류 응답을 공통 명세로 정의해 프론트·백엔드 연동 기준 마련 |

## 6. 협업 워크플로우와 서비스 구조

![workflow](./assets/workflow_architecture.png)

## 7. 4차 → 5차 Before → After

| 항목 | 4차 (Before) | 5차 (After) |
| --- | --- | --- |
| 좋아요 | 누를 때마다 증가, 사용자별 제한·취소 없음 | 회원별 토글·중복 제한으로 데이터 정합성 확보 |
| AI 호출 | 사용자가 OpenAI 키 입력·요금 부담 | 서버 키로 호출하고 로그인·생성 권한 확인 |
| 인증 | 브라우저 해시 비교 → JWT (만료 전 무효화 제한) | 서버 세션 토큰, 로그아웃·탈퇴 시 즉시 무효화 |
| 저장 방식 | db.json + 로컬 PC 표지 폴더 | PostgreSQL + Railway Volume으로 저장 구조 전환 |
| 배포 주소 | Quick Tunnel 재실행 시 주소 변경 | Railway 고정 도메인, dev·main 구분 |
| AI 생성 정책 | 생성 권한 기준 미확정 | 구독 정책 확정 전 관리자만 허용 (팀 정책) |

## 8. 서비스 화면

![screens](./assets/screens.png)

작품 탐색부터 AI 분석 · 표지 생성 · 미리보기 · 저장까지 (PNG 원본 · WebP 썸네일)

## 9. 회고

- Railway 시작 명령이 JAR를 찾지 못해 기동 실패 → 시작 명령 지정 후 기동 성공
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
