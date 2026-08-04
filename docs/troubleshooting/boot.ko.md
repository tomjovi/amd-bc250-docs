# 부팅 문제 해결 가이드

BC-250의 부팅 문제를 진단하고 해결하는 완전한 가이드입니다. 설치 중 검은 화면부터 커널 패닉, 부트로더 문제까지 모두 다룹니다.

---

## 빠른 진단 플로우차트

**여기서부터 문제를 식별하세요:**

1. **보드에 전원이 들어오나요?** (팬 회전, LED 점등)
   - **아니오** → [하드웨어 문제](#hardware-power-issues) 참조
   - **예** → 2번으로 계속

2. **BIOS 메뉴가 보이나요?** (부팅 중 Del 키)
   - **아니오** → [하드웨어 문제](#hardware-power-issues) 참조
   - **예** → 3번으로 계속

3. **부팅을 시도하면 어떻게 되나요?**
   - **설치 중 검은 화면** → [설치 중 디스플레이 없음](#no-display-during-installation)
   - **설치 후 검은 화면** → [설치 후 디스플레이 없음](#no-display-after-installation)
   - **부팅 후 검은 화면, OS 없음** → [GRUB 이후 검은 화면](#black-screen-after-grub)
   - **부팅 중 멈춤/동결** → [부팅 멈춤](#boot-hangs-or-freezes)
   - **커널 패닉 또는 오류 메시지** → [부팅 시 커널 패닉](#kernel-panic-on-boot)
   - **GRUB이 나타나지 않음** → [GRUB/부트로더 문제](#grubbootloader-problems)

---

## 설치 중 디스플레이 없음

### 문제: 설치 프로그램 부팅 시 검은 화면

**증상:**
- USB로 부팅되지만 화면이 검게 됨
- 설치 프로그램이 나타나지 않음
- 모니터에 "No Signal" 표시
- BIOS에서는 작동하지만 설치 프로그램에서는 안 됨

**원인:**
설치 프로그램에 BC-250 GPU 드라이버가 없습니다. Linux framebuffer(KMS)가 GPU 초기화를 시도하지만 실패하여 디스플레이가 나오지 않습니다.

**해결: nomodeset 파라미터 사용**

!!!tip "Fedora: 기본 그래픽 모드 사용"
    Fedora 설치 프로그램 부팅 메뉴에서:

    1. **"Troubleshooting"** 선택
    2. **"Install in Basic Graphics Mode"** 선택

    이렇게 하면 `nomodeset`이 자동으로 활성화됩니다.

#### 수동 방법 (모든 배포판)

1. GRUB 부팅 메뉴에서 **e** 키를 눌러 부팅 항목 편집
2. `linux` 또는 `linuxefi`로 시작하는 줄 찾기
3. 해당 줄의 끝으로 이동
4. 공백을 추가한 뒤 `nomodeset` 입력
5. **Ctrl+X** 또는 **F10**을 눌러 부팅

**예시:**
```bash
# Before:
linux /vmlinuz root=live:CDLABEL=Fedora quiet

# After:
linux /vmlinuz root=live:CDLABEL=Fedora quiet nomodeset
```

#### nomodeset이 하는 일

- **커널 모드 설정(KMS) 비활성화** - 커널이 GPU를 초기화하지 않음
- **VESA/UEFI framebuffer로 폴백** - 기본 디스플레이 모드 사용
- **GPU 드라이버 없이 디스플레이 가능** - 모든 GPU에서 작동
- **설치 진행 가능** - 설치를 완료할 수 있음

!!!warning "드라이버 설치 후 반드시 제거"
    Mesa 드라이버가 설치되면 `nomodeset`을 **반드시** 제거해야 GPU 가속이 작동합니다. [nomodeset 제거](#removing-nomodeset-after-driver-installation) 참조.

---

## 설치 후 디스플레이 없음

### 문제: 설치는 완료되었지만 부팅 시 디스플레이 없음

**증상:**
- 설치가 성공적으로 완료됨
- 시스템 부팅 (팬 회전, LED 점등, 디스크 활동)
- 디스플레이에 "No Signal" 또는 검은 화면
- 로그인 화면에 도달할 수 없음

**원인:**
설치 프로그램과 동일한 문제 — GPU 드라이버가 아직 설치되지 않았습니다. 시스템이 그래픽을 초기화하려다 실패합니다.

**해결 옵션:**

#### 옵션 1: nomodeset으로 부팅 (권장)

1. 전원을 켜고 **즉시** GRUB 메뉴 확인 (5초 동안 표시)
2. GRUB이 나타나면 **e** 키를 눌러 편집
3. `linux`가 있는 줄 찾기 (보통 `linux /boot/vmlinuz`로 시작)
4. 해당 줄 끝에 `nomodeset` 추가
5. **Ctrl+X**를 눌러 부팅

GRUB이 나타나지 않는 경우:
- 부팅 중 **Shift**(BIOS) 또는 **Esc**(UEFI) 키를 누르고 유지
- 또는 BIOS 화면 직후 키를 반복해서 누르기

6. 부팅 후 드라이버 설치 (배포판 가이드 참조)
7. `nomodeset` 영구 제거 (아래 참조)

#### 옵션 2: 복구 모드

일부 배포판은 기본 그래픽이 포함된 복구/안전 모드를 제공합니다:

1. GRUB에서 "Advanced options" 선택
2. "(recovery mode)" 접미사가 있는 커널 선택
3. 네트워킹이 있는 "Resume normal boot" 선택
4. 부팅 후 드라이버 설치
5. 정상적으로 재부팅

#### 옵션 3: 드라이버를 미리 다운로드한 뒤 재설치

1. `nomodeset`으로 설치 프로그램 다시 부팅
2. OS 설치
3. 재부팅 전에 설치된 시스템에 chroot
4. 설치 프로그램에서 Mesa 25.1+ 설치
5. `nomodeset` 없이 재부팅

---

## GRUB 이후 검은 화면

### 문제: GRUB은 보이지만 항목 선택 후 검은 화면

**증상:**
- GRUB 메뉴가 나타나고 작동함
- 부팅 항목 선택
- 화면이 검게 되고 아무 일도 일어나지 않음
- 시스템이 멈춘 것 같음

**원인:**
커널은 로드되지만 드라이버가 없거나 호환되지 않아 디스플레이를 초기화할 수 없음.

**즉시 해결:**

1. 재부팅 후 GRUB 메뉴로 이동
2. 부팅 항목 강조
3. **e** 키를 눌러 편집
4. 커널 줄에 `nomodeset` 추가
5. **Ctrl+X**를 눌러 부팅

**장기 해결:**

nomodeset으로 부팅한 후:

```bash
# Check if drivers installed
glxinfo | grep "OpenGL version"
# Should show Mesa 25.1+

# If not installed, install drivers first
# (See distribution-specific guides)

# Then verify kernel version
uname -r
# Should be 6.18.18 LTS (recommended), 6.17.11+, or 6.12.x-6.14.x LTS (stable)
# AVOID 6.15.0-6.15.6 and 6.17.8-6.17.10
```

커널이 6.15.0-6.15.6 또는 6.17.8-6.17.10인 경우:
```bash
# Fedora - install working kernel
sudo dnf install kernel-6.18.18-*  # current LTS, recommended

# List available kernels
sudo grubby --info=ALL

# Set working kernel as default
sudo grubby --set-default /boot/vmlinuz-6.18.*
```

!!!danger "문제 있는 커널 버전"
    커널 버전 6.15.0-6.15.6 및 6.17.8-6.17.10은 Cyan Skillfish GPU와 드라이버 호환성 문제가 있습니다. 최상의 성능을 위해 6.18.18 LTS(권장) 또는 6.17.11+를 사용하세요.

---

## 부팅 멈춤 또는 동결

### 문제: 부팅이 시작되지만 멈춤

**증상:**
- 부팅 프로세스 시작 (텍스트 스크롤 또는 로고)
- 특정 지점에서 멈춤
- 오류 메시지 없이 그냥 멈춤
- 로그인 화면에 도달하지 못함

**흔한 원인 및 해결:**

#### 1. IOMMU 충돌

**진단:**
부팅 로그에서 "AMD-Vi" 메시지 이후 시스템 멈춤.

**해결:**
BIOS에서 IOMMU 비활성화:

1. 재부팅 후 **Del** 키로 BIOS 진입
2. **Advanced** 또는 **Chipset Configuration**으로 이동
3. **IOMMU** 또는 **AMD IOMMU** 찾기
4. **Disabled**로 설정
5. 저장 후 종료 (F10)

부팅 후 확인:
```bash
dmesg | grep -i iommu
# Should show: "AMD-Vi: AMD IOMMU disabled"
```

!!! danger "BC-250에서 IOMMU는 고장"
    BC-250에서 IOMMU는 고장 상태이며 디스플레이 문제, 검은 화면, 시스템 불안정을 유발합니다. **항상 비활성화 상태로 유지**하세요. 가상화용으로도 IOMMU는 이 보드에서 안정적으로 작동하지 않습니다.

#### 2. VRAM 할당이 적용되지 않음

**진단:**
BIOS에서 512MB 동적 VRAM을 설정했지만 설정이 유지되지 않음.

**원인:**
CMOS를 지우지 않으면 플래시 후 BIOS 설정이 유지되지 않습니다.

**해결:**
CMOS 지우기:

**방법 A: 배터리 제거**
1. 완전히 전원 차단
2. 전원 케이블 분리
3. CR2032 CMOS 배터리 제거
4. 60초 대기 (또는 전원 버튼 5회 누르기)
5. 배터리 재장착
6. 전원 켜기, BIOS 진입
7. VRAM 할당 재설정
8. 저장 후 종료

**방법 B: CMOS 점퍼**
1. 전원 차단 및 케이블 분리
2. 보드의 CLR_CMOS 점퍼 찾기
3. 점퍼를 지우기 위치로 이동 (보드 핀아웃 참조)
4. 10초 대기
5. 점퍼를 정상 위치로 복귀
6. 전원 켜고 BIOS 재설정

!!!success "플래시 후 '브릭' 문제의 대부분 해결"
    BIOS 플래시 후 보드가 죽은 것처럼 보이면 90% 확률로 CMOS 지우기로 해결됩니다.

#### 3. RAM 부족 (ZRAM 충돌)

**진단:**
데스크톱 또는 애플리케이션 로드 시 시스템 멈춤.

**원인:**
ZRAM(압축 스왑)이 512MB 동적 VRAM 할당과 충돌.

**해결:**
ZRAM 비활성화:

```bash
# Temporarily disable
sudo swapoff /dev/zram0

# Permanently disable
sudo systemctl disable systemd-zram-setup@zram0.service

# Or reduce ZRAM size
# Edit /etc/systemd/zram-generator.conf
[zram0]
zram-size = ram / 4  # Instead of ram / 2
```

**대안:**
BIOS에서 512MB 동적에서 고정 할당(10GB RAM / 6GB VRAM)으로 전환.

#### 4. 부팅 타임아웃 문제

**진단:**
90초 이상 멈춘 후 계속 진행.

**가능한 원인:**
- 네트워크 타임아웃 대기
- systemd 서비스 실패
- 스왑 파티션 없음

**해결:**
부팅 로그 확인:
```bash
# After successful boot
journalctl -b | grep -i "time"
journalctl -b | grep -i "fail"

# Look for timed out services
systemctl --failed
```

문제가 있는 서비스 비활성화:
```bash
sudo systemctl disable <service-name>
```

---

## 부팅 시 커널 패닉

### 문제: 커널 패닉 오류 메시지

**증상:**
- 부팅 프로세스 시작
- 커널 패닉 메시지 표시
- 자주 "unable to mount root" 언급
- 시스템 완전 정지

**흔한 원인:**

#### 1. 잘못된 커널 버전

**오류 메시지:**
- "Kernel panic - not syncing: VFS: Unable to mount root fs"
- "amdgpu initialization failed"
- GPU 관련 크래시 메시지

**해결:**
이전 커널로 부팅:

1. GRUB 메뉴에서 **"Advanced options"** 선택
2. 이전 커널 선택 (6.12 또는 6.13)
3. 시스템이 성공적으로 부팅되면 기본값으로 설정:

```bash
# List all installed kernels
sudo grubby --info=ALL

# Set older kernel as default
sudo grubby --set-default /boot/vmlinuz-6.18.*

# Or remove broken kernel
sudo dnf remove kernel-6.15.5\* kernel-6.17.8\*  # Fedora (example versions)
sudo apt remove linux-image-6.15.5\* linux-image-6.17.8\*  # Debian/Ubuntu
```

#### 2. 손상된 initramfs

**오류 메시지:**
- "Failed to execute /init"
- "Unable to find root device"
- "No init found"

**해결:**
initramfs 재생성:

1. USB 설치 프로그램으로 부팅
2. 설치된 시스템에 chroot:

```bash
# Mount root partition
sudo mount /dev/nvme0n1p2 /mnt  # Adjust device name
sudo mount /dev/nvme0n1p1 /mnt/boot/efi  # If separate boot

# Chroot
sudo arch-chroot /mnt  # Arch-based
# Or on Debian/Ubuntu:
for i in /dev /dev/pts /proc /sys /run; do sudo mount -B $i /mnt$i; done
sudo chroot /mnt

# Regenerate initramfs
# Fedora/RHEL:
sudo dracut -f

# Debian/Ubuntu:
sudo update-initramfs -u -k all

# Arch:
sudo mkinitcpio -P

# Exit chroot and reboot
exit
sudo umount -R /mnt
sudo reboot
```

#### 3. initramfs에 드라이버 없음

**해결:**
initramfs에 amdgpu 드라이버 포함 확인:

```bash
# Fedora/RHEL - edit /etc/dracut.conf.d/amdgpu.conf
add_drivers+=" amdgpu "

# Debian/Ubuntu - edit /etc/initramfs-tools/modules
amdgpu

# Arch - edit /etc/mkinitcpio.conf
MODULES=(amdgpu)

# Regenerate initramfs (commands above)
```

---

## GRUB/부트로더 문제

### GRUB이 나타나지 않음

**증상:**
- 시스템이 검은 화면으로 직접 부팅
- 부팅 메뉴 표시 없음
- 옵션 선택 또는 항목 편집 불가

**해결:**

#### GRUB 메뉴 표시

GRUB 설정을 편집하여 항상 메뉴 표시:

```bash
# Boot from live USB with nomodeset
# Mount system partition and chroot (see above)

sudo nano /etc/default/grub

# Find and change:
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0

# To:
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10

# Update GRUB
# Fedora:
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Debian/Ubuntu:
sudo update-grub

# Arch:
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

#### GRUB 강제 표시

임시 방법:
- 부팅 중 **Shift** 키 유지 (BIOS 시스템)
- 부팅 중 **Esc** 키 반복 입력 (UEFI 시스템)
- GRUB 로드 중 전원을 껐다 켜서 부팅 중단

### GRUB 명령줄 또는 복구 모드

**증상:**
- 부팅이 `grub>` 프롬프트로 전환
- 또는 `grub rescue>` 프롬프트
- 부팅 항목 표시 없음

**원인:**
GRUB이 설정 또는 부팅 파일을 찾을 수 없음.

**grub> 프롬프트에서 해결:**

```bash
# List partitions
grub> ls
(hd0) (hd0,gpt1) (hd0,gpt2)

# Find root partition (try each)
grub> ls (hd0,gpt2)/boot
# If you see vmlinuz files, that's your boot partition

# Set root
grub> set root=(hd0,gpt2)
grub> set prefix=(hd0,gpt2)/boot/grub

# Load config
grub> insmod normal
grub> normal
```

**grub rescue> 프롬프트에서 해결:**

```bash
grub rescue> set prefix=(hd0,gpt2)/boot/grub
grub rescue> set root=(hd0,gpt2)
grub rescue> insmod normal
grub rescue> normal
grub rescue> boot
```

성공적으로 부팅한 후 GRUB 재설치:

```bash
# Fedora:
sudo grub2-install /dev/nvme0n1
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Debian/Ubuntu:
sudo grub-install /dev/nvme0n1
sudo update-grub

# Arch:
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### systemd-boot 문제

GRUB 대신 systemd-boot를 사용하는 배포판:

**문제:**
부팅 항목이 없거나 작동하지 않음.

**해결:**

```bash
# Boot from live USB
sudo mount /dev/nvme0n1p2 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot

# Reinstall systemd-boot
bootctl --path=/mnt/boot install

# Regenerate entries
sudo arch-chroot /mnt  # Or appropriate chroot command
bootctl update
exit

# Reboot
```

---

## 드라이버 설치 후 nomodeset 제거

드라이버가 설치되면 GPU 가속이 작동하도록 `nomodeset`을 **반드시** 제거해야 합니다.

### 영구 제거

**Fedora/RHEL:**
```bash
# Edit GRUB config
sudo nano /etc/default/grub

# Find line:
GRUB_CMDLINE_LINUX_DEFAULT="quiet nomodeset"

# Remove 'nomodeset':
GRUB_CMDLINE_LINUX_DEFAULT="quiet"

# Update GRUB
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Reboot
sudo reboot
```

**Debian/Ubuntu:**
```bash
sudo nano /etc/default/grub

# Remove 'nomodeset' from:
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"

# Update
sudo update-grub
sudo reboot
```

**Arch:**
```bash
sudo nano /etc/default/grub

# Remove 'nomodeset'

# Update
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo reboot
```

**systemd-boot:**
```bash
sudo nano /boot/loader/entries/arch.conf

# Remove 'nomodeset' from options line
options root=UUID=xxx rw nomodeset  # Before
options root=UUID=xxx rw            # After

# Save and reboot
```

### 제거 확인

재부팅 후:
```bash
# Check kernel command line
cat /proc/cmdline
# Should NOT contain 'nomodeset'

# Check GPU acceleration working
glxinfo | grep "direct rendering"
# Should show: "direct rendering: Yes"

# Check Vulkan
vulkaninfo --summary | grep deviceName
# Should show: AMD Radeon Graphics (RADV GFX1013)
```

---

## 부팅에 영향을 주는 BIOS 설정

특정 BIOS 설정이 부팅 문제를 유발할 수 있습니다:

### IOMMU (AMD-Vi)

**권장:** **반드시 비활성화** (BC-250에서 IOMMU는 고장)

**위치:** Advanced → AMD CBS → NBIO → IOMMU

**비활성화 이유:**
- **BC-250에서 IOMMU는 고장**
- 디스플레이 실패, 검은 화면, 크래시 유발
- 가상화/GPU 패스스루에도 안정적으로 작동하지 않음

### VRAM 할당

**권장:** 대부분의 사용자에게 **512MB (Dynamic)**

**위치:** Advanced → Chipset → UMA Frame Buffer Size

**중요:**
- 플래시 후 CMOS 지우기 없이는 설정이 유지되지 않음
- 고정 할당(4GB, 6GB, 8GB)이 일부 용도에서 더 안정적
- 동적 512MB는 ZRAM과 충돌할 수 있음

### Secure Boot

**권장:** **비활성화**

**이유:**
- Secure Boot가 켜져 있으면 커스텀 커널이 부팅되지 않음
- 패치된 커널(주파수 범위 수정)은 비활성화 필요
- 대부분의 Linux 배포판은 비활성화 시 더 잘 작동

### CSM (Compatibility Support Module)

**권장:** **비활성화** (순수 UEFI 모드)

**이유:**
- 최신 Linux 배포판은 UEFI 선호
- CSM이 부팅 순서 문제를 유발할 수 있음
- UEFI 모드에서 DisplayPort 초기화가 더 좋음

---

## 하드웨어 전원 문제

### 보드에 전원은 들어오지만 부팅되지 않음

**증상:**
- 팬 회전
- LED 점등
- 디스플레이 없음, 부팅 활동 없음
- BIOS 접근 불가

**확인 사항:**

#### 1. 8핀 전원 연결 확인
- 단단히 장착되어 있는지 확인
- 핀이 꺾어졌는지 확인
- PSU 레일이 12V를 공급하는지 확인
- 가능하면 멀티미터로 테스트

#### 2. 최소 전원 요구 사항
- 최소 300W PSU
- 안정성을 위해 400W+ 권장
- Dell 220W 어댑터는 부하 시 부족
- ATX PSU 또는 서버 PSU(HP/Dell 750W+) 사용

#### 3. CMOS 배터리
- CMOS 배터리를 장착한 상태로 부팅 시도
- 일부 보드는 CMOS 배터리 없이 POST하지 않음
- 새 CR2032 사용

#### 4. 단락 확인
- 보드에 금속 이물질이 있는지 검사
- 마운팅 스탠드오프가 트레이스를 단락시키지 않는지 확인
- 히트싱크에 닿는 꺾인 커패시터 확인

#### 5. Windows 파티션이 있는 NVMe SSD
NVMe SSD에 이전에 Windows가 설치되어 있으면 보드가 완전히 부팅되지 않을 수 있습니다.

**증상:**
- 보드가 전혀 반응하지 않음
- BIOS 없음, 디스플레이 없음
- SSD를 제거하면 정상 작동

**해결:**
1. BC-250에서 SSD 제거
2. USB 어댑터로 다른 컴퓨터에 연결
3. 모든 파티션 삭제 (특히 Windows EFI 및 복구 파티션)
4. BC-250에 다시 설치

```bash
# On another Linux system, wipe the drive:
sudo wipefs -a /dev/sdX  # Replace sdX with your SSD
# Or use GParted to delete all partitions
```

---

## 진단 명령

### 부팅 프로세스 확인

```bash
# View current boot
journalctl -b

# Previous boot (if current boot fails)
journalctl -b -1

# Kernel messages
dmesg | less

# Boot time analysis
systemd-analyze blame

# Critical errors only
journalctl -p 3 -b
```

### GPU 초기화 확인

```bash
# GPU detected?
lspci | grep VGA
# Should show: AMD/ATI Device [1002:13fe]

# Driver loaded?
lsmod | grep amdgpu

# GPU initialization errors
dmesg | grep -i amdgpu | grep -i error

# Firmware loading
dmesg | grep -i firmware
```

### 디스플레이 연결 확인

```bash
# Displays detected
xrandr --listproviders
# Should show: Provider 0: AMD Radeon Graphics

# DRM devices
ls -la /sys/class/drm/
# Should show card0, card0-DP-1

# Current display mode
xrandr
```

### 커널 명령줄 확인

```bash
# Current boot parameters
cat /proc/cmdline

# Should show parameters like:
# BOOT_IMAGE=/vmlinuz root=UUID=xxx rw quiet

# Should NOT contain 'nomodeset' after drivers installed
```

---

## 복구 절차

### 완전한 부팅 실패 복구

변경 후 시스템이 완전히 부팅되지 않는 경우:

**1단계: Live USB 부팅**
- 설치된 것과 동일한 배포판 사용
- 필요 시 `nomodeset`으로 부팅

**2단계: 시스템에 chroot**
```bash
# Mount root partition
sudo mount /dev/nvme0n1p2 /mnt

# Mount boot if separate partition
sudo mount /dev/nvme0n1p1 /mnt/boot

# Mount system directories
for i in /dev /dev/pts /proc /sys /run; do
    sudo mount -B $i /mnt$i
done

# Chroot
sudo chroot /mnt
```

**3단계: 설정 수정**
```bash
# Restore GRUB defaults
sudo nano /etc/default/grub
# Add nomodeset back temporarily

# Regenerate config
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Or reinstall GRUB entirely
sudo grub2-install /dev/nvme0n1
```

**4단계: 드라이버 설치/재설치**
```bash
# Install Mesa 25.1+ (see distro guides)
# Regenerate initramfs
# Exit chroot and reboot
```

### BIOS 복구

BIOS가 손상된 것으로 보이는 경우:

**방법 1: USB로 재플래시**
1. BIOS 파일이 있는 부팅 가능 USB 생성
2. USB로 부팅 (자동으로 진행되어야 함)
3. 플래시 프로세스 대기 (LED 깜빡임)
4. 완료 후 전원 차단
5. CMOS 지우기
6. 부팅 후 재설정

**방법 2: 하드웨어 프로그래머**
USB 방법이 실패하는 경우:

1. CH341A 프로그래머 구매 (AliExpress에서 약 $5)
2. 보드의 SPI 플래시 칩 찾기 (W25Q64)
3. 프로그래머로 정상 BIOS 플래시
4. 자세한 단계는 BIOS 복구 가이드 참조

[BIOS 복구 가이드 →](../bios/recovery.md)

---

## 흔한 부팅 문제 요약

| 증상 | 가장 가능성 높은 원인 | 빠른 해결 |
|---------|-------------------|-----------|
| NVMe 장착 시 반응 없음 | SSD의 Windows 파티션 | SSD 파티션 삭제 |
| 설치 중 검은 화면 | 드라이버 없음 | `nomodeset` 추가 |
| 설치 후 검은 화면 | 드라이버 미설치 | `nomodeset`으로 부팅, Mesa 설치 |
| 부팅되지만 GRUB 없음 | GRUB timeout 0 | 부팅 중 Shift 유지 |
| 부팅 시 커널 패닉 | 잘못된 커널 버전 | 6.12-6.14 커널 부팅 |
| 부팅 중 멈춤 | IOMMU 활성화 | BIOS에서 IOMMU 비활성화 |
| GRUB 후 검은 화면 | 드라이버 없음/잘못됨 | `nomodeset` 추가, Mesa 25.1+ 설치 |
| BIOS 플래시 후 작동, 이후 실패 | CMOS 미지우기 | CMOS 배터리 지우기 |
| 작동 후 업데이트로 고장 | 커널 6.15.0-6.15.6 또는 6.17.8-6.17.10 설치 | 6.18.18 LTS 또는 6.17.11+ 설치 |

---

## 고급: 커스텀 파라미터로 부팅

테스트 또는 문제 해결을 위해 GRUB에서 다음 파라미터 추가:

```bash
# Basic display
nomodeset

# Disable AMD GPU completely (use CPU graphics)
modprobe.blacklist=amdgpu

# More verbose boot messages
quiet → remove this
loglevel=7

# Single user mode (root shell)
systemd.unit=rescue.target

# Emergency mode (minimal system)
systemd.unit=emergency.target

# Disable specific hardware
amdgpu.sg_display=0    # Scatter-gather display (pre-6.10)
iommu=off              # Disable IOMMU
acpi=off               # Disable ACPI (not recommended)

# Debug specific subsystem
amdgpu.debug=0xffff    # AMD GPU debug output
drm.debug=0x1f         # DRM debug output
```

---

## FAQ

**Q: BIOS는 접근할 수 있지만 OS가 전혀 부팅되지 않습니다. 어떻게 하죠?**
A: GRUB에서 커널 파라미터에 `nomodeset`을 추가하세요. BC-250 부팅 문제의 1순위 해결책입니다.

**Q: 어제는 작동했는데 오늘 부팅되지 않습니다. 아무것도 바꾸지 않았습니다.**
A: 시스템이 커널을 업데이트했는지 확인하세요. 시스템 드라이브를 마운트한 Live USB에서 `uname -r`을 실행하세요. 6.15.0-6.15.6 또는 6.17.8-6.17.10이면 그것이 문제입니다.

**Q: 드라이버를 설치했는데 여전히 검은 화면입니다.**
A: 드라이버 설치 후 `nomodeset`을 제거했나요? GRUB 설정에서 반드시 제거해야 합니다.

**Q: 커널이 문제인지 어떻게 알 수 있나요?**
A: BC-250은 6.18.18 LTS 또는 6.19.x stable에서 가장 잘 작동합니다. 6.17.11+도 작동합니다. 커널 6.15.0-6.15.6 및 6.17.8-6.17.10은 GPU 드라이버를 망가뜨립니다. 6.10 이하는 피하세요 (너무 오래됨).

**Q: 플래시 후 BIOS가 죽은 것 같습니다. 브릭된 건가요?**
A: 90% 확률로 CMOS만 지우면 됩니다. 배터리를 60초간 제거하세요. 거의 진짜 브릭은 아닙니다.

**Q: 이런 부팅 문제를 예방할 수 있나요?**
A: 가능합니다! 커널 6.15.0-6.15.6 및 6.17.8-6.17.10을 피하세요. 6.18.18 LTS 또는 6.19.x stable을 사용하세요. Mesa 25.1+ 유지, BIOS에서 IOMMU 비활성화, BIOS 플래시 후 항상 CMOS 지우기.

---

**관련 가이드:**
- [디스플레이 문제](display.md) - 디스플레이 전용 문제 해결
- [Linux 설치](../linux/distributions.md) - 배포판 설정 가이드
- [BIOS 플래시](../bios/flashing.md) - 커스텀 BIOS 플래시 방법
- [Mesa 설치](../linux/mesa.md) - Mesa 드라이버 설치
- [BIOS 복구](../bios/recovery.md) - 브릭 복구 절차
