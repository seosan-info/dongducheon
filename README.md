# 동두천시 생활정보 — `dongducheon`

경기도 동두천시(8행정동 · 14법정동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/dongducheon/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 139곳 (약국 41 · 치과 29 · 한의원·한방 14 · 내과·가정의학과 10 · 병원·요양병원 9 · 정형외과·외과 9 · 일반의원 6 · 피부과·비뇨의학과·신경과 6 · 이비인후과 4 · 산부인과 3 · 소아청소년과 3 · 안과·기타 3 · 보건기관 1 · 종합병원·응급 1) | 카카오맵 동두천시 전수(8개 권역 × 29개 키워드 교차) + 건강보험심사평가원·E-Gen·카카오 진료시간 교차(panel3) |
| 🛒 마트·편의 | 146곳 (편의점 103 · 동네마트·식자재 31 · 전통시장 6 · 대형마트·슈퍼 3 · 생활·편의 3) | 카카오맵 + 동두천시 대형마트 의무휴업(매월 둘째·넷째 수요일) 조례 확인 |
| 💪 운동·체육 | 87곳 (헬스·PT 25 · 태권도·무예 25 · 공공체육·수영 15 · 골프 14 · 요가·필라테스 8) | 카카오맵 |
| 🛝 놀이터·키즈 | 44곳 (근린공원·놀이터 42 · 키즈카페 2) | 카카오맵 |
| 🚗 나들이 | 406곳 (1시간 227 · 1~2시간 176 · 2~3시간 3) | 카카오맵 여행 카테고리 68개 시·군·구 + OSRM 실제 도로 소요시간(동두천시청 출발, ×1.03 보정) + 대표 명소 90곳 직접 확인 |
| 🎉 축제·공연 | 7건 (공연 4 · 축제·행사 2 · 전시 1) | 동두천시 공지·문화관광, 니지모리스튜디오·니지모리갤러리 공식, 경기관광플랫폼, 동두천문화원 (2026-12-12 ~ 2027-03-01 창) |
| 🎁 내주변할인 | 48개 브랜드 · 89개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 동두천 매장 실측 |
| 🚌 버스노선표 | 34개 노선 · 2,405개 정류장 | 국토교통부 TAGO(동두천시 `31080`) 노선 목록 + 경기버스정보 공개자료(노선별 정류장 순서·좌표) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 0.9MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.DONGDUCHEON_CLINIC`, 139곳)
- `routes.json` — 노선·정류장(노선도 모달, 34개 노선)
- `guide/` — 주제별·동별 정적 SEO 페이지 15개(동 9곳), `sitemap.xml`(20 URL), `robots.txt`
- `banner.jpg` · `og.jpg` — 소요산 자재암 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다

## 빌드 (로컬 작업 폴더 `/workspace/ddc`)

```bash
python3 build/clinic_harvest.py 0 232        # 병의원·약국 수집(동두천 8개 권역 × 29개 키워드 + 시 전체 20개 키워드)
python3 build/panel_fetch.py                 # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py                # → dongducheon/data-clinic.js
python3 build/routes_gbis.py                 # → dongducheon/routes.json (TAGO 31080 + 경기버스정보)
python3 build/cat_harvest.py mart big,small,market,cvs,life ''
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial ''
python3 build/cat_harvest.py park play,kids ''
python3 build/tour_harvest.py 0 70           # 나들이 후보(3시간 권역 68곳)
python3 build/kids_build.py                  # OSRM 3시간 이내 선별
python3 build/kids_curate.py                 # 대표 명소 90곳 보강(동두천·경기북부·서울·인천·강원)
python3 build/events_build.py                # → raw/events_final.json
python3 build/deals_harvest.py 0 66          # 할인 브랜드 매장
python3 build/data_build.py                  # → dongducheon/index.html
cd dongducheon && python3 tools/gen_guide.py # guide/ + sitemap.xml
```

## 검증 (2026-12-12)

로컬 HTTP 서버 + 헤드리스 크로미움(390×844 · 1440×900)에서 9개 탭을 모두 눌렀고
콘솔 오류 0건, 가로 넘침 0px, `010` 휴대전화 번호 0건, `무료주차` 문구 0건입니다.
스크린샷은 `/workspace/동두천-사이트-구축-화면캡처/`에 있습니다.
