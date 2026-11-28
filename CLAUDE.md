# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소의 코드를 다룰 때 참고하는 안내 문서입니다.

## 프로젝트

브라우저에서 쓰는 용돈 기입장 앱입니다.

- 요구사항: [allowance-PRD.md](allowance-PRD.md). `(제안)` 표시 항목은 요청 자료에 없어 임시로 정한 것이므로 확정된 요구사항과 구분합니다.
- 만들 순서와 진행 상황: [allowance-STEPS.md](allowance-STEPS.md)
- 모든 HTML·CSS·JS는 `index.html` 한 파일에 작성합니다.
- 서버, 설치, 빌드 과정이 없습니다. 린트와 자동 테스트도 없습니다.
- 실행: `open index.html`
- GitHub 저장소 이름 `wllowance`는 오타이지만 사용자가 그대로 쓰기로 했습니다. 폴더와 파일 이름은 `allowance`를 씁니다.

## 작업 규칙

- [allowance-STEPS.md](allowance-STEPS.md)의 단계(뼈대 → 기능 → 디자인 → 점검) 순서대로 진행하고, 확인을 마친 항목에 체크합니다.
- 마크다운 문서는 한국어로 작성합니다.
- 디자인은 용이 사는 던전 모험 게임 컨셉입니다. 외부 글꼴·그림 파일 없이 CSS와 코드로 그린 도트만 사용합니다.

## 데이터와 계산

- `records` 배열이 원본 데이터이며 localStorage의 `allowance` 키에 저장합니다. 파일로 여는 다른 앱의 데이터와 섞이지 않게 이 키를 씁니다. 데이터를 바꾸면 `saveRecords()`를 호출합니다.
- 불러올 때 `isValidRecord()`를 통과한 기록만 남깁니다. 걸러진 기록은 다음 저장 때 사라지므로, 데이터 구조나 카테고리 이름을 바꿀 때는 기존 데이터를 변환하는 코드가 필요합니다.
- 잔액은 수입 합계 − 지출 합계이고, 마이너스면 빨간색입니다.
- 지출 비율은 수입을 빼고 지출만으로 계산합니다. 기타에 직접 입력한 말(`etc`)이 달라도 기타로 합칩니다.
- `sumAmounts()`는 **BigInt**를 돌려줍니다. `Number`로 바꾸어 더하면 아주 큰 금액에서 1원 단위가 어긋납니다. 그래프를 그릴 때만 `Number`로 바꿉니다.
- 수입 기록에는 카테고리가 없습니다.
- 추가는 `render()`로 전체를 다시 그리고, 삭제는 해당 항목만 지운 뒤 `renderBalance()`와 `renderRatios()`를 호출합니다.
- 사용자가 입력한 글자는 `innerHTML`이 아닌 `textContent`로 표시합니다.

## 화면

- 카테고리는 여러 곳에 정의되어 있어 함께 고쳐야 합니다: `CATEGORIES`, `CATEGORY_COLORS`, `SPRITES`의 같은 이름 아이콘, HTML의 `#ratio-list` 항목과 `#category-field` 선택 버튼.
- `drawCave()`의 좌표는 180×92 기준이고 캔버스는 2배 크기(360×184)입니다. 용은 한 도트를 1.5칸으로 그립니다.
- 용은 평소에 보이지 않습니다. `dragonVisibility()`가 0보다 큰 동안에만 나타나며, 이때는 **항상 불을 뿜어야** 합니다.
- 지출 비율 그래프는 `drawCoinChart()`가 그리는 동전 디자인입니다. 사용자가 다른 디자인을 시험한 뒤 처음 디자인을 선택했습니다.

## 지우면 안 되는 처리

- Claude 앱의 파일 미리보기(`data:` 주소)에서는 `confirm()`이 자동으로 취소되고 localStorage를 쓸 수 없습니다. 그래서 삭제 확인은 화면 안의 버튼(`.delete-confirm`)으로 받습니다.
- `.game-button:active::before`는 버튼이 내려가는 동안 누르는 영역을 위로 늘립니다. 없애면 버튼 위쪽 가장자리의 클릭이 빠집니다.
- 한글 조합 중의 Enter(`isComposing`, `keyCode 229`)는 무시합니다.

## 확인 방법

- [allowance-PRD.md](allowance-PRD.md)의 완료 기준을 브라우저에서 점검합니다. 저장 동작은 실제 브라우저에서 확인합니다.
- 계산 예: 수입 30,000원, 지출 6,000원(식비)·3,000원(교통)·1,000원(문화생활) → 잔액 20,000원, 식비 60%·교통 30%·문화생활 10%·기타 0%.
- `file://` 동작은 헤드리스 Chrome을 `--remote-debugging-pipe`로 띄우면 Python 표준 라이브러리만으로 시험할 수 있습니다. 시험 코드는 저장소에 없습니다.
- 아직 확인하지 않은 것: 실제 한글 자판의 Enter, Safari 동작.
