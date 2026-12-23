# 냉각 팬 설정 · Quiet와 Cool

[초기 설정으로 돌아가기](README.md)

**회전 여부와 프로필은 따로 확인한다.** 실기에서 팬이 돌기 시작한 뒤에도 `sudo nvfancontrol -q`는 `FAN1:FAN_PROFILE:quiet`를 반환했다. 마지막으로 확인한 활성 프로필은 Quiet이다.

## 1. 상태 확인

Xavier의 Ubuntu 터미널이나 Xavier에 접속한 SSH 터미널에서 실행한다.

```bash
systemctl is-active nvfancontrol
sudo nvfancontrol -q
grep FAN_DEFAULT_PROFILE /etc/nvfancontrol.conf
```

첫 명령에서 `active`, 두 번째에서 현재 프로필, 세 번째에서 설정 파일의 기본 프로필을 확인한다. 마지막 두 값이 다르면 아래 적용 단계를 확인한다.

| 기본 프로필 | 온도가 올라갈 때 첫 회전 기준 | 다음 가속 기준 |
|---|---:|---|
| `quiet` | 50 °C | 63 · 72 · 81 °C |
| `cool` | 35 °C | 53 · 62 · 73 °C |

AGX Xavier의 기본 설정은 CPU 30%, GPU 30%, AUX 40%를 반영한 제어 온도를 사용한다. 온도가 낮을 때는 Cool에서도 팬이 멈출 수 있다. 가속과 감속 기준에 차이가 있어 경계 온도에서 매번 켜졌다 꺼지지 않는다. [NVIDIA Xavier 팬 프로필과 nvfancontrol](https://docs.nvidia.com/jetson/archives/r35.6.0/DeveloperGuide/SD/PlatformPowerAndPerformance/JetsonXavierNxSeriesAndJetsonAgxXavierSeries.html#nvfancontrol)

## 2. Cool을 기본값으로 설정하기

먼저 두 프로필 정의와 현재 기본값을 확인한다.

```bash
grep -E 'FAN_PROFILE|FAN_DEFAULT_PROFILE' /etc/nvfancontrol.conf
```

`FAN_PROFILE cool {`이 있고 `FAN_DEFAULT_PROFILE quiet`일 때만 다음 명령을 한 번 실행한다. 기본값이 이미 `cool`이면 3단계로 간다. 설치 이미지에는 `nano`가 없어 `sed`를 사용한다. 설정 파일의 심볼릭 링크를 유지하고 최초 백업을 남긴다.

```bash
cfg=/etc/nvfancontrol.conf
sudo cp -nL "$cfg" "$cfg.before-cool"
sudo sed -i --follow-symlinks '/FAN_DEFAULT_PROFILE/s/quiet/cool/' "$cfg"
grep FAN_DEFAULT_PROFILE "$cfg"
```

마지막 줄이 `FAN_DEFAULT_PROFILE cool`인지 확인한다. 두 `FAN_PROFILE` 정의, `pid`, `open_loop`는 유지한다. 백업이나 수정 단계에서 오류가 났다면 서비스는 그대로 두고 아래 표를 먼저 확인한다.

## 3. 실행 중인 서비스에 적용하기

재부팅은 필요 없다. 아래 세 줄을 순서대로 이어서 실행한다. 두 번째 줄은 기존 프로필을 기억하는 상태 파일만 지운다. 팬 제어가 멈춰 있는 시간을 줄이도록 고부하 작업은 먼저 종료한다.

```bash
sudo systemctl stop nvfancontrol
sudo rm -f /var/lib/nvfancontrol/status
sudo systemctl start nvfancontrol
```

```bash
systemctl is-active nvfancontrol
sudo nvfancontrol -q
```

서비스가 `active`이고 아래처럼 첫 줄이 `cool`이면 적용이 끝났다.

```text
FAN1:FAN_PROFILE:cool
FAN1:FAN_GOVERNOR:pid
FAN1:FAN_CONTROL:open_loop
```

## 4. 오류와 복원

| 증상 | 확인할 내용 |
|---|---|
| `nano: command not found` | 편집기가 설치되지 않았다. 위의 `sed` 절차를 사용한다. |
| `sed: no input files` | 마지막 파일 인수가 누락됐다. 같은 터미널에서 `cfg=/etc/nvfancontrol.conf`를 먼저 실행한다. |
| `unknown option to 's'` | 닫는 작은따옴표 다음에 공백 한 칸, 그 뒤에 `"$cfg"`를 입력한다. |
| `Unit nvfancontro.service not found` | 서비스 이름 끝에 영문 소문자 `l`을 붙여 `sudo systemctl start nvfancontrol`을 실행한다. |
| 설정 파일은 `cool`, 조회 결과는 `quiet` | 서비스 중지 후 상태 파일을 지우고 다시 시작했는지 확인한다. |
| 서비스가 시작되지 않음 | `journalctl -u nvfancontrol -n 30 --no-pager`로 오류를 확인한다. 팬 제어가 복구되기 전에는 고부하 작업을 중단한다. |

이전에 저장한 파일이 원하는 원본인지 먼저 확인한다. 복원할 때는 아래 명령 후 **3단계**를 반복해 서비스와 프로필을 확인한다.

```bash
grep FAN_DEFAULT_PROFILE /etc/nvfancontrol.conf.before-cool
sudo cp /etc/nvfancontrol.conf.before-cool /etc/nvfancontrol.conf
```
