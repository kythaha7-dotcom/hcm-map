# 호치민 맛집·골프 지도 171곳

호치민 미슐랭·빕구르망·셀렉티드·껌땀·일반·골프장·연습장 **171곳**을 Leaflet 멀티핀 지도로 한눈에 보는 모바일 퍼스트 웹앱입니다.
GitHub Pages: https://kythaha7-dotcom.github.io/hcm-map/

## 주요 기능
- **멀티핀 지도**: OpenStreetMap 타일 + Leaflet, 7개 카테고리 색상 원형 핀 171개 (선택 시 링 강조·표시 이름)
- **카테고리/시간 필터**: 전체·미슐랭·빕구르망·셀렉티드·일반·껌땀·골프·연습장 + 🌅 새벽 06~09시 + 🌙 심야 22시+
- **검색(악센트 무시)**: `pho`=`phở`, `com tam`=`cơm tấm`, `dang dung`=`đặng dung`
- **실시간 영업 상태**: `Asia/Ho_Chi_Minh` 기준 영업 중/종료/폐업/일시휴업 자동 계산
- **🏠 숙소 기준 핀**: 기본 `1군 벤탄`, 장소 상세에서 `내 숙소로 고정`(localStorage 유지) · 모든 장소에 `숙소에서 X.Xkm`(Haversine×1.3) · 위치 켜면 `내 위치에서 X.Xkm`
- **🚗 차량 시간 + 그랩 요금 추정**: `약 X분 · 그랩 약 X.X만동 (약 X,XXX원) · 추정` (기본 17,500동 + km당 13,000동 중간값, 100동≈5.1원)
- **⛳ 연습장 10곳 스펙 배지**: 기존 설명에서 확인된 사실만 (잔디타석·매트·야간조명·스윙분석 등)
- **🧭 원데이 루트 3코스**: ① 빈탄(힘람) ② 7군(남사이공) ③ 1군 시내·맛집 — 실제 장소 4곳씩 번호 핀·폴리라인·스톱별 길찾기
- **아이폰 홈 화면 앱**: `apple-mobile-web-app-capable`, `100dvh`, safe-area, manifest·apple-touch-icon

## 파일
- `index.html` — 단일 페이지 앱 (장소 데이터 인라인 포함)
- `vendor/leaflet.js`, `vendor/leaflet.css` — Leaflet 1.9.4 로컬 번들
- `manifest.json`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
- `places.json` — 원본 171곳 데이터 스냅샷
- `template.html`, `build.py` — 소스 템플릿과 빌드 스크립트

## 빌드
```bash
python3 build.py   # ../hcm-map-full/places.json → index.html
```
