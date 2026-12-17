# 펌웨어 굽기

## 1. 미리 빌드한 펌웨어

[Releases](https://github.com/sookigom-co/FairberryBluetooth/releases/tag/rev10) 의 `rev10` 에 바로 구울 수 있는 `.uf2` 파일이 있습니다.

| 파일 | 용도 |
|---|---|
| `bbq10-ble-rev10-pairing.uf2` | **기본.** 기기에서 확인 버튼을 눌러 페어링합니다 |
| `bbq10-ble-rev10-pairing-passkey.uf2` | 선택. 페어링할 때 6자리 숫자를 키보드로 입력합니다 → [페어링](pairing.md#6-패스키-버전) |
| `bbq10-ble-rev10-basic.uf2` | 페어링 레이어가 없는 이전 빌드 |
| `bbq10-ble-rev10-matrix-diag.uf2` | 진단용. 눌린 키의 매트릭스 위치를 USB 시리얼로 출력합니다 |

## 2. 굽는 순서

1. 전원 스위치 `SW1` 을 **ON** 으로 두고 USB-C 를 연결합니다. `SW1` 이 OFF 이면 `Q3` 가 모듈을 리셋 상태로 묶어 부트로더도 시작하지 않습니다.
2. 리셋 버튼 `SW2` 를 0.5초 안에 두 번 누릅니다. UF2 USB 드라이브가 나타납니다.
3. 드라이브의 `INFO_UF2.TXT` 를 열어 `SoftDevice` 줄이 `S140` 7.x 인지 확인합니다. 아니면 굽지 마십시오.
4. `.uf2` 파일을 드라이브에 끌어다 놓습니다. 드라이브가 사라지고 기판이 키보드로 다시 시작합니다. macOS 의 "디스크를 올바르게 추출하지 않음" 경고는 정상입니다.

이후 업데이트할 때는 NAV 레이어의 `&bootloader` 키로 리셋 버튼 없이 UF2 드라이브를 열 수 있습니다. → [키 배열](keymap.md)

## 3. 주의

> **경고 —** 일반 XIAO 용 ZMK 빌드를 굽지 마십시오. 핀 배치가 다르고, P0.13 을 잘못 다루면 `SW1` 의 정격 50 mA 를 넘을 수 있습니다.

직접 빌드하는 방법은 [`firmware/README.md`](../firmware/README.md) 에 있습니다.
