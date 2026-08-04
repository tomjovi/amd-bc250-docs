# 빠른 참조 가이드

흔한 질문에 대한 빠른 답변입니다. 자세한 내용은 전체 문서 페이지를 참조하세요.

---

## 빠른 시작 체크리스트

### 하드웨어 설정

- [ ] BC-250 보드
- [ ] PCIe 8핀 300W+ 12V PSU
- [ ] 높은 정압 120mm 팬 (Arctic P12/P14)
- [ ] DisplayPort 케이블 또는 패시브 DP-HDMI 어댑터
- [ ] BIOS 플래시용 USB (FAT32)
- [ ] M.2 NVMe SSD (선택 사항이지만 권장)
- [ ] USB WiFi 어댑터 (보드에 무선 없음)

### 소프트웨어 설정

1. **BIOS 플래시** - [GitLab](https://gitlab.com/TuxThePenguin0/bc250-bios/)에서 modded BIOS 받기
2. **플래시 후 BIOS에서 VRAM을 512MB로 설정**
3. **CMOS 지우기** (USB 플래시 후 필수)
4. **"Basic Graphics Mode"로 Fedora/Bazzite 설치**
5. **Mesa 25.1+ 및 governor 설치용 설정 스크립트 실행**
6. **드라이버 설치 후 GRUB에서 nomodeset 제거**
7. **게임 테스트!**

[전체 빠른 시작 가이드 →](../getting-started/quick-start.md)

---

## 중요 설정

### BIOS 구성

| 설정 | 값 | 이유 |
|---------|-------|-----|
| UMA Frame Buffer Size | 512MB | 동적 VRAM 할당 |
| IOMMU | **반드시 비활성화** | IOMMU 고장 — 디스플레이 실패 및 크래시 유발 |
| Fan Control | Customize | 스톡이 너무 공격적이거나 너무 조용함 |

[BIOS 가이드 →](../bios/flashing.md)

### 커널 요구 사항

- **사용:** 커널 6.18.18 LTS(권장), 6.17.11+, 또는 6.12.x-6.14.x LTS (stable)
- **피하기:** 커널 6.15.0-6.15.6, 6.17.8-6.17.10 (GPU 실패)
- **부팅 파라미터:** 설치 중 `nomodeset`, 드라이버 설치 후 제거

### 커널 파라미터

```bash
# Standard in /etc/default/grub GRUB_CMDLINE_LINUX_DEFAULT:
quiet

# Optional performance boost (+18 FPS in some games):
mitigations=off

# For older kernels < 6.10 only (not needed on 6.10+):
amdgpu.sg_display=0
```

---

## 전원 및 냉각

### 전력 소비

| 상태 | 소비량 |
|-------|-------------|
| 유휴 | 50-80W |
| 가벼운 게임 | 100-150W |
| 고부하 게임 | 150-200W |
| 최대 (RT) | 최대 235W |

### 온도 목표

| 상태 | 온도 | 상태 |
|-------|-------------|--------|
| 유휴 | 40-60°C | ✅ 좋음 |
| 게임 | 70-85°C | ✅ 좋음 |
| 스트레스 | 85-90°C | ⚠️ 주의 |
| 위험 | >90°C | ❌ 너무 뜨거움 |

### 권장 팬

1. **Arctic P12 Max** - 6.9 mmH2O, 최고의 가성비
2. **Noctua NF-A12x25** - 더 조용함, 프리미엄
3. **Arctic P14 Max** - 140mm 옵션

!!!warning "높은 정압 필수"
    3+ mmH2O 정압의 팬이 **필요**합니다. 일반 케이스 팬은 작동하지 않습니다.

[냉각 가이드 →](../hardware/cooling.md)

---

## 소프트웨어 요구 사항

### 운영 체제

**권장:**
- Fedora 43 Workstation (가장 쉬움)
- Bazzite (게임에 최적)
- CachyOS (최고 성능, 설정이 어려움)

**작동함:**
- Manjaro, Arch, Debian (노력 필요)

**작동 안 함:**
- Windows (GPU 드라이버 없음)

**참고:** Mesa 업데이트 후 SteamOS도 작동

### 드라이버 버전

| 구성 요소 | 최소 | 권장 |
|-----------|---------|-------------|
| Mesa | 25.1.0 | 25.3.x+ (Fedora 43에서 25.3.6) |
| Kernel | 6.12.x | 6.18.18 LTS 또는 6.19.x stable |
| Governor | Any | cyan-skillfish-governor-smu (권장) |

[Linux 설정 가이드 →](../linux/distributions.md)

---

## VRAM 구성

### 512MB Dynamic (권장)

- CPU/GPU 사이에서 자동 할당
- ~10-15GB CPU RAM, 필요 시 최대 12GB VRAM
- 대부분의 사용자에게 최적

### 고정 할당

- **10GB/6GB** - AAA 게임에 최적, ZRAM 충돌 해결
- **8GB/8GB** - 균형, AI/컴퓨트에 좋음
- **12GB/4GB** - 가벼운 게임, 최대 시스템 RAM

!!!info "ZRAM 충돌"
    RDR2 또는 Company of Heroes 3가 크래시되면 512MB 동적에서 10GB/6GB 고정으로 전환하세요.

[VRAM 가이드 →](../bios/vram.md)

---

## 디스플레이 연결

### 작동하는 솔루션

| 방법 | 해상도 | 오디오 | 참고 |
|--------|------------|-------|-------|
| Native DP | 최대 4K60 | ✅ | 최선의 옵션 |
| Passive DP-HDMI | 최대 1440p60 | ✅ | 가장 흔함 |
| Active DP-HDMI | 4K60+ | ❌ | 영상만, 오디오 없음 |
| USB DAC | N/A | ✅ | 오디오 우회 |

!!!danger "액티브 어댑터는 오디오를 망가뜨립니다"
    액티브(전원식) DP-to-HDMI 어댑터는 오디오를 제대로 전달하지 않습니다. 패시브 어댑터를 사용하세요.

---

## GPU Governor

governor는 GPU 주파수와 전압을 제어합니다. **게임 성능에 필수입니다.**

### 설치

```bash
# Fedora:
sudo dnf copr enable filippor/bazzite
sudo dnf install cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service

# Bazzite (rpm-ostree):
sudo dnf copr enable filippor/bazzite
rpm-ostree install cyan-skillfish-governor-smu
systemctl reboot
sudo systemctl enable --now cyan-skillfish-governor-smu.service

# Arch/CachyOS:
yay -S cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### 설정

`/etc/cyan-skillfish-governor-smu/config.toml` 편집:

```toml
# Safe starting point:
min_frequency = 1000  # MHz
max_frequency = 2000  # MHz
min_voltage = 700     # mV (hard minimum, don't go lower)
max_voltage = 1050    # mV
```

변경 후 governor 재시작:

```bash
sudo systemctl restart cyan-skillfish-governor-smu
```

### GPU 주파수 확인

!!!note "GPU 카드 번호"
    BC-250 GPU는 일반적으로 `card0`입니다. 다른 GPU(iGPU)도 나열된 시스템에서는 `card1`일 수 있습니다. 확인: `ls /sys/class/drm/ | grep "^card"`.

```bash
cat /sys/class/drm/card0/device/pp_dpm_sclk
# Should show multiple frequencies, current one marked with *
```

governor 없이 GPU는 1500MHz에 고정 = 성능 저하.

[Governor 가이드 →](../system/governor.md)

---

## 흔한 명령

### 시스템 정보

```bash
# Check Mesa version
glxinfo | grep "OpenGL version"

# Check GPU
lspci | grep VGA
vulkaninfo | grep deviceName

# Check RAM/VRAM split
free -h
cat /sys/class/drm/card0/device/mem_info_vram_total

# Check temperatures
sensors

# Monitor GPU
nvtop
```

### GRUB 구성

```bash
# Edit boot parameters
sudo nano /etc/default/grub

# Update GRUB (Fedora/RHEL):
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Update GRUB (Debian/Ubuntu):
sudo update-grub

# Reboot
sudo reboot
```

### Governor 관리

```bash
# Check status (use whichever you installed)
systemctl status cyan-skillfish-governor-smu
# Or: systemctl status cyan-skillfish-governor-tt

# Start/stop
sudo systemctl start cyan-skillfish-governor-smu
sudo systemctl stop cyan-skillfish-governor-smu

# Restart after config change
sudo systemctl restart cyan-skillfish-governor-smu

# View logs
journalctl -u cyan-skillfish-governor-smu -f
```

---

## 게임 성능

### 실행 옵션 (Steam)

대부분의 게임:
```
RADV_DEBUG=nohiz %command%
```

시각적 glitch가 있는 게임 (Mesa < 25.1만 — 25.1+에서는 `nocompute` 자동):
```
RADV_DEBUG=nohiz %command%
```

### 예상 FPS (1080p)

| 게임 | 설정 | FPS 범위 |
|------|----------|-----------|
| Cyberpunk 2077 | High, FSR | 60-90 |
| Control | High, RT off | 60+ |
| Control | Medium, RT on | 30-40 |
| DMC 5 | High | 100+ |
| CS2 | High | 120+ |
| Elden Ring | High | 60 (capped) |

[게임 호환성 목록 →](../gaming/compatibility.md)

---

## 문제 해결 빠른 수정

### 디스플레이 없음

**해결:** `nomodeset` 파라미터로 부팅

```bash
# At GRUB, press 'e'
# Add 'nomodeset' to linux line
# Press Ctrl+X to boot
```

### GPU가 인식되지 않음

**확인:**
1. Mesa 버전 ≥ 25.1: `glxinfo | grep Mesa`
2. 커널 ≤ 6.14: `uname -r`
3. GRUB에서 nomodeset 제거
4. Governor 실행 중: `systemctl status cyan-skillfish-governor-smu`

### BIOS 설정이 유지되지 않음

**해결:** CMOS를 제대로 지우기

1. 전원 차단, 케이블 분리
2. CMOS 배터리 60초간 제거
3. 배터리 없이 전원 버튼 5회
4. 배터리 재장착, 부팅, 재설정

### 게임 크래시

**확인:**
1. VRAM 할당 (512MB 동적 + ZRAM 사용 시 10GB/6GB 고정 시도)
2. ZRAM 비활성화: `sudo systemctl disable zram-swap`
3. Mesa를 최신으로 업데이트
4. 커널 버전 확인 (6.18.18 LTS, 6.17.11+, 또는 6.12-6.14 LTS 사용)

### 높은 온도

**수정:**
1. 팬 회전 확인: `sensors`
2. 히트싱크 핀 정리
3. 서멀 페이스트 교체
4. 높은 정압 팬 확인 (3+ mmH2O)

[전체 문제 해결 →](../troubleshooting/display.md)

---

## 중요 경고

!!!danger "중요 경고"
    1. **USB BIOS 플래시 후 항상 CMOS 지우기**
    2. **BIOS에서 IOMMU 비활성화** (IOMMU 고장 — 반드시 비활성화)
    3. **설치 중 nomodeset 사용, 드라이버 설치 후 제거**
    4. **커널 6.15.0-6.15.6, 6.17.8-6.17.10 피하기** (GPU 드라이버 실패)
    5. **700mV 최소 전압** (이하로 GPU가 1500MHz에 고정)
    6. **액티브 DP-HDMI 어댑터는 오디오를 망가뜨립니다**
    7. **ACPI 수정 권장** — SSDT 테이블이 CPU C-States(유휴 전력) 및 P-States(주파수 스케일링 800-3200 MHz)를 활성화합니다. 커널 6.19.8에서 확인됨. ([bc250-acpi-fix](https://github.com/bc250-collective/bc250-acpi-fix))
    8. **HW 영상 인코딩/디코딩 없음** — Sony가 VCN 펌웨어 차단, 소프트웨어 디코딩만 가능
    9. **Smokeless_UMAF 사용 금지** — 보드에 영구 손상을 유발할 수 있음

---

## 주요 커뮤니티 자료

### 공식 문서
- **GitHub:** https://github.com/mothenjoyer69/bc250-documentation
- **BIOS Repo:** https://gitlab.com/TuxThePenguin0/bc250-bios/
- **Governor:** [Cyan Skillfish Governor SMU](https://github.com/filippor/cyan-skillfish-governor/tree/smu) (권장)

### 커뮤니티
- **Discord:** 활발한 커뮤니티, GitHub에 링크
- **TheRetroWeb:** https://theretroweb.com/motherboards/s/amd-bc-250

### 주요 기여자
- mothenjoyer69 - 설정 스크립트
- Average Data Hoarder - Modded BIOS
- Magnap - Cyan Skillfish Governor
- FilippoR - COPR 패키지, Bazzite 통합

---

**더 자세한 내용이 필요하신가요?** 전체 문서 섹션을 참조하세요:
- [시작하기](../getting-started/introduction.md)
- [BIOS 플래시](../bios/flashing.md)
- [Linux 설정](../linux/distributions.md)
- [문제 해결](../troubleshooting/display.md)
