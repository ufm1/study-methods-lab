# 회차별 재귀개선 요약판

> 이 문서는 매 작업 회차의 실제 확인 결과를 기록한다. 이전 회차의 HEAD를 현재 상태로 재사용하지 않는다.

## 이번 회차: 2027-01-01

- 저장소: `ufm1/study-methods-lab` (Public)
- 기본 브랜치: `main`
- 작업 시작 HEAD: `0611d9d8d73efdd5d9c57af62dbd990333d5d092`
- 시작 HEAD 확인: GitHub branch API의 `main` 응답과 최근 커밋 목록에서 일치 확인
- PR 확인: 저장소의 전체 상태 PR 목록은 빈 배열(열린 PR 없음)
- 브랜치 보호: API 응답상 `protected=false`, protection enabled=false
- 저장소 권한: 현재 연결 응답에서 pull/push 권한 true
- 이번 회차 목표: 다섯 축을 실제 근거로 점검하고, 학습 모니터링을 계획-수행-성찰 및 지연 독립 검증까지 연결한다.

## 시작 시 읽은 자료

- `README.md`
- `docs/recursive-improvement-ko.md`
- `docs/session-dashboard-ko.md`
- `docs/editorial-standards-ko.md`
- `research/learning-science/README.md`
- `wiki/learning-science/evidence-based-study-ko.md`

## 다섯 개선 축 결과

| 축 | 상태 | 이번 회차의 확인·조치 |
|---|---|---|
| GitHub 위키 | 개선 | 요약판의 시작 HEAD가 이전 커밋으로 남은 오류 확인. 현재 HEAD 기준으로 기록 갱신. 공부법 안내서의 중복된 §11 번호를 정리. |
| ChatGPT 작업 방식 | 개선 | 출처 원문 확인 범위와 분석 한계를 분리. 분야 미지정 상태에서 임의 주제를 만들지 않고 UNKNOWN/대기 상태로 둠. 버튼은 새 턴 요청이지 백그라운드 자동화가 아님을 유지. |
| 공부법 연구 | 개선 | Radović et al. (2026) SRL 지원 수준 메타분석 추가. 39개 논문·41개 실험 조건·124개 효과, 3,492명. 이질성·출판 편향·분석상 제약도 함께 기록. Ruitenburg et al. (2026), Dignath et al. (2023) 원문과 대조. |
| 분야별 전문 지식 | 대기(주제 미지정) | 수학·과학·프로그래밍·전자 등 구체 학습 주제가 주어지지 않아 임의 확장하지 않음. |
| 학습자 피드백 | UNKNOWN/대기 | 이번 회차에는 새 오답·실제 학습 결과가 제공되지 않음. 실제 수행했다고 가정하지 않음. 다음 회차부터 목표·오답 유형·지연 확인 결과를 근거로 조정. |

## 연구 근거와 적용

1. Dignath et al. (2023), *Educational Psychology Review*, 32개 개입 연구·3,492명·109개 효과 크기. 학습 내용과 학습 행동을 함께 점검하는 도구의 효과가 더 높았으며, 피드백 후 실제 수정이 중요하다는 설계 시사점을 제공한다. DOI: https://doi.org/10.1007/s10648-023-09718-4
2. Ruitenburg et al. (2026), *Educational Psychology Review*, 53개 학교 연구·7,303명. 인출 연습 g=0.37, 간격 연습 g=0.20, 교차 연습 g=0.40. 효과는 지식 유형·평가 형식·피드백 등 조건에 따라 달라진다. DOI: https://doi.org/10.1007/s10648-026-10225-5
3. Radović et al. (2026), *Frontiers in Education*, 39개 논문·41개 실험 조건·124개 효과. SRL 지원 수준과 결과의 관련성을 보고했으나, 이질성·출판 편향 가능성·연구 수 및 분석상 한계가 있다. DOI: https://doi.org/10.3389/feduc.2026.1852722

## 이번 회차 실제 반영 및 GitHub 커밋

| 파일 | 변경 커밋 | 최종 확인 Blob SHA | 변경 내용 |
|---|---|---|---|
| `research/learning-science/README.md` | `76190cd1ac3ece149e1af355d60988084029d859` | `46606a3592165844c466c07e548ebad6ab2401f8` | Radović et al. (2026) 연구 및 공통 설계 규칙 추가 |
| `wiki/learning-science/evidence-based-study-ko.md` | `a6926354a637f1c400bafb0200914e4a2f73a39d` | `d3067dc493a74e06971e51e413062b02177afe97` | SRL 예제·전문 설명·연습·정답·지연 검증 추가, 절 번호 수정 |
| `docs/recursive-improvement-ko.md` | `b523da557ecfe0c890a971c6418dcbf36f7cd19e` | `a925f4817279a91282653389724bfe091f3b8b40` | 학습 모니터링 최소 규칙과 AI 작업 안전장치 추가 |
| `docs/session-dashboard-ko.md` | 이번 최종 갱신에서 확정 | 재조회 후 기록 | 현재 회차의 실제 기준·축별 결과·검증 내역 기록 |

## 검증 결과

- 작업 시작 HEAD: `0611d9d8d73efdd5d9c57af62dbd990333d5d092`
- 수정 파일 4개 모두 쓰기 응답을 받았고, GitHub main에서 다시 읽어 Blob SHA와 핵심 문구를 확인했다.
- 요약판 자체의 최종 커밋 및 Blob SHA는 이번 마지막 갱신 후 재조회 결과로 확정한다.
- 링크 자동검사·문제 세트의 실제 학습자 실행·성적 측정: 수행하지 않음.
- 개인에게 가장 적합한 복습 간격과 이 위키 운영 절차 자체의 학습 효과: UNKNOWN.

## 다음 회차 우선 작업

사용자가 선택한 한 분야와 실제 질문을 받아, 해당 분야의 공식 원문·전문 연구를 조사하고 중2 수준 설명 → 전문 설명 → 예제 → 연습·정답 → 독립 검증을 해당 분야 문서에 추가한다. 실제 학습 결과가 있으면 그 오답과 지연 확인 결과로 난이도·복습 간격을 조정한다.
