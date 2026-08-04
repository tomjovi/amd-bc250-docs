# 하드웨어 핀아웃

BC-250 보드의 상세 커넥터 핀아웃 및 칩 식별.

!!!info "출처"
    이 정보는 [mothenjoyer69의 bc250-documentation](https://github.com/mothenjoyer69/bc250-documentation) 저장소 문서를 기반합니다. mothenjoyer69, Segfault, neggles, yeyus의 리버스 엔지니어링 작업에 감사합니다.

## 커넥터 개요

M.2 헤더부터 시계 방향으로 커넥터를 나열합니다. Pin 1은 일반적으로 PCB의 흰색 silkscreen 삼각형으로 표시됩니다 (아래 `>` 또는 `^`로 표시).

## 저장 장치

### M2_1

M-keyed M.2 슬롯 지원:

- PCIe 2.0 2 lane
- SATA III 연결

## 점퍼

### AUTO_PWRON1

```
> [ 1 2 3 ]
```

| 점퍼 위치 | 동작 |
|-----------------|----------|
| Pins 1-2 | 12V 인가 시 자동 전원 켜기 (기본값) |
| Pins 2-3 | 전원 버튼 누름 대기 |

### CLRCMOS1

```
> [ 1 2 3 ]
```

| 점퍼 위치 | 동작 |
|-----------------|----------|
| Pins 1-2 | CR2032 배터리로 CMOS 전원 (기본값) |
| Pins 2-3 | CMOS 설정 클리어 |

## I2C 및 Debug 헤더

### I2C_HEADER1

```
> [ SCL SDA GND ]
```

SCL 핀은 보드 "하단" 쪽, 전원 커넥터에 가까운 위치입니다.

Intersil PMIC에 대한 PMBUS 통신을 제공하는 I2C 인터페이스를 노출합니다.

### TPMS1 (LPC Header)

부팅 시 모니터링용 18-pin 2.0mm pitch 헤더:

```
 PCICLK -- [  1   2 ] -- GND
  FRAME -- [  3   4 ] -- SMB_CLK_MAIN
PCIRST# -- [  5   6 ] -- SMB_DATA_MAIN
   LAD3 -- [  7   8 ] -- LAD2
     3V -- [  9  10 ] -- LAD1
   LAD0 -- [ 11  12 ] -- GND
           [     14 ] -- S_PWRDWN#
   3VSB -- [ 15  16 ] -- SERIRQ#
    GND -- [ 17  18 ] -- GND
```

LPC는 33MHz `PCICLK`에 대해 클럭됩니다.

**LPC 모니터링 최소 연결:**

```
  [ GND    -     - LAD2 LAD1 -    - - - ]
> [ PCICLK FRAME - LAD3 -    LAD0   - - ]
```

### J2 (JTAG Debug)

보드 하단의 미장착 20-pin 1.27mm pitch footprint. JTAG 디버깅용 AMD HDT+ debug 커넥터입니다.

```
 VDDIO -- [  1   2 ] -- TCK
   GND -- [  3   4 ] -- TMS
   GND -- [  5   6 ] -- TDI
   GND -- [  7   8 ] -- TDO
TRST_L -- [  9  10 ] -- PWROK_BUF
DBRDY3 -- [ 11  12 ] -- RESET_L
DBRDY2 -- [ 13  14 ] -- DBRDY0
DBRDY1 -- [ 15  16 ] -- DBREQ_L
   GND -- [ 17  18 ] -- TEST19
 VDDIO -- [ 19  20 ] -- TEST18
```

참고: `TEST18`, `TEST19`, `DBRDY0` 핀은 이 PCB에서 floating입니다.

## 팬 헤더

### CPU_FAN1

표준 4-pin PWM 팬 헤더:

```
[ PWM Tach 12V GND ]
                ^
```

### J4003 (Multi-Fan Header)

5개 80mm 팬 제어용 2.54mm-pitch 커넥터 (랙 섀시용):

```
[ GND F1T F2T F3T F4T F5T DET     ]
[ GND F1P F2P F3P F4P F5P GND GND ]
   ^
```

| 핀 | 용도 |
|-----|---------|
| `F1T` | Fan 1 (`CPU_FAN1`) Tachometer 신호 |
| `F1P` | Fan 1 PWM 제어 입력 |
| `FnT` | Fan `n` Tachometer |
| `FnP` | Fan `n` PWM 제어 |
| `DET` | 전원 분배 보드에 연결 시 GND |
| `GND` | Ground |

Fan 1 신호는 `CPU_FAN1` tachometer 및 PWM 핀에 해당합니다.

**팬 번호 (BIOS vs Linux):**

| BIOS Fan | Linux Fan (NCT6686) |
|----------|---------------------|
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |
| 4 | 5 |
| 5 | 1 |

## 전원 커넥터

## 전원 공급 장치 제어

!!!danger "네이티브 ATX 전원 제어 없음"
    BC-250에는 네이티브 ATX 24-pin 또는 PS_ON 제어 회로가 없습니다. 표준 ATX PSU는 수동 활성화가 필요합니다.

### 수동 PS_ON 제어

표준 ATX PSU를 사용하려면 PS_ON 신호(녹색 선, 일반적으로 24-pin ATX의 pin 16)를 ground(검은 선)에 수동으로 브리지해야 합니다. 다음으로 가능합니다:

- 순간 푸시 버튼
- 래칭 버튼
- 릴레이 회로

이 브리지 없이 PSU는 켜지지 않습니다.

### PSU 팬 제어 이슈

마더보드 제어 없는 표준 ATX PSU는 BC-250이 tachometer 피드백을 제공할 수 없어 팬이 100% 속도로 계속 실행됩니다. 해결 방법:

- 전용 제어 보드가 있는 PSU 사용 (예: 3.3V 또는 12V 레일에 연결된 릴레이 회로)
- 최대 속도 팬 작동 수용

**권장 BIOS 설정:** 외부 PSU 제어 솔루션 사용 시 AUTO_PWRON1을 pins 1-2(자동 전원 켜기)로 설정.

### TPMS1 3.3V 전원 레일

TPMS1의 3.3V 핀(pin 9)은 보드 전원이 켜진 상태에서만 활성화되어, 시스템 전원 상태를 감지해야 하는 릴레이 또는 제어 회로에 적합합니다.

### J1000 (PCIe 8-pin)

표준 8-pin PCIe 전원 커넥터:

```
[ GND GND GND GND ]
[ GND 12V 12V 12V ]
```

**권장 선 굵기:** 안정적인 전원 공급을 위해 최소 16AWG.

**전류 용량:** MiniFit Jr 접점은 9A 처리 가능 (산업용 접점은 최대 13A). 3개 12V 핀으로 이 커넥터는 최대 324W (9A × 3 × 12V), 산업용 접점으로 최대 468W 공급 가능.

오버클럭 또는 고전력 응용에서는 J2000/J2001 전원을 보완하거나 보드에 직접 솔더링을 고려하세요.

### J2000 및 J2001

Molex Micro-Fit BMI [444280801](https://www.molex.com/en-us/products/part-detail/444280801) 호환 대체 전원 커넥터:

```
        J2000                J2001
   v                     v
[ LED1 12V 12V 12V ]  [ 12V 12V 12V PGD ]
[ LED2 GND GND GND ]  [ GND GND GND GND ]
```

| 핀 | 용도 |
|-----|---------|
| `PGD` | `PGOOD` - PSU2가 랙 섀시에 연결 시 5V |
| `LED1` | Active-low LED 출력 - 녹색 backplane LED 미러 |
| `LED2` | Active-low LED 출력 - 빨간 backplane LED 미러 |

이 커넥터에서 전원 공급 시 redundancy를 위해 J2000과 J2001을 모두 사용하세요.

## SPI Flash 헤더

### J4004

BIOS SPI flash 칩 재플래싱용 2.54mm 헤더:

```
[ GND SCLK MOSI UNK ]
[ VCC  CS  MISO     ]
   ^
```

| 핀 | 기능 |
|-----|----------|
| VCC | 3.3V |
| GND | Ground |
| CS | Chip Select |
| SCLK | Serial Clock |
| MOSI | Master Out, Slave In |
| MISO | Master In, Slave Out |
| UNK | Unknown (10kOhm 저항으로 ground에 연결) |

## 보조 칩 식별

| # | Designator | Chip | 설명 |
|---|------------|------|-------------|
| 1 | `M2U2` | NXP CBTL04083B | 2:1 PCIe x4 Multiplexer |
| 2 | `PUIO1` | Intersil ISL95712 | Core supply PMIC |
| 3 | `PUA11`, etc | Intersil ISL99360 | Smart Power Stage (phase controller) |
| 4 | `PUA1` | Intersil ISL69247 | Main PMIC |
| 5 | `U30` | Realtek RTL8111H | Ethernet NIC (PCIe x1) |
| 6 | `BIOS_A1` | Winbond 25Q128JVSQ | 16MiB SPI flash (BIOS) |
| 7 | `SU1` | AMD 218-0844029 | A68H Bolton-D2H FCH chipset |
| 8 | `UIO1` | Nuvoton NCT6686D | SuperIO controller |
| 9 | `SIO1_R` | Macronix MX25L4006E | 512KiB SPI flash (SuperIO program) |

!!!danger "두 개의 Flash 칩"
    보드에는 SPI flash 칩이 두 개 있습니다. BIOS 플래싱 시:

    - **대상:** `BIOS_A1` (16MB) - Winbond 또는 Macronix
    - **피하기:** `SIO1_R` (512KB) - 이 칩을 플래시하면 SuperIO controller가 brick됩니다

## 참고

- [하드웨어 사양](specifications.md)
- [전원 요구 사항](power.md)
- [BIOS 플래싱 가이드](../bios/flashing.md)
- [센서 & 모니터링](../system/sensors.md)
