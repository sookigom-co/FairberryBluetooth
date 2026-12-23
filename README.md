# FairberryBluetooth

<img alt="BBQ10 BLE 메인보드 rev10, 부품면" src="images/render-top.png" width="600">

BlackBerry Q10 키보드 모듈을 **블루투스(BLE) 무선 키보드**로 쓰기 위한 메인보드와 펌웨어입니다.
휴대폰·태블릿·PC 에 블루투스로 붙여 쓰고, USB-C 케이블로 연결하면 유선 키보드로도 동작합니다.

> **이 프로젝트는 [Fairberry](https://github.com/Dakkaron/Fairberry) 의 공식 버전이 아닙니다.**
> Fairberry 에서 영감을 받아 따로 만든 독립 프로젝트이며, Fairberry 원작자와 관계가 없고 원작자의 검토·보증을 받지 않았습니다.

## 감사의 말

이 프로젝트는 [Dakkaron](https://github.com/Dakkaron) 님의 **[Fairberry](https://github.com/Dakkaron/Fairberry)** 에서 출발했습니다.
"BlackBerry Q10 키보드를 다른 휴대폰에 붙여 쓴다"는 생각, 그리고 Q10 키보드 모듈의 키 배열 정보를 Fairberry 가 먼저 공개해 주신 덕분에 이 무선 버전을 만들 수 있었습니다.
좋은 프로젝트를 공개해 주신 Dakkaron 님께 감사드립니다.

Fairberry 의 회로·코드·문서는 이 레포에 복사하지 않았습니다. 기판은 처음부터 새로 설계했고, 펌웨어는 [ZMK](https://zmk.dev) 기본 기능으로 새로 구성했습니다.
자세한 경계는 [`firmware/NOTICE`](firmware/NOTICE) 에 적었습니다.

## AI 로 작성했음을 알립니다

이 레포의 **기판 설계, 펌웨어 설정, 문서는 Anthropic 의 [Claude](https://www.anthropic.com/claude) 를 사용해 작성했습니다.**
사람은 요구사항을 정하고, 기판을 주문·조립하고, 실물로 시험했습니다.
실물로 확인한 항목과 아직 확인하지 않은 항목은 [현재 상태](#현재-상태) 에 나눠 적었습니다. 확인하지 않은 항목은 그대로 믿지 마시고 직접 확인해 주십시오.

실제로 JLCPCB 측에서 일부 수정 요청이 들어온 내용이 있습니다. 현재 이 레포에서는 수정되지 않았습니다.
배터리 연결 시, - 단자 납땜 어려움이 있습니다.

## 특징

- **무선 + 유선** — 블루투스 LE 로 연결하고, USB-C 로 연결하면 유선 키보드로도 쓸 수 있습니다.
- **기기 5대 기억** — 최대 5대와 페어링하고 키보드에서 바로 전환합니다.
- **자체 배터리** — 소형 Li-Po 셀을 쓰고, 모듈의 USB-C 로 충전합니다.
- **쉬운 펌웨어 업데이트** — `.uf2` 파일을 USB 드라이브에 끌어다 놓으면 끝납니다. 별도 장비가 필요 없습니다.
- **상태 LED** — 모듈의 RGB LED 가 현재 프로필과 연결 상태를 깜빡임으로 알려 줍니다.

## 사양

| 항목 | 값 |
|---|---|
| 키보드 | BlackBerry Q10 키보드 모듈 · 35키 (7행 × 5열) |
| 컨트롤러 | Seeed XIAO nRF52840 (`102010448`) |
| 펌웨어 | [ZMK](https://zmk.dev) · shield `bbq10_ble` |
| 연결 | Bluetooth LE (이름 `BBQ10 BLE`) · USB HID |
| 전원 | Li-Po 셀 1개 이상 (보호회로 포함 제품) · USB-C 충전 |
| 기판 | rev10 · 66.6 × 36.0 mm · 2층 · 두께 0.8 mm · 한쪽 면에만 부품 |
| 설계 도구 | KiCad 9 |

## 현재 상태

첫 조립 기판(2026-11-25 수령)으로 시험한 결과입니다.

**확인됨**

| 항목 | 결과 |
|---|---|
| USB 로 `.uf2` 굽기 | 정상 |
| 블루투스 연결 (`BBQ10 BLE`) | 정상 |
| 키 입력 (35키) | 정상 |
| macOS 한/영 전환 (`Ctrl`+`Space`) | 정상 |
| 리셋 버튼 `SW2` | 정상 |

**아직 확인하지 않음**

| 항목 | 비고 |
|---|---|
| 백라이트 | 켜기·끄기·밝기 조절은 정상(2026-12-23). 재부팅 후 상태 유지(v0.1.0)·대기 시 꺼짐·밝기 측정 미확인 |
| 배터리 잔량 표시 | 정확도 미확인 |
| 블루투스 신호 세기 | 뒷면 셀 자리가 안테나 금지 구역과 64.7 mm² 겹칩니다 |
| 기기 5대 전환·삭제·LED 색 | 펌웨어 빌드와 핀 확인만 했고 실물 시험은 하지 않았습니다 |
| 모듈 높이 | 약 4.5 mm 로 추정, 실측하지 않았습니다 |
| 케이스 | 이 기판용 케이스는 아직 없습니다 |

## 먼저 읽어 주십시오 — 충전 전류

> **경고 — 기본 부품값으로는 작은 셀 1개에 충전 전류가 너무 큽니다.**
> 기본 `R3` = 5.1 kΩ 이면 충전 전류가 스위치 OFF 일 때 약 196 mA, ON 일 때 약 246 mA 입니다.
> 110 mAh 셀 1개(예: CL 301230)에는 약 1.8 C / 2.2 C 로, 보통 권장하는 1 C 의 약 2배입니다.
>
> 충전하기 전에 아래 중 하나를 하십시오.
> - `R3` 를 **20 kΩ** 으로 바꿉니다 (110 mAh 셀 1개 기준 약 0.45 C / 0.91 C).
> - 110 mAh 셀을 **3~4개 병렬**로 연결합니다 (3개 기준 약 0.59 C / 0.75 C).
> - 더 큰 셀을 씁니다 (기판은 약 400 mAh 302550 셀을 기준으로 설계했습니다).
>
> 기본 `R3` 그대로 110 mAh 셀 1개를 충전할 때는 자리를 비우지 마십시오.

다른 알려진 문제는 [`docs/known-issues.md`](docs/known-issues.md) 에 있습니다.

## 빠른 시작

1. **기판 주문** — `hardware/gerber/` 의 Gerber 와 `hardware/cpl/` 의 BOM·CPL 로 JLCPCB 에 주문합니다. 두께는 **0.8 mm** 입니다. → [`docs/build-guide.md`](docs/build-guide.md)
2. **조립과 첫 점검** — 단락 검사, 첫 전원, 키 시험 순서로 진행합니다. → [`docs/build-guide.md`](docs/build-guide.md)
3. **펌웨어 굽기** — [Releases](../../releases) 에서 `.uf2` 를 받아 UF2 드라이브에 끌어다 놓습니다. → [`docs/flashing.md`](docs/flashing.md)
4. **페어링** — `BBQ10 BLE` 를 찾아 연결합니다. → [`docs/pairing.md`](docs/pairing.md)

키 배열과 레이어는 [`docs/keymap.md`](docs/keymap.md) 에 있습니다.

## 레포 구성

| 폴더 | 내용 |
|---|---|
| [`hardware/`](hardware/) | KiCad 프로젝트, 부품 라이브러리, Gerber, BOM, CPL, 핀 배치, 전원 설계 |
| [`firmware/`](firmware/) | ZMK 펌웨어 설정 (shield `bbq10_ble`), 직접 빌드하는 방법 |
| [`docs/`](docs/) | 조립·굽기·페어링·키 배열·알려진 문제 |
| [`images/`](images/) | 기판 렌더 이미지 |

## 라이선스

| 대상 | 라이선스 |
|---|---|
| `hardware/` (기판 설계) | **CERN-OHL-P v2** — [`hardware/LICENSE`](hardware/LICENSE). 기판 실크에도 인쇄돼 있습니다 |
| `hardware/library/bbq10ble.pretty/XIAO-nRF52840-SMD.kicad_mod` | CC BY-SA 4.0 (Seeed Open Parts Library) |
| `firmware/` (ZMK 설정) | **MIT** — [`firmware/LICENSE`](firmware/LICENSE) · [`firmware/NOTICE`](firmware/NOTICE) |
| `docs/` · `images/` · 이 README | **CC BY 4.0** — [`LICENSE.md`](LICENSE.md) |

## 사용한 오픈소스

- [ZMK Firmware](https://github.com/zmkfirmware/zmk) — MIT
- [Seeed Studio XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/) 풋프린트 (Seeed Open Parts Library) — CC BY-SA 4.0
- [ZitaoTech BBQ10 Keyboard Pro](https://github.com/ZitaoTech) — MIT · Q10 키 매트릭스 배선 참고
