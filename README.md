![Agora](https://raw.githubusercontent.com/116lv-agora/.github/main/profile/assets/header.svg)

# Agora · Frontend

실시간 채팅과 가격 협상을 지원하는 중고거래 플랫폼의 **frontend 포트폴리오 분리본**입니다.

[Project Overview](https://github.com/116lv-agora) · [Backend](https://github.com/116lv-agora/backend) · [Frontend](https://github.com/116lv-agora/frontend) · [Original Project](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora)

## 프로젝트와 내 역할

팀장으로 참여해 인증·마켓플레이스·채팅·결제·관리자 화면을 구현하고, 관리자/사용자 계정 분리와 후기·거래 목록 API를 담당했습니다.

[팀 역할](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora#팀-구성)

## 기술 구성

`Java 21` `Spring Boot` `MySQL` `Redis` `WebSocket` `React`

위 기술은 프로젝트 전체 구성입니다. 이 저장소에는 frontend 부분을 담았습니다.

## 로컬 실행

Node.js 24를 권장합니다.

```bash
npm ci
npm run dev
```

`.env.example`을 `.env.local`로 복사하고 로컬 백엔드 주소와 필요한 공개 결제 설정을 채워주세요.

화면의 실제 API 기능에는 백엔드와 데이터베이스 등 원본 실행 조건이 필요합니다. 기존 팀의 운영 서버나 결제 키를 자동으로 연결하지 않습니다.

## 원본과 변경 범위

- [원본·저작자·분리 이력](provenance/README.md)
- [기준 커밋과 경로 정보](provenance/source.json)
- [원본 → 분리 커밋 대응표](provenance/commit-map.txt)
- [원본 기여자](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora/graphs/contributors) · [116Lv의 PR](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora/pulls?q=is%3Apr+author%3A116Lv)

팀 개발 당시 이슈·PR·리뷰는 원본에 남아 있습니다. 종료 후 진행한 경로 분리와 문서 정비는 당시 팀 성과와 구분합니다. 기존 팀의 배포 Actions는 이 저장소에서 실행되지 않습니다.

검증 범위와 결과는 [VALIDATION.md](VALIDATION.md)에 기록합니다.
