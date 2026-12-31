# 동탄 3D 체이스 캠 타임어택

실제 동탄 도로(OpenStreetMap) **1.63km** 폐쇄 루프를 차 뒤에서 따라가는 3D 체이스 캠으로 달리는 1랩 타임어택 데모입니다. Three.js r160, 단일 `index.html`(외부 요청 0).

- 라이브: https://dhjo0824-arch.github.io/dongtan-car-3d/

## 조작

- **PC**: `WASD` / 방향키 조향·가속·후진, `Space` 브레이크, `R` 체크포인트 리셋, `Enter` 시작, `Esc` 모달 닫기
- **모바일**: 화면 하단 터치 버튼(◀ ▶ / 브레이크 ▼ / 가속 ▲)
- 저사양: 주소 끝에 `?q=low` (안티앨리어스 끄기, 그림자 축소)

## 구성

- 차종 3종(City-Mini · EV-Compact · Terrain-4WD), 체크포인트 6개, 미니맵, AI 교통 차량
- 점수는 완주 시간과 충돌 횟수로만 결정됩니다 (고스트·니어미스 등 별도 보너스 없음)
- 도로변 광고판·쿠폰은 모두 가상 예시이며 실제 상호·브랜드가 아닙니다
- 운전 중 조작 금지 · 주차된 상태에서만 플레이하세요

## 출처

- 도로·건물·녹지 데이터: © OpenStreetMap contributors (ODbL) — Overpass API 고정 스냅숏
- Three.js r160 (MIT License)
