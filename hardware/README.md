# BBQ10 BLE 메인보드 rev11 (작업 중) — 기판 설계

> **NOTE — rev11 은 아직 주문·제작하지 않았습니다.** 이 KiCad 프로젝트는 rev11-3(기판 축소, 새 셀 패드, M2 구멍, via-in-pad 제거)입니다.
> `gerber/` · `cpl/` 의 파일은 아직 **rev10** 주문 파일이며 이 PCB 와 맞지 않습니다. rev11 을 주문하기 전에 이 프로젝트에서 다시 만드십시오.

블루투스(BLE) 키보드 메인보드의 KiCad 프로젝트입니다. 전체 안내는 [레포 README](../README.md) 에 있습니다.

> **경고 — 충전 전류.** 기본 `R3` = 5.1 kΩ 이면 외부 충전 IC `U2` 의 충전 전류가 약 196 mA 입니다(스위치 ON 이면 약 246 mA).
> 110 mAh 같은 작은 셀 1개를 그대로 쓰지 **마십시오.** `R3` 를 20 kΩ 으로 바꾸거나 같은 셀 3~4개를 병렬로 연결하십시오.
> → [알려진 문제](../docs/known-issues.md)

## 기판

| 항목 | 값 |
|---|---|
| 크기 | 66.6 × 27.6 mm · 2층 · 두께 0.8 mm · 한쪽 면에만 부품 (rev10: 66.6 × 36.0 mm) |
| MCU 모듈 | Seeed XIAO nRF52840 `102010448` (LCSC `C17209540`) — 출고 시 UF2 부트로더, USB-C, 충전 IC 내장 |
| 부품 | 실장 15개 + 미실장 1개(`J3` 셀 납땜 패드) · BOM 11줄 |
| KiCad | 9 |

## 파일

| 경로 | 내용 |
|---|---|
| `BBQ10_BLE_Mainboard.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad 프로젝트 |
| `fp-lib-table` · `sym-lib-table` | 프로젝트 라이브러리 표 (`library/` 를 가리킴) |
| `library/bbq10ble.kicad_sym` | 프로젝트 심볼 |
| `library/bbq10ble.pretty/` | 프로젝트 풋프린트 |
| `LICENSE` | CERN-OHL-P v2 — 이 기판 설계의 라이선스 |
| `library/LICENSE-CC-BY-SA-4.0-Seeed-OPL.txt` | Seeed XIAO 풋프린트의 라이선스 |
| `gerber/BBQ10_BLE_Mainboard-gerber.zip` | JLCPCB 용 Gerber + 드릴 파일 |
| `cpl/BBQ10_BLE_Mainboard-BOM.csv` | JLCPCB 조립용 BOM |
| `cpl/BBQ10_BLE_Mainboard-CPL.csv` | JLCPCB 조립용 부품 배치 |

발주 파일 3개는 실제 **rev10** 주문(2026-11-10)에 쓴 파일입니다.

| 파일 | sha256 |
|---|---|
| `BBQ10_BLE_Mainboard-gerber.zip` | `7e7067fdf896ff203b614b38f23b26a194d59e7ebee2f151a1f8f4b9f536bd2f` |
| `BBQ10_BLE_Mainboard-BOM.csv` | `d03bdc2f7167ab56f086091e54e099d655c648eb4935e92ea9cf07ef89c13c3b` |
| `BBQ10_BLE_Mainboard-CPL.csv` | `91861fe7afa42851e1b1cbe3e7e75cd59c599b218cb8fdf1b77612efb3ae16b7` |

CPL 의 `SW1` X 좌표와 `U1` X 좌표는 JLCPCB 미리보기 후 보정한 값입니다(`SW1` X 3.75 · `U1` X 54.213). 주문할 때 이 CPL 을 그대로 쓰십시오.

rev11-3 검사 결과: ERC 0 · DRC 오류 0 · DRC 경고 7 · 미배선 0 · 회로도/PCB 불일치 0.

### via-in-pad (rev11-3)

SMD 패드에 닿는 비아가 없습니다. 모든 비아는 SMD 패드 구리와 0.1 mm 이상 떨어져 있습니다.
SMD 패드에 닿던 비아: rev10 13개(패드 안 10 · 가장자리 3), rev11-2 18개(패드 안 14 · 가장자리 4).
`C1` · `C2` · `C3` · `Q2` · `Q3` · `R8` · `R10` · `SW1` · `U1` · `J1` 에 있던 비아를 패드 옆으로 옮기고 짧은 배선(dog-bone)으로 연결했습니다.

## 부품표

| 참조 | 부품 | LCSC | 용도 |
|---|---|---|---|
| U1 | Seeed XIAO nRF52840 `102010448` | `C17209540` | MCU · BLE · USB-C · 충전 IC BQ25100 내장 |
| J1 | BM14B(0.8)-24DS-0.4V(53) | `C3640874` | 키보드 플렉스 커넥터 (28핀) |
| J3 | 스루홀 납땜 패드 2개 (미실장) | — | 셀 전선, 손 납땜. 사각 = `+` · 원형 = `−` |
| SW1 | MSK-12C02 | `C431540` | 전원 스위치 · **정격 50 mA** |
| SW2 | TS-1088-AR02016 | `C720477` | 리셋 → U1 뒷면 패드 17 |
| Q2 | AO3400A | `C347475` | 백라이트 로우사이드 스위치 |
| R8, R9 | 47 Ω 0402 | `C25118` | 백라이트 LED 전류 제한 |
| R10 | 10 kΩ 0402 | `C25744` | Q2 게이트 풀다운 |
| C1 | 10 µF 0603 | `C96446` | `BAT_SW` 벌크 |
| U2 | TP4054 SOT-23-5 | `C382138` | 스위치 OFF 때의 충전 IC · 출력이 셀로 바로 갑니다 |
| R3 | 5.1 kΩ 0402 | `C25905` | U2 충전 전류 약 196 mA (위 경고 참고) |
| C2, C3 | 10 µF 0603 | `C96446` | U2 입력 · 출력 |
| Q3 | AO3400A | `C347475` | 스위치 OFF 동안 리셋 유지 |
| R11 | 1 MΩ 0402 | `C26083` | Q3 게이트 풀다운 |

## 전원

```mermaid
flowchart LR
  CELL["셀 · J3 · VBAT"] --> COM["SW1 공통 단자"]
  COM -->|"ON"| BATSW["BAT_SW<br/>U1 BAT+ · LED 애노드"]
  COM -->|"OFF"| OFF["PWR_OFF<br/>R11"]
  OFF --> Q3["Q3"]
  Q3 -->|"리셋 유지"| U1["U1 XIAO RST"]
  V5["U1 5V 핀 · VBUS_5V"] --> U2["U2 TP4054 · R3"]
  U2 -->|"셀로 직접"| CELL
```

| 상태 | 키보드 | 충전 전류 | `SW1` 통과 전류 |
|---|---|---|---|
| OFF + USB | 꺼짐 | 약 196 mA (`U2`) | 약 0 |
| ON + USB | 켜짐 | 약 246 mA (`U2` 196 + 모듈 50) | 모듈 충전, 최대 50 mA |
| OFF, USB 없음 | 꺼짐 | — | 셀 소모 약 7 µA |
| ON, USB 없음 | 켜짐 | — | 모듈 + 백라이트, 최대 약 30 mA |

- 펌웨어는 `SW1` 이 ON 일 때만 구울 수 있습니다. `SW1` 이 OFF 이면 `Q3` 가 모듈을 리셋 상태로 묶습니다.
- 펌웨어는 P0.13 을 LOW 로 두면 안 됩니다. LOW 이면 모듈 충전 전류가 100 mA 가 되어 `SW1` 정격 50 mA 를 넘습니다.

## 핀 배치

| 신호 | J1 핀 | XIAO 핀 | nRF52840 |
|---|---|---|---|
| COL1 · COL2 · COL3 · COL4 · COL5 | 7 · 9 · 10 · 17 · 19 | NFC2 · D8 · D9 · D0 · D2 | P0.10 · P1.13 · P1.14 · P0.02 · P0.28 |
| ROW1 · ROW2 · ROW3 · ROW4 | 6 · 8 · 18 · 20 | NFC1 · D7 · D1 · D3 | P0.09 · P1.12 · P0.03 · P0.29 |
| ROW5 · ROW6 · ROW7 | 21 · 22 · 27 | D4 · D5 · D6 | P0.04 · P0.05 · P1.11 |
| BL_PWM | — | D10 | P1.15 |
| RESET_N | — (`SW2` · `Q3`) | 뒷면 패드 17 (RST) | — |
| BAT_SW | 24 · 26 (LED 애노드) | 뒷면 패드 19 (BAT+) | — |
| VBUS_5V | — (`U2` 입력) | 14 (5V) | — |

## 기구

| 항목 | 값 |
|---|---|
| USB-C | XIAO 모듈 자체의 USB-C. 단자 면이 동쪽 끝 `x 66.600` 과 나란하고, 중심은 `y 17.69` 입니다 |
| XIAO 모듈 | x 44.135–65.090 · y 8.800–26.600 · 높이 미실측 (약 4.5 mm 추정) |
| 안테나 금지 구역 | 모듈 앞쪽과 아래, x 41.1–48.1 · y 11.3–20.7, 양면. 반대 면의 셀 자리와 64.7 mm² 겹칩니다 |
| 셀 자리 (뒷면) | 302550 셀, x 5.6–55.6 · y 1.3–26.3. 셀 리드는 셀의 서쪽 끝에서 나옵니다 |
| `J3` 패드 | `+` (2.75, 19.5) · `−` (2.75, 24.5) · 간격 5.0 mm · 드릴 1.0 mm · 패드 2.5 mm · `−` 는 접지면과 열차단(thermal relief) 연결 |
| M2 구멍 | 비도금 3개, 드릴 2.2 mm, 풋프린트 `MountingHole_M2_D2.2mm_NPTH` (기판에만 있고 회로도에는 없음). 각 중심에서 지름 5.0 mm 안에 구리·부품이 없습니다. 아래 표 참고 |

### M2 구멍

기판 좌표(mm), 원점은 왼쪽 위 모서리입니다(x = 0 이 서쪽 끝, y = 0 이 플렉스 쪽 끝). 거리는 구멍 중심에서 잰 값입니다.

| 구멍 | x | y | 드릴 | 가장 가까운 구리 | 기판 끝까지 | 셀 자리까지 |
|---|---|---|---|---|---|---|
| H1 | 2.75 | 14.00 | 2.2 | 2.538 | 2.75 (서쪽) | 2.85 |
| H2 | 58.30 | 3.20 | 2.2 | 2.537 | 3.20 (북쪽) | 2.70 |
| H3 | 63.60 | 3.20 | 2.2 | 2.538 | 3.00 (동쪽) | 8.00 |

H2–H3 중심 거리는 5.30 mm 입니다. 네 번째 구멍은 들어가지 않습니다. 셀 자리가 x 5.6–55.6 사이에서 기판 높이 전체를 덮고, 그 서쪽·동쪽 빈 띠는 `SW1` · `J3` · XIAO 모듈이 차지합니다.

## 라이선스

이 기판 설계는 기판 실크에 인쇄된 대로 **CERN Open Hardware Licence Version 2 - Permissive**
(CERN-OHL-P v2, [`LICENSE`](LICENSE)) 를 따릅니다. 처음부터 새로 설계했고 Fairberry 회로를 쓰지 않았습니다.

`library/bbq10ble.pretty/XIAO-nRF52840-SMD.kicad_mod` 의 Seeed XIAO 풋프린트는 Seeed Open Parts Library 를
바탕으로 하며 CC BY-SA 4.0 을 따릅니다 (`library/LICENSE-CC-BY-SA-4.0-Seeed-OPL.txt`).
