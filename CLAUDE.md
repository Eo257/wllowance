# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소의 코드를 다룰 때 참고하는 안내 문서입니다.

## 현재 상태

용돈 기입장 앱입니다. 아직 소스 코드는 없고 문서만 있습니다.

- 요구사항: [allowance-PRD.md](allowance-PRD.md). `(제안)` 표시 항목은 요청 자료에 없어 임시로 정한 것이므로 확정된 요구사항과 구분합니다.
- 만들 순서와 진행 상황: [allowance-STEPS.md](allowance-STEPS.md)
- GitHub 저장소 이름 `wllowance`는 오타이지만 사용자가 그대로 쓰기로 했습니다. 폴더와 파일 이름은 `allowance`를 씁니다.

## 제약 조건

- 모든 HTML·CSS·JS는 `index.html` 한 파일에 작성합니다.
- 데이터는 localStorage에 저장합니다.
- 빌드·린트·테스트 설정은 없습니다.

## 작업 규칙

- [allowance-STEPS.md](allowance-STEPS.md)의 단계(뼈대 → 기능 → 디자인 → 점검) 순서대로 진행하고, 확인을 마친 항목에 체크합니다.
- 마크다운 문서는 한국어로 작성합니다.
- 디자인은 용이 사는 던전 모험 게임 컨셉입니다. 용은 불을 뿜을 때만 보입니다(`dragonVisibility()`). 외부 글꼴·그림 파일 없이 CSS와 코드로 그린 도트(`SPRITES`, `drawCave()`, `drawCoinChart()`)만 사용합니다.
- 카테고리 색은 `CATEGORY_COLORS`, 아이콘은 `SPRITES`의 같은 이름 항목에 있습니다.

## 요구사항에서 놓치기 쉬운 점

- 잔액은 수입 합계 − 지출 합계이고, 마이너스면 빨간색입니다.
- 카테고리별 지출 비율은 수입을 빼고 지출만으로 계산합니다.
- `(제안)` 수입 기록에는 카테고리가 없습니다.
- 기타 지출은 직접 말을 입력할 수 있습니다. `(제안)` 지출 비율에서는 입력한 말과 상관없이 기타로 합칩니다.
- `(제안)` localStorage 키는 `allowance`입니다. 파일로 여는 다른 앱의 데이터와 섞이지 않게 합니다.
- `(제안)` 삭제 확인에는 `confirm()` 대신 화면 안의 버튼을 씁니다. Claude 앱의 파일 미리보기에서는 `confirm()`이 자동으로 취소됩니다.
