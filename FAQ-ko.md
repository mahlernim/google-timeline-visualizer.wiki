# 자주 묻는 질문

[[English|FAQ]] · **한국어** · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

## 타임라인 비주얼라이저는 어떤 데이터를 사용하나요?

Google 지도에서 내보낸 `Timeline.json`으로 이동 경로 영상을 만듭니다. Google 포토, 사진의 위치 정보, 휴대전화의 실시간 위치는 사용하지 않습니다.

## iPhone이나 iPad에서도 사용할 수 있나요?

네. 최신 브라우저에서 [웹 앱](https://ahn-lab.org/google-timeline-visualizer/)을 사용하세요. iPhone이나 iPad에서는 **Google 지도 → 프로필 사진 → 설정 → 개인 콘텐츠 → 타임라인 데이터 내보내기**에서 데이터를 내보낼 수 있습니다.

APK는 Android 전용이므로 Apple 기기에는 설치할 수 없습니다.

## Android에서는 무엇을 받아야 하나요?

[최신 릴리스](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)를 열고 이름이 `.apk`로 끝나는 파일 하나만 받으세요. 설치할 때 소스 코드 압축 파일이나 체크섬 파일은 필요하지 않습니다.

APK는 반드시 이 저장소에서만 받으세요.

## Google Play에서 검색되지 않는 이유는 무엇인가요?

아직 Google Play에서 공개 검색할 수 없습니다. GitHub 최신 릴리스에서 APK를 설치하세요. Android가 브라우저나 파일 앱에 알 수 없는 앱 설치 권한을 잠시 허용하라고 요청할 수 있습니다. 설치 후에는 이 권한을 다시 꺼도 됩니다.

Android 8.0 이상이 필요합니다.

## Timeline.json은 어떻게 내보내나요?

Android에서는 **휴대전화 설정 → 위치 → 위치 서비스 → 타임라인 → 타임라인 데이터 내보내기**로 이동하세요. 휴대전화에 따라 메뉴 이름이 다를 수 있습니다.

iPhone이나 iPad에서는 **Google 지도 → 프로필 사진 → 설정 → 개인 콘텐츠 → 타임라인 데이터 내보내기**로 이동하세요.

메뉴가 보이지 않으면 [Google 지도 타임라인 도움말](https://support.google.com/maps/answer/6258979?hl=ko)을 확인하세요.

## 타임라인이 비어 있거나 이전 여행이 보이지 않는 이유는 무엇인가요?

타임라인 비주얼라이저는 내보낸 파일에 이미 들어 있는 기록만 표시할 수 있습니다. Google 지도 타임라인이 꺼져 있던 기간의 위치를 복구할 수는 없습니다.

휴대전화를 바꾸거나 초기화한 뒤 기록이 사라졌다면 먼저 [Google 지도 타임라인 복원 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.ko.md)를 확인하세요. Google 지도에서 기록을 복원한 다음 새 JSON 파일을 내보내야 합니다.

## Apple 지도나 다른 위치 파일도 지원하나요?

현재는 지원하지 않습니다. Google 지도 타임라인 JSON 내보내기 파일만 사용할 수 있습니다. Apple 지도는 형식이 다릅니다. 중복 이슈를 만들지 말고 [Apple 지도 요청](https://github.com/mahlernim/google-timeline-visualizer/issues/100)을 확인하거나 댓글을 남겨 주세요.

## 위치 기록이 업로드되나요?

Android 앱은 선택한 JSON과 결과물을 휴대전화 안에서 처리합니다. 웹 앱은 브라우저 탭 안에서 처리합니다. Timeline JSON, 전체 경로, 제목, 영상 프레임, 완성된 영상은 개발자에게 업로드되지 않습니다.

배경 지도는 OpenStreetMap 데이터를 사용하는 CARTO에서 받습니다. 지도 타일 요청과 일반적인 네트워크 정보로 CARTO가 표시된 지도 영역을 알 수 있습니다. 웹 앱의 Cloudflare Web Analytics는 전체 방문 통계만 수집하며 타임라인 내용이나 경로 좌표는 포함하지 않습니다.

자세한 내용은 [Android 개인정보 보호 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.ko.md)와 [웹 개인정보 보호 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md)를 확인하세요.

## 집이나 직장 같은 비공개 장소를 숨길 수 있나요?

비공개 위치 기능을 시험하고 있지만 아직 일반 안정 버전에는 포함되지 않았습니다. 정식으로 제공되기 전에는 만든 영상이나 이미지를 공개하기 전에 반드시 내용을 확인하세요.

## 불러오기나 영상 만들기가 실패하면 어떻게 하나요?

1. [최신 릴리스](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)로 업데이트하세요.
2. 선택한 파일이 ZIP이나 다른 JSON이 아니라 Google 지도 타임라인 JSON 내보내기 파일인지 확인하세요.
3. 메모리가 적은 기기에서는 더 짧은 기간으로 시도하세요.
4. 앱 버전, Android 또는 브라우저 버전, 기기 모델, 대략적인 JSON 크기, 선택 기간, 정확한 오류 문구를 기록하세요.
5. [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)에서 먼저 질문하고, 반복 재현되는 문제라면 Issue를 열어 주세요.

전체 Timeline JSON을 첨부하거나 공개하지 마세요. 민감한 위치 기록이 들어 있습니다. 예제가 필요하다면 문제 재현에 필요한 구조만 남긴 작은 비식별 샘플을 사용하세요.

## 질문이나 기능 제안은 어디에 올리나요?

- 사용법과 도움 요청은 [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)를 이용하세요.
- 초기 아이디어는 [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas)에 올리세요.
- 반복 재현되는 버그나 구체적이고 검증 가능한 기능 작업은 [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues)를 이용하세요.

글을 올리기 전에 Wiki, Discussions, 열린 이슈와 닫힌 이슈를 검색해 주세요.
