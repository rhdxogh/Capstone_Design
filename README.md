<div align="center">

# ⚾ 직관메이트 (Jikgwan Mate)

### 야구장에 가기 전부터 직관 기록까지, 야구 팬을 위한 모바일 앱

Flutter · Firebase · KBO 경기/구장 정보 · 구단 뉴스 · 날씨

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)

</div>

> 야구 입문자와 기존 팬이 경기 일정, 구장 정보, 날씨, 뉴스 및 직관 기록을 한곳에서 확인하도록 돕는 **iOS / Android 크로스플랫폼 애플리케이션**입니다.

## 📌 프로젝트 소개

야구장 직관을 준비할 때 **좌석 후기, 구장 먹거리, 날씨, 경기 정보**가 여러 커뮤니티와 SNS에 흩어져 있다는 문제에서 출발했습니다. **'야구장 직관에 필요한 정보만 한 번에 담아 제공하자'**는 목표로, 응원 구단에 맞춘 UI부터 경기 정보·구장 후기·날씨·커뮤니티·직관 기록까지 한 앱에 담았습니다.

### 프로젝트가 해결하려는 문제

- **정보 파편화:** 좌석·먹거리 후기와 경기 정보가 여러 서비스에 분산
- **처음 방문하는 관람객의 진입 장벽:** 구장별 편의 정보 탐색의 어려움
- **개인화 부족:** 응원팀 정보와 자신의 직관 기록을 따로 관리해야 하는 번거로움

## ✨ 주요 기능

| 영역 | 기능 | 구현 참고 |
| --- | --- | --- |
| 계정 및 개인화 | 이메일·Google 로그인, 신규 사용자 닉네임·응원 구단 설정, 프로필 관리 | `lib/screens/login_screen.dart`, `lib/screens/auth_gate.dart`, `lib/screens/settings_screen.dart` |
| 홈 / 경기 | 응원 구단 중심의 경기 카드, 경기 일정·결과 관련 화면 | `lib/screens/tabs/home_tab.dart`, `lib/screens/lineup_screen.dart` |
| 구장 안내 | 야구장 정보, 좌석 구역/시야, 먹거리·교통 안내 | `lib/screens/tabs/stadium_tab.dart`, `lib/screens/seat_guide_screen.dart`, `lib/screens/food_guide_screen.dart`, `lib/screens/traffic_guide_screen.dart` |
| 뉴스 | Naver 뉴스 검색 API 기반 구단 뉴스, 검색어별 결과 취합과 기사 표시 | `lib/services/naver_news_service.dart`, `lib/screens/team_news_screen.dart` |
| 날씨 | 구장별 현재 날씨·예보, 날씨 상세/지도 화면 | `lib/services/weather_service.dart`, `lib/screens/tabs/weather_tab.dart` |
| 기록 및 커뮤니티 | 직관 기록 확인, 리뷰·게시글 관리 및 팬 커뮤니티 | `lib/screens/tabs/my_tab.dart`, `lib/screens/tabs/community_tab.dart` |

**안내:** 일부 정보의 갱신 시점과 정확도는 외부 API 및 데이터 소스에 따라 달라집니다.

## 📱 실행 화면 (졸업작품 발표 PPT 기준)

아래 스크린샷은 졸업작품 발표 PPT **4~10페이지**에서 추출한 앱 화면입니다.

| 홈 | 경기 상세 | 좌석 후기 | 식음매장 후기 |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/home.jpg" width="175" alt="홈 화면"> | <img src="docs/screenshots/game.jpg" width="175" alt="경기 상세 화면"> | <img src="docs/screenshots/seat-review.jpg" width="175" alt="좌석 후기 화면"> | <img src="docs/screenshots/food-review.jpg" width="175" alt="식음매장 후기 화면"> |

| 날씨 | 커뮤니티 | 마이페이지 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/weather.jpg" width="175" alt="날씨 화면"> | <img src="docs/screenshots/community.jpg" width="175" alt="커뮤니티 화면"> | <img src="docs/screenshots/mypage.jpg" width="175" alt="마이페이지 화면"> |

## 🛠️ 기술 스택 및 시스템 구성

PPT **11페이지(작품 구현)**의 구성도를 참고하되, 현재 저장소에서 확인되는 구현을 기준으로 정리했습니다.

| 구분 | 기술 | 활용 방식 |
| --- | --- | --- |
| **Client** | **Flutter / Dart** | iOS·Android 공통 UI 및 앱 기능 개발 |
| **Authentication** | **Firebase Authentication** | 이메일 및 Google 계정 인증 등 |
| **Database** | **Cloud Firestore** | 사용자·커뮤니티·직관 기록, 경기 데이터 연동 |
| **News API** | **Naver Search API** | 구단별 뉴스 검색, 결과 가공·표시 |
| **Weather API** | **OpenWeather API** | 전국 야구장 현재 날씨 및 예보 |
| **Local data** | **CSV / Flutter Assets** | 경기 일정, 구장·좌석·먹거리 자료 관리 |
| **Version control** | **Git / GitHub** | 소스 버전 관리 |

### 발표 자료에 기재된 추가 아키텍처

발표 PPT에는 **Node.js, Firebase Cloud Functions, GitHub Actions, 기상청 API**도 시스템 구성 요소로 표기되어 있습니다. 다만 현재 공개 브랜치에서 해당 서버 함수·자동화 워크플로의 실행 코드는 확인되지 않아, 위의 **코드로 확인된 기술 목록과 별도로 구분**했습니다.

### 데이터 흐름

```text
사용자 (iOS / Android)
        │
        ▼
   Flutter App
        ├── Firebase Authentication  → 로그인 및 인증
        ├── Cloud Firestore          → 사용자·경기·커뮤니티 데이터
        ├── Naver Search API         → 구단 뉴스
        ├── OpenWeather API          → 구장별 날씨
        └── CSV / Assets             → 일정·좌석·구장 안내
```

## 🧭 프로젝트 구조

```text
lib/
├── config/          # 외부 서비스 설정 (민감정보 주의)
├── data/            # 앱 내 데이터 정의
├── models/          # 데이터 모델
├── screens/
│   └── tabs/        # 홈 / 구장 / 날씨 / 커뮤니티 / 마이
├── services/        # 인증, 뉴스, 날씨 서비스
├── widgets/         # 재사용 UI 컴포넌트
├── team_theme.dart  # 응원 구단별 테마
└── main.dart        # 앱 진입점
assets/
└── data/            # 경기, 구장, 좌석 등 CSV
docs/                # 프로젝트 데이터 및 참고 문서
```

## 🔍 QA 관점에서 살펴볼 수 있는 주요 검증 항목

앱 개발 중 드러났던 조건별 동작 차이를 바탕으로 검증 항목을 분리했습니다.

- 로그인 유형별(이메일/Google) 프로필 초기화와 비밀번호 변경 메뉴 분기
- 신규 사용자/기존 사용자의 닉네임 및 응원 구단 유지
- 구단별 뉴스 관련성과 최신순 정렬, 중복·빈 목록·네트워크 오류 처리
- Android와 iOS 환경에서 인증 동작 차이
- Firestore 데이터 갱신 및 구장/날씨/기록 UI의 데이터 표시

테스트 항목과 결함 사례는 프로젝트 진행 중 추가로 검증하고 기록할 예정입니다.

> 문서의 테스트 항목은 **검증 계획/재현 가이드**이며, 자동 테스트 통과나 모든 플랫폼에서의 검증 완료를 의미하지 않습니다.

## ▶️ 개발 환경에서 실행하기

1. [Flutter SDK](https://docs.flutter.dev/get-started/install), Android Studio(또는 iOS의 경우 macOS + Xcode)를 준비합니다.
2. `flutter pub get`으로 의존성을 설치합니다.
3. Firebase 프로젝트에 각 플랫폼 앱을 등록하고 올바른 구성 파일을 적용합니다.
4. 별도로 발급받은 API 인증 정보를 준비합니다. 저장소에 키/비밀 값을 커밋하지 마세요.
5. `flutter run`으로 실행합니다.

**보안 주의:** 현재 저장소에 API Client Secret을 코드에 직접 포함한 부분이 확인되어 있습니다. 공개된 키의 폐기·재발급 및 안전한 서버 측 관리로의 이전이 필요합니다. 앱 식별자와 비밀 키는 구분하여 관리해야 합니다.

---

<sub>이 README는 현재 저장소 코드 기반으로 정리한 문서입니다. 추가 검증이 필요한 기능은 구현 완료/운영 보장으로 단정하지 않았습니다.</sub>
