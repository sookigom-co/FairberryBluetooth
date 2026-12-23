# 키 배열

## 1. 전기 매트릭스와 실제 키 위치

키보드 모듈은 7행 × 5열 = 35키입니다. ZMK 키 위치 번호는 행 우선입니다: `(행-1) × 5 + (열-1)`.

| 위치 | 전기 ROW/COL | Q10 키 | 실제 줄 | 실제 칸 |
|---|---|---|---|---|
| 0 | ROW1 / COL1 | `Q` | 1 | 0 |
| 1 | ROW1 / COL2 | `E` | 1 | 2 |
| 2 | ROW1 / COL3 | `R` | 1 | 3 |
| 3 | ROW1 / COL4 | `U` | 1 | 6 |
| 4 | ROW1 / COL5 | `O` | 1 | 8 |
| 5 | ROW2 / COL1 | `W` | 1 | 1 |
| 6 | ROW2 / COL2 | `S` | 2 | 1 |
| 7 | ROW2 / COL3 | `G` | 2 | 4 |
| 8 | ROW2 / COL4 | `H` | 2 | 5 |
| 9 | ROW2 / COL5 | `L` | 2 | 8 |
| 10 | ROW3 / COL1 | `sym` | 4 | 0 |
| 11 | ROW3 / COL2 | `D` | 2 | 2 |
| 12 | ROW3 / COL3 | `T` | 1 | 4 |
| 13 | ROW3 / COL4 | `Y` | 1 | 5 |
| 14 | ROW3 / COL5 | `I` | 1 | 7 |
| 15 | ROW4 / COL1 | `A` | 2 | 0 |
| 16 | ROW4 / COL2 | `P` | 1 | 9 |
| 17 | ROW4 / COL3 | `shift(R)` | 4 | 4 |
| 18 | ROW4 / COL4 | `enter` | 3 | 9 |
| 19 | ROW4 / COL5 | `backspace` | 2 | 9 |
| 20 | ROW5 / COL1 | `alt` | 4 | 1 |
| 21 | ROW5 / COL2 | `X` | 3 | 2 |
| 22 | ROW5 / COL3 | `V` | 3 | 4 |
| 23 | ROW5 / COL4 | `B` | 3 | 5 |
| 24 | ROW5 / COL5 | `$` | 3 | 8 |
| 25 | ROW6 / COL1 | `space` | 4 | 2 |
| 26 | ROW6 / COL2 | `Z` | 3 | 1 |
| 27 | ROW6 / COL3 | `C` | 3 | 3 |
| 28 | ROW6 / COL4 | `N` | 3 | 6 |
| 29 | ROW6 / COL5 | `M` | 3 | 7 |
| 30 | ROW7 / COL1 | `mic` | 4 | 3 |
| 31 | ROW7 / COL2 | `shift(L)` | 3 | 0 |
| 32 | ROW7 / COL3 | `F` | 2 | 3 |
| 33 | ROW7 / COL4 | `J` | 2 | 6 |
| 34 | ROW7 / COL5 | `K` | 2 | 7 |


실제 배치는 1줄 10키 / 2줄 10키 / 3줄 10키 / 4줄(엄지 줄) 5키입니다.
알파벳 26개와 특수키 9개(`sym` `alt` `space` `mic` `shift` ×2 `enter` `backspace` `$`)를 더하면 정확히 35개입니다.
이 숫자로 매핑이 실제 Q10 배치와 맞는지 교차 확인했습니다.

## 2. 레이어별 키 배열

### BASE — 기본

| | COL1 | COL2 | COL3 | COL4 | COL5 |
|---|---|---|---|---|---|
| **ROW1** | `&kp Q` | `&kp E` | `&kp R` | `&kp U` | `&kp O` |
| **ROW2** | `&kp W` | `&kp S` | `&kp G` | `&kp H` | `&kp L` |
| **ROW3** | `&sym_key SYM SYM` | `&kp D` | `&kp T` | `&kp Y` | `&kp I` |
| **ROW4** | `&kp A` | `&kp P` | `&sk RSHFT` | `&kp RET` | `&kp BSPC` |
| **ROW5** | `&sk LALT` | `&kp X` | `&kp V` | `&kp B` | `&kp LANG_HANGEUL` |
| **ROW6** | `&kp SPACE` | `&kp Z` | `&kp C` | `&kp N` | `&kp M` |
| **ROW7** | `&sk LCTRL` | `&sk LSHFT` | `&kp F` | `&kp J` | `&kp K` |


### SYM — 기호와 숫자

| | COL1 | COL2 | COL3 | COL4 | COL5 |
|---|---|---|---|---|---|
| **ROW1** | `&kp HASH` | `&kp N2` | `&kp N3` | `&kp UNDER` | `&kp PLUS` |
| **ROW2** | `&kp N1` | `&kp N4` | `&kp FSLH` | `&kp COLON` | `&kp DQT` |
| **ROW3** | `&tog SYM` | `&kp N5` | `&kp LPAR` | `&kp RPAR` | `&kp MINUS` |
| **ROW4** | `&kp STAR` | `&kp AT` | `&sk RSHFT` | `&kp RET` | `&kp BSPC` |
| **ROW5** | `&kp TAB` | `&kp N8` | `&kp QMARK` | `&kp EXCL` | `&kp DLLR` |
| **ROW6** | `&kp SPACE` | `&kp N7` | `&kp N9` | `&kp COMMA` | `&kp DOT` |
| **ROW7** | `&kp N0` | `&sk LSHFT` | `&kp N6` | `&kp SEMI` | `&kp SQT` |


### NAV — 커서와 시스템

| | COL1 | COL2 | COL3 | COL4 | COL5 |
|---|---|---|---|---|---|
| **ROW1** | `&kp ESC` | `&kp PG_UP` | `&kp HOME` | `&kp PG_DN` | `&kp END` |
| **ROW2** | `&kp UP` | `&kp DOWN` | `&kp TAB` | `&kp INS` | `&kp DEL` |
| **ROW3** | `&tog NAV` | `&kp RIGHT` | `&studio_unlock` | `&bootloader` | `&sys_reset` |
| **ROW4** | `&kp LEFT` | `&kp C_PP` | `&sk RSHFT` | `&kp RET` | `&kp BSPC` |
| **ROW5** | `&sk LALT` | `&out OUT_TOG` | `&kp C_VOL_DN` | `&to BT` | `&kp LANG_HANGEUL` |
| **ROW6** | `&kp SPACE` | `&bt BT_PRV` | `&bt BT_NXT` | `&kp C_MUTE` | `&kp C_VOL_UP` |
| **ROW7** | `&sk LCTRL` | `&sk LSHFT` | `&bl BL_TOG` | `&bl BL_INC` | `&bl BL_DEC` |

백라이트는 부팅 시 꺼져 있습니다. NAV 레이어의 `F` 로 켜고 끄며, `J` 로 밝게, `K` 로 어둡게 합니다. 마지막 조작 후 5초가 지나면 상태가 저장되어 다음 부팅에도 유지됩니다. 5초 안에 전원을 끄면 저장되지 않습니다.


### BT — 블루투스

| | COL1 | COL2 | COL3 | COL4 | COL5 |
|---|---|---|---|---|---|
| **ROW1** | `&to BASE` | `&bt_2` | `&bt_3` | `&out OUT_USB` | `&none` |
| **ROW2** | `&bt_1` | `&bt_4` | `&none` | `&none` | `&none` |
| **ROW3** | `&to BASE` | `&bt_5` | `&out OUT_TOG` | `&none` | `&bt_status` |
| **ROW4** | `&lp_bt_clr_all BT_CLR_ALL_CMD 0` | `&bt BT_PRV` | `&sk RSHFT` | `&none` | `&none` |
| **ROW5** | `&none` | `&none` | `&none` | `&out OUT_BLE` | `&none` |
| **ROW6** | `&none` | `&none` | `&lp_bt_clr BT_CLR_CMD 0` | `&bt BT_NXT` | `&none` |
| **ROW7** | `&none` | `&sk LSHFT` | `&none` | `&none` | `&none` |

## 3. 레이어 전환

| 동작 | 결과 |
|---|---|
| `sym` 한 번 | 다음 키 1개만 SYM 레이어 (`&sl`, sticky) |
| `sym` 두 번 | SYM 레이어 고정. 한 번 더 누르면 풀립니다 (`&tog`) |
| `sym` 을 200 ms 이상 누름 | 누르는 동안만 SYM 레이어 (`&mo`) |
| `shift(L)` + `shift(R)` 함께 | NAV 레이어 켜기/끄기 (위치 31 + 17) |
| NAV 에서 `sym` | NAV 에서 나갑니다 |
| NAV 에서 `B` | BT 레이어로 갑니다 (`&to BT`) |
| BT 에서 `sym` 또는 `Q` | BASE 로 돌아갑니다 |

## 4. 블루투스 페어링 키

[페어링](pairing.md) 을 보십시오.

## 5. 한/영 전환

`$` 키는 `LANG_HANGEUL` 을 보냅니다. macOS 는 이 키 코드에 반응하지 않습니다.
macOS 에서는 `Ctrl`+`Space`(`mic` → `space`)로 입력 소스를 바꿉니다.
