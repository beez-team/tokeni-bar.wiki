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
- 부화·진화할 에너지가 모이면 메뉴바 단색 상태 아이콘에 준비 뱃지 표시
- 제공자별 핵심 쿼터를 카드로 요약하고 추가 쿼터·토큰·비용·출처는 상세 보기로 제공
- 최근 24시간·7일·30일의 로컬 사용량 기록
- 성장 단계, 종류, 등급, 제공자별 성장 토큰, 도감과 출석을 포함한 Tokeni 펫
- 별조각으로 영구 해금하고 착용하는 세 가지 펫 꾸미기
- 모든 데스크톱 위에 배치할 수 있는 선택형 플로팅 펫

## 메뉴바 팝오버

팝오버의 헤더와 하단 액션은 고정되고 제공자 및 펫 영역만 스크롤됩니다.
제공자 카드는 첫 번째 핵심 쿼터와 초기화 시각을 먼저 보여주며
**상세 보기**에서 나머지 쿼터, 토큰, API 환산 참고 비용, 데이터 출처와
갱신 시각을 확인할 수 있습니다.

하단에서는 사용량 기록을 바로 열 수 있고 설정과 종료에 접근할 수 있습니다.

## 펫 성장과 제공자별 토큰

펫 도감의 **행동 에너지**에서는 오늘 성장에 반영된 토큰을 Codex, Claude Code
등 제공자별로 나누어 확인할 수 있습니다. 제공자별 숫자의 합계, 오늘 에너지
목표와 다음 에너지 1에 필요한 추가 토큰도 함께 표시됩니다.

완전한 일일 합계를 제공하지 않는 CLI는 Tokeni Bar가 확인한 세션·누적
증가분만 반영합니다. 신뢰할 수 있는 값이 아직 없으면 0으로 표시하지 않고
**확인 대기**로 구분합니다.

Codex의 계정 일일 사용량은 같은 계정의 여러 PC 사용량을 합산하지만 당일
버킷이 아직 없을 수 있습니다. 최근 3일 안에 도착한 최신 확정값은 원래 사용
날짜의 성장량으로 계산해 확인된 날 행동 에너지에 정산합니다. 팝오버와 도감은
**오늘 사용량 확정**, **오늘 집계 대기**, **오늘 정산**과 조회 오류를 구분합니다.

메뉴바 앱은 터미널보다 제한된 실행 경로를 사용할 수 있으므로 Homebrew뿐 아니라
`~/.local/bin`, Volta, asdf, Bun, mise, nvm과 fnm의 사용자 설치 위치에서도
Codex를 찾습니다. nvm/fnm 설치에서는 Codex와 같은 디렉터리의 `node`도 실행할
수 있도록 경로를 보완합니다. 조회 오류가 계속되면 터미널에서 `codex`를 한 번
실행해 로그인과 CLI 업데이트를 확인한 뒤 Tokeni Bar를 다시 시작하세요.

## 별조각 꾸미기

출석, 새로운 펫 발견, 성체 여정과 도감 달성으로 얻은 별조각은 펫 도감에서
영구 꾸미기를 구매하는 데 사용합니다.

| 꾸미기 | 가격 |
|---|---:|
| 반짝임 오라 | 별조각 60개 |
| 별 왕관 | 별조각 120개 |
| 밤하늘 링 | 별조각 200개 |

구매한 꾸미기는 자유롭게 착용하거나 해제할 수 있으며 메뉴 팝오버, 펫 도감,
설정 미리보기와 화면 위 펫에 함께 적용됩니다. 꾸미기는 성장 에너지, 등급,
진화 확률이나 보장에 영향을 주지 않습니다.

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
