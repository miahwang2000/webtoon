# 열두 동물(12지신) 픽셀아트 — 저사양 태블릿용 경량판

`pixelart-xmas-lite` 와 같은 방식(한 장짜리 HTML + 외부 CDN 없음)으로 만든 **새 독립 앱**입니다.
기존 `pixelart-xmas-lite/`, `pixelart-v3-1/`, `greeting-card/` 는 건드리지 않았습니다.

## 구성 파일
- `index.html` : 입장 화면 + 16×16 그리기 에디터 (약 39KB)
- `icons/` : 왼쪽 도구 막대 아이콘 (`fill`·`eraser`·`zoom-in`·`zoom-out`·`zoom-reset.png`) — `pixelart-xmas-lite/icons/` 와 같은 파일
- `game.html` : 초경량 미니게임 — **쉬움(3개 톡 퍼즐)** / **보통(합치기 수박게임)**
- `guides/` : 16×16 초급 가이드 12종 (`16_rat.png` … `16_pig.png`, 512×512 RGBA 투명)
  - 기존 8종: `pixelart-v3-1/guides/zodiac/` 에서 복사 (pig, snake, tiger, hen, dog, horse, lamb, monkey)
  - 사용자 그림 4종: `downloads/zodiac_user_blush/` 에서 복사 (rat, cow, rabbit, dragon)
- `fonts/PressStart2P.woff2` : 게임 글꼴(폴더 안에 있어 인터넷 없이 동작)

## 12지신 순서 (ANIMALS 설정)
쥐(rat) → 소(cow) → 호랑이(tiger) → 토끼(rabbit) → 용(dragon) → 뱀(snake)
→ 말(horse) → 양(lamb) → 원숭이(monkey) → 닭(hen) → 개(dog) → 돼지(pig)

## index.html — 그리기
- **입장 화면**: 학교(신도림초·등현초·신남초·신미림초) / 반(선택 안 함·A반·B반) / 이름. `localStorage` 에 유지.
- **동물 스트립**: 12동물 썸네일 버튼. 그린 칸이 있는 동물은 초록 ✓ 완료 배지.
- **16×16 에디터**: 왼쪽 도구 막대는 `pixelart-xmas-lite/` 와 같은 순서·아이콘 — 연필 · 채우기(flood fill) · 지우개 · 되돌리기(30단계) · 다시 하기 · 확대 · 축소 · 손바닥(그림 옮기기). 두 손가락으로도 화면 이동.
  - **오른쪽 팔레트 패널**: `pixelart-xmas-lite/` 와 같은 3열 13색 고정 팔레트 + 무지개 버튼(HSV/SV 캔버스 + 색상 막대 팝업으로 직접 고르기) + `🖼 가이드 바꾸기`(12동물 고르기 모달) + `👁 가이드 켬/끔`.
  - 패널 맨 위 `▶/◀` 버튼으로 오른쪽 메뉴를 **접었다 펼 수 있음**(폭 128px ↔ 40px).
  - 위 `⋯` 메뉴: 🖼 PNG 저장 · 🆕 새 작품(입장 화면으로) · 🗑 이 그림 지우기 · ⛶ 전체화면.
- **자동 저장**: `localStorage` 키 `pzodiac_v1::{학교}::{반}::{이름}`
  → `boards["16"][동물id]` 에 16×16 픽셀 배열(색 문자열 또는 null). 붓을 뗄 때 0.4초 뒤 1회 저장.
- **가이드 밑그림(흑백)**: 그림 캔버스에 깔리는 가이드는 **흑백**으로만 보임.
  - 가이드 이미지를 한 번만 오프스크린 캔버스로 복사해 휘도 `0.299R + 0.587G + 0.114B` 로 RGB를 회색으로 바꿔 캐시(`guideGray`)하고, 30% 알파로 겹쳐 그림.
  - `ctx.filter` 없이 픽셀을 직접 바꾸므로 오래된 Android WebView 에서도 같게 동작.
  - 12동물 스트립·가이드 고르기 모달 썸네일은 원래대로 **컬러** 그대로.
- **📤 제출**: 상단바 주황 버튼. `pixelart-xmas-lite` 와 같은 Cloudinary unsigned upload.
  - 누르면 확인창 → `제출 중…`(버튼 비활성) → 지금 고른 동물 1종을 투명 배경 512×512 PNG로 업로드.
  - Cloudinary: `https://api.cloudinary.com/v1_1/qmbonapf/image/upload`, `upload_preset: stickman`
  - 폴더 `pixelart/class_{학교약어}_{반}` — `CLOUDINARY_FOLDER_MAP`으로 영문 통일 (예: `신도림초A` → `pixelart/class_sd_A`, `신도림초` → `pixelart/class_sd` — 반은 `A반`→`A`, 반을 고르지 않으면 반 없이)
    - 매핑: 신남초 `sn` · 신도림초 `sd` · 등현초 `dh` · 신미림초 `sm` (A/B반은 `_A`/`_B`). 표에 없는 값은 예전처럼 `pixelart/{학교}{반}`
  - 파일명 `{학교}{반}_{이름}_{동물명}_pixelart.png` (예: `신도림초A_김민준_쥐_pixelart.png`)
  - context `student={이름}|school={학교}|className={반}|animal={동물명}`
  - 성공 토스트 `🎉 제출 완료! 잘했어요`, 실패 `⚠️ 제출에 실패했어요. 다시 시도해주세요`
- **🖼 PNG 저장** (`⋯` 메뉴 안): 누를 때만 1회 실행. 누르면 메뉴가 닫힘.
  - 현재 동물 1종을 **투명 배경 512×512 PNG**(한 칸 32px, 가이드 밑그림 제외)로 내보냄.
  - 파일명 `{학교}_{이름}_{동물명}_16.png` (학교·이름이 비면 `학교`·`이름` 기본값).
  - `<a download>` 를 body 에 붙여 클릭 → **1.5초 뒤**에 `<a>` 제거 + `URL.revokeObjectURL` (Android WebView 안전).
  - `toBlob` 이 없거나 null 이면 `canvas.toDataURL('image/png')` 로 대체.
- **🎮 게임하기**: `game.html?school=..&cls=..&name=..` 로 이동.

## game.html — 미니게임 (Pure Canvas 2D, 물리 라이브러리 없음)
- `localStorage` 의 내가 그린 16×16 픽셀을 투명 오프스크린 캔버스(64×64)로 그려 스프라이트로 사용.
  안 그린 동물은 `guides/16_{id}.png` 기본 그림으로 대신. (그린 동물이 하나도 없어도 게임은 그대로 동작)
- 고정 타임스텝 1/60초 + `requestAnimationFrame`(dt 0.1초 제한), 화면 그리기는 ~30fps.
- **쉬움 — 같은 크기 3개 톡!**: 6×10 칸(뿌요뿌요식). 6종 동물(내가 그린 동물 우선)이 떨어지고,
  상하좌우로 같은 동물 3마리 이상 이어지면 톡! → 점수(20×마리수×콤보) + 연쇄 낙하 콤보.
  회전 없음. 탭=그 칸으로 이동 후 떨어뜨리기, 드래그=좌우 이동, 아래로 스와이프=떨어뜨리기, ◀ ⬇ ▶ 버튼, ← → ↓ Space.
- **보통 — 합치기 수박게임**: 원형 간이 물리(O(N²) 충돌, 반발 0.16·마찰, 개체 수 최대 36마리).
  같은 동물 2마리가 닿으면 다음 띠 동물로 커짐(쥐→소→…→돼지), 돼지 2마리는 톡! (+500).
  탭/드래그로 위치를 잡고 손을 떼면 떨어짐, ← → 로 위치, Space/↓ 로 떨어뜨리기.
  위험선 위로 1.4초 넘게 머물거나 36마리를 넘으면 게임 끝.
- 상단: 점수 · 다음 동물 미리보기 · 🔄 다시하기 · 🎨 그리기로 · 🏠 난이도 고르기.

## 가이드 추가 (중급 26×26)
- `index.html` 맨 위 `SIZES` 에 한 줄 추가 + `guides/26_*.png` 넣기:
  `26: { grid:26, exportCell:20, filePrefix:"26_", label:"중급" }`
- 동물 목록 `ANIMALS` 는 12지신 순서만 적혀 있고, 이미지 경로는 `guides/${filePrefix}${id}.png` 로 자동 생성됩니다.
- 게임 스프라이트도 `guides/16_${id}.png` (또는 `boards["16"]`)만 사용하므로 26 가이드를 넣어도 영향 없음.
