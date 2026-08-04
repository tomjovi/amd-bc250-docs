# 사전 준비 사항

시작하기 전에 필요한 모든 것을 확보하세요. 핵심 구성 요소가 없으면 진행이 막힙니다.

## 필수 하드웨어

### 보드

**AMD BC-250 보드**

- 구매처: AliExpress, eBay
- 확인 사항: 모든 BIOS 버전 가능 (P2.00, P3.00, P4.00, P5.00)
- 피해야 할 것: 히트싱크 없음 또는 명백한 물리적 손상

### 전원 공급 장치

**PCIe 8-pin 커넥터가 있는 12V PSU**

최소 요구 사항:

- **전력:** 300W+ 권장 (최소 250W)
- **커넥터:** PCIe 8-pin (6+2 pin)
- **전압:** 적절한 전류를 제공하는 12V 레일

**용례별 전력 소비:**

- 유휴: 70-85W (governor 사용), 85-105W (governor 없음)
- 가벼운 게이밍: 100-150W
- 고부하 게이밍: 150-200W
- 최대 부하 (RT on): 최대 235W (GPU 주파수 패치 시 250W+ 초과 가능)

**권장 PSU:**

- **저예산:** Flex ATX 500W
- **컴팩트:** FSP500-30AS
- **초소형:** MeanWell LOP-300-12 (베어 PCB, 전문 지식 필요)
- **Full ATX:** 집에 있는 400W+ ATX PSU

!!!warning "6-pin 어댑터"
    일부 사용자는 6-pin to 8-pin 어댑터로 성공했다고 보고하지만, **권장하지 않습니다**. 보드는 150W(6-pin 한계) 이상을 소비할 수 있습니다.

### 쿨링

**고정압 120mm 팬**

재고 히트싱크는 패시브이며 랙 마운트 섀시 공기 흐름용으로 설계되었습니다. **반드시** 능동 쿨링을 추가해야 합니다.

**최소:** 1x 120mm 팬
**권장:** push-pull 2x 120mm 팬

**최고 팬 (커뮤니티 테스트 기준):**

1. **Arctic P12 Max / P12 Pro** - 최고 가성비, 6.9 mmH2O 정압 (P12 Pro 더 구하기 쉬움)
2. **Noctua NF-A12x25** - 프리미엄 옵션, 더 조용함
3. **Arctic P14 Max** - 공간이 있으면 더 큰 옵션

!!!danger "팬 요구 사항"
    **고정압 팬**(3+ mmH2O)이 필요합니다. 일반 케이스 팬은 dense fin array에 충분한 공기를 밀어넣지 못합니다.

**히트싱크 수정:** 축류 팬에 필요

- 휘어진 핀을 곧게 펴기 (제조/운송 중 자주 휘어짐)
- 또는 공기 흐름을 위해 fin array 상단 절단 (고급)

[전체 쿨링 가이드 →](../hardware/cooling.md)

### 디스플레이 연결

**DisplayPort 케이블 또는 어댑터**

보드는 **네이티브** DisplayPort 출력을 갖습니다.

**옵션:**

- **최선:** 네이티브 DisplayPort 케이블 (1080p/1440p/4K, 오디오 작동)
- **좋음:** 패시브 DP to HDMI 어댑터 (1080p/1440p, 오디오 작동)
- **피하기:** 액티브 DP to HDMI 어댑터 (영상 작동, 오디오 손상)

!!!info "오디오 제한"
    Linux에서 네이티브 DP 오디오가 부분적으로 손상됨. 패시브 어댑터가 최선의 결과, 또는 USB 오디오로 우회.

[디스플레이 문제 해결 →](../troubleshooting/display.md)

### BIOS 플래싱

**FAT32 USB (크기 무관)**

- 모드 BIOS 플래싱용
- 저렴한 USB 2.0/3.0이면 됨
- FAT32로 포맷해야 함

---

## 필수 소프트웨어

### Linux 배포판

BC-250은 GPU 지원을 위해 Linux가 필요합니다. Windows에는 드라이버가 없습니다.

**권장 (가장 쉬운 설정):**

- **Fedora 43 Workstation** - 가장 많이 테스트됨, 문서화 우수 (Fedora 42는 EOL)
- **Bazzite** - 게이밍 특화, 즉시 사용 가능

**잘 작동하는 배포판:**

- CachyOS (최고 성능, 설정 어려움)
- Manjaro
- Arch Linux (고급 사용자)
- Ubuntu (Mesa 25.1.5+ PPA)
- SteamOS (Mesa 업데이트됨)

**피해야 할 것:**

- Kernel 6.15.0-6.15.6 및 6.17.8-6.17.10 (GPU 드라이버 이슈 — 6.17.11+에서 수정)

[전체 배포판 비교 →](../linux/distributions.md)

### 모드 BIOS 파일

다운로드: [bc250-bios 저장소](https://gitlab.com/TuxThePenguin0/bc250-bios/)

필요 파일:

- `BC250_3.00_CHIPSETMENU.ROM` - 메인 BIOS 파일
- BIOS 플래싱 유틸리티 (저장소에 포함)

[BIOS 플래싱 가이드 →](../bios/flashing.md)

---

## 강력 권장

### 열 관리

**서멀 페이스트**

- 재고 페이스트는 오래되어 건조됨
- **권장:** Arctic MX-4, Thermal Grizzly Kryonaut
- **저예산:** 비전도성 페이스트
- **고급:** PTM7950 phase-change 패드 (최고 온도)

**서멀 패드 (VRAM용)**

모든 GDDR6는 APU 반대편 보드 하단에 있으며, 해당 면이 뜨거워집니다.

- **두께:** 2mm (보드의 간격을 먼저 확인)
- **옵션:** 백플레이트에 히트싱크 추가로 패시브 쿨링

전체 절차는 [메모리 서멀 패드 교체](../hardware/cooling.md#memory-thermal-pad-replacement)를 참고하세요.

### 저장 장치

**M.2 NVMe SSD**

보드에는 M.2 2280 슬롯 1개 (PCIe Gen 2 x2).

- **최소:** OS + 몇 개 게임용 256GB
- **권장:** 편안한 게임 라이브러리용 1TB
- **참고:** USB 3.0 포트로 외장 SSD 가능 (~1 GB/s 제한)

### 연결성

**USB WiFi/Bluetooth 어댑터**

보드에 **내장 무선 없음**.

- **저예산:** USB WiFi 동글
- **권장:** Realtek RTL8822BU 칩셋 (6.12+ kernel 내장 드라이버)
- **대안:** USB-C DAC/헤드폰으로 오디오

!!!warning "WiFi와 커스텀 Kernel"
    일부 커스텀 kernel 빌드나 패치 이미지(예: Bazzite "performance mode")에는 WiFi 어댑터 드라이버가 포함되지 않을 수 있습니다. kernel 변경 또는 이미지 rebase 후 WiFi가 작동하지 않으면 Ethernet으로 연결하고 드라이버를 재설치하세요. in-kernel 드라이버 어댑터(RTL8822BU 등)를 선택하면 호환성이 가장 좋습니다.

### 케이스/마운팅

보드는 베어 PCB이므로 enclosure 또는 마운팅이 필요합니다.

**옵션:**

- **3D 프린트 케이스** - Printables에 많은 디자인
- **GPU enclosure** - BC-250에 맞는 것도 있음
- **DIY:** 스탠드오프 + 아크릴/목재 판
- **랙 마운트:** 원래 용도 (호환 섀시 필요)

BC250 Discord에서 커뮤니티 케이스 디자인과 3D 프린트 옵션을 확인하세요.

---

## 선택 사항이지만 유용

### 도구

- **Phillips 드라이버** - 마운팅, 케이블 관리
- **서멀 페이스트 도구** - 또는 신용카드 사용
- **멀티미터** - 전원 문제 해결

### 복구 도구

**CH341A BIOS Programmer**

플래싱 실패 시 BIOS 복구용 (드물지만 가능).

- BIOS 칩에 클립하여 외부 플래싱
- BIOS brick 시에만 필요 (드묾)

### 모니터링/튜닝

설정 후 Linux 패키지 관리자로 설치:

- **nvtop** - GPU 모니터링
- **sensors** (lm-sensors) - 온도 모니터링
- **mangohud** - 인게임 FPS 오버레이
- **CoolerControl** - 팬 커브 구성

---

---

## 주문 전 확인

### 기존 하드웨어 확인

- [ ] HDMI 또는 DisplayPort 모니터
- [ ] 키보드와 마우스
- [ ] Linux ISO 다운로드용 다른 PC
- [ ] 설치용 USB (8GB+)
- [ ] 기본 도구 (드라이버)

### 빌드 계획

- [ ] 어디에 둘 것인가? (데스크, TV 콘솔, 랙)
- [ ] 어떻게 쿨링할 것인가? (팬 배치)
- [ ] 어떻게 마운트/enclose할 것인가?
- [ ] 오디오 솔루션? (패시브 어댑터, USB DAC, 또는 DisplayPort)

---

## 주문 준비 완료?

목록의 모든 항목을 확보했다면 진행할 준비가 되었습니다:

1. [BIOS 플래싱](../bios/flashing.md) - 하드웨어 도착 후 첫 단계
2. [빠른 시작 가이드](quick-start.md) - 빠른 설정
3. [전체 Linux 설정](../linux/distributions.md) - 상세 설치 가이드

---

**커뮤니티 팁:** BC-250을 먼저 주문하세요 (AliExpress 배송이 가장 오래 걸림), 기다리는 동안 나머지를 주문하세요.
