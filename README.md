# Phantomancer 한국어 패치

Cloudgear Games의 **Phantomancer**를 한국어로 플레이할 수 있는 비공식 팬 패치입니다. Phantomancer는 카드를 모아 덱을 짜고 팬텀을 소환해 싸우는 덱 빌딩 로그라이트입니다. [Steam에서 게임 보기](https://store.steampowered.com/app/3442280/Phantomancer/)

**[최신 패치 다운로드](https://github.com/iode12/Phantomancer-Korean-Patch/releases/latest)**

## 한글화 범위

게임 현지화 테이블 28개의 문구 1,745개와 일부 화면 고정 문구를 번역했습니다.

- 제목 화면, 설정, 도감, 지도, 상점 및 전투 UI
- 카드 이름과 효과, 상태 효과, 적 이름 및 행동 안내
- 튜토리얼, 이벤트와 상인 대사, 프롤로그 및 회상

튜토리얼의 예시 이미지에는 일본어가 들어 있습니다. 게임의 영어 슬롯을 사용하며, 패치 적용 후 언어 목록에서 해당 슬롯이 **한국어**로 표시됩니다.

## 지원 환경

| 항목 | 지원 기준 |
| --- | --- |
| 플랫폼 | Windows 64비트, Steam판 |
| 게임 버전 | 1.2.0, Steam 빌드 25989220 |
| 패치 버전 | 0.1.2 |

설치 프로그램이 게임 파일을 검사해 지원 빌드인지 확인합니다. Windows 기본 글꼴 **맑은 고딕**을 사용하며, ZIP에 BepInEx 로더가 포함되어 있습니다.

## 설치 및 업데이트

1. 게임을 종료합니다.
2. [Releases](https://github.com/iode12/Phantomancer-Korean-Patch/releases/latest)의 **Assets**에서 `Phantomancer_Korean_Patch_v0.1.2.zip`을 내려받아 전부 압축 해제합니다.
3. `Install.cmd`를 실행합니다. Steam 설치 경로를 자동으로 찾습니다. 경로를 묻는다면 `Phantomancer.exe`가 있는 폴더를 입력하세요.
4. Steam에서 게임을 실행하고 **설정 → 언어 → 한국어**를 선택하세요. 일본어 화면에서는 **設定 → 言語 → 한국어**입니다.

이전 패치도 같은 절차로 업데이트할 수 있습니다. 게임 폴더에 파일을 복사하는 도중 액세스 거부 메시지가 뜨면 `Install.cmd`를 관리자 권한으로 실행하세요. 다른 버전의 로더가 설치되어 있으면 설치 프로그램에 충돌 파일의 이름이 표시됩니다.

## 제거 및 문의

- 게임을 종료한 뒤 압축을 풀었던 폴더에서 `Uninstall.cmd`를 실행하면 영어 표시로 돌아갑니다. BepInEx는 다른 모드에서도 사용할 수 있습니다.
- 오류를 제보할 때는 게임과 패치 버전, 재현 순서, 문제 화면을 [Issues](https://github.com/iode12/Phantomancer-Korean-Patch/issues)에 남겨 주세요. 실행 오류라면 게임 폴더의 `BepInEx/LogOutput.log`에서 관련 오류 줄과 앞뒤 몇 줄을 첨부해 주세요.

## 제3자 구성 요소

배포 ZIP에는 [BepInEx 5.4.23.5 Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5)와 라이선스 고지가 포함되어 있습니다. 로더의 소스와 구성 요소의 라이선스는 [BepInEx 프로젝트](https://github.com/BepInEx/BepInEx/tree/v5.4.23.5)에서 확인할 수 있습니다.
