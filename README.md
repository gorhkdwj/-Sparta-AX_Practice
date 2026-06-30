# AX해커톤 DA-10 비즈니스 인사이트 리포트

> 마케팅 성과 CSV를 입력하면 핵심 수치 요약·채널별 ROI 비교·이슈 3개·전주 대비 변화율을 담은 리포트(.md)를 자동 생성합니다.

## 개요
- 목적: 마케팅 성과 데이터를 빠르게 인사이트 리포트로 변환
- 주요 사용자: 해커톤 심사위원 (데이터분석가 직무)
- 최종 산출물: `out/report_YYYYMMDD.md`

## 실행 방법
(구현 완료 후 작성 예정 — 미구현 기능은 기재하지 않음)

## 프로젝트 구조
- `src/` 실행 코드
- `tests/` 테스트 및 검증 스크립트
- `data/raw/` 입력 CSV (원본, 수정 금지)
- `data/processed/` 가공 데이터
- `docs/` 기획·요구사항·구현·검증 문서
- `out/` 생성된 리포트·임시 산출물 (Git 제외)

## 문서
- 작업 규칙: `CLAUDE.md`
- 작업 이력: `Worklog.md`
- 주요 결정: `Decisionlog.md`
- 문제 해결: `Troubleshootinglog.md`
- 기준 계약: `docs/requirements-contract.md`
