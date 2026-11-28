# 펭귄 대작전 (Android)

WebView로 게임(`app/src/main/assets/index.html`)을 실행하는 안드로이드 앱 프로젝트입니다.

## APK 만드는 법

### 방법 1. GitHub Actions (PC에 설치할 것 없음)
1. 이 폴더 전체를 GitHub 저장소에 올립니다.
2. 저장소의 **Actions** 탭에서 `Build APK` 작업이 끝날 때까지 기다립니다 (약 3~5분).
3. 완료된 작업을 열고 **Artifacts**의 `PenguinWar-apk`를 내려받아 압축을 풀면 `PenguinWar.apk`가 나옵니다.

### 방법 2. Android Studio
1. Android Studio에서 이 폴더를 엽니다.
2. 메뉴 **Build → Build App Bundle(s) / APK(s) → Build APK(s)** 를 누릅니다.

## 폰에 설치
- APK 파일을 폰으로 옮겨 실행하고, "출처를 알 수 없는 앱 설치"를 허용하세요.
- 디버그 키로 서명되어 있어서 개인 설치용으로만 쓰세요. Play 스토어에 올리려면 본인 서명 키가 필요합니다.
