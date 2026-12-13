<p align="center">
  <a href="https://dotorilab.github.io/JetDeck/">
    <img src="docs/banner.svg" alt="JetDeck: 흩어진 창 다섯 개를 작업 공간 한 개로 합치는 Jetson용 SSH 앱">
  </a>
</p>

<h1 align="center">JetDeck</h1>

<p align="center">
  <strong>Jetson · SSH · 터미널 · 원격 편집 · 시스템 모니터 · ROS2 · 시리얼을 한 창에 모은 임베디드 계측 워크벤치</strong><br>
  NVIDIA Jetson에 특화된 모든 리눅스 기기용 데스크톱 클라이언트. 기기에는 SSH 서버 외에 아무것도 설치하지 않습니다.
</p>

<p align="center">
  <a href="https://github.com/DotoriLab/JetDeck/releases/tag/v6.1.3"><img src="https://img.shields.io/badge/version-v6.1.3-35690E?style=flat-square" alt="버전 v6.1.3"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-1B1F29?style=flat-square" alt="Apache-2.0 라이선스"></a>
  <a href="https://dotorilab.github.io/JetDeck/"><img src="https://img.shields.io/badge/docs-dotorilab.github.io%2FJetDeck-256D9C?style=flat-square" alt="공식 사이트"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20x64%20%7C%20arm64-36444C?style=flat-square" alt="Windows, Linux x64, Linux arm64">
</p>

<p align="center">
  <a href="https://github.com/DotoriLab/JetDeck/releases/latest"><strong>다운로드 (v6.1.3)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dotorilab.github.io/JetDeck/"><strong>공식 사이트 · 화면 도감</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dotorilab.github.io/JetDeck/packs/"><strong>서명된 플러그인 모음</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/releases/v6.1.3.md"><strong>릴리스 노트</strong></a>
</p>

---

## 한눈에 보기

PuTTY, WinSCP, VS Code 원격, `jtop`, 시리얼 터미널 등 보드 하나를 다루기 위해 띄우던 창 다섯 개를 작업 공간 한 개로 합칩니다. 왼쪽에서 원격 파일을 열고, 가운데에서 코드를 편집하고 명령을 실행하며, 오른쪽에서 Jetson 상태를 실시간으로 계측합니다.

<p align="center">
  <img src="docs/images/workspace.png" alt="JetDeck 작업 공간: 왼쪽 탐색기, 가운데 편집기와 터미널, 오른쪽 시스템 모니터" width="900">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/hosts.png" alt="연결 관리 화면"><br><sub><strong>연결 관리</strong> · 호스트 저장, 온라인 표시, 주변 Device 자동 검색</sub></td>
    <td width="50%"><img src="docs/images/files.png" alt="파일 전송 화면"><br><sub><strong>파일 전송</strong> · 양쪽 폴더 목록, 끌어다 놓기, 동시 4개 전송</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/ros.png" alt="ROS2 도구 화면"><br><sub><strong>ROS2 도구</strong> · 토픽·노드, 실시간 echo·hz, launch·bag</sub></td>
    <td width="50%"><img src="docs/images/serial.png" alt="시리얼 콘솔 화면"><br><sub><strong>시리얼 콘솔</strong> · SSH가 안 될 때의 비상구, 자동 재연결</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/plugins.png" alt="플러그인 팩 화면"><br><sub><strong>플러그인 팩 (5.0~6.1)</strong> · 선언형 JSON 팩, 서명 모음, 권한 관리</sub></td>
    <td width="50%"><img src="docs/images/ai-read.png" alt="AI 터미널 읽기 승인 화면"><br><sub><strong>MCP · AI 승인</strong> · 위험 명령 허용 창, 비밀 값 자동 가림</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/diff.png" alt="원격 파일 비교 화면"><br><sub><strong>파일 비교 · 탭 복원</strong> · 기기 저장본과 나란히 비교</sub></td>
    <td width="50%"><img src="docs/images/device-manage.png" alt="기기 관리 화면"><br><sub><strong>기기 관리 · 점검</strong> · apt·디스크·전원·로그 4탭, 상태 알림</sub></td>
  </tr>
</table>

나머지 화면(포트 포워딩, 프로세스, 모니터 기록, 영상 입력 미리보기, 탐색기 배지, 테마 17종 등)은 **[공식 사이트](https://dotorilab.github.io/JetDeck/)**에서 확인할 수 있습니다.

---

## 주요 기능 (v6.1.3)

### 매일 쓰는 기본
- **터미널**: 다중 탭·화면 분할·스크롤백 한글 검색·로그 저장. 연결이 끊기면 탭을 유지한 채 자동 재연결합니다.
- **원격 편집기 (Monaco)**: 기기에 별도 서버를 설치하지 않습니다. 기기 저장본과 diff 비교, 재연결 시 열린 탭 복원을 지원합니다.
- **파일·폴더 전송 및 포트 포워딩**: 양쪽 목록 끌어다 놓기, 폴더 통째 전송(동시 4개), Jupyter·TensorBoard 프리셋과 로컬·원격·SOCKS5 포워딩.
- **개발 흐름**: 최대 4개 기기 분할 화면, `colcon`·`catkin_make` 빌드와 오류 줄 이동, 원격 파일 검색·바꾸기(`Ctrl+Shift+F`), 탐색기 Git 상태 표시, 스니펫, 설정 내보내기·가져오기(비밀번호 제외), 진단 정보 저장(비밀 값 가림).

### 상태 계측 · 기기 관리
- **시스템 모니터 & 여러 기기 대시보드**: 코어별 CPU, GPU, 메모리, 온도, 소비 전력, JetPack·CUDA 버전, 전원 모드 전환, Wake-on-LAN. 최근 1시간 그래프와 CSV 내보내기를 지원합니다.
- **서비스 · Docker · 기기 점검**: systemd 시작·정지·`journalctl` 실시간 로그, Docker 컨테이너·이미지 관리, 온도·Wi-Fi·SMART·실패 서비스 1분 주기 점검.
- **기기 관리 4탭**: apt 업데이트, 큰 폴더 분석·디스크 정리, 전원·부팅·예약 재부팅, 로그 보기(변경 작업은 확인 창과 명령 미리보기 제공).
- **SSH 키 마법사**: PC의 SSH 키를 생성·등록해 비밀번호 없는 접속을 한 번에 구성합니다.

### 로봇 · 하드웨어
- **ROS2 도구**: 토픽·노드 조회, 실시간 `echo`·`hz`, `launch` 실행, 서비스 호출, 파라미터 읽기·설정, `bag` 재생·녹화.
- **시리얼 콘솔**: 네트워크가 끊긴 보드의 디버그 UART에 포트와 보율(Jetson 기본 115200)만 골라 연결합니다.
- **영상 입력 미리보기 & 기기 화면**: V4L2 USB 카메라 실시간 확인, SSH 터널 기반 VNC 내장 뷰어(noVNC), 외부 VNC·RDP 실행, X11(`rviz2`·`rqt`) 포워딩.

### AI(MCP) · 플러그인 생태계 · 환경
- **MCP 연결**: Claude, Cursor, VS Code, Codex CLI, Gemini CLI 등이 기기에서 명령 실행·파일 편집·터미널 읽기(`read_terminal`)·상태 조회(`get_status`)를 수행합니다. 위험 명령과 터미널 읽기는 승인 창을 거치며 비밀처럼 보이는 값은 가립니다.
- **플러그인 팩 (v5.0 ~ v6.1.3)**: PC에서 임의 코드를 실행하지 않는 선언형 JSON 팩 구조입니다.
  - 명령·표·버튼(5.0), 실시간 로그·입력 폼(5.1), 시계열 센서 그래프(5.2), 탐색기 배지(5.3), ROS2 launch·bag 베타 팩(5.4)
  - Ed25519 서명 기반 앱 내 **모음**(5.5), 철회 팩 자동 끄기·업데이트 표시·신고·PR 제출(5.6)
  - 권한 선언 모델: `sftp.read`·`sftp.write`·`tunnel`(6.0), 이 PC 시리얼 포트 읽기 전용 권한 `serial.read` 및 공식 베타 `uart-log`(6.1, 일부 장치는 포트를 열 때 재시작 주의)
  - 보안 후속 수정(6.1.1~6.1.3): 보드 교체 감지, 속임 글자 차단, 터널 정리, 폴더 보기 2001개·10초 읽기 상한 적용
- **테마 17종 & 이중 언어**: 에센셜·컬러 무드·네온 사인·마스코트 17종 즉시 전환, 한국어 ↔ English 전환, 앱 내 업데이트 내용 보기.

---

## 빠른 시작 / 설치 방법

### 1. 다운로드 (`v6.1.3`)

[GitHub Releases](https://github.com/DotoriLab/JetDeck/releases/latest) 또는 [공식 사이트](https://dotorilab.github.io/JetDeck/#install)에서 운영체제에 맞는 패키지를 받습니다.

| 플랫폼 | 파일명 (`v6.1.3`) | 비고 |
|---|---|---|
| **Windows 10 / 11 (추천)** | `JetDeck-Setup-6.1.3.exe` | 설치판, 자동 업데이트 지원 |
| **Windows 포터블** | `JetDeck-6.1.3-portable.exe` | 설치 없이 바로 실행 |
| **Linux (x64)** | `JetDeck-6.1.3-x86_64.AppImage` | `chmod +x` 후 실행 |
| **Linux (arm64, Jetson 본체)** | `JetDeck-6.1.3-arm64.AppImage` | 젯슨 본체에서 직접 실행 시 |

```sh
# Linux (x64 / arm64) 실행 예시
chmod +x JetDeck-6.1.3-x86_64.AppImage && ./JetDeck-6.1.3-x86_64.AppImage
```

- **Windows SmartScreen**: "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다.
- **Linux AppImage**: 실행되지 않으면 `libfuse2` (Ubuntu 24.04는 `libfuse2t64`)를 설치합니다.
- **지원 기기**: NVIDIA Jetson은 전체 기능(`tegrastats`, 전원 모드, JetPack·CUDA), 라즈베리 파이·우분투 등 일반 리눅스는 터미널·편집·파일 전송·포트 포워딩·기본 모니터를 지원합니다. 기기 쪽 준비물은 SSH 서버뿐입니다.

### 2. 세 단계로 연결

1. **새 연결**에서 기기 IP(USB 직접 연결 시 `192.168.55.1`), 사용자 이름, 비밀번호 또는 SSH 키를 넣고 **저장 후 연결**을 누릅니다.
2. 최초 접속 시 **호스트 키 확인** 창에서 지문을 대조하고 **신뢰하고 연결**을 누릅니다.
3. 왼쪽에서 파일을 열고, 아래에서 명령을 실행하며, 오른쪽에서 상태를 확인합니다. 모든 기능은 `Ctrl+Shift+P` 명령 팔레트에 있습니다.

---

## 문서 · 링크 · 기술 구성

- **공식 사이트**: <https://dotorilab.github.io/JetDeck/>
- **서명된 플러그인 모음**: <https://dotorilab.github.io/JetDeck/packs/> (`usb-camera-check`, `network-check`, `storage-check`)
- **플러그인 팩 제작 · 권한 문서**: [docs/plugins/README.md](docs/plugins/README.md) · [권한 안내](docs/plugins/permissions.md) · [보안 모델](docs/plugins/security.md)
- **릴리스 노트**: [v6.1.3](docs/releases/v6.1.3.md) · [전체 릴리스 폴더](docs/releases/)
- **빌드 · 기여 · 보안 제보**: [BUILDING.md](BUILDING.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [Issues](https://github.com/DotoriLab/JetDeck/issues)
- **기술 스택**: Electron 45 · React 19 · TypeScript · ssh2 · xterm.js · Monaco Editor · serialport · noVNC([MPL-2.0](https://github.com/novnc/noVNC/blob/master/LICENSE.txt)) · electron-updater · electron-vite · electron-builder

## 라이선스

코드는 [Apache License 2.0](LICENSE)을 따릅니다. 이름 "JetDeck"·로고·마스코트는 [TRADEMARKS.md](TRADEMARKS.md)를, 제3자 구성요소 고지는 [NOTICE](NOTICE)를 참고하세요.

---

<p align="center">
  <strong>DotoriLab</strong> —
  <a href="https://dotorilab.github.io/Beot/">Beot</a> ·
  <a href="https://dotorilab.github.io/clew/">clew</a> ·
  <a href="https://dotorilab.github.io/Sky_Farm/">Sky_Farm</a> ·
  <a href="https://dotorilab.github.io/JetDeck/"><strong>JetDeck</strong></a> ·
  <a href="https://dotorilab.github.io/Kinema/">Kinema</a>
</p>
