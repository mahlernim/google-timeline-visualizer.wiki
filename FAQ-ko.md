# 자주 묻는 질문

[[English|FAQ]] · **한국어** · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

- Android · [Google Play에서 MahlerLab의 Timeline Visualizer Original 설치](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone, iPad, 컴퓨터 · [웹 앱 열기](https://ahn-lab.org/google-timeline-visualizer/)

## 타임라인 비주얼라이저는 어떤 데이터를 사용하나요?

Google 지도에서 내보낸 `Timeline.json`이나 `location-history.json`으로 이동 경로 영상을 만듭니다. Google 포토, 사진의 위치 정보, 휴대전화의 실시간 위치는 사용하지 않습니다.

## iPhone, iPad, 컴퓨터에서도 사용할 수 있나요?

네. 별도 설치 없이 지원되는 브라우저에서 [웹 앱](https://ahn-lab.org/google-timeline-visualizer/)을 사용하세요. iPhone이나 iPad에서는 **Google 지도 → 프로필 사진 → 설정 → 개인 콘텐츠 → 타임라인 데이터 내보내기**에서 데이터를 내보내고 JSON을 파일 앱에 저장하세요. 컴퓨터에서 사용하려면 휴대전화에서 내보낸 JSON 파일을 컴퓨터로 옮긴 뒤 웹 앱에서 선택하세요.

iPhone과 iPad에서 MP4를 만들려면 H.264 인코딩을 지원하는 Safari 16.4 이상이 필요합니다. 영상을 만드는 동안 브라우저 탭을 열어 두세요. APK는 Android 전용입니다.

## Android에서는 무엇을 받아야 하나요?

[Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)에서 MahlerLab의 **Timeline Visualizer Original**을 설치하세요. Android 8.0 이상이 필요합니다. 기기와 국가의 지원 여부는 Google Play에서 확인할 수 있습니다.

APK를 직접 설치하려면 [GitHub 최신 릴리스](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)에서 이름이 `.apk`로 끝나는 파일 하나만 받으세요. 소스 코드 압축 파일이나 체크섬 파일은 설치에 필요하지 않습니다. APK는 반드시 이 저장소에서만 받으세요. APK를 직접 설치할 때에만 Android가 브라우저나 파일 앱에 알 수 없는 앱 설치 권한을 잠시 허용하라고 요청할 수 있습니다. 설치 후에는 이 권한을 다시 꺼도 됩니다.

## 원본 앱과 공식 웹사이트는 어떻게 확인하나요?

[Google Play의 원본 앱](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)은 **MahlerLab**이 제공하는 **Timeline Visualizer Original**입니다. 공식 웹사이트는 [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/)이며, 소스 저장소는 [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer)입니다.

같은 이름이나 비슷한 이름을 사용하는 다른 앱이나 웹사이트가 원본 프로젝트에서 제공하는 것은 아닐 수 있으므로 개발자와 주소를 확인하고 위 공식 링크를 이용하세요. 타임라인 비주얼라이저는 독립적인 앱이며 Google과 제휴 관계가 없고 Google의 보증을 받지 않습니다.

## Timeline.json은 어떻게 내보내나요?

Android에서는 **휴대전화 설정 → 위치 → 위치 서비스 → 타임라인 → 타임라인 데이터 내보내기**로 이동하세요. 휴대전화에 따라 메뉴 이름이 다를 수 있습니다.

iPhone이나 iPad에서는 **Google 지도 → 프로필 사진 → 설정 → 개인 콘텐츠 → 타임라인 데이터 내보내기**로 이동하세요.

메뉴가 보이지 않으면 [Google 지도 타임라인 도움말](https://support.google.com/maps/answer/6258979?hl=ko)을 확인하세요.

## 타임라인이 비어 있거나 이전 여행이 보이지 않는 이유는 무엇인가요?

타임라인 비주얼라이저는 불러온 타임라인 데이터에 들어 있는 기록만 표시할 수 있습니다. Android의 여행 기록에는 이전에 불러온 데이터가 남아 있을 수 있습니다. Google 지도 타임라인이 꺼져 있던 기간의 위치를 복구할 수는 없습니다.

휴대전화를 바꾸거나 초기화한 뒤 기록이 사라졌다면 먼저 [Google 지도 타임라인 복원 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.ko.md)를 확인하세요. Google 지도에서 기록을 복원한 다음 새 JSON 파일을 내보내야 합니다.

## Apple 지도나 다른 위치 파일도 지원하나요?

현재는 지원하지 않습니다. Google 지도 타임라인 JSON 내보내기 파일만 사용할 수 있습니다. Apple 지도는 형식이 다릅니다. 중복 이슈를 만들지 말고 [Apple 지도 요청](https://github.com/mahlernim/google-timeline-visualizer/issues/100)을 확인하거나 댓글을 남겨 주세요.

## 위치 기록이 업로드되나요?

Android 앱은 선택한 JSON과 결과물을 휴대전화 안에서 처리합니다. 웹 앱은 브라우저 탭 안에서 처리합니다. Timeline JSON, 전체 경로, 제목, 영상 프레임, 완성된 영상은 개발자에게 업로드되지 않습니다.

Android의 여행 기록은 불러온 여정을 이 기기의 앱 전용 저장소에 보관하며, Android 백업과 기기 간 전송에서 제외됩니다. 앱 저장공간을 지우거나 앱을 삭제하면 여행 기록도 삭제되므로, 다시 불러올 필요가 있다면 원본 내보내기 파일을 보관하세요.

배경 지도는 OpenStreetMap 데이터를 사용하는 CARTO에서 받습니다. 지도 타일 요청과 일반적인 네트워크 정보로 CARTO가 표시된 지도 영역을 알 수 있습니다. 웹 앱의 Cloudflare Web Analytics는 전체 방문 통계만 수집하며 타임라인 내용이나 경로 좌표는 포함하지 않습니다.

자세한 내용은 [Android 개인정보 보호 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.ko.md)와 [웹 개인정보 보호 안내](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md)를 확인하세요.

## 집이나 직장 같은 비공개 장소를 숨길 수 있나요?

현재 일반 안정 버전은 집, 직장 또는 다른 비공개 장소의 위치를 가려 주지 않습니다. Android와 웹 앱의 **날짜 숨기기** 옵션은 거리를 유지하면서 영상에 표시되는 날짜를 숨기지만, 제목을 바꾸거나 경로를 숨기지는 않습니다. 영상이나 이미지를 공개하기 전에 제목과 전체 경로를 반드시 확인하세요.

## 불러오기나 영상 만들기가 실패하면 어떻게 하나요?

1. Android 앱은 [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)에서 업데이트하거나, APK로 설치했다면 [GitHub 최신 릴리스](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)로 업데이트하세요. 웹 앱은 페이지를 새로고침한 뒤 파일을 다시 선택하세요.
2. 선택한 파일이 `Timeline.json`이나 `location-history.json`과 같은 Google 지도 타임라인 JSON 내보내기 파일인지 확인하세요. ZIP이나 타임라인과 관계없는 JSON 파일은 사용할 수 없습니다.
3. 불러오기는 성공했지만 영상 만들기가 실패한다면 더 짧은 기간으로 시도하세요. 특히 메모리가 적은 기기에서 도움이 될 수 있습니다.
4. 앱 버전, Android 또는 브라우저 버전, 기기 모델, 대략적인 JSON 크기, 선택 기간, 정확한 오류 문구를 기록하세요.
5. [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)에서 먼저 질문하고, 반복 재현되는 문제라면 Issue를 열어 주세요.

전체 Timeline JSON을 첨부하거나 공개하지 마세요. 민감한 위치 기록이 들어 있습니다. 예제가 필요하다면 문제 재현에 필요한 구조만 남긴 작은 비식별 샘플을 사용하세요.

## 질문이나 기능 제안은 어디에 올리나요?

- 사용법과 도움 요청은 [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a)를 이용하세요.
- 초기 아이디어는 [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas)에 올리세요.
- 반복 재현되는 버그나 구체적이고 검증 가능한 기능 작업은 [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues)를 이용하세요.

글을 올리기 전에 Wiki, Discussions, 열린 이슈와 닫힌 이슈를 검색해 주세요.
