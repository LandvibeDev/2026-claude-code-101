# Week 04 – 개발 1: MVP 한 바퀴 + 증거

- 작성자: yenachang924

> 이번 주 한 줄: **"주장 대신 측정 — 동시 200 vs 10, 오버셀 0."**

## 1. 한 것

- **맨땅 대신 부검** ([ADR-001](https://github.com/yenachang924/bbangkeep/blob/main/docs/adr/001-reference-autopsy.md)) — 같은 시장의 유사 서비스 FE/BE를 탐색 에이전트 2개 병렬로 전수 분석(~30만 토큰). 결과를 **가져올 것 / 버릴 것 / 달라야 할 것** 3분류로 먼저 적고 설계를 시작했다. 가져옴: 결제 신뢰 경계, 조건부 원자 UPDATE, 픽업 UX. 버림: 목표수량 달성형 상태머신, 운영자 건별 승인, 정산·어드민 풀스택. 달리함: **시간대(BakeSlot)가 1급 엔티티**, 요일 템플릿, 1명이어도 즉시 확정.
- **MVP 전체 플로우** — 시간표 발행 → 킵(선결제) → 취소·환불 → 픽업(코드/QR 검증). Server Actions + Prisma 6(7에서 다운그레이드, [ADR-003](https://github.com/yenachang924/bbangkeep/blob/main/docs/adr/003-sqlite-prisma6.md)).
- **결제 5원칙을 코드로** ([ADR-005](https://github.com/yenachang924/bbangkeep/blob/main/docs/adr/005-payment-trust-boundary.md)) — 금액은 서버 확정 · PG 재조회 · 조건부 원자 UPDATE · 멱등 · 감사로그. 사업자등록 전이라 **PG를 인터페이스 뒤에 두고 모의 PG로**([ADR-006](https://github.com/yenachang924/bbangkeep/blob/main/docs/adr/006-payment-gateway-abstraction.md)) — 제약이 추상화를 낳았다.
- **증거** — 결제 코어 테스트 12개, GitHub Actions CI. 동시성 증명: 잔여 10개에 동시 200명 → 예약 10·**오버셀 0**·190명 자동 환불([proof](https://github.com/yenachang924/bbangkeep/blob/main/docs/proof/concurrency-latest.md)). 부하 실측: 읽기 p99 360ms @ 210rps.
- ADR 8건, 주간 로그 시작([docs/log](https://github.com/yenachang924/bbangkeep/tree/main/docs/log)), 아티클 #0 초안.

## 2. 막힌 것

- **환불 순서 창** — "PG 환불 성공 → DB 반영 실패" 사이. 당시엔 감사로그 기반 수동 복구를 전제로 "알려진 구멍"으로 ADR에 적어두고 넘어갔다(멘토링 질문으로). ✍️ (6주차에 어떻게 닫혔는지는 6주차 글에)
- Prisma 7의 파괴적 변경 → 6으로 명시적 다운그레이드. "최신"이 아니라 "지금 나를 빠르게 하는 버전".
- Windows: python cp949 인코딩, 브라우저 pane 스크린샷 불가 → `PYTHONUTF8=1`, Playwright headless로 우회.

## 3. 배운 것

- **재고 차감을 단일 방어로** — 레퍼런스의 3중 방어에서 2개를 근거 있게 뺐다([ADR-004](https://github.com/yenachang924/bbangkeep/blob/main/docs/adr/004-atomic-update-inventory.md)). 뺀 이유와 "인스턴스 2대+면 재검토"를 같이 적어야 뺀 것이 된다.
- 결정마다 **재검토 조건**을 적어두니 "왜 이렇게 했지?"가 "이 조건이 바뀌면 다시 본다"로 바뀐다.
- ✍️ (AI가 짠 코드 중 내가 읽고 고친 지점 하나)

## 4. 다음 주

- SQLite 쓰기 한계 실측 → Postgres 전환 → Vercel 배포(파일럿 가게 앞에 세울 상태)
- 킬 기준: 부하 테스트에서 오버셀 1건이면 기능 추가 중단
