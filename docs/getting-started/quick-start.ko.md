# 빠른 시작 가이드

이 빠른 체크리스트로 BC-250을 설정하고 실행하세요.

!!!warning "먼저 요구 사항 확인"
    시작하기 전에 [사전 준비 사항](prerequisites.md) 페이지의 모든 항목을 확보했는지 확인하세요.

## 설정 체크리스트

### 1단계: BIOS 플래시 (필수)

!!!danger "먼저 수행해야 함"
    모드된 BIOS는 dynamic VRAM 할당, 적절한 팬 제어 등 필수 기능을 잠금 해제합니다. 이 단계를 건너뛰면 문제가 발생합니다.

1. [bc250-bios 저장소](https://gitlab.com/TuxThePenguin0/bc250-bios/)에서 모드 BIOS 다운로드
2. USB를 FAT32로 포맷
3. BIOS 파일 이름을 `Robin5.00`으로 변경 (R은 대문자)
4. USB 루트 디렉터리에 복사
5. 포함된 플래싱 유틸리티 사용
6. **중요:** 플래싱 후 CMOS 클리어 (배터리 60초 제거)

**난이도:** 쉬움

[전체 BIOS 가이드 →](../bios/flashing.md)

### 2단계: BIOS 구성

시작 중 Del 키로 BIOS 진입 후 구성:

- **VRAM Split:** 512MB (Dynamic)
- **Fan Control:** Full Speed (테스트용) 또는 Customize
- **IOMMU:** **Disabled** (반드시 비활성화 — IOMMU가 손상됨)
- **Boot Mode:** UEFI

!!!info "백플레이트 쿨링 권장"
    백플레이트의 VRAM 칩에는 온도 센서가 없습니다. 게이밍 작업 시 백플레이트에 공기 흐름을 확보하세요. 픽셀 아티팩트가 보이면 VRAM 과열일 수 있습니다 — 팬 추가 또는 케이스 공기 흐름 개선.

[VRAM 구성 가이드 →](../bios/vram.md)

### 3단계: Linux 설치

!!!tip "권장: Fedora 또는 Bazzite"
    Fedora 43과 Bazzite는 즉시 사용 가능한 지원이 가장 좋습니다. 다른 배포판도 작동하지만 수동 설정이 더 필요합니다.

**Fedora 설치:**

1. Fedora 43 Workstation 다운로드
2. 설치 프로그램을 "Basic Graphics Mode"로 부팅 (nomodeset 자동 활성화)
3. 일반적으로 설치 완료
4. 재부팅

**난이도:** 쉬움

[배포판 비교 →](../linux/distributions.md)

### 4단계: 드라이버 & Governor 설치

자동 설정 스크립트 실행:

```bash
# For Fedora 43 (Fedora 42 is EOL — upgrade if still on it)
# Mesa 25.x is included in Fedora 43 repos - no additional setup needed
sudo dnf update

# Install governor from COPR
sudo dnf copr enable filippor/bazzite
sudo dnf install cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

!!!info "TT Governor 대안"
    같은 COPR에서 `cyan-skillfish-governor-tt`도 사용 가능합니다. kernel 주파수 범위 패치가 필요합니다 (Bazzite에 사전 포함).

!!!success "ACPI Fix — 권장"
    [bc250-collective/bc250-acpi-fix](https://github.com/bc250-collective/bc250-acpi-fix)는 CPU C-States (유휴 전력 절감) 및 P-States (CPU 주파수 스케일링 800-3200 MHz)를 활성화합니다. initrd override로 로드됩니다. 설치 지침은 [Governor 페이지](../system/governor.md)를 참고하세요.

!!!warning "Governor 디바이스 타겟팅"
    **알려진 이슈:** Governor가 잘못된 디바이스(card0 vs card1)를 타겟할 수 있습니다. governor 구성에서 올바른 디바이스 할당을 확인하세요.

**난이도:** 쉬움

### 5단계: nomodeset 제거

!!!warning "중요 단계"
    드라이버 설치 후 nomodeset을 **반드시** 제거해야 GPU가 제대로 작동합니다.

**Fedora / 표준 GRUB 배포판:**
```bash
sudo nano /etc/default/grub

# Find this line:
GRUB_CMDLINE_LINUX_DEFAULT="quiet nomodeset"

# Change to:
GRUB_CMDLINE_LINUX_DEFAULT="quiet"

# Save and update GRUB
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Reboot
sudo reboot
```

**Bazzite / Fedora Atomic (rpm-ostree):**

Bazzite는 `/etc/default/grub`을 사용하지 않습니다 — 직접 편집하면 효과가 없습니다. `rpm-ostree kargs`를 사용하세요:

```bash
# Remove nomodeset if it was added
rpm-ostree kargs --delete-if-present="nomodeset"

# Reboot
systemctl reboot
```

또는 영구 kernel 파라미터 변경을 위해 `/etc/default/grub.d/user.cfg` 생성 또는 편집:

```bash
echo 'GRUB_CMDLINE_LINUX_DEFAULT="quiet"' | sudo tee /etc/default/grub.d/user.cfg
```

!!!info "Bazzite는 보통 nomodeset 불필요"
    Bazzite는 일반적으로 nomodeset 없이도 정상 부팅합니다. 추가하지 않았다면 이 단계를 건너뛸 수 있습니다.

### 6단계: 설치 확인

모든 것이 작동하는지 확인:

```bash
# Check Mesa version (should be 25.1+)
glxinfo | grep "OpenGL version"

# Check GPU detected
vulkaninfo | grep deviceName
# Should show: AMD Radeon Graphics (RADV GFX1013)

# Check governor running (use whichever you installed)
systemctl status cyan-skillfish-governor-smu
# Or: systemctl status cyan-skillfish-governor-tt
# Should show: active (running)

# Check GPU frequency
cat /sys/class/drm/card0/device/pp_dpm_sclk
# Should show multiple frequencies, one marked with *
```

### 7단계: Steam & 게이밍 도구 설치

```bash
sudo dnf install steam mangohud goverlay

# Enable Steam Proton for Windows games
# In Steam: Settings → Compatibility → Enable Proton for all titles
```

### 8단계: 게임 테스트!

Steam으로 게임을 실행하세요. 대부분의 게임은 Proton으로 즉시 작동합니다.

Steam 실행 옵션 (게임 우클릭 → Properties → Launch Options):

```bash
RADV_DEBUG=nohiz %command%
```

일부 게임의 그래픽 glitch를 수정합니다.

---

## 빠른 문제 해결

### 디스플레이 없음

**문제:** 설치 중/후 검은 화면
**해결:** nomodeset 파라미터로 부팅 (Fedora Basic Graphics Mode에서 자동 추가)

### GPU 미검출

**문제:** `vulkaninfo`에 llvmpipe 표시, AMD GPU 아님
**해결:**

1. Mesa 25.1+ 설치 확인: `dnf list mesa-*`
2. kernel 버전 확인: `uname -r` (6.18.18 LTS, 6.17.11+, 또는 6.12-6.14 LTS — 6.15.0-6.15.6 또는 6.17.8-6.17.10 아님)
3. GRUB에서 nomodeset 제거 확인

### 성능 저하 / 낮은 FPS

**문제:** 게임이 15-20 FPS로 실행
**해결:**

1. governor 실행 확인: `systemctl status cyan-skillfish-governor-smu`
2. GPU 주파수 확인: `cat /sys/class/drm/card0/device/pp_dpm_sclk`
3. 1500MHz에 고정되어 있지 않아야 함

### 높은 온도

**문제:** GPU 90°C+
**해결:**

1. 팬이 최대 속도로 회전하는지 확인
2. 히트싱크 핀을 곧게 펴기 (자주 휘어 있음)
3. 서멀 페이스트 교체
4. 고정압 팬 사용 (Arctic P12 권장)

[전체 문제 해결 가이드 →](../troubleshooting/display.md)

---

## 다음 단계

BC-250이 실행 중이면:

1. **쿨링 최적화:** [쿨링 가이드](../hardware/cooling.md)
2. **성능 튜닝:** [GPU governor 구성](../system/governor.md)
3. **게임 테스트:** [게임 호환성 목록](../gaming/compatibility.md)
4. **커뮤니티 참여:** GitHub 저장소의 Discord 링크
