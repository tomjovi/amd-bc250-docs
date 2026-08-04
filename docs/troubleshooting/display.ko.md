# 디스플레이 및 No Signal 문제

디스플레이 문제는 BC-250 신규 사용자가 가장 자주 겪는 문제입니다. 이 가이드는 알려진 모든 디스플레이 관련 문제와 해결 방법을 다룹니다.

---

## 빠른 진단

**증상 체크리스트:**

- [ ] 완전한 검은 화면, 신호 없음
- [ ] BIOS에서는 작동하지만 OS에서는 안 됨
- [ ] 디스플레이가 깜빡이거나 간헐적으로 검게 됨
- [ ] 첫 부팅에서는 작동, 재부팅 후 실패
- [ ] BIOS 플래시 후 디스플레이 없음

**가장 흔한 원인:**

1. GPU 드라이버 없음 + nomodeset 없음
2. BIOS 설정 미적용 (CMOS 미지우기)
3. 호환되지 않는 디스플레이 어댑터 (액티브 DP-HDMI)
4. BIOS에서 IOMMU 활성화
5. 문제 있는 커널 버전 (6.15.0-6.15.6 또는 6.17.8-6.17.10) 드라이버 문제

---

## 설치 중 디스플레이 없음

### 문제: 설치 프로그램 부팅 시 검은 화면

**증상:**
- USB로 부팅되지만 화면이 검게 됨
- 설치 프로그램이 나타나지 않음
- 모니터에 "No Signal" 표시

**원인:**
설치 프로그램에 BC-250 GPU 드라이버가 없습니다. Linux framebuffer(KMS)가 GPU 초기화를 시도하지만 실패합니다.

**해결: nomodeset 사용**

!!!tip "Fedora: 기본 그래픽 모드 사용"
    Fedora 설치 프로그램 부팅 메뉴에서 "Troubleshooting" → "Install in Basic Graphics Mode"를 선택하세요. nomodeset이 자동으로 활성화됩니다.

**수동 방법 (모든 배포판):**

1. GRUB 부팅 메뉴에서 **e** 키를 눌러 편집
2. `linux` 또는 `linuxefi`로 시작하는 줄 찾기
3. 해당 줄의 끝으로 이동
4. 공백을 추가한 뒤 `nomodeset` 입력
5. **Ctrl+X**를 눌러 부팅

예시:
```bash
# Before:
linux /vmlinuz root=live:CDLABEL=Fedora quiet

# After:
linux /vmlinuz root=live:CDLABEL=Fedora quiet nomodeset
```

**nomodeset이 하는 일:**
- 커널 모드 설정(KMS) 비활성화
- VESA/UEFI framebuffer로 폴백
- GPU 드라이버 없이 디스플레이 가능
- 설치 진행 가능

!!!warning "설치 후 반드시 제거"
    Mesa 드라이버가 설치되면 nomodeset을 **반드시** 제거해야 GPU 가속이 작동합니다.

---

## 설치 후 디스플레이 없음

### 문제: 부팅되지만 검은 화면

**증상:**
- 설치가 성공적으로 완료됨
- 시스템 부팅 (팬 회전, LED 점등)
- 하지만 디스플레이에 아무것도 표시되지 않음

**원인:**
설치 프로그램과 동일 — GPU 드라이버가 아직 없음.

**해결:**

**옵션 1: nomodeset으로 부팅 (임시 해결)**

1. GRUB 부팅 메뉴(잠깐 표시)에서 **e** 키
2. `linux` 줄 찾기
3. 끝에 `nomodeset` 추가
4. **Ctrl+X**로 부팅
5. 드라이버 설치 ([드라이버 설치 가이드](../linux/distributions.md) 참조)
6. GRUB에서 nomodeset 영구 제거

**옵션 2: 복구 모드에서 드라이버 설치**

일부 배포판은 기본 디스플레이 드라이버가 포함된 복구/안전 모드를 제공합니다.

**영구 해결:**

nomodeset으로 부팅한 후:

```bash
# Install drivers (distro-specific)
# Fedora 43 - Mesa 25.1+ included in repos:
sudo dnf update
sudo dnf install mesa-vulkan-drivers mesa-dri-drivers

# Install GPU governor (recommended)
sudo dnf copr enable filippor/bazzite
sudo dnf install cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service

# Then remove nomodeset:
sudo nano /etc/default/grub
# Remove 'nomodeset' from GRUB_CMDLINE_LINUX_DEFAULT
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo reboot
```

---

## BIOS에서는 작동, OS에서는 실패

### 문제: BIOS는 접근 가능하지만 OS 부팅 불가

**증상:**
- BIOS 메뉴는 정상 표시
- 부팅 프로세스 시작
- OS가 로드될 때 화면이 검게 됨

**원인:**
OS가 KMS로 GPU 초기화를 시도하지만 드라이버가 없거나 호환되지 않아 실패.

**해결:**
커널 파라미터에 nomodeset 추가 (위 섹션과 동일).

**드라이버가 설치된 경우:**

커널 버전 확인:
```bash
uname -r
```

커널이 6.15.0-6.15.6 또는 6.17.8-6.17.10인 경우:
```bash
# Install working kernel
# Fedora:
sudo dnf install kernel-6.18.18-*  # current LTS, recommended
# Or: sudo dnf install kernel-6.17.11+

# Update GRUB to use working kernel as default
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

!!!danger "문제 있는 커널 버전"
    커널 6.15.0-6.15.6 및 6.17.8-6.17.10은 BC-250과 드라이버 호환성 문제가 있습니다. 최상의 성능을 위해 6.18.18 LTS(권장) 또는 6.17.11+를 사용하세요.

---

## BIOS 플래시 후 디스플레이 없음

### 문제: BIOS 플래시 후 디스플레이 없음

**증상:**
- USB BIOS 플래시가 성공한 것으로 보임
- 보드에 전원 들어옴 (팬 회전)
- BIOS까지 디스플레이 전혀 없음

**원인:**
1. CMOS 미지우기 (가장 흔함)
2. BIOS 플래시 손상
3. 디스플레이 어댑터 호환성 문제
4. 새 BIOS에서 IOMMU가 기본으로 활성화

**해결 (가능성 순서):**

**1. CMOS 지우기 (90%의 경우 해결)**

!!!success "보통 이것으로 해결됩니다"
    플래시 후 "브릭"된 대부분의 보드는 CMOS 지우기만 기다리는 상태입니다.

방법 A: 배터리 제거
1. 전원 차단, 모든 케이블 분리
2. CR2032 CMOS 배터리 제거
3. 60초 대기 (또는 배터리 없이 전원 버튼 5회)
4. 배터리 재장착
5. 다시 연결 후 전원 켜기

방법 B: CMOS 점퍼 사용
1. 전원 차단, 케이블 분리
2. CMOS 지우기 점퍼 찾기 (보드 핀아웃 확인)
3. 점퍼를 지우기 위치로 이동
4. 10초 대기
5. 점퍼를 정상 위치로 복귀
6. 전원 켜기

**2. 다른 디스플레이 어댑터 시도**

- 액티브 DP-HDMI 어댑터를 사용 중이면 패시브로 시도
- 패시브를 사용 중이면 네이티브 DP 케이블 시도
- 가능하면 다른 모니터 시도

**3. BIOS 재플래시**

보드에 여전히 디스플레이가 없는 경우:
- BIOS가 손상되었을 수 있음
- USB 방법으로 다시 플래시
- 또는 하드웨어 프로그래머(CH341A) 사용

[BIOS 복구 가이드 →](../bios/recovery.md)

---

## 간헐적 검은 화면

### 문제: 디스플레이는 작동하지만 무작위로 검게 됨

**증상:**
- 처음에는 디스플레이 작동
- 게임 중 또는 시간이 지나면 검게 됨
- 복구를 위해 재부팅 필요

**가능한 원인:**

**1. 과열**

온도 확인:
```bash
sensors
```

GPU >90°C인 경우:
- 냉각 개선 (더 나은 팬, 핀 정리)
- governor 설정에서 클럭 속도 낮추기
- 팬 속도 증가

**2. 불안정한 오버클럭**

커스텀 governor 설정을 사용하는 경우:

```bash
# Edit governor config (e.g., /etc/cyan-skillfish-governor-smu/config.toml)
# Reduce max_frequency or increase voltage
sudo systemctl restart cyan-skillfish-governor-smu
```

**3. 전원 공급 문제**

- 전력 부족 (300W+ 필요)
- 8핀 연결 불량
- 부하 시 전압 강하

낮은 전력 제한으로 테스트:
```bash
# Limit max frequency to reduce power draw
# Edit /etc/cyan-skillfish-governor-smu/config.toml
# Set max safe-point to 1500 MHz
```

**4. 디스플레이 어댑터 과열**

일부 액티브 어댑터는 과열되어 고장납니다.
- 패시브 어댑터로 전환
- 어댑터에 공기 흐름 확보

---

## 디스플레이 깜빡임 / 아티팩트

### 문제: 화면에 시각적 glitch

**증상:**
- 화면 깜빡임
- 색상 아티팩트
- 수평선
- 부분 디스플레이 손상

**원인 및 해결:**

**1. 불량 디스플레이 케이블**
- 다른 DP 또는 HDMI 케이블 시도
- 케이블이 해상도/주사율을 지원하는지 확인

**2. 주사율가 너무 높음**
- 일부 패시브 어댑터는 60Hz로 제한
- 디스플레이 설정에서 주사율 낮추기:
  ```bash
  # KDE: System Settings → Display
  # GNOME: Settings → Displays
  ```

**3. VRAM 할당 문제**

고정 VRAM 할당 사용 중 아티팩트가 보이는 경우:
- 더 많은 VRAM이 필요할 수 있음
- BIOS에서 4GB에서 6GB 또는 8GB VRAM으로 전환

**4. 불안정한 GPU 오버클럭**

governor 설정에서 주파수를 낮추거나 전압을 높이세요.

---

## 디스플레이는 작동하지만 BIOS 메뉴 접근 불가

### 문제: BIOS 설정에 접근할 수 없음

**증상:**
- 디스플레이에 부팅 프로세스 표시
- BIOS 메뉴 진입 불가
- Del/F2 키가 작동하지 않음

**해결:**

**1. Del 키를 더 일찍 누르기**
- 전원을 켜자마자 Del 키를 누르기 시작
- 일부 보드는 매우 짧은 시간만 제공

**2. 다른 키 시도**
- Del (가장 흔함)
- F2
- F12
- Esc

**3. 부팅이 너무 빠름**
- GRUB 타임아웃 지연 추가
- 또는 부팅 중 Shift 유지하여 GRUB 메뉴 표시
- GRUB에서 BIOS로 재부팅

**4. 디스플레이 어댑터 문제**
- 일부 어댑터는 BIOS용으로 초기화가 너무 느림
- 다른 어댑터 시도
- 네이티브 DP 케이블 시도

**5. 키보드가 인식되지 않음**
- 다른 USB 포트 시도
- USB 3.0 대신 USB 2.0 시도
- 전원 켜기 전에 키보드 연결 확인

---

## 특수 사례: 액티브 vs 패시브 어댑터

### 차이점 이해

**패시브 DP-to-HDMI 어댑터:**
- 단순한 물리적 커넥터 변환
- 전원 불필요
- 일반적으로 1080p60 또는 1440p60으로 제한
- 오디오 정상 작동
- 가격: $5-10

**액티브 DP-to-HDMI 어댑터:**
- 신호 변환용 전자 회로/칩 포함
- DP 포트에서 전원 공급
- 4K60Hz, 4K120Hz 지원
- **BC-250에서 오디오 작동 안 함**
- 가격: $15-30

### 액티브 어댑터의 알려진 문제

!!!warning "액티브 어댑터에서 오디오 고장"
    액티브 DP-HDMI 어댑터는 BC-250에서 일관되게 오디오를 망가뜨립니다. 영상은 작동하지만 오디오는 안 됩니다.

**이유:** 액티브 어댑터는 신호를 재인코딩합니다. BC-250의 DP 오디오 구현은 비표준이며, 액티브 어댑터가 제대로 디코딩할 수 없습니다.

**우회 방법:**
1. 패시브 어댑터 사용 (최선의 해결)
2. USB DAC로 오디오 사용
3. 네이티브 DP 모니터 사용
4. USB-C 헤드폰 사용

!!!note "패시브 어댑터 또는 네이티브 DP에서 오디오 지연, 낮은 음정 또는 크랙?"
    이것은 별개의 문제입니다: 어댑터가 아니라 DisplayPort 출력 자체에 영향을 주는 디스플레이 드라이버의 spread-spectrum 버그입니다. [DisplayPort 오디오: 동기 불일치, 지연 및 크랙](audio.md) 참조.

### 권장 어댑터

**작동하는 패시브 어댑터:**
- Amazon Basics DP to HDMI 어댑터
- Cable Matters DP to HDMI 어댑터
- 대부분의 저렴한 무명 패시브 어댑터

**피해야 할 것:**
- "4K120" 또는 "8K"를 광고하는 모든 어댑터
- USB 전원 포트가 있는 어댑터
- 상태 LED가 있는 어댑터 (보통 액티브)

---

## IOMMU 관련 디스플레이 문제

### 문제: 특정 어댑터에서 디스플레이 실패

**증상:**
- 일부 디스플레이 어댑터에서는 작동, 다른 것에서는 안 됨
- 무작위 "no signal" 문제
- 처음에는 작동한 후 실패

**원인:**
BC-250에서 IOMMU는 고장 상태이며 **반드시 비활성화**해야 합니다. 디스플레이 실패, 검은 화면, 시스템 불안정을 유발합니다.

**해결:**

BIOS에서 IOMMU 비활성화:

1. BIOS 설정 진입 (부팅 중 Del)
2. Advanced 또는 Chipset 메뉴로 이동
3. "IOMMU" 또는 "AMD IOMMU" 찾기
4. **Disabled**로 설정
5. 저장 후 종료

OS에서 비활성화 확인:
```bash
dmesg | grep -i iommu
# Should show "AMD-Vi: AMD IOMMU disabled"
```

!!! danger "BC-250에서 IOMMU는 고장"
    BC-250에서 IOMMU는 고장 상태이며 디스플레이 문제, 검은 화면, 시스템 불안정을 유발합니다. **항상 비활성화 상태로 유지**하세요. 가상화용으로도 IOMMU는 이 보드에서 안정적으로 작동하지 않습니다.

---

## 커널별 디스플레이 문제

### 문제 있는 커널 버전 - 디스플레이 없음

**문제:**
- 커널을 6.15.0-6.15.6 또는 6.17.8-6.17.10으로 업그레이드
- 이제 부팅 후 디스플레이 없음

**원인:**
커널 6.15.0-6.15.6 및 6.17.8-6.17.10은 BC-250과 드라이버 호환성 문제가 있습니다. 6.18.18 LTS 또는 6.17.11+를 사용하세요.

**해결:**

작동하는 커널로 부팅:
1. GRUB에서 "Advanced options" 선택
2. 커널 6.18.x LTS, 6.17.11+, 또는 6.12-6.14 LTS 선택
3. 부팅

작동하는 커널을 기본값으로 설정:
```bash
# Fedora:
sudo grubby --set-default /boot/vmlinuz-6.18.*  # 6.18.18 LTS recommended

# Or remove broken kernel entirely
sudo dnf remove kernel-6.15.5\* kernel-6.17.8\*  # example versions
```

### 커널 6.10+ 및 sg_display 파라미터

**참고:** 커널 6.10+에서는 `amdgpu.sg_display=0` 파라미터가 필요하지 않습니다

GRUB 설정에 이것이 있고 커널 ≥6.10인 경우 제거할 수 있습니다:

```bash
sudo nano /etc/default/grub
# Remove amdgpu.sg_display=0
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## 하드웨어 수준 디스플레이 문제

### DisplayPort 고장

**증상:**
- 디스플레이가 한 번도 작동하지 않음
- 위의 모든 방법을 시도함
- 여러 어댑터가 작동하지 않음

**진단:**

1. **보드 전원 확인:**
   - 팬 회전
   - LED 점등
   - 따뜻해짐

2. **다른 모니터에서 테스트**

3. **네 개의 디스플레이 포트 레인 모두 시도:**
   - 일부 DP 포트는 실제로 DP++(듀얼 모드)
   - 다른 방향/핀 시도

**정말 고장인 경우:**

드물지만 가능합니다. 보드의 DP 컨트롤러가 손상되었을 수 있습니다.

**옵션:**
- 판매자에게 반품 (최근 구매한 경우)
- 헤드리스 컴퓨트용으로 보드 사용
- 하드웨어 수리 (고급)

---

## 진단 명령

### 디스플레이 연결 확인

```bash
# List displays detected
xrandr

# Should show:
# DisplayPort-0 connected ...

# Check DRM
ls /sys/class/drm/
# Should show card0, card0-DP-1, etc.
```

### GPU 초기화 확인

```bash
# Check GPU detected
lspci | grep VGA
# Should show: AMD Radeon Graphics

# Check driver loaded
lsmod | grep amdgpu
# Should show amdgpu module

# Check for errors
dmesg | grep -i amdgpu
# Look for errors or failures
```

### Mesa/드라이버 확인

```bash
# Mesa version
glxinfo | grep "OpenGL version"
# Should be Mesa 25.1+

# Vulkan
vulkaninfo | grep deviceName
# Should show: AMD Radeon Graphics (RADV GFX1013)
```

---

## 복구 절차

### 디스플레이를 전혀 얻을 수 없는 경우

**1단계: 하드웨어 확인**
- 전원 공급 작동? (8핀 단단히 연결)
- 팬 회전?
- LED 점등?

**2단계: CMOS 지우기**
- 배터리 60초간 제거
- 배터리 없이 전원 버튼 5회
- 재장착 후 전원 켜기

**3단계: BIOS 재플래시**
- modded BIOS가 있는 부팅 가능 USB 생성
- 다시 플래시
- CMOS 다시 지우기

**4단계: 하드웨어 프로그래머**
- CH341A로 BIOS 직접 재플래시
- 손상된 BIOS 우회

[BIOS 복구 가이드 →](../bios/recovery.md)

### Linux에서는 작동하지만 Windows에서는 안 되는 경우

!!!info "Windows 드라이버 없음"
    BC-250에는 Windows GPU 드라이버가 **없습니다**. 디스플레이는 BIOS와 Linux에서만 작동합니다. 이것은 예상된 동작이며 수정할 수 없습니다.

---

## FAQ

**Q: 어제는 디스플레이가 작동했는데 지금은 안 됩니다. 무엇이 바뀌었나요?**
A: 커널이 업데이트되었는지 확인하세요 (`uname -r`). 6.15.0-6.15.6 또는 6.17.8-6.17.10이면 작동하는 커널(6.18.18 LTS 또는 6.17.11+)로 부팅하세요.

**Q: HDMI를 직접 사용할 수 있나요?**
A: 아니요, 보드에는 DisplayPort만 있습니다. DP 케이블 또는 어댑터를 사용해야 합니다.

**Q: USB-C to HDMI가 작동하나요?**
A: 아니요, 보드에는 USB-C DisplayPort alt mode가 없습니다. DP 포트를 사용하세요.

**Q: BIOS는 보이는데 Linux는 왜 안 되나요?**
A: BIOS는 UEFI framebuffer를 사용합니다. Linux는 GPU 드라이버를 사용하려 하며, 드라이버가 없거나 고장일 수 있습니다.

**Q: 디스플레이가 때때로 작동하고 때때로 안 됩니다?**
A: 케이블 느슨함, 불량 어댑터, 또는 과열일 가능성이 높습니다. 모든 연결과 온도를 확인하세요.

---

**관련 가이드:**
- [BIOS 플래시](../bios/flashing.md)
- [Linux 설치](../linux/distributions.md)
- [하드웨어 설정](../hardware/power.md)
- [BIOS 복구](../bios/recovery.md)
