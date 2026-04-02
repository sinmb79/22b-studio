# SOURCE-MAP

## 원칙

> **22B Studio MVP = n8n-first, Ghibli-only, 실행은 MediaForge/ComfyUI, 기획은 Shorts-engine 참고, 배포/알림은 blog-writer 자산 재사용, 22b-core는 MVP 범위 밖.**

- 새 프로그램을 만들지 않는다.
- CLI를 만들지 않는다.
- `src/` 디렉토리를 만들지 않는다.
- 22B Studio는 `n8n 워크플로우 JSON + ComfyUI 워크플로우 JSON + 프롬프트 템플릿 + 문서`로 구성한다.

## 외부 자산 역할 정의

| 소스 레포 | 역할 | 재사용 방식 | 복사 금지 |
|-----------|------|------------|-----------|
| `sinmb79/Shorts-engine` | 기획 참고 (플랫폼 스펙, 모션 플래닝, 비용 라우팅 로직) | 참고만. 코드 복사 안 함. n8n Function 노드에서 필요한 로직만 JS로 재작성 | 전체 `src/` 복사 금지 |
| `sinmb79/mediaforge` | 실행 백엔드 (로컬 생성/편집/오디오/파이프라인) | n8n에서 HTTP/CLI로 호출. 코드 수정 안 함 | `.env`, 인증 파일 복사 금지 |
| `sinmb79/blog-writer` | 배포/알림 자산 (Telegram 봇, Blogger API, 스케줄) | n8n에서 기존 봇을 CLI로 호출. 코드 수정 안 함 | `.env`, `token.json` 복사 금지 |
| `ComfyUI (localhost:8188)` | 이미지/영상 생성 엔진 | n8n HTTP Request 노드로 API 호출 | 해당 없음 |

## MVP 범위

### IN

- n8n 워크플로우
- ComfyUI 워크플로우
- 프롬프트 템플릿
- Gold Standard 이미지
- 문서

### OUT

- `22b-core` 공용 패키지
- 취향(Taste) 시스템
- 인터스텔라 스타일
- 독립 CLI
- 웹 대시보드

## 재사용 규칙

- 기존 기능이 `mediaforge`에 있으면 이 레포로 포팅하지 말고 호출한다.
- 기존 기능이 `blog-writer`에 있으면 이 레포로 포팅하지 말고 호출한다.
- `Shorts-engine`의 로직은 참고만 하고, 필요한 최소 로직만 n8n Function 노드용 JavaScript로 다시 작성한다.
- 민감 정보와 인증 파일은 이 레포에 저장하지 않는다.

## 보안 메모

- `.env`, OAuth 토큰, API 키, 개인 메모는 커밋하지 않는다.
- `blog-writer-blog/.env`, `blog-writer-blog/token.json` 같은 파일은 로컬 상태로 취급하고 이 레포로 가져오지 않는다.
- 이 레포는 공개 가능한 워크플로우/템플릿 레포 상태를 유지한다.
