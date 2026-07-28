# Tokeni Bar

Tokeni Bar는 AI 코딩 에이전트의 토큰·쿼터 상태를 메뉴바에서 확인하고,
검증된 토큰 사용량으로 다섯 종류의 픽셀 펫을 키우는 macOS 앱입니다.

확인할 수 없는 쿼터나 비용은 추정하지 않고 **사용 불가** 또는 **오래됨**으로
표시합니다. 프롬프트, 응답, 인증 토큰과 쿠키는 저장하지 않습니다.

## 빠른 설치

```bash
brew install --formula 90ms/tap/tokeni-bar
tokeni-bar --install-app
tokeni-bar
```

macOS 14 Sonoma 이상과 최신 Xcode Command Line Tools가 필요합니다.

## 주요 기능

- Codex, Claude Code, Grok, Gemini CLI와 OpenCode 사용량을 한곳에서 확인
- 가장 낮은 쿼터, 선택한 제공자, 월 예상 비용 또는 펫 상태를 메뉴바에 표시
- 부화·진화할 에너지가 모이면 메뉴바 앱 아이콘에 준비 뱃지 표시
- 제공자별 핵심 쿼터를 카드로 요약하고 추가 쿼터·토큰·비용·출처는 상세 보기로 제공
- 최근 24시간·7일·30일의 로컬 사용량 기록
- 성장 단계, 종류, 등급, 도감, 출석과 별조각을 포함한 Tokeni 펫
- 모든 데스크톱 위에 배치할 수 있는 선택형 플로팅 펫

## 메뉴바 팝오버

팝오버의 헤더와 하단 액션은 고정되고 제공자 및 펫 영역만 스크롤됩니다.
제공자 카드는 첫 번째 핵심 쿼터와 초기화 시각을 먼저 보여주며
**상세 보기**에서 나머지 쿼터, 토큰, API 환산 참고 비용, 데이터 출처와
갱신 시각을 확인할 수 있습니다.

하단에서는 사용량 기록을 바로 열 수 있고 설정과 종료에 접근할 수 있습니다.

## 화면 위 펫

**설정 → Tokeni → 화면 위에 펫 표시**에서 플로팅 펫을 활성화할 수 있습니다.

- 작게·보통·크게 중 크기 선택
- 드래그한 위치 저장
- 위치 잠금과 마우스 클릭 통과
- 위치 초기화 및 모니터 구성 변경 시 화면 안으로 복구
- 모든 데스크톱 Space와 지원되는 전체화면 앱에 표시

## 문서

- [한국어 README](https://github.com/90ms/tokeni-bar/blob/main/README.md)
- [English README](https://github.com/90ms/tokeni-bar/blob/main/README.en.md)
- [사용량 표시와 성장 집계](https://github.com/90ms/tokeni-bar/blob/main/docs/usage.ko.md)
- [Usage display and growth accounting](https://github.com/90ms/tokeni-bar/blob/main/docs/usage.md)
- [Tokeni 펫 성장과 도감](https://github.com/90ms/tokeni-bar/blob/main/docs/bytebot.ko.md)
- [Tokeni pet growth and collection](https://github.com/90ms/tokeni-bar/blob/main/docs/bytebot.md)
- [Homebrew 설치·업데이트·이전 안내](https://github.com/90ms/tokeni-bar/blob/main/docs/HOMEBREW.ko.md)
- [Homebrew installation and migration](https://github.com/90ms/tokeni-bar/blob/main/docs/HOMEBREW.md)

## 개인정보 보호

사용량 기록, 펫 상태와 화면 위 펫 설정은 Mac에만 저장됩니다. 펫 및 보상
상태에는 제공자 이름, 원본 토큰 합계, 프롬프트 또는 응답 내용을 넣지 않습니다.
분석 도구나 원격 게임 서버도 사용하지 않습니다.

문제 제보와 기능 제안은
[GitHub Issues](https://github.com/90ms/tokeni-bar/issues)를 이용해 주세요.
