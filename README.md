# 홍대 치이카와 토벌 지도

## GitHub Pages 배포
1. GitHub에서 새 **Public** 저장소를 `hongdae-chiikawa-map` 이름으로 생성합니다.
2. 저장소 최상위에 `index.html`을 업로드합니다.
3. **Settings → Pages → Build and deployment**에서 `Deploy from a branch`를 선택합니다.
4. Branch `main`, Folder `/(root)`를 선택하고 Save 합니다.
5. Pages 배포가 끝나면 `https://<GitHub사용자명>.github.io/hongdae-chiikawa-map/` 주소로 접속합니다.

GitHub Free에서는 저장소를 Public으로 만들어야 Pages를 무료로 사용할 수 있습니다. 저장소와 사이트는 공개됩니다. 민감한 정보는 올리지 마세요.

## 기능
- Leaflet + OpenStreetMap 지도
- Nominatim 주소 검색으로 매장 핀을 순차 로딩
- iPhone Safari HTTPS에서 Geolocation API GPS 추적
- Google Maps 도보 길찾기 연결
- 방문 완료 체크 및 브라우저 localStorage 저장

## 참고
- 지도 타일과 주소 검색은 인터넷 연결이 필요합니다.
- Nominatim 주소 검색은 순차 호출(초당 1회 미만)합니다.
- 주소 검색 결과는 건물 단위의 근사 위치일 수 있습니다. 실제 입구/층은 현장에서 확인하세요.
- 매장 운영/재고는 변동되므로 방문 전에 확인하세요.
