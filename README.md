# 실시간 번역 (크롬 실시간 음성)

크롬의 연속 음성 인식(SpeechRecognition)으로 상대가 한 말을 듣고 바로 번역해 주는 **설치 없는 웹 페이지**입니다.

- 별도 서버(백엔드)가 없습니다. HTML/CSS/JS 한 파일이 전부입니다.
- 번역은 무료 [MyMemory](https://mymemory.translated.net/) API를 브라우저에서 바로 호출합니다.
- 한국어 발음(근사치)과 상황별 추천 답변 3개를 내장 생성기로 함께 보여줍니다.
- 음성 인식은 HTTPS에서만 동작하므로 GitHub Pages 주소로 열어 주세요.

## 사용 방법

1. Chrome에서 이 페이지를 엽니다: https://golden84-84.github.io/realtime-translate/
2. 마이크 버튼(🎤)을 누르고 마이크 권한을 허용합니다.
3. 상대의 말을 들으면 자동으로 번역되고, 아래에 추천 답변이 나옵니다.

## 파일

- `index.html` — 페이지 전체 (스타일·스크립트 포함)
