# Attendance Check

Apps with attendance checking features.

- Flutter 3.47.7
- Dart 3.13.5

## Preparation

- Issuance of Google API for using Google Maps within the Google Cloud Platform.
- Detailed location native permissions settings.

## Key Components

- GoogleMap
- Geolocator
- Expanded
- FutureBuilder
- Marker
- Circle
- Dialog

## Additional Components

- Class
- SendData
- TextEditingController
- SharedPreferences
- SnackBar
- Form
- UserAccountsDrawerHeader
- TextFormField

## Plugin

- geolocator: ^14.1.2
- google_maps_flutter: ^2.19.0
- http: ^1.6.0
- intl: ^0.20.3
- shared_preferences: ^2.5.6

## Features

- Implementing a map screen using Google Maps
- Show current location on the map
    -  Pre-set radius display
- Press the button to go to the current location
- Press the button to open the material-type notification dialog
- If the location allows attendance, display the attendance button in the dialog
- Hide the attendance check button in the dialog if the location is uncheckable
- Pressing the attendance check button sends the attendance information to the server for storage
- You can register your name and email on the personal settings page

## 기능

- 구글 지도를 활용해서 지도 화면 구현
- 지도에 현재 위치 표현
    - 미리 설정한 반경 표시
- 버튼을 누르면 현재 위치로 이동
- 버튼을 누르면 머터리얼 형식의 알림 다이얼로그 실행
- 출석체크 가능한 위치라면 다이얼로그에서 출석체크 버튼 노출
- 출석체크 불가능한 위치라면 다이얼로그에서 출석체크 버튼 숨김
- 출석체크 버튼을 누르면 출근 정보를 서버로 보내서 저장
- 개인 설정 페이지에서 이름 및 이메일 등록 가능