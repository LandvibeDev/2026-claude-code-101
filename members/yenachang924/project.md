# 빵킵 (BbangKeep)

동네 빵집의 오늘 굽는 양을 선결제 픽업 예약으로 바꾸는 서비스.
사장님은 아침에 한 줄("내일 소금빵 11시 40개, 앙버터 쉬어감")을 적고, 손님은 시간대를 골라 정가로 미리 결제하고 줄 없이 픽업합니다.

- 서비스: https://bbangkeep.vercel.app (데모 계정 `owner@salt.com`, `test@test.com`, 비밀번호 `Test1234!`)
- 레포: https://github.com/yenachang924/bbangkeep
- 스택: Next.js 16, Prisma 6, Postgres(Render), Vercel. Spring Boot(Kotlin)로 결제와 재고를 이식하는 중

## 만든 것

- 사장님 AI 비서: 한 줄 문장을 초안 카드로 바꾸고, 사장님이 승인해야 발행. LLM은 게이트웨이 뒤(기본은 룰 파서, 키가 있으면 OpenAI)
- 재고와 결제: 조건부 원자 UPDATE로 재고 차감, 금액은 서버가 정함, 승인은 멱등, PG는 인터페이스 뒤(모의 PG로 시연)
- 운영: CI(테스트, 빌드, 브라우저 E2E, API 계약), keepalive, 주간 백업, 픽업 리마인더
- 문서: ADR 11건, 측정 결과(proof), 인수인계(HANDOFF), OpenAPI 계약

## Claude Code를 어떻게 썼나

- 규약은 AGENTS.md에, 결정은 ADR에, 숫자는 proof에. 에이전트가 읽고 지킬 수 있는 문장으로
- 마지막 주는 HANDOFF 한 장과 프롬프트로 새 세션을 시작해 PR 단위로 받고, 내가 읽고 머지
- 스키마 변경, 운영 DB, 시크릿은 승인 없이는 못 건드리게 금지 목록을 먼저 줌
- MCP 서버로 Claude가 사장님 비서 도구(시간표 조회, 초안, 발행)를 쓰게 함
