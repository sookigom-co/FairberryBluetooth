# BBQ10 BLE — ZMK 펌웨어 설정 (rev10)

블루투스(BLE) 키보드의 [ZMK](https://zmk.dev) shield 정의와 키맵입니다. 전체 안내는 [레포 README](../README.md) 에 있습니다.

- 빌드 대상: board `xiao_ble//zmk` + shield `bbq10_ble`
- MCU: Seeed XIAO nRF52840 (`102010448`, nRF52840 QIAA), 출고 시 UF2 부트로더 + SoftDevice S140 7.x
- 키보드: BlackBerry Q10 키보드 모듈, 7행 × 5열 = 35키, 다이오드 없음
- 출력: USB HID + BLE (프로필 5개 = 기기 5대), BLE 이름 `BBQ10 BLE`
- 페어링: 프로필 선택 · 순환 · 연결 끊기 · 길게 눌러 삭제 · 재페어링 덮어쓰기 · RGB 상태 LED · 패스키 버전 → [`docs/pairing.md`](../docs/pairing.md)
- 하드웨어 리비전: **rev10** → [`hardware/`](../hardware/README.md)
- 라이선스: MIT (`LICENSE`, `NOTICE`) — 이 폴더에만 적용

미리 빌드한 `.uf2` 와 굽는 방법은 [`docs/flashing.md`](../docs/flashing.md) 에 있습니다.

## 구성

| 경로 | 내용 |
|---|---|
| `boards/shields/bbq10_ble/bbq10_ble.overlay` | 매트릭스, 백라이트, NFC 핀 전환, `xiao_ble` 기본 버스 끄기 |
| `boards/shields/bbq10_ble/bbq10_ble-layouts.dtsi` | ZMK Studio 용 실제 배치 (35키) |
| `boards/shields/bbq10_ble/bbq10_ble.keymap` | shield 기본 키맵 |
| `boards/shields/bbq10_ble/bbq10_ble.conf` | shield Kconfig (PWM, LED_PWM, `EXT_POWER` 끔) |
| `config/bbq10_ble.keymap` | 사용자 키맵 (빌드에 쓰이는 키맵) |
| `config/bbq10_ble.conf` | 사용자 Kconfig |
| `zephyr/module.yml` | 이 폴더를 Zephyr 모듈로 노출 (`board_root`, `dts_root`, `snippet_root`, 소스) |
| `src/bt_status_led.c` | 프로필 · 연결 · 출력 상태를 XIAO RGB LED 로 깜빡임 |
| `src/behaviors/behavior_bt_status.c` · `dts/bindings/` | 상태를 다시 보여 주는 `&bt_status` behavior |
| `snippets/bbq10-ble-passkey/` | 키보드로 6자리 패스키를 입력하는 버전 |

## 빌드

`west` 작업 공간은 이 폴더 안이 아니라 **별도 디렉터리**에 만듭니다.
이 폴더의 `zephyr/module.yml` 이 `west` 가 받아 오는 `zephyr/` 와 충돌합니다.

```sh
mkdir ws && cd ws
cp -R /path/to/FairberryBluetooth/firmware/config .
west init -l config
west update
west zephyr-export

# 기본
west build -s zmk/app -d build/uf2 -b xiao_ble/nrf52840/zmk -- \
  -DSHIELD=bbq10_ble \
  -DZMK_CONFIG=/path/to/FairberryBluetooth/firmware/config \
  -DZMK_EXTRA_MODULES=/path/to/FairberryBluetooth/firmware

# 패스키 버전
west build -s zmk/app -d build/passkey -b xiao_ble/nrf52840/zmk -S bbq10-ble-passkey -- \
  -DSHIELD=bbq10_ble \
  -DZMK_CONFIG=/path/to/FairberryBluetooth/firmware/config \
  -DZMK_EXTRA_MODULES=/path/to/FairberryBluetooth/firmware

# 매트릭스 진단 (키 위치를 USB 시리얼로 출력)
west build -s zmk/app -d build/diag -b xiao_ble/nrf52840/zmk -S zmk-usb-logging -- \
  -DSHIELD=bbq10_ble \
  -DZMK_CONFIG=/path/to/FairberryBluetooth/firmware/config \
  -DZMK_EXTRA_MODULES=/path/to/FairberryBluetooth/firmware
```

결과물은 `build/*/zephyr/zmk.uf2` 입니다. `build.yaml` 에 ZMK `build-user-config` GitHub workflow 용으로 3가지 버전을 적어 두었습니다.
그 workflow 는 설정이 레포 최상위에 있어야 동작하므로, 이 레포에서는 자동 빌드를 쓰지 않습니다.

## 하드웨어 전제

| 항목 | 값 |
|---|---|
| 매트릭스 | `col2row`, 열 출력 5개 / 행 입력 7개, 행에 내부 풀다운. ROW1 = P0.09 와 COL1 = P0.10 은 NFC 핀이며 `&uicr { nfct-pins-as-gpios; }` 로 GPIO 로 바꿉니다 |
| 디바운스 | 누름 10 ms / 뗌 10 ms |
| 백라이트 | 채널 1개 `BL_PWM` = P1.15 (D10), `&pwm0` 채널 0, 1 kHz, 극성 NORMAL, 로우사이드 N-FET. pinctrl 반전 없음 (대기 LOW = 꺼짐). 부팅 시 꺼짐 |
| 배터리 | `xiao_ble` 정의 그대로 — AIN7 (P0.31), 분압 510 kΩ / 1510 kΩ, 측정 스위치 P0.14 오픈드레인 active LOW |
| P0.13 | 펌웨어가 건드리지 않습니다. LOW 이면 모듈 충전 전류가 100 mA 가 되어 `SW1` 정격 50 mA 를 넘습니다 |
| P0.14 | HIGH 로 구동하지 않습니다 (배터리 측정 스위치, 오픈드레인) |
| 리셋 | P0.18, `gpio-as-nreset` (`xiao_ble` 정의) |
| 파티션 | SoftDevice 0x00000–0x27000 · app 0x27000 · storage 0xEC000 · bootloader 0xF4000. UF2 family `0xADA52840` |
| `EXT_POWER` | 없음 (`CONFIG_ZMK_EXT_POWER=n`) |
| 상태 LED | XIAO 모듈 RGB LED — 빨강 P0.26 · 초록 P0.30 · 파랑 P0.06, active LOW (`led0`–`led2`) |

`xiao_ble` 에서 기본으로 켜지는 `i2c1`(D4, D5)과 `spi2`(D8, D9, D10)는 매트릭스·백라이트 핀과 겹쳐 shield 에서 끕니다.
`uart0`(D6, D7)는 `xiao_ble//zmk` 에서 이미 꺼져 있습니다.

## 라이선스

이 폴더는 MIT 라이선스입니다. 이 펌웨어에는 Fairberry 의 코드나 회로를 쓰지 않았습니다.
Fairberry 에서 가져온 것은 타사 하드웨어에 대한 사실(Q10 매트릭스 위치가 어떤 키인지)과 Fairberry 펌웨어의 사용자 동작 설명뿐이며,
이는 ZMK 기본 behavior 로 새로 구현했습니다. `NOTICE` 를 보십시오.
