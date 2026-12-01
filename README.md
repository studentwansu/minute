## 내가 맡은 것: 게시판 세 가지와 신고 관리, 첨부 파일 업로드

MIN:UTE는 국비 과정 최종 프로젝트로 만든 여행 숏폼 웹입니다. 6명이 2025년 5월부터 6월까지 약 5주 동안 만들었고, 저는 팀원으로 참여했습니다. 공지, 자유게시판, 문의 게시판과 신고된 글 관리를 서버부터 관리자 화면까지 맡았습니다.

이 저장소는 팀 저장소 두 곳(서버, 화면)을 하나로 합쳐 2025년 10월에 새로 올린 개인 정리본이라, 팀 커밋 이력은 들어 있지 않습니다.

- 자유게시판의 글과 댓글, 좋아요, 신고를 만들었습니다. 자기 글을 신고하거나 같은 글을 두 번 신고하는 것은 막았습니다.
- 관리자는 신고가 많은 순으로 글을 보고 숨기거나 다시 보이게 할 수 있고, 숨긴 글은 사용자 목록에서 빠집니다.
- 문의 글을 쓰거나 고칠 때 첨부 파일을 올릴 수 있도록 AWS S3 업로드를 만들었습니다. S3 설정, 업로드 인터페이스, 구현 클래스를 직접 만들었고, 파일을 고유한 이름으로 올린 뒤 그 주소를 첨부 정보로 저장했습니다. 팀 프로젝트가 끝난 뒤 개인 저장소로 옮기면서 로컬 파일 저장으로 바꿔 두어, 개인 저장소의 S3 설정과 구현 코드는 주석 상태로 남아 있습니다.
- 자유게시판 목록이 글마다 좋아요 여부와 신고 여부를 따로 조회해서, 한 페이지에 글이 N개면 쿼리가 2N개 더 나갔습니다. 그 페이지의 글 번호를 모아 IN 절로 한 번에 묻는 쿼리 2개로 바꿨고, 작성자 정보는 @EntityGraph로 글과 함께 불러오게 했습니다.
- 로그인과 JWT 인증은 다른 팀원이 만든 것을 함께 썼습니다. 그 보안 설정에 제가 맡은 게시판 주소마다 권한 규칙을 더했고, 관리자 권한 검사 11곳을 hasAuthority에서 hasRole 방식으로 한 번에 맞췄습니다.

사용 기술: Java 17, Spring Boot 3.3.0, Spring Security, JWT, Spring Data JPA, MySQL, AWS S3 (AWS SDK v2), React 19, Vite, Axios

### 맡은 기능

| 기능 | 내용 | 주요 파일 |
|:--|:--|:--|
| 공지 | 목록, 상세, 작성, 수정, 삭제, 중요 공지 표시, 검색 필터, 관리자 공지 화면 | [NoticeService.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/notice/service/NoticeService.java), [NoticeSpecification.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/notice/service/NoticeSpecification.java), [ManagerNotice.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/pages/Admin/ManagerNotice.jsx) |
| 자유게시판 | 글과 댓글 작성, 수정, 삭제, 글과 댓글 좋아요, 검색 | [FreeboardPostServiceImpl.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/free/service/FreeboardPostServiceImpl.java), [FreeboardCommentServiceImpl.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/free/service/FreeboardCommentServiceImpl.java), [freeboardDetail.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/pages/Board/freeboardDetail.jsx) |
| 신고와 신고 글 관리 | 글 신고(자기 글, 중복 신고 막기), 관리자 신고 목록, 숨김과 해제 | [FreeboardPostReportRepository.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/free/repository/FreeboardPostReportRepository.java), [ReportedPosts.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/pages/Admin/ReportedPosts.jsx) |
| 문의와 관리자 답변 | 사용자 문의 작성과 조회, 관리자 문의 목록과 답변 | [QnaController.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/qna/controller/QnaController.java), [AdminQnaController.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/qna/controller/AdminQnaController.java), [QnaServiceImpl.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/qna/service/implement/QnaServiceImpl.java) |
| S3 첨부 파일 업로드 | AWS SDK 추가, S3 클라이언트 설정, 업로드와 삭제 서비스, 문의 작성과 수정에 연결 | [AwsS3Config.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/common/config/AwsS3Config.java), [FileStorageService.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/common/file/service/FileStorageService.java), [S3FileStorageService.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/common/file/service/implement/S3FileStorageService.java) |
| 목록 쿼리 줄이기 | 작성자는 @EntityGraph로 함께 조회, 좋아요와 신고 여부는 IN 절 쿼리 2개로 한 번에 조회 | [FreeboardPostLikeRepository.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/free/repository/FreeboardPostLikeRepository.java), [FreeboardPostServiceImpl.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/board/free/service/FreeboardPostServiceImpl.java) |
| 게시판 권한 규칙 | 공지, 자유게시판, 문의, 신고, 숨김 주소별 권한 규칙, 관리자 권한 검사 방식 통일 | [WebSecurityConfig.java](https://github.com/studentwansu/minute/blob/main/backend/src/main/java/com/minute/security/config/WebSecurityConfig.java) |
| 관리자 화면 틀 | 관리자 레이아웃, 공통 모달, 로그인한 사용자만 들어가는 보호 라우트, 게시판 관리 화면 | [adminLayout.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/layouts/adminLayout.jsx), [Modal.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/components/Modal/Modal.jsx), [ProtectedRoute.jsx](https://github.com/studentwansu/minute/blob/main/frontend/src/components/common/ProtectedRoute.jsx) |

### 흐름 도식

**1. 신고 처리 (자유게시판 글)**

사용자가 글을 신고하면 자기 글과 중복 신고를 거른 뒤 저장하고, 관리자는 신고가 많은 글부터 보고 숨기거나 다시 보이게 합니다.

<img src="./images/flow/board-flow-1-report.svg" width="900">

**2. 문의 작성과 S3 첨부 파일 업로드**

문의 글과 첨부 파일을 한 요청으로 받아, 글을 저장하고 파일은 S3에 올린 뒤 그 주소를 첨부 정보로 남깁니다.

<img src="./images/flow/board-flow-2-qna-s3.svg" width="376">

**3. 자유게시판 목록 쿼리 줄이기**

글마다 따로 묻던 좋아요 여부와 신고 여부를, 그 페이지 글 번호를 모아 두 번에 묻도록 바꿨습니다.

<img src="./images/flow/board-flow-3-list-query.svg" width="900">

## 프로젝트 소개 
<img src="./images/4.png" width="900">

## 아키텍처 
<img src="./images/7.png" width="900">

## DB 설계 
<img src="./images/10.png" width="900">

## 담당 기능 화면들
<img src="./images/14.png" width="900">

<img src="./images/15.png" width="900">

<img src="./images/16.png" width="900">

<img src="./images/17.png" width="900">

<img src="./images/18.png" width="900">

<img src="./images/19.png" width="900">

<img src="./images/20.png" width="900">

## 트러블슈팅 - N+1 문제
<img src="./images/21.png" width="900">

<img src="./images/22.png" width="900">

<img src="./images/23.png" width="900">

## 실행에 필요한 환경변수
값은 저장소에 넣지 않습니다.

**`frontend/api/.env`** (유튜브 수집 스크립트 `saveYoutube.js` — 예시: `frontend/api/.env.example`)

| 이름 | 용도 |
|:--|:--|
| `YOUTUBE_API_KEY` | YouTube Data API v3 키 |
| `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` | 영상을 저장할 MySQL 접속 정보 |

**`frontend/.env`** (선택): `VITE_API_BASE_URL` — 백엔드 주소

**`backend` `application.yml`** (git에서 제외된 파일): `jwt.key`, `jwt.time`, `youtube.api.key`, `weather.api.key`와 DB 설정
