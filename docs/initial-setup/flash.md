# OS 설치와 복구 · Jetson AGX Xavier

[초기 설정으로 돌아가기](README.md) · [포트와 버튼 사진](README.md#1-케이블과-버튼-찾기)

> [!WARNING]
> **플래시를 실행하면 내장 eMMC의 기존 데이터가 지워진다.** 필요한 코드, 센서 보정값과 설정을 별도 저장장치에 백업한 다음 실제로 열리는지 확인한다. SSH 연결이나 팬 설정만 고치려면 이 절차를 실행하지 않는다.

## 1. 이번 설치의 구성

| 위치 | 역할 | 확인한 환경 |
|---|---|---|
| Windows 노트북 | USB 전달과 원격 개발 | WSL 2, usbipd-win 5.3.0, OpenSSH, VS Code |
| WSL 배포판 `Xavier-Focal` | 플래시 이미지 준비 및 전송 | Ubuntu 20.04.6 LTS, x86_64 |
| Jetson AGX Xavier | 정상 부팅 후 개발 및 실행 | P2888-0004, FAB 400, RAM 32 GB, 내장 eMMC, aarch64 |

기존 JetPack 4 환경을 초기화하고 [JetPack 5.1.8](https://developer.nvidia.com/embedded/jetpack-sdk-518)에 포함된 **Jetson Linux 35.7.0 BSP와 Ubuntu 20.04.6 루트 파일시스템**을 설치했다. CUDA와 TensorRT 등 전체 개발 패키지의 설치 여부는 별도로 확인한다.

## 2. Windows에서 준비하기

1. WSL 2와 Ubuntu 20.04 x86_64 환경을 준비한다. 이번에는 Ubuntu 20.04의 amd64 루트 파일시스템을 별도 배포판 `Xavier-Focal`로 가져왔다. 아래 예시의 경로는 각 PC에 맞춘다. 이미 등록한 경우 `--import`는 건너뛴다.
2. [Microsoft의 WSL USB 연결 안내](https://learn.microsoft.com/windows/wsl/connect-usb)를 따라 usbipd-win을 설치한다. 설치 시 Windows 서비스와 USB 공유용 방화벽 규칙이 추가된다.
3. WSL 터미널을 열어 둔 채 PowerShell에서 USB 연결 상태를 확인한다.

```powershell
wsl --list --verbose
```

새 배포판을 가져올 때만, 내려받은 **호스트용 amd64** 파일이 있는 폴더에서 실행한다.

```powershell
wsl --import Xavier-Focal D:\WSL\Xavier-Focal\distro .\ubuntu-20.04-server-cloudimg-amd64-root.tar.xz --version 2
```

```powershell
wsl -d Xavier-Focal -u root
```

WSL 안에서 `uname -m`은 `x86_64`, `cat /etc/os-release`는 Ubuntu 20.04가 나오는지 확인한다. 작업 디렉터리는 Linux 파일 권한을 보존하는 WSL 내부에 둔다. 압축 파일, 루트 파일시스템, 이미지 두 개를 함께 저장하므로 `df -h /root`와 Windows 디스크 여유 공간을 모두 확인한다.

<details>
<summary>기존 WSL 환경 보관 기록</summary>

이 노트북에서는 기존 Ubuntu 22.04의 TurtleBot4 작업 공간과 Ubuntu 24.04 가상 디스크를 별도로 백업하고 검증한 뒤 두 배포판의 등록을 해제했다. 최종 기본 배포판은 `Xavier-Focal`이다. 다른 WSL 배포판을 보유한 채로도 이 작업을 할 수 있다. 가상 디스크와 프로젝트 백업은 개인 장비에만 보관한다.

</details>

## 3. Force Recovery 모드로 연결하기

| USB 데이터 케이블 | 전원 · 복구 · 리셋 |
|:---:|:---:|
| ![40핀 헤더 오른쪽의 복구 USB-C](photos/recovery-usb.jpg) | ![왼쪽 전원, 가운데 복구, 오른쪽 리셋](photos/buttons.jpg) |

전용 어댑터를 원형 DC 단자에 연결한다. 금색 40핀 헤더 오른쪽의 USB-C 단자와 노트북을 데이터 전송용 케이블로 연결한다.

- **전원이 꺼져 있을 때** 가운데 복구 버튼을 누른 채 왼쪽 전원 버튼을 한 번 눌렀다 뗀 다음 복구 버튼을 놓는다.
- **이미 켜져 있을 때** 작업을 저장하고 가운데 복구 버튼을 누른 채 오른쪽 리셋 버튼을 한 번 눌렀다 뗀 다음 복구 버튼을 놓는다.

복구 중 모니터가 검은 상태일 수 있다. PowerShell에서 `usbipd list`를 실행해 NVIDIA APX `0955:7019`를 확인한다. 아래 `1-4`는 당시 BUSID 예시다. 현재 목록에서 **해당 장치의 번호**를 사용한다.

```powershell
usbipd list
```

처음 공유할 때만 관리자 PowerShell에서 실행한다.

```powershell
usbipd bind --busid 1-4
```

이 장비에서는 APX 드라이버 문제로 강제 바인딩을 사용한 이력이 있다. 일반 바인딩이 성공하면 추가 변경은 필요 없다. 일반 PowerShell에서 WSL에 연결한다.

```powershell
usbipd attach --wsl --busid 1-4
usbipd list
```

WSL에서 아래 명령으로 USB 전달을 확인한다. `0955:7019`가 나오지 않으면 플래시를 시작하지 않는다. 복구 모드 재진입 후 BUSID와 연결 상태가 바뀔 수 있다.

```bash
apt-get update
apt-get install -y usbutils
lsusb -d 0955:7019
```

## 4. 이미지 준비와 eMMC 기록

이 절은 **WSL의 root 셸**에서 진행한 과정을 재현한다. [NVIDIA Jetson Linux 35.7 다운로드](https://developer.nvidia.com/embedded/jetson-linux-r357)에서 같은 버전의 Driver Package(BSP)와 Sample Root Filesystem을 준비한다. 두 파일은 **대상 장비용 aarch64**이다. 아래 작업 폴더에 파일을 넣고, 제공처의 체크섬과 대조한 뒤 새 작업 폴더에서 한 번만 압축을 푼다.

```bash
mkdir -p /root/jetpack-5.1.8
cd /root/jetpack-5.1.8
sha256sum *.tbz2
```

<details>
<summary>이번 설치에서 저장한 파일의 SHA-256 비교값</summary>

```text
02c320ed19552d3de38d00d63fea22355665a2a562dd84cbf46b86e9d9c9be24  jetson_linux_r35.7.0_aarch64.tbz2
f9b10e679d32b6e4747da49d1fc72775fc84aa7d7eeebc05b8ae8a2787fbaf38  tegra_linux_sample-root-filesystem_r35.7.0_aarch64.tbz2
```

</details>

```bash
tar -xpf jetson_linux_r35.7.0_aarch64.tbz2
tar -xpf tegra_linux_sample-root-filesystem_r35.7.0_aarch64.tbz2 -C Linux_for_Tegra/rootfs
cd Linux_for_Tegra
bash tools/l4t_flash_prerequisites.sh
./apply_binaries.sh
head -n 1 rootfs/etc/nv_tegra_release
grep PRETTY_NAME rootfs/etc/os-release
```

출력에서 `R35`와 `REVISION: 7.0`, Ubuntu 20.04를 확인한다. 이전 명령에 오류가 있으면 중단한다. [NVIDIA Quick Start](https://docs.nvidia.com/jetson/archives/r35.6.2/DeveloperGuide/IN/QuickStart.html)의 AGX Xavier 개발 키트 대상은 `jetson-agx-xavier-devkit internal`이다. 이 장비에서는 이미지 생성과 전송을 분리했다.

**먼저 이미지 생성과 검증까지만 진행한다.**

```bash
lsusb -d 0955:7019
./flash.sh --no-flash jetson-agx-xavier-devkit internal
ls -lh bootloader/system.img* bootloader/flashcmd.txt
cd bootloader
sha256sum system.img > ../../system.img.sha256
sha256sum -c ../../system.img.sha256
```

실기에서는 원본 이미지가 28 GiB, 희소 이미지가 약 5.5 GiB였다. 생성 로그의 보드 ID `2888`, SKU `0004`, FAB `400`과 대상 저장장치를 대조했다. 이미지 크기는 구성에 따라 달라진다. 출력이 `system.img: OK`인지 확인한다.

> [!CAUTION]
> **다음 명령이 실제 기록 단계다.** 백업과 대상 확인을 마친 뒤 같은 보드에 대해 방금 생성한 `flashcmd.txt`만 사용한다. 복구 USB가 끊겼다면 다시 연결하고 `lsusb -d 0955:7019`로 확인한다. 전송 중 전원, USB, WSL을 끊지 않는다.

```bash
# 실행 위치는 Linux_for_Tegra/bootloader
bash ./flashcmd.txt
```

이번 작업의 마지막 로그에서 `Flashing completed`와 `Coldbooting the device`를 확인했다. 도중에 화면이 꺼져 있어도 호스트 로그를 기준으로 진행 여부를 판단한다. [NVIDIA 플래시 도구 안내](https://docs.nvidia.com/jetson/archives/r35.6.2/DeveloperGuide/SD/FlashingSupport.html)

## 5. 첫 부팅 후 확인

모니터, 키보드와 마우스를 Xavier에 연결한다. NVIDIA 이용약관을 검토하고 언어, 키보드, 시간대, 사용자 계정을 설정한다. Chromium 설치는 선택 사항이다. 이 기록의 사용자 이름은 `jetson`, 컴퓨터 이름은 `agx-xavier`다. 비밀번호는 기기에서 직접 정한다.

**Xavier 터미널**에서 다음 명령을 실행한다.

```bash
cat /etc/os-release
head -n 1 /etc/nv_tegra_release
uname -m
findmnt -no SOURCE /
df -h /
dpkg-query -W nvidia-l4t-core nvidia-jetpack
```

Ubuntu 20.04 계열, L4T R35.7.0, `aarch64`를 예상한다. `nvidia-jetpack` 메타 패키지가 조회되지 않으면 필요한 개발 패키지의 설치 상태를 각각 확인한다. 정상 부팅 후에는 복구 USB를 분리하고 [LAN 연결과 SSH 설정](README.md#2-같은-공유기에-연결하기)으로 이동한다.
