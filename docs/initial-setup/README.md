# Go2x Mark2 초기 설정 · Jetson AGX Xavier

[프로젝트로 돌아가기](../../README.md) · [OS 설치와 복구](flash.md) · [냉각 팬](fan.md) · [VS Code 작업 공간](Xavier-WiFi.code-workspace)

**다시 접속할 때는 Xavier에 전원과 LAN 케이블을 연결하고 노트북에서 `ssh xavier-wifi`를 실행한다.** 처음 설정할 때는 아래에서 IP와 호스트 키를 확인한다. 이미 Ubuntu 바탕화면이 열리면 플래시 단계는 건너뛴다.

| 작업 | 실기에서 확인한 결과 |
|---|---|
| 보드 및 부팅 | Jetson AGX Xavier Developer Kit · 모듈 P2888-0004 · 내장 eMMC에서 Ubuntu 첫 부팅 완료 |
| 운영체제 | JetPack 5.1.8 기반 Jetson Linux R35.7.0 · Ubuntu 20.04.6 LTS · ARM64 |
| 개발 접속 | 노트북 Wi-Fi → 공유기 → Xavier 유선 LAN. SSH 인증과 VS Code Server 실행 확인 |
| 냉각 | 팬 회전 확인. 마지막 조회는 `quiet`이므로 `cool` 적용은 [별도 확인](fan.md) 필요 |
| 남은 작업 | Xavier 외부 DNS 점검, 원격 확장 설치 재시도, CUDA·TensorRT 설치 여부 확인, ROS 2 Galactic 및 센서 연동 |

## 1. 케이블과 버튼 찾기

| 복구용 USB-C | 버튼 3개 | 전원과 유선 LAN |
|:---:|:---:|:---:|
| ![금색 40핀 헤더 오른쪽의 USB-C](photos/recovery-usb.jpg) | ![전원, 복구, 리셋 순서로 놓인 버튼](photos/buttons.jpg) | ![원형 DC 입력 단자와 오른쪽 RJ45 LAN 포트](photos/power-lan.jpg) |
| 금색 40핀 헤더 오른쪽 USB-C를 플래시에 사용 | 사진 왼쪽부터 전원 · Force Recovery · Reset | 왼쪽 아래 원형 단자에 전원, 바로 오른쪽 RJ45에 LAN 케이블 연결 |

- **처음 설치하거나 eMMC를 초기화할 때** [Windows와 WSL 2에서 복구 모드로 설치하기](flash.md)를 따른다.
- **평소 개발할 때** 전원 버튼으로 정상 부팅한다. USB-C와 WSL은 필요 없다. 첫 설정 후에는 SSH로 접속할 수 있다.

## 2. 같은 공유기에 연결하기

```text
노트북 Wi-Fi                  공유기                 Xavier 유선 LAN
192.168.0.3  ─── 무선 ───  192.168.0.1  ─── LAN ───  eth0 192.168.0.5
     └──────────────────────── SSH · TCP 22 ─────────────────────┘
```

주소는 실험 당시의 예시이며 DHCP로 달라질 수 있다. 노트북은 Wi-Fi만 사용해도 된다. 공유기에서 기기 간 통신을 허용해야 하므로 게스트망이나 단말 격리가 켜진 네트워크는 피한다. 인터넷이 끊겨도 내부 SSH는 가능하지만 서버와 확장 프로그램을 새로 받으려면 다운로드 경로가 필요하다.

**Xavier의 Ubuntu 터미널**에서 `Ctrl+Alt+T`를 누르고 실행한다.

```bash
ip -br -4 addr
ip route
```

마지막으로 확인한 출력의 주요 두 줄은 다음과 같다.

```text
eth0     UP      192.168.0.5/24
l4tbr0   DOWN    192.168.55.1/24
```

LAN으로 연결할 때는 `UP`인 유선 인터페이스의 주소에서 `/24`를 뺀다. 앞선 측정에서는 `eth1`에 `192.168.0.4`가 할당됐다. 포트를 바꾸거나 재부팅하면 다시 확인한다. `l4tbr0`는 USB용 브리지다. USB를 분리한 상태에서 `DOWN`이어도 LAN 접속에는 영향이 없다.

**노트북의 Windows PowerShell**에서 아래 명령으로 연결 경로를 확인한다. 다음 예시부터 `192.168.0.5`는 현재 Xavier 주소로 바꾼다.

```powershell
ipconfig
Test-NetConnection 192.168.0.5 -Port 22
```

`TcpTestSucceeded`가 `True`이면 SSH 포트에 도달했다. 유선과 Wi-Fi가 동시에 연결돼 있다면 `InterfaceAlias`와 `SourceAddress`를 본다. 이 구성에서는 노트북 유선 주소로 시도할 때 시간 초과가 났고 Wi-Fi 주소로 연결했을 때 성공했다.

## 3. SSH 로그인과 기기 확인

1. Xavier 화면에서 아래 명령으로 **이 기기의** ED25519 호스트 키 지문을 확인한다.

   ```bash
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

2. Windows PowerShell에서 직접 접속한다. 첫 연결에서는 화면에 나온 ED25519 지문과 Xavier의 `SHA256` 값을 대조하고 일치할 때만 `yes`를 입력한다. 다른 종류의 키가 표시되면 그 종류의 호스트 키를 확인한다. 비밀번호는 Xavier에서 만든 계정의 암호다. 터미널에 입력 문자가 표시되지 않아도 정상이다.

   ```powershell
   ssh jetson@192.168.0.5
   ```

3. 접속한 터미널에서 아래 명령을 실행한다. 이번 장비의 결과는 순서대로 `jetson`, `agx-xavier`, `aarch64`다. `exit`으로 PowerShell에 돌아온다.

   ```bash
   whoami
   hostname
   uname -m
   exit
   ```

### 짧은 이름으로 접속하기

Windows의 `%USERPROFILE%\.ssh\config` 파일에 다음 블록을 한 번만 추가한다. 기존 `Host xavier-wifi`가 있으면 해당 블록에서 `HostName`만 확인한다. 파일 이름에 `.txt`를 붙이지 않는다.

```sshconfig
Host xavier-wifi
    HostName 192.168.0.5
    User jetson
    Port 22
    HostKeyAlias xavier-wifi
    StrictHostKeyChecking yes
    ConnectTimeout 10
    ServerAliveInterval 30
```

`HostKeyAlias`를 사용하면 숫자 IP와 별칭의 신뢰 기록이 구분된다. 새 노트북이라면 아래 첫 명령으로 **한 번만** 별칭에 대해 지문 확인을 요청한다. 앞서 Xavier에서 확인한 지문과 대조한다. 기존 노트북에는 확인한 키를 이미 등록했으므로 평소에는 두 번째 명령만 사용한다.

```powershell
ssh -o StrictHostKeyChecking=ask -o HostKeyAlgorithms=ssh-ed25519 xavier-wifi
```

```powershell
ssh xavier-wifi
```

호스트 키 변경 경고가 뜨면 접속을 중지하고 실제 IP, 재설치 여부와 현재 기기의 지문을 다시 확인한다. 개인키나 비밀번호를 저장소에 올리지 않는다.

## 4. VS Code에서 Xavier 폴더 열기

1. 노트북에 Microsoft **Remote - SSH** 확장을 설치한다.
2. 왼쪽 아래 `><` 아이콘 → **호스트에 연결...** (Remote-SSH) → **xavier-wifi**를 선택한다. 플랫폼은 원격 장비의 **Linux**를 선택한다.
3. 창 상단에 암호 입력란이 뜨면 `jetson` 계정의 비밀번호를 입력한다. 첫 설치 중 파일 복사 단계에서 한 번 더 요청할 수 있다.
4. **파일 → 폴더 열기**에서 `/home/jetson`을 연다. 왼쪽 아래 `SSH: xavier-wifi` 표시와 **터미널 → 새 터미널**의 `hostname` 결과를 확인한다.
5. 다음부터는 **최근 항목 → jetson [SSH: xavier-wifi]** 또는 저장소를 내려받은 뒤 [Xavier-WiFi.code-workspace](Xavier-WiFi.code-workspace)를 열면 된다.

PowerShell에서 `ssh`를 실행하면 그 터미널에서 원격 명령을 실행할 수 있다. Remote - SSH로 폴더를 열면 탐색기, 편집기, 새 터미널이 Xavier의 파일과 개발 환경을 함께 사용한다. [Microsoft Remote - SSH 안내](https://code.visualstudio.com/docs/remote/ssh-tutorial)

## 5. 연결이 막힐 때

| 증상 | 확인 순서 |
|---|---|
| `Object "br" is unknown` | `ip -br -4 addr`에서 `br` 앞의 하이픈을 확인한다. |
| Wi-Fi 메뉴가 없음 | Xavier에서 `nmcli device status`와 `nmcli radio wifi`를 확인한다. 실기에서는 무선 스위치가 `enabled`여도 `wifi` 장치가 표시되지 않아 RJ45를 사용했다. |
| LAN 주소가 없음 | 케이블과 공유기 LAN 포트를 확인하고 `ip -br link`, `nmcli device status`를 실행한다. |
| SSH 연결 시간 초과 | 현재 IP와 공유기 격리 설정을 확인한다. Xavier에서 `systemctl is-active ssh`, Windows에서 위의 포트 검사를 실행한다. |
| `xavier-usb`가 간헐적으로 끊김 | USB 네트워크 어댑터 두 개와 짧은 DHCP 임대 갱신이 관찰됐다. 시험했던 어댑터 설정을 원복하고 LAN으로 전환했다. Windows의 다른 어댑터를 변경할 필요가 없다. |
| VS Code 서버 초기화에서 멈춤 | 창 위쪽의 암호 요청을 확인한다. **보기 → 출력 → Remote - SSH**에서 최초 오류와 서버 설치 단계를 확인한다. |
| `EAI_AGAIN` 또는 `unable to resolve host address` | 아래의 경로 및 DNS 점검을 수행한다. SSH 로그인 성공과 외부 사이트 접속은 별개다. |

### 실제 남은 문제 · 외부 DNS

Xavier에서 `update.code.visualstudio.com` 주소 조회가 실패했다. VS Code가 노트북에서 파일을 받아 SCP로 전송하면서 서버는 실행됐지만 `marketplace.visualstudio.com` 조회도 실패해 원격 언어 팩 설치는 끝나지 않았다. 다음 명령은 **Xavier 터미널**에서 실행하며 설정을 바꾸지 않는다.

```bash
ip route
nmcli -f GENERAL.DEVICE,IP4.GATEWAY,IP4.DNS device show
getent hosts update.code.visualstudio.com
getent hosts marketplace.visualstudio.com
timedatectl status
```

`default via` 경로가 없으면 공유기와 DHCP 설정을 확인한다. 기본 경로가 있는데 두 도메인이 모두 조회되지 않으면 공유기의 인터넷 연결과 할당된 DNS 서버를 점검한다. 시각도 맞는지 확인한 뒤 실패한 확장 설치를 다시 시도한다.

## 다음 실험

- [팬 프로필과 서비스 상태 확인](fan.md)
- `df -h /`와 `dpkg-query -W nvidia-l4t-core nvidia-jetpack`으로 eMMC 여유 공간과 패키지 상태 확인
- Ubuntu 20.04에서 ROS 2 Galactic 설치 경로 검토. [지원 종료된 배포판](https://www.ros.org/reps/rep-2000.html)이므로 패키지 가용성과 의존성부터 확인
- Livox MID-360L 드라이버와 Unitree Go2-X SDK의 호환성을 확인한 뒤 포인트 클라우드·IMU·로봇 상태 수신 검증

이 기록의 실기 검증 범위는 Ubuntu 부팅 및 원격 개발 서버 실행까지다. ROS 2 빌드, 센서 수신, 로봇 동작 시험은 후속 작업이다.
