# 잇다경주

컴퓨터공학기초설계 팀 프로젝트. 경주 방문지와 주변 맛집을 탐색하고 여행 동선을 저장하는 Android 앱입니다.

## 빌드

[소스 ZIP](ITDA-Gyeongju-source-only.zip)을 풀고, Android Studio에서 압축을 푼 폴더를 연 뒤 Android SDK 37을 설치한 후 Debug로 빌드하세요. Android 8.0 이상을 지원합니다.

카카오 연동에는 본인의 `KAKAO_NATIVE_APP_KEY`와 `KAKAO_REST_API_KEY`가 필요합니다. 프로젝트의 `local.properties` 또는 환경 변수로 설정하세요. 네이티브 지도 사용에는 패키지 `com.itda.gyeongju`와 해당 빌드의 서명 키 해시를 카카오에 등록해야 합니다.

## 매장 및 지도 데이터

공개 소스에는 매장 DB, 영업시간, 사진 URL, 지도 경계 데이터가 포함되지 않습니다. 매장 추천을 실행하려면 사용할 권한이 있는 데이터를 `app/src/main/assets/catalog/places.csv`와 `app/src/main/assets/catalog/hours.csv`에 추가하세요. 탐색 지도 경계는 `app/src/main/assets/maps/gyeongju-boundary.geojson`에서 읽습니다.
