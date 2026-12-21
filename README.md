# 호치민 맛집·골프 지도 171곳

호치민 미슐랭·빕구르망·셀렉티드·껌땀·일반·골프장·연습장 **171곳**을 Leaflet 멀티핀 지도로 한눈에 보는 모바일 퍼스트 웹앱입니다.
GitHub Pages: https://kythaha7-dotcom.github.io/hcm-map/

## 주요 기능
- **멀티핀 지도**: Esri World Street Map + Leaflet(`detectRetina: true` → 아이폰 2x 레티나에서 한 단계 선명한 타일을 1:1 픽셀로 표시, 워터마크 없음) · 7개 카테고리 색상 원형 핀 171개 (선택 시 링 강조·표시 이름)
- **초기 뷰**: `zoom 11.5` · 중심 `[10.806, 106.718]` — 7군 남사이공 ~ 1군(벤탄) ~ 빈탄 ~ 타오디엔이 상단 패널·하단 시트 사이에 여유 있게 한눈에 보임 (기존 zoom 12에서 축소)
- **카테고리/시간 필터**: 전체·미슐랭·빕구르망·셀렉티드·일반·껌땀·골프·연습장 + 🌅 새벽 06~09시 + 🌙 심야 22시+
- **검색(악센트 무시)**: `pho`=`phở`, `com tam`=`cơm tấm`, `dang dung`=`đặng dung`
- **실시간 영업 상태**: `Asia/Ho_Chi_Minh` 기준 영업 중/종료/폐업/일시휴업 자동 계산
- **🏠 숙소 기준 핀**: 기본 `1군 벤탄`, 장소 상세에서 `내 숙소로 고정`(localStorage 유지) · 모든 장소에 `숙소에서 X.Xkm`(Haversine×1.3) · 위치 켜면 `내 위치에서 X.Xkm`
- **🚗 차량 시간 + 그랩 요금 추정**: `약 X분 · 그랩 약 X.X만동 (약 X,XXX원) · 추정` (기본 17,500동 + km당 13,000동 중간값, 100동≈5.1원)
- **⛳ 연습장 10곳 스펙 배지**: 기존 설명에서 확인된 사실만 (잔디타석·매트·야간조명·스윙분석 등)
- **🧭 원데이 루트 3코스 + 💰 비용 요약**: ① 빈탄(힘람) ② 7군(남사이공) ③ 1군 시내·맛집 — 실제 장소 4곳씩 번호 핀·폴리라인·스톱별 길찾기 · 코스 상단에 **🚗 그랩 합계 + 🍽️ Google 가격대(`pl`) 환산 1인 식대·카페 추정 + 💰 총 예상 비용(1/2/3/4인 토글: 그랩은 1대 공유·식대는 인원 배수, 모두 `추정`)** · 스톱별 1인 예상 지출 칩(가격대 없는 골프·연습장은 `가격대 미확인 · 현장 확인`으로 합산 제외 명시)
- **⭐ 찜한 곳 나만의 루트**: 찜한 곳이 2곳 이상이면 루트 목록에 버튼이 열리고, 숙소에서 가까운 순(최근접 이웃)으로 번호 핀·폴리라인·총 거리·그랩 합계·식대 추정·총 예상 비용을 표시
- **🏆 정복률 & 단계별 상 배지**: 상단 패널 스트립 + 상세 시트 — 미슐랭 X/6 · 골프 X/14 · 전체 X/171 진행바, `🥉 첫 발자국(1)` · `🥈 호치민 탐험가(10)` · `🥇 미식 마스터(25)` · `⭐ 미슐랭 정복(6/6)` · `⛳ 골프 투어 완주(14/14)` · `👑 호치민 전설(171/171)`. 찜(`hcm_{id}_star`)·가본 곳(`hcm_{id}_visited`)·획득 상(`hcm_tiers_v1`)·인원(`hcm_party_v1`)은 localStorage 유지
- **✨ 3단계 탭 이펙트**: ① 매 탭(찜·가본 곳·루트·길찾기 등) 미니 폭죽 스파클 12~16개 + 버튼 바운스 · ② 1/10/25곳 상 달성 시 컨페티 35개 + 상 배지 배너 · ③ 100% 정복(미슐랭 6/6·골프 14/14·전체 171/171) 시 다색 폭죽 84개 2연발 + 컨페티 2연발 + 골드 플래시 + 초대형 배너 (`prefers-reduced-motion` 존중)
- **📱 아이폰 홈 화면 앱**: `apple-mobile-web-app-capable`, `viewport-fit=cover`, `100dvh`, 상단 `env(safe-area-inset-top)` 패딩 + 상태바 배경(`.statusbar-fill`, black-translucent 흰 글자 대비), 하단 `env(safe-area-inset-bottom)`(바텀시트 peek·상세·토스트), 좌우 `env(safe-area-inset-left/right)`, manifest·apple-touch-icon

## 파일
- `index.html` — 단일 페이지 앱 (장소 데이터 인라인 포함)
- `vendor/leaflet.js`, `vendor/leaflet.css` — Leaflet 1.9.4 로컬 번들
- `manifest.json`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
- `places.json` — 원본 171곳 데이터 스냅샷
- `template.html`, `build.py` — 소스 템플릿과 빌드 스크립트
- `deploy.py` — GitHub Contents API 업로드 (`GITHUB_HCM_MAP_TOKEN`)
- `qa/qa.py` — Playwright QA (390×844 @2x, 157개 체크)

## 빌드 · QA
```bash
python3 build.py   # ../hcm-map-full/places.json → index.html
LD_LIBRARY_PATH=/workspace/tmp/sysroot/usr/lib/x86_64-linux-gnu python3 qa/qa.py
```
