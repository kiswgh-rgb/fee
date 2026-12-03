# Fee — 일일 습관 트래커 (개발 규약)

세무사 수험 일지를 모바일에서 기록하는 정적 단일 HTML 앱(`index.html`).
데이터는 전부 폰 브라우저 **localStorage**에 쌓인다. 서버·빌드 없음.

---

## ⭐ 최우선 불변식 — 버전업 시 데이터 연속성

> **버전을 올려도 로컬에 이미 쌓인 기존 JSON 데이터를 그대로 재사용해 이어가야 한다.
> 버전업이 기존 데이터를 초기화하면 절대 안 된다.**

홈화면 웹클립은 service worker(network-first)로 매번 최신 `index.html`을 받아오지만,
**localStorage(일지 데이터)는 코드 교체와 무관하게 같은 저장칸에 그대로 남는다.**
따라서 새 버전 코드는 반드시 그 기존 데이터를 읽어 이어써야 한다.

### 데이터 초기화가 일어나는 유일한 조건
`loadConfig()`에서 **`itemsSignature`(항목 name:weight 조합) 불일치**가 감지될 때만
`day:*` / `legacy:*` / `total_liter` 등을 전부 지운다.
→ **항목(아침공부/점심공부/저녁공부/케틀벨)·가중치를 바꾸면 = 전 데이터 삭제.** 의도 없이 절대 건드리지 말 것.
→ 항목을 나누거나 끼울 땐 `ITEM_SPLIT` 처럼 **시그니처 비교 전에** 옛 `day:*` 의 checks 를 옮기는 이전 함수를 같이 넣는다(v10.39 선례).

### 예외 — 이름만 바꾸는 리네임은 `ITEM_RENAMES` 로 (v10.8~)
`day:*`의 `checks`는 **인덱스**로 저장된다 → 순서·가중치가 그대로면 이름만 바뀌어도 데이터 의미가 안 깨진다.
그래서 `ITEM_RENAMES = { '옛이름': '새이름' }` 에 한 줄 넣고 `DEFAULT_CONFIG.items`의 이름을 바꾼다.
`loadConfig()`가 **시그니처 비교 *전에*** 저장된 config의 이름을 갈아끼워 초기화 경로를 타지 않는다(복구 import 경로도 동일하게 보호).
- ⭕ 이름만 교체(순서·가중치 유지) → 데이터 보존 + 상단에 `항목 이름 변경 — …` 안내
- ❌ 가중치·순서·개수 변경 → 여전히 전 데이터 삭제(리네임으로 우회 불가)
- 리네임 항목은 과거 기록의 의미도 새 이름으로 읽히게 된다(예: 5~8월 체크는 원래 수면의식 실행분).

### CONFIG_VERSION 올리기는 안전
`CONFIG_VERSION` 문자열만 바꾸는 건 `c.version` 필드만 갱신할 뿐 데이터를 지우지 않는다.
버전업 시 체크리스트:
- ✅ `CONFIG_VERSION`·`APP_VERSION`·`<title>`·`sw.js` `CACHE` 이름 **넷 다** 올린다(sw.js 바이트가 바뀌어야 폰 SW 가 갱신된다)
- ✅ ★재발간 = 폰 캐시까지: `sw.js` fetch 의 `cache:'no-cache'` 유지(빼면 Pages max-age=600 로 최대 10분 옛 화면) · push 후 Pages 배포 완료 + 라이브 `sw.js` CACHE 이름 확인까지가 끝
- ❌ `DEFAULT_CONFIG.items` 배열(이름/가중치)은 건드리지 않기
- ✅ `loadConfig()` 마이그레이션 경로가 기존 데이터를 보존하는지 확인

---

## 절대 변경 금지 (데이터/스키마 호환성)
- localStorage 키 구조: `config` / `day:*` / `legacy:*` / `total_liter` / `legacy_cutoff` / `sync` (접두사 `fee_v10_`)
- JSON 스키마: `fee-record-1` (`collectRecord()` 생성, `applyRecord()` 소비)
- 항목 구성·가중치·통/리터 계산·달력 렌더링·기록 모달의 복사/반영(import) 로직

---

## 동기화 기능 (→ private 레포 CHI_fee_data)
- "동기화" 버튼: `collectRecord()`의 `fee-record-1` JSON을 GitHub Contents API로
  `CHI_fee_data/daily_routine.json`에 PUT(전체 덮어쓰기). GET으로 sha 조회 후 충돌 없이 덮어씀.
- 설정(owner/repo/path/branch/**PAT**)은 localStorage 키 `sync`에만 저장.
  **PAT는 코드에 하드코딩 금지** — `fee` 레포는 public이라 유출 위험.
- 방향: 폰 → repo **한 방향**. 빈-데이터 가드 있음: 폰이 비었는데 repo에 데이터가 있으면 PUT 차단
  (빈 깡통으로 백업을 날리는 사고 방지). 복구는 GitHub의 daily_routine.json을 복사해 "기록 → 반영".

## 제약
- `fetch` / `navigator.clipboard`는 HTTPS(github.io) 또는 localhost에서만 동작. `file://` 테스트 금지.
- 단일 사용자 개인용. 과도한 추상화/프레임워크 금지, 기존 vanilla JS 스타일 유지.
- 동기화 실패가 앱 기본 동작(체크/기록)을 막지 않게 할 것.

---

## 버전별 설계 (v10.6～) → `.claude/rules/fee-design.md`
`index.html`·`sw.js` 를 만질 때 자동으로 뜬다 — Study 데이터 모델·비파괴 마이그레이션·**동기화 2파일**(`daily_routine.json` + `semu_study.json`)·속도계·목표 baseline(원천 = `inner_data/plans/semu_master.json` · fee 엔 상수로만)·v10.8～v10.48 변경 기록(2026-12-03 이관 — 원문 그대로). ★새 버전 기록도 그 파일 끝에 붙인다(여기 ❌).
