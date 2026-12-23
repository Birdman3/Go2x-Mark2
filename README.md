# Go2x Mark2

Unitree Go2-X에 장착한 **NVIDIA Jetson AGX Xavier**를 노트북에서 원격으로 개발하기 위한 설정 기록이다. Ubuntu 설치부터 VS Code로 Xavier의 홈 폴더를 여는 과정까지 실기에서 확인했다.

## 01 · 초기 설정

| 무엇을 하려는가? | 바로가기 |
|---|---|
| 처음 전원과 케이블을 연결한다 | [실물 사진으로 포트와 버튼 확인](docs/initial-setup/README.md) |
| 기존 보드를 초기화하거나 복구한다 | [Windows · WSL 2 · USB 복구 모드 · eMMC 플래시](docs/initial-setup/flash.md) |
| 노트북에서 코드를 편집하고 실행한다 | [LAN · SSH · VS Code 접속과 오류 해결](docs/initial-setup/README.md#2-같은-공유기에-연결하기) |
| 팬이 멈춰 있거나 설정을 바꾸고 싶다 | [Quiet와 Cool 설정, 적용 확인, 복원](docs/initial-setup/fan.md) |

### 평소에 다시 접속하기

Xavier를 공유기의 LAN 포트에 연결하고 노트북은 같은 내부망의 Wi-Fi에 연결한다. [SSH 별칭 설정](docs/initial-setup/README.md#짧은-이름으로-접속하기)을 마쳤다면 다음 중 하나를 사용한다.

- **터미널** · Windows PowerShell에서 `ssh xavier-wifi`
- **VS Code** · 최근 항목에서 `jetson [SSH: xavier-wifi]` 선택 또는 [작업 공간 파일](docs/initial-setup/Xavier-WiFi.code-workspace)을 로컬에서 열기

### 실기 진행 상황

- [x] Jetson Linux 35.7.0과 Ubuntu 20.04.6 LTS 설치 및 첫 부팅
- [x] SSH 지문 대조와 계정 인증, VS Code Server 실행
- [x] 냉각 팬 회전 확인
- [ ] `cool` 프로필 적용 재확인 및 Xavier 외부 DNS 문제 해결
- [ ] ROS 2 Galactic 설치 가능 여부 및 Livox MID-360L · Go2-X 연동 검증

기구 설계와 조립은 별도 [Go2-X용 AGX Xavier 마운트 V2.1](https://github.com/Birdman3/unitree-go2x-jetson-agx-xavier-mount/blob/main/README.ko.md)에 정리했다.
