# Tokeni Bar

Tokeni Bar는 AI 코딩 에이전트의 토큰·쿼터 상태를 메뉴바에서 확인하고, 검증된
토큰 사용량으로 세 세대 열다섯 종의 픽셀 펫을 발견하고 키우는 macOS 앱입니다.
검증된 Windows portable ZIP도 macOS 파일과 함께 GitHub Release에 게시합니다.

제품 설명과 사용 문서의 기준은
[Tokeni Bar 본 저장소](https://github.com/90ms/tokeni-bar)입니다. 이 Wiki는 최신
문서를 찾기 위한 입구로만 사용하며, 기능 설명은 저장소 문서를 따릅니다.

## 설치

macOS (Homebrew):

```bash
brew install --formula 90ms/tap/tokeni-bar
tokeni-bar --install-app
tokeni-bar
```

macOS 14 Sonoma 이상과 최신 Xcode Command Line Tools가 필요합니다. Homebrew가
신뢰를 요구하면 `brew trust --formula 90ms/tap/tokeni-bar`로 이 Formula만
신뢰합니다.

Windows: [GitHub Releases](https://github.com/90ms/tokeni-bar/releases)에서
portable ZIP을 내려받습니다. 서명된 설치 프로그램은 아직 배포하지 않습니다.
자세한 내용은 [Windows 사용자 안내](https://github.com/90ms/tokeni-bar/blob/main/docs/WINDOWS_USER_GUIDE.ko.md)를 참고하세요.

## 문서

- [전체 문서 목차](https://github.com/90ms/tokeni-bar/blob/main/docs/README.md)
- [한국어 README](https://github.com/90ms/tokeni-bar/blob/main/README.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/README.en.md)

### 사용자 문서

- [사용량 표시와 성장 집계](https://github.com/90ms/tokeni-bar/blob/main/docs/usage.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/usage.md)
- [Tokeni 펫 성장과 알 도감](https://github.com/90ms/tokeni-bar/blob/main/docs/bytebot.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/bytebot.md)
- [로컬 펫 팩 가져오기](https://github.com/90ms/tokeni-bar/blob/main/docs/COMPANION_PACKS.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/COMPANION_PACKS.md)
- [Homebrew 설치·업데이트·이전 안내](https://github.com/90ms/tokeni-bar/blob/main/docs/HOMEBREW.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/HOMEBREW.md)
- [Windows 사용자 안내](https://github.com/90ms/tokeni-bar/blob/main/docs/WINDOWS_USER_GUIDE.ko.md)

### 정책 문서

- [Tokeni 펫 시스템 정책](https://github.com/90ms/tokeni-bar/blob/main/docs/companion-policy.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/companion-policy.md)

### 개발 및 기여

- [릴리스 및 배포 절차](https://github.com/90ms/tokeni-bar/blob/main/docs/RELEASING.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/RELEASING.md)
- [AI 에이전트 스킬 및 작업 워크플로](https://github.com/90ms/tokeni-bar/blob/main/docs/AGENT_SKILLS.ko.md) · [English](https://github.com/90ms/tokeni-bar/blob/main/docs/AGENT_SKILLS.md)

## 제보와 릴리스

문제 제보와 기능 제안은 [GitHub Issues](https://github.com/90ms/tokeni-bar/issues),
새 버전과 변경 내역은 [GitHub Releases](https://github.com/90ms/tokeni-bar/releases)에서
확인할 수 있습니다.
