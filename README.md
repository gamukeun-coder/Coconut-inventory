# 코코넛 라이팅 재고관리 — 홈 화면 바로가기

코코넛 라이팅 재고관리 웹앱을 휴대폰 홈 화면에 로고 아이콘으로 추가해 쓰기 위한 GitHub Pages 패키지입니다.

- 바로가기 주소: https://gamukeun-coder.github.io/Coconut-inventory/
- 재고 앱 주소: https://script.google.com/macros/s/AKfycbzcCY4jXVPvoA24x1Grt_7-iNihciHdPeSIVNPeCg9cSwA_wZxbio6XDN4BHYcav4YG/exec

## 처음 한 번만

- **안드로이드 Chrome**: 주소를 연 뒤 우측 상단 `⋮ → 홈 화면에 추가` (또는 화면의 `홈 화면에 로고 앱으로 추가` 버튼)
- **아이폰 Safari**: 하단 `공유 → 홈 화면에 추가`

홈 화면 아이콘으로 열면 재고 앱으로 바로 이동합니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 안내 화면 + 홈 화면에서 열면 재고 앱으로 자동 이동 |
| `manifest.json` | 앱 이름, 테마 색상, 아이콘 설정 |
| `sw.js` | Chrome 설치 프롬프트용 서비스 워커 |
| `icon-512.png` / `icon-192.png` | 512·192px 라이트 아이콘 |
| `apple-touch-icon.png` | 180px 아이폰용 아이콘 |
