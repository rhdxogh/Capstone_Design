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

> **대학교 캡스톤디자인 팀 프로젝트**  
> 야구 입문자와 기존 팬이 경기 일정, 구장 정보, 날씨, 뉴스 및 직관 기록을 한곳에서 확인하도록 돕는 애플리케이션입니다.

## 📌 프로젝트 소개

야구장 직관을 준비할 때 경기 정보, 구장별 좌석, 이동 및 날씨 등 필요한 정보를 여러 곳에서 확인해야 하는 불편함에 착안해 개발했습니다. 응원 구단에 맞춘 UI와 뉴스, 구장 안내, 개인 기록 및 커뮤니티를 통합하는 것을 목표로 합니다.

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

## 🖼️ 실행 화면

실제 앱 실행 화면은 추후 추가할 예정입니다. 화면을 게시할 때는 계정·개인정보를 가린 캡처를 사용합니다.

| 홈 | 구장 | 날씨 | 커뮤니티 | 마이 |
| --- | --- | --- | --- | --- |
| 이미지 준비 중 | 이미지 준비 중 | 이미지 준비 중 | 이미지 준비 중 | 이미지 준비 중 |

## 🛠️ 기술 스택

| 분야 | 기술 | 사용 목적 |
| --- | --- | --- |
| 클라이언트 | Flutter, Dart | Android·iOS를 고려한 UI 개발 |
| 인증·데이터 | Firebase Authentication, Cloud Firestore | 계정 인증, 사용자 정보·게시글·기록 등의 데이터 연동 |
| 뉴스 | Naver Search API | 구단 뉴스 검색 |
| 날씨 | OpenWeather API | 구장 위치 기반 날씨 및 예보 |
| 로컬 리소스 | CSV, Flutter assets | 구장·일정·좌석 등 데이터와 이미지 |
| 협업 | Git, GitHub | 팀 단위 소스 버전 관리 |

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

## 🤝 팀 프로젝트 및 기여

대학교 캡스톤디자인 팀 프로젝트입니다. 개인 기여 내용과 역할 구분은 팀원 확인 후 업데이트할 예정입니다.

---

<sub>이 README는 현재 저장소 코드 기반으로 정리한 문서입니다. 추가 검증이 필요한 기능은 구현 완료/운영 보장으로 단정하지 않았습니다.</sub>
