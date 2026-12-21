# 호치민 맛집·골프 지도 171곳

호치민 미슐랭·빕구르망·셀렉티드·껌땀·일반·골프장·연습장 **171곳**을 Leaflet 멀티핀 지도로 한눈에 보는 모바일 퍼스트 웹앱입니다.
GitHub Pages: https://kythaha7-dotcom.github.io/hcm-map/

## 주요 기능
- **멀티핀 지도**: Esri World Street Map + Leaflet(`detectRetina: true` → 아이폰 2x 레티나에서 한 단계 선명한 타일을 1:1 픽셀로 표시, 워터마크 없음) · 7개 카테고리 색상 원형 핀 171개 (선택 시 링 강조·표시 이름)
- **초기 뷰**: `zoom 11.5` · 중심 `[10.806, 106.718]` — 7군 남사이공 ~ 1군(벤탄) ~ 빈탄 ~ 타오디엔이 상단 패널·하단 시트 사이에 여유 있게 한눈에 보임
- **카테고리/시간 필터**: 전체·미슐랭·빕구르망·셀렉티드·일반·껌땀·골프·연습장 + 🌅 새벽 06~09시 + 🌙 심야 22시+ · **칩을 누르면 해당 카테고리의 모든 핀이 패널 아래 ~ 시트 위 가시 영역 안에 여백과 함께 한 번에 fit**(`paddingTopLeft`/`paddingBottomRight`에 핀 반지름 여유 반영)
- **검색(악센트 무시)**: `pho`=`phở`, `com tam`=`cơm tấm`, `dang dung`=`đặng dung`
- **실시간 영업 상태**: `Asia/Ho_Chi_Minh` 기준 영업 중/종료/폐업/일시휴업 자동 계산
- **🏠 내 숙소 고정**: 상단 `🏠 숙소 설정` 칩(고정 시 `🏠 숙소: <이름>`) → 간편 시트에서 ① OpenStreetMap Nominatim(`countrycodes=vn`) 주소 검색·선택 ② `📍 지도에서 위치 직접 찍기` ③ `⚡ 빠른 프리셋`(1군 벤탄·7군 Studio 79·7군 빅토리 호텔·타오디엔)으로 1초 고정. `localStorage hcm_home_v1` 저장(이전 `hcm_lodging_v1` 자동 이전). 지도에 `🏠 내 숙소` 전용 핀 표시
- **거리·그랩비·비용 전면 재계산**: 고정 숙소 기준으로 171곳 전부 `🏠 숙소에서 X.Xkm · 🚗 그랩 Y만동` + 상세 시트 `💰 숙소 출발 1곳 예상 총액`(왕복 그랩(동·원) + 식대/골프비 × 인원 토글 1~4인) + `📋 거리순 목록`(171곳 거리순/이름순 정렬, 행마다 거리·편도/왕복 그랩·1인 요금)
- **⛳ 골프·연습장 실제 요금**: 골프장 14/14곳(18홀 그린피) + 연습장 9/10곳(타석권)을 공식 요금표·2026 현지 요금표에서 확인해 1인 KRW/VND 범위·포함 항목·출처 표시. 위킹 골프는 1회 요금 비공개라 `현장 확인`(월정액만 안내)으로 유지 — 지어낸 금액 없음
- **🧭 원데이 루트 3코스 + 💰 비용 요약**: ① 빈탄(힘람) ② 7군(남사이공) ③ 1군 시내·맛집 — 실제 장소 4곳씩 번호 핀·폴리라인·스톱별 길찾기·구간별 거리/그랩 줄 · `🚗 이동비(그랩)` + `🍽️ 식대·카페(추정)` + `⛳ 골프·연습장(확인된 곳 × 인원)` = `💰 총 예상 합산` (1/2/3/4인 토글) · 미확인 곳은 `현장 확인`·합산 제외 명시
- **⭐ 찜한 곳 나만의 루트 · 순서 편집 · 카톡 공유**: 찜 2곳 이상이면 숙소(고정 내 숙소) 출발 최근접 이웃 순으로 생성 → 스톱 오른쪽 `↑`/`↓`로 순서를 바꾸면 지도 폴리라인·번호 핀·구간 거리·그랩·총액이 즉시 재계산(`hcm_my_route_order_v1` 저장) · `↺ 자동 최단거리 정렬` 리셋 · `📤 카톡 공유 복사`(코스명·인원·총액·스톱 순서·구글맵 링크 텍스트, `navigator.clipboard` 실패 시 `execCommand` → 선택 시트 폴백, 토스트 + 미니 폭죽)
- **🚕 그랩 부르기 · 🎟️ 그랩 쿠폰 찾기**: 상세 시트·루트 각 스톱에 `🚕 그랩 부르기` — Grab 딥링크(`grab://open?screenType=BOOKING&dropOffLatitude=…&dropOffLongitude=…&dropOffName=…&pickUpLatitude=숙소&pickUpLongitude=숙소`) + 베트남어 주소 클립보드 자동 복사 + 토스트 + 미니 폭죽(미설치/PC용 원링크 `grab.onelink.me/2695613898` 안내). `🎟️ 그랩 쿠폰 찾기` 모달 — Grab Vietnam 공식 프로모션, 최신 베트남 쿠폰 구글 검색, Klook·Traveloka 바우처 검색 링크, Grab 앱 Offers/GrabUnlimited 가이드, 트래블카드 수수료 팁(가짜 코드 없음)
- **🏆 정복률 & 상 배지**: 상단 패널 스트립 + 상세 시트 — 미슐랭 X/6 · 골프 X/14 · 전체 X/171, `🥉 첫 발자국(1)` · `🥈 호치민 탐험가(10)` · `🥇 미식 마스터(25)` · `⭐ 미슐랭 정복(6/6)` · `⛳ 골프 투어 완주(14/14)` · `👑 호치민 전설(171/171)` · 찜(`hcm_{id}_star`)·가본 곳(`hcm_{id}_visited`)·획득 상(`hcm_tiers_v1`)·인원(`hcm_party_v1`) localStorage 유지
- **✨ 3단계 탭 이펙트 2.0**: ① 매 탭 미니 폭죽 스파클 12~16개 + 버튼 바운스 · ② 1/10/25곳 상 달성 시 다크+브론즈/실버/골드 **슬라이드 업 업적 토스트 카드**(메달 SVG·리본·수치 칩) + 소프트 리본 컨페티 · ③ 100% 정복 시 **시네마틱 메달 카드**(블러 백드롭 + 골드 오라 + 2중 파동 링 + 옵시디언 금테·쉬머·메달 SVG·통계 칩·확인 버튼 4.2초 자동 종료) + Canvas **3연발 불꽃놀이**(좌/우/중앙 로켓 발사→폭발→중력·트레일) + **3D 회전 리본 컨페티**(별도 캔버스) — `prefers-reduced-motion`은 움직임 없이 정적 카드만
- **📱 아이폰 홈 화면 앱**: `apple-mobile-web-app-capable`, `viewport-fit=cover`, `100dvh`, 상단 `env(safe-area-inset-top)` 패딩 + 상태바 배경(`.statusbar-fill`), 하단 `env(safe-area-inset-bottom)`, manifest·apple-touch-icon

## 파일
- `index.html` — 단일 페이지 앱 (장소 데이터 인라인 포함)
- `vendor/leaflet.js`, `vendor/leaflet.css` — Leaflet 1.9.4 로컬 번들
- `manifest.json`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
- `places.json` — 원본 171곳 데이터 스냅샷 (골프·연습장 `golfFeeVndMin/Max`, `golfFeeKrwMin/Max`, `golfFeeBasis`, `golfFeeNote`, `golfFeeSrc`)
- `template.html`, `build.py` — 소스 템플릿과 빌드 스크립트
- `deploy.py` — GitHub Contents API 업로드 (`GITHUB_HCM_MAP_TOKEN`)
- `qa/qa.py` — Playwright QA (390×844 @2x, 233개 체크)

## 빌드 · QA
```bash
python3 build.py   # ../hcm-map-full/places.json → index.html
LD_LIBRARY_PATH=/workspace/tmp/sysroot/usr/lib/x86_64-linux-gnu python3 qa/qa.py
```
