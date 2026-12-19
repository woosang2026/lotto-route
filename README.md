# 🍀 가는 길 로또 (로또루트) — iPhone 390px 웹앱 시안

출발지 → 도착지 **운전 경로를 따라가는 길에 들를 수 있는 로또 6/45 실제 판매점**을 찾아주는 웹앱 프로토타입입니다.
iPhone 390×844 세로 화면 기준이며, 최상단 `env(safe-area-inset-top)` 안전영역을 포함합니다.
**GitHub에는 아직 push하지 않았습니다.**

## 파일 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 앱 전체 (HTML + CSS + JS, 외부 라이브러리는 로컬 Leaflet만 사용) |
| `stores.json` | 실제 로또 6/45 판매점 9,039곳 데이터 (1.39MB, 오프라인 검색용 로컬 JSON) |
| `stores-data.js` | 같은 데이터를 `window.LOTTO_STORES`로 감싼 파일 — `file://`로 바로 열 때 / `fetch` 실패 시 폴백 |
| `vendor/leaflet/` | Leaflet 1.9.4 (BSD-2-Clause, `LICENSE.txt`) — CDN 없이 로컬 로드 |
| `fonts/PretendardVariable.woff2` | Pretendard 가변 폰트 (SIL OFL 1.1, `LICENSE.txt`) |
| `tools/fetch_stores.py` | 동행복권 공개 API에서 실제 판매점·1등 배출 이력을 다시 수집해 `stores.json`/`stores-data.js` 재생성 |
| `tools/flow_test.py` | 390×844 Playwright E2E 테스트 (81개 체크) |
| `tools/render_preview.py` | 미리보기 스크린샷 2장 생성 (`downloads/lotto-preview-home.png`, `downloads/lotto-preview-list.png`) |

## 실제 데이터 (지어낸 판매점 없음)

- **판매점 9,039곳**: 2026-12-19 동행복권(dhlottery.co.kr) 「복권 판매점 찾기」 공개 조회 API(`/prchsplcsrch/selectAdmst.do` → `/prchsplcsrch/selectLtShp.do`)에서 전국 16개 시·도 254개 시·군·구를 757페이지에 걸쳐 수집.
  - 필드: `id`(ltShpId), `name`, `lat`, `lng`, `addr`(도로명 주소), `tel`(있는 곳 3,634곳), `sido`, `sgg`, `dong`, `w1`(전체 1등 배출 횟수), `w1r`(최근 2년 1등 배출 횟수), `last`(마지막 1등 배출 회차)
  - 지역 분포: 경기 2,262 · 서울 1,611 · 경남 629 · 부산 591 · 전남광주 563 · 인천 513 · 충남 498 · 대구 435 · 경북 423 · 전북 314 · 충북 306 · 강원 266 · 대전 258 · 울산 218 · 제주 111 · 세종 41
  - **좌표 검증**: 9,039곳 전부 대한민국 영내(위도 33.22~38.50, 경도 124.72~130.91), 좌표 누락·중복 ID 0곳
- **1등 배출 이력**: 제262회~제1254회(2026-12-12 추첨) 990회차, 9,440건의 1등 배출 판매점 기록을 `ltShpId`로 집계. 3,284곳이 1회 이상 1등을 배출했고 최다 배출은 스파(노원구) 51회, 부일카서비스(부산 동구) 42회, 잠실매점(송파구) 22회 등.
  - 원천: 동행복권 「당첨 판매점 조회」 공개 데이터의 공개 CSV 미러(`https://cashlogy.kr/lotto/stores.csv`). dhlottery 당첨 판매점 API는 판매점 목록 크롤링 직후 일시적으로 응답을 막아(타임아웃) 미러 CSV로 집계했습니다. 미러에 없는 3회차(289·295·463)는 기록에서 빠져 있습니다. 현재 영업 중인 판매점 ID와 매칭되는 기록만 집계되며, 폐업·이전으로 매칭되지 않는 ID(1,358개)는 뺐습니다.
- `stores.json`은 `meta.columns` 순서의 배열 행(row) 형식으로 압축되어 있고, 앱은 HTTP에서는 `fetch('stores.json')`, `file://`에서는 `stores-data.js`를 사용합니다.

## 경로 · 지오코딩 (유료 키 불필요)

- **장소 검색/지오코딩**: OpenStreetMap **Nominatim** (`/search`, `format=jsonv2`, `countrycodes=kr`, `accept-language=ko`, CORS `*`).
  - 공용 서버 예절에 맞춰 요청을 **1.1초 간격으로 직렬화**하고, 결과를 `localStorage`에 7일 캐시합니다.
  - Nominatim 결과가 없으면(예: “모란역 1번출구”처럼 출구 번호가 붙은 검색어는 정리 후 재시도) **Photon** (`photon.komoot.io`, CORS `*`)을 폴백으로 사용합니다.
  - 입력 중 420ms 디바운스로 자동완성 목록을 보여주고, 목록을 탭하면 좌표를 확정합니다. 목록을 고르지 않고 `경로 찾기`/Enter를 누르면 입력어의 최상위 결과로 지오코딩합니다.
- **내 위치**: `navigator.geolocation` → Nominatim `/reverse`로 지명을 붙여 출발지를 채우고, 도착지가 있으면 바로 경로를 다시 계산합니다.
- **운전 경로**: OSRM 공개 서버 `https://router.project-osrm.org/route/v1/driving/{lng},{lat};{lng},{lat}?overview=full&geometries=geojson` (CORS `*`). 실제 도로 폴리라인·거리·예상 시간을 받습니다.
  - OSRM이 9초 안에 응답하지 않거나 `code !== "Ok"`이면 **대권(great-circle) 65점 직선 경로로 자동 폴백**하고 요약줄에 `직선 기준 경로`로 표시합니다. 이때도 2km 버퍼(위도 ±0.021°, 경도 ±0.027°) 안의 판매점을 같은 방식으로 계산합니다.
- **경로 이탈 거리 · 소요 거리 계산**:
  - 판매점에서 경로 폴리라인의 각 선분에 수선의 발을 내려 **수직 이탈 거리(off)** 와 **경로 누적 거리(along)** 를 구합니다(경위도를 출발점 기준 등각원통 근사 m 단위로 변환, 선분별 bbox로 빠르게 거름).
  - `출발지로부터 N km` = along, `경로에서 +Nm` = 왕복 들렀다 나오는 여분 **detour = 2 × off** (10m 단위 반올림).
  - 상단 필터 `500m 이내` / `1km 이내` / `2km 이내`는 **off ≤ 500/1000/2000m** 기준이며, 선택값은 `localStorage`에 유지됩니다.
- **정렬**: `명당 순`(기본, 전체 1등 배출 `w1` 내림차순 → 최근 2년 `w1r` → 가까운 순) / `가까운 순`(off 오름차순). 상단 카드와 지도 번호는 현재 정렬의 순번입니다.
- **지도 핀**: 상위 12곳까지, 경로 길이에 비례(경로의 10%, 0.6~30km)한 최소 간격으로 겹치지 않게 골라 번호를 표시합니다. 핀을 탭하면 목록 보기로 이동해 해당 카드로 스크롤합니다.

## 화면 · 디자인

- **60-30-10 다크 에메랄드-슬레이트**: 바탕 `#0a1210`(60%) · 카드 `#121e1a`/`#182721` + 화이트·슬레이트 텍스트(30%) · 에메랄드 `#10b981`(10%). 금색 `#fbbf24`는 **1등 당첨 명당 배지에만** 사용.
- 화면 흐름: 상단 브랜드/실제 판매점 수 배지 → 경로 카드(기본은 모란역→잠실역 샘플, `변경`으로 출발·도착 검색 + `내 위치` + `빠른 길` 프리셋/최근 검색) → 요약(거리·시간·1등 명당 수·경로 종류) → 이탈 범위 칩 + `지도|목록` 전환 → 지도(에메랄드 경로선 + 번호 핀 + 출발/도착 + 상단 1픽 카드) 또는 목록(카드마다 번호, `1등 당첨 명당 N회` 배지, `출발지로부터 N km`, `경로에서 +Nm`, 주소, 지도 버튼 3개).
- **1탭 길찾기 버튼**
  - **네이버지도**: `nmap://route/car?dlat={lat}&dlng={lng}&dname={name}&appname={앱 URL}` (앱 스킴, 공식 문서 형식). 앱이 없으면 1.3초 뒤 `https://map.naver.com/p/search/{이름 주소}`로 폴백.
  - **카카오내비**: `https://map.kakao.com/link/to/{이름},{lat},{lng}` (카카오 공식 지도 링크 — 카카오내비는 공개 URL 스킴을 지원하지 않아 카카오맵 공식 링크로 연결).
  - **티맵**: `tmap://route?goalname={name}&goalx={lng}&goaly={lat}` (x=경도, y=위도). 앱이 없으면 토스트 안내.
- 지도 타일: Esri Dark Gray Canvas(Base+Reference, 키 불필요)에 CSS 필터로 다크 틴트. (원래 검토한 CartoDB `dark_all`은 2026-12 현재 타일에 “API KEY REQUIRED” 워터마크가 찍혀 키 없는 공개 타일인 Esri Dark Gray로 바꿨습니다.) Leaflet 1.9.4 로컬 번들.
- 좌표/타일은 Leaflet 기본 규격대로 출처(© Esri, HERE, Garmin, © OpenStreetMap contributors)를 표기합니다.

## 실행 · 검증

```bash
# 로컬 서버로 열기 (GitHub Pages와 같은 HTTP 환경)
python3 -m http.server 8000 -d lotto-route
# → http://localhost:8000/index.html  (또는 file:///workspace/lotto-route/index.html 로 직접 열어도 동작)

# 390×844 Playwright E2E (실제 데이터·실시간 Nominatim/OSRM 사용, 81개 체크)
python3 lotto-route/tools/flow_test.py

# 미리보기 스크린샷 2장 재생성 (390×844 @2x → 780×1688 PNG)
python3 lotto-route/tools/render_preview.py

# 데이터 재수집 (동행복권 판매점 API + 1등 배출 CSV → stores.json / stores-data.js)
python3 lotto-route/tools/fetch_stores.py
```

### flow_test.py가 확인하는 것 (2026-12-19 실행 결과: 81 passed / 0 failed)

1. 실제 판매점 데이터 9,039곳 로드, ID 유일성, 전 좌표 대한민국 영내, 1등 배출 이력 로드
2. 기본 경로 모란역→잠실역: Nominatim 실시간 지오코딩 → OSRM 실제 도로 경로(약 10.1km, 208점) → 1km 내 82곳 → 상단 1픽 `잠실매점 · 1등 당첨 명당 22회 · 출발지로부터 9.8 km · 경로에서 +250m` (off 127m × 2 = 254m → 10m 단위 반올림)
3. 지도: Esri 다크 타일 로드, `#10b981` 경로선, 출발/도착 점과 범례, 번호 핀(1~12, 1번 강조), 상단 1픽 카드·배지·주소
4. 이탈 범위 500m → 1km → 2km 필터 결과가 모두 해당 거리 이내이고 개수·라벨·핀 갱신
5. `명당 순`(w1 내림차순)·`가까운 순`(off 오름차순) 정렬, 목록 카드 수·번호·주소
6. 카드마다 네이버지도/카카오내비/티맵 링크의 스킴·좌표·이름·앱 파라미터 정확성
7. 새 경로 검색: `성남 모란` → 자동완성 선택 → `강남역` → 자동완성 선택 → OSRM 15.8km 재계산, 지도 재핏, 최근 검색 저장
8. `내 위치`(판교 좌표 목 위치): 역지오코딩 라벨(`카카오 판교오피스`)·좌표 반영 후 경로 재계산
9. OSRM 장애 시뮬레이션(`code:NoRoute`) → 대권 65점 폴백, `직선 기준 경로` 표시, 판매점 검색 계속 동작
10. 390px 가로 넘침 없음, 콘솔 에러 0, 실패 HTTP 응답 0

## 이번 시안에서 하지 않은 것

- GitHub push / 배포 / 로그인·서버 동기화 / 실시간 교통·길찾기 API(유료) / 로또 구매·번호 생성 기능.
- 1등 이력은 공개 CSV 미러 기준이라 최신 회차(제1254회)까지이며, dhlottery 당첨 판매점 API가 다시 열리면 `fetch_stores.py`의 `fetch_winners()` 경로로 교체할 수 있습니다.
