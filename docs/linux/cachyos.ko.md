# CachyOS 설정 가이드

<img src="https://raw.githubusercontent.com/CachyOS/calamares-config/master/etc/calamares/branding/cachyos/logo.png" alt="CachyOS" width="48"/>

CachyOS는 BORE 스케줄러와 CPU 최적화 패키지를 특징으로 하는 성능 최적화 Arch 기반 Linux 배포판입니다. BC-250에 대해 테스트된 배포판 중 최고의 성능을 제공합니다.

**상태:** 즉시 사용 가능 (2025년 말부터)
**난이도:** 중급 (Arch 기반이지만 설치 프로그램 제공)
**성능:** 전반적으로 최고 (BORE 스케줄러, 최적화된 패키지)
**커널:** 기본적으로 호환 커널 포함

!!! success "2025년 11월 업데이트"
    CachyOS는 이제 기본적으로 호환 커널을 제공합니다. 이전 가이드의 복잡한 커스텀 ISO 빌드 절차는 **더 이상 필요하지 않습니다**. 표준 ISO를 다운로드하고 일반적으로 설치하세요.

!!!tip "스크립트를 선호하세요?"
    [redbeard1083/bc250-toolkit](https://github.com/redbeard1083/bc250-toolkit)은 CachyOS에서 거버너, 스왑, 오버클럭, CU 잠금 해제를 자동화합니다(Limine 부트로더 필요). [커뮤니티 설정 툴킷](distributions.md#community-setup-toolkits)을 참조하세요.

---

## CachyOS를 선택하는 이유

### 장점

- **최고의 게임 성능** - BORE 스케줄러가 프레임 타임과 지연 시간을 개선
- **최적화된 패키지** - 더 빠른 실행을 위한 x86-64-v3/v4 CPU 최적화
- **Mesa 25.1+** 기본 포함
- **커널 관리자 GUI** - 쉬운 커널 관리 및 패치
- **롤링 릴리스** - 최신 패키지 및 드라이버
- **활발한 개발** - 정기적인 업데이트 및 최적화

### 고려 사항

- **롤링 릴리스** - 가끔 유지보수 필요
- **Arch 기반** - Fedora/Bazzite보다 고급
- **패키지 가용성** - 일부 소프트웨어는 AUR 필요할 수 있음
- **초보자에게 친화적이지 않음** - Linux에 익숙한 사용자에게 권장

---

## 설치

### 표준 설치 (권장)

CachyOS는 이제 표준 ISO를 사용하여 BC-250에 직접 설치할 수 있습니다.

**요구 사항:**
- 8GB+ USB 드라이브
- 인터넷 연결
- 15-30분

**단계:**

1. **CachyOS ISO 다운로드:**
   - [cachyos.org](https://cachyos.org/) 방문
   - 최신 ISO 다운로드 (KDE 또는 GNOME 에디션)

2. **부팅 가능 USB 생성:**
   ```bash
   # Linux
   sudo dd if=cachyos.iso of=/dev/sdX status=progress conv=sync && sync
   # Replace /dev/sdX with your USB drive (check with lsblk)

   # Or use Ventoy, balenaEtcher, Rufus, etc.
   ```

3. **BC-250에서 USB 부팅:**
   - BC-250에 USB 연결
   - 전원 켜고 부팅 메뉴에서 USB 선택

4. **설치 프로그램 실행:**
   - 라이브 환경에서 CachyOS 설치 프로그램 실행
   - 설치 마법사 따르기:
     - **파티션:** 자동 또는 수동 (GPT, EFI 파티션)
     - **데스크톱:** KDE Plasma 또는 GNOME
     - **부트로더:** GRUB (권장)
     - **커널:** 기본 선택 (호환되어야 함)

5. **커널 버전 확인:**
   ```bash
   # After installation completes
   uname -r
   # Should show compatible version (6.18.x LTS recommended, or 6.17.11+)
   ```

6. **재부팅 및 사용**

!!! warning "설치 ISO가 부팅되지 않는 경우"
    표준 ISO에 문제가 있는 경우(블랙 스크린, GPU 패닉), 설치 프로그램이 손상된 커널 버전으로 되돌아갔을 수 있습니다. 아래 [레거시 설치 방법](#legacy-installation-method)을 참조하거나 [Arch 마이그레이션](#arch-migration-alternative-method) 방법을 시도하세요.

---

### Arch 마이그레이션 (대안 방법)

Arch Linux를 먼저 설치한 후 CachyOS 저장소로 마이그레이션하여 최적화된 패키지를 사용합니다.

**단계:**

1. **Arch Linux 설치:**

   [Arch 설치 가이드](https://wiki.archlinux.org/title/Installation_guide)를 따르세요

   **주요 선택:**
   - 커널: `linux-lts` (6.18.18 LTS 권장) 또는 `linux` (버전이 6.17.11+인지 확인)
   - 데스크톱: KDE Plasma 또는 GNOME
   - 부트로더: GRUB

2. **Arch Linux 부팅**

3. **CachyOS 마이그레이션 스크립트 실행:**
   ```bash
   wget https://mirror.cachyos.org/cachyos-repo.tar.xz
   tar xvf cachyos-repo.tar.xz
   cd cachyos-repo
   sudo ./cachyos-repo.sh

   # Select x86-64-v3 optimization (best compatibility for Zen 2)
   # Or x86-64-v4 for maximum performance (verify CPU support)
   ```

4. **CachyOS 커널 설치 (선택 사항):**
   ```bash
   # For LTS stability
   sudo pacman -S linux-cachyos-lts linux-cachyos-lts-headers

   # Or for latest features (verify version is compatible)
   sudo pacman -S linux-cachyos linux-cachyos-headers

   # Update GRUB
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   sudo reboot
   ```

5. **확인:**
   ```bash
   uname -r  # Check kernel version
   pacman -Sl cachyos  # Should show CachyOS packages
   ```

---

## 설치 후 설정

### GPU 거버너 설치

거버너 없이는 GPU가 1500MHz에 고정됩니다.

**방법 1: AUR의 SMU 거버너 (권장 — 커널 패치 불필요)**
```bash
# Install cyan-skillfish-governor-smu (bypasses kernel patches entirely)
yay -S cyan-skillfish-governor-smu

# Enable and start
sudo systemctl enable --now cyan-skillfish-governor-smu.service

# Verify
systemctl status cyan-skillfish-governor-smu
```

**방법 2: AUR의 TT 거버너 (대안 — 커널 패치 필요)**
```bash
# Install cyan-skillfish-governor-tt
yay -S cyan-skillfish-governor-tt

# Enable and start
sudo systemctl enable --now cyan-skillfish-governor-tt.service

# Verify
systemctl status cyan-skillfish-governor-tt
```

**방법 3: 소스에서 빌드**

빌드 지침은 [github.com/filippor/cyan-skillfish-governor](https://github.com/filippor/cyan-skillfish-governor)를 참조하세요. SMU 변형은 `smu` 브랜치에 있습니다.

**동작 확인:**
```bash
cat /sys/class/drm/card0/device/pp_dpm_sclk
# Should show multiple frequencies, * moves based on load
# Note: Verify with: ls /sys/class/drm/  (BC-250 is usually card0 unless an iGPU is enumerated first)
```

---

### 센서 구성

```bash
# Install lm_sensors
sudo pacman -S lm_sensors
```

**읽기 전용 모니터링**(온도, 전압, 팬 속도)의 경우:

```bash
echo 'nct6683' | sudo tee /etc/modules-load.d/nct6683.conf
echo 'options nct6683 force=true' | sudo tee /etc/modprobe.d/sensors.conf
sudo mkinitcpio -P
sudo reboot
```

**PWM 팬 제어**의 경우 `nct6687` 모듈을 사용하세요 — 전체 지침은 [센서 가이드](../system/sensors.md)를 참조하세요.

확인:

```bash
sensors
# Should show nct6686-isa-0a20 with temperatures and fan speeds
```

---

### 커널 파라미터

```bash
# Edit GRUB
sudo nano /etc/default/grub

# For kernels 6.10+, amdgpu.sg_display=0 not needed
GRUB_CMDLINE_LINUX_DEFAULT="quiet"

# With performance boost (disables security mitigations):
GRUB_CMDLINE_LINUX_DEFAULT="quiet mitigations=off"

# Update GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo reboot
```

---

### 게임 필수 소프트웨어 설치

```bash
# Steam and gaming tools
sudo pacman -S steam mangohud goverlay gamemode gamescope

# Monitoring tools
sudo pacman -S nvtop htop fastfetch

# Proton GE
sudo pacman -S protonup-qt
```

---

### 레거시 설치 방법

!!! warning "표준 ISO가 실패한 경우에만"
    이 방법은 **표준 CachyOS ISO가 부팅되지 않을 때만**(블랙 스크린, GPU 패닉) 필요합니다. 대부분의 사용자는 위의 [표준 설치](#standard-installation-recommended)를 사용해야 합니다.

CachyOS가 손상된 커널 6.15.0-6.15.6을 제공했을 때의 원래 설치 방법입니다. CachyOS가 호환되지 않는 커널 버전으로 되돌아가면 여전히 유용할 수 있습니다.

**옵션 A: 다른 PC에 설치**
1. BC-250 저장 드라이브 제거
2. 다른 PC에 드라이브 설치 (필요 시 SATA/NVMe 어댑터 사용)
3. CachyOS ISO 부팅 및 BC-250 드라이브에 설치
4. 제거 전 호환 커널 설치:
   ```bash
   sudo pacman -S linux-cachyos-lts linux-cachyos-lts-headers
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```
5. BC-250에 드라이브 다시 설치

**옵션 B: 커스텀 ISO 빌드**
1. 다른 Linux PC에서:
   ```bash
   sudo pacman -S archiso git
   git clone https://github.com/CachyOS/CachyOS-Live-ISO
   cd CachyOS-Live-ISO
   # Replace standard kernel with LTS
   grep -rl 'linux-cachyos' ./ | xargs sed -i 's/linux\-cachyos/linux\-cachyos\-lts/g'
   # Build ISO (follow repo instructions, takes 20-40 min)
   ```
2. 커스텀 ISO를 USB에 플래시하고 일반적으로 설치

---

## 성능 최적화

### BORE 스케줄러

CachyOS 커널에 이미 활성화되어 있음 — 구성 불필요. 표준 CFS 스케줄러 대비 더 나은 게임 성능과 낮은 지연 시간을 제공합니다.

**이점:**
- 프레임 타임 일관성 개선
- 입력 지연 시간 감소
- 게임 중 더 나은 멀티태스킹

### 최적화된 패키지

CachyOS 저장소에는 CPU 최적화 빌드 패키지가 포함되어 있습니다.

**CachyOS 마이그레이션 스크립트 중:**
- 최상의 호환성을 위해 **x86-64-v3** 선택 (Zen 2는 v3를 완전히 지원)
- 최대 성능을 위해 **x86-64-v4** 선택 (CPU가 AVX-512를 지원하는지 확인)

**성능 향상:**
- stock 패키지 대비 일부 게임에서 약 5-10% 더 나은 FPS
- 더 빠른 컴파일, 압축, 인코딩
- 더 반응성 높은 데스크톱

### GPU 주파수 패치

GPU 범위를 1000-2000MHz에서 350-2230MHz로 확장합니다. GPU 주파수 수정에 대한 자세한 내용은 [오버클럭 가이드](../bios/overclocking.md)를 참조하세요.

**빠른 설치:**
```bash
# Use CachyOS Kernel Manager GUI
cachyos-kernel-manager
# Download and apply BC-250 GPU frequency patch
# Rebuild kernel with patch (8-45 minutes depending on method)
```

---

### 팬 제어

```bash
# Install CoolerControl
yay -S coolercontrol

# Enable service
sudo systemctl enable --now coolercontrold

# Launch GUI to set custom fan curves
coolercontrol
```

---

## 확인 체크리스트

```bash
# 1. Check kernel
uname -r  # Expected: 6.18.x-lts (recommended) or 6.17.11+

# 2. Check Mesa
glxinfo | grep "OpenGL version"  # Expected: Mesa 25.1.x+

# 3. Check GPU
vulkaninfo | grep deviceName  # Expected: AMD Radeon Graphics (RADV GFX1013)

# 4. Check governor (use whichever you installed)
systemctl status cyan-skillfish-governor-smu  # Expected: active (running)

# 5. Check GPU frequency
cat /sys/class/drm/card0/device/pp_dpm_sclk  # Expected: Multiple frequencies

# 6. Check sensors
sensors  # Expected: nct6686-isa-0a20, GPU temp, fan speeds
```

---

## 알려진 문제

### 부팅 시 거버너가 시작되지 않음

**증상:** 부팅 시 GPU가 1500MHz에 고정, 게임 실행 후 동작

**알려진 문제** CachyOS/Arch에서 (Fedora에서는 정상)

**우회:** 게임을 한 번 실행하여 활성화, 이후 정상 동작

---

### 커널 호환성

**호환 커널:**
- **6.18.18 LTS** - 현재 LTS, 권장
- **6.17.11+** - 안정성 확인
- **6.12.x - 6.14.x LTS** - 구형이지만 안정적

**손상된 커널 (피하기):**
- **6.15.0 - 6.15.6** - GPU 초기화 실패, 커널 패닉
- **6.17.8-6.17.10** - GPU 드라이버 문제 (6.17.11+에서 수정)
- **6.19.x** - 현재 stable, 잘 동작

손상된 커널을 실수로 설치한 경우:
```bash
# Install working kernel
sudo pacman -S linux-cachyos-lts linux-cachyos-lts-headers
# Or
sudo pacman -S linux-lts linux-lts-headers

# Update GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo reboot
```

---

## BC-250에 CachyOS를 선택하는 이유

**성능:**
- **BORE 스케줄러**가 프레임 타임을 개선하고 지연 시간을 감소
- **최적화된 패키지** (x86-64-v3/v4)가 일부 게임에서 5-10% 더 나은 FPS 제공
- **최신 Mesa** 및 커널 업데이트로 최상의 GPU 성능
- 다른 배포판 대비 더 반응성 높은 데스크톱 느낌

**고급 기능:**
- 쉬운 커널 패치를 위한 **커널 관리자 GUI** (BC-250 GPU 주파수 패치 포함)
- **롤링 릴리스**가 항상 최신 드라이버 및 기능 제공
- **Arch 기반** AUR 패키지 및 Arch Wiki 접근

**트레이드오프:**
- Fedora/Bazzite보다 복잡 (Arch 기반)
- 롤링 릴리스는 가끔 유지보수 필요
- Linux에 익숙한 사용자에게 더 적합

---

## 요약

CachyOS는 표준 설치로 BC-250에서 잘 동작합니다. 이전 가이드의 복잡한 커스텀 ISO 빌드는 대부분의 경우 **더 이상 필요하지 않습니다**. 표준 ISO를 다운로드하고 일반적으로 설치하여 BORE 스케줄러와 최적화된 패키지의 성능 이점을 즐기세요.

**빠른 시작:**
1. [cachyos.org](https://cachyos.org/)에서 CachyOS ISO 다운로드
2. 일반 설치 (설치 마법사 따르기)
3. 호환 커널이 설치되었는지 확인 (6.18.18 LTS 권장, 또는 6.17.11+)
4. GPU 거버너 설치 (AUR의 `cyan-skillfish-governor-smu` 권장)
5. 센서 구성, 게임 도구 설치, 사용

---

## 커뮤니티 리소스

- **CachyOS 웹사이트:** [cachyos.org](https://cachyos.org/)
- **CachyOS Wiki:** [wiki.cachyos.org](https://wiki.cachyos.org/)
- **CachyOS GitHub:** [github.com/CachyOS](https://github.com/CachyOS)
- **GPU 거버너:** [cyan-skillfish-governor-smu](https://github.com/filippor/cyan-skillfish-governor/tree/smu) (권장) 또는 [cyan-skillfish-governor-tt](https://github.com/filippor/cyan-skillfish-governor) (대안)

---

**관련 가이드:**
- [Arch Linux 설정](arch.md) - 수동 Arch 설치용
- [Fedora 설정](fedora.md) - 초보자를 위한 더 쉬운 대안
- [Bazzite 설정](bazzite.md) - 게임 중심 대안
- [GPU 거버너](../system/governor.md) - BC-250 성능에 필수
