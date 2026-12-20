# BAND NIGHT

공연 정보와 관객 참여 기능을 한곳에 제공하는 모바일 중심 공연 초대 웹사이트입니다.

[English README](README.md)

**서비스:** https://daeil-band.vercel.app

![BAND NIGHT 공연 랜딩 페이지](docs/images/event-home.png)

<details>
<summary>추가 화면 예시</summary>

### 공연 종료 후 랜딩 페이지
공연 카운트다운이 종료 안내 메시지로 바뀐 화면입니다.

![공연 종료 후 랜딩 페이지](docs/images/event-post-event.png)

### 공연 종료 후 사진 갤러리
공연 후 공개된 사진 모음 화면입니다.

![공연 종료 후 사진 갤러리](docs/images/event-post-gallery.png)

### 사진 아카이브
공연 사진을 모아볼 수 있는 아카이브 영역입니다.

![사진 아카이브](docs/images/event-photo-archive.png)

</details>

## 주요 기능

- 공연 일정, 장소, 지도 링크, 밴드 멤버 및 세트리스트 안내
- 관객 닉네임 등록, 이모지 응원, 질문 및 참석 응답
- 방문 활동과 관객 메시지를 확인하는 관리자 대시보드
- 공연 중 활동 갤러리와 공연 종료 후 정적 사진 아카이브
- 공연 종료 후에는 데이터베이스 요청 없이 주요 콘텐츠를 제공하는 모드

## 아키텍처

![BAND NIGHT 아키텍처](docs/diagrams/event-website-architecture.svg)

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프런트엔드 | Next.js, React, JavaScript |
| 데이터베이스 | Supabase |
| 호스팅 | Vercel |
| 미디어 | WebP 이미지 및 동영상 |

## 로컬 실행

요구 사항: Node.js 22 LTS 이상, npm, Supabase 프로젝트.

~~~bash
git clone https://github.com/BaeDoge/nextjs-band-concert-webpage.git
cd nextjs-band-concert-webpage
npm install
~~~

로컬 환경설정 파일을 생성합니다.

Windows 명령 프롬프트:

~~~bat
copy .env.example .env.local
~~~

.env.local에 다음 환경변수를 설정합니다.

| 변수 | 설명 |
| --- | --- |
| SUPABASE_URL | Supabase 프로젝트 URL |
| SUPABASE_SECRET_KEY | 서버 전용 Supabase Secret 키 |
| ADMIN_ACCESS_KEY | 관리자 페이지 접근 키 |

Supabase SQL Editor에서 supabase/schema.sql을 실행한 다음 개발 서버를 시작합니다.

~~~bash
npm run dev
~~~

브라우저에서 http://localhost:3000 에 접속합니다.

## 사용 가능한 스크립트

~~~bash
npm run dev
npm run build
npm run start
~~~

## 배포

저장소를 Vercel에 연결하고 프로젝트 설정에 동일한 환경변수를 등록합니다. 연결된 운영 브랜치에 변경 사항을 push하면 새 배포가 실행됩니다.

## 보안 및 개인정보

Supabase 인증정보와 관리자 접근 키는 서버 측에만 보관해야 합니다. NEXT_PUBLIC_ 환경변수로 노출하거나 Git에 커밋하지 마세요.

관객 식별은 현재 완전한 계정 시스템이 아니라 브라우저 식별자를 사용합니다. 따라서 관리 기능의 식별 범위는 브라우저별로 다르며, 다른 기기나 시크릿 브라우징 환경에서 동일인을 식별하지 못할 수 있습니다. 이 프로젝트는 소규모 공연 운영을 위한 기능으로, 일반적인 인증·권한 관리 시스템을 대체하지 않습니다.