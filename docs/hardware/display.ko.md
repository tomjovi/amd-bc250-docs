# 디스플레이 연결

BC-250에 디스플레이를 연결하고 디스플레이 문제를 해결하는 가이드.

## 디스플레이 출력 개요

### 사용 가능한 커넥터

- **DisplayPort:** 1x full-size DisplayPort 1.4
- **HDMI:** 없음 (어댑터 필요)
- **해상도 지원:** 최대 4K @120Hz
- **HDR 지원:** 예 (HDR10)

!!!info "DisplayPort 전용"
    BC-250은 DisplayPort 출력만 있습니다. HDMI 디스플레이에는 DP to HDMI 어댑터가 필요합니다.

## DisplayPort 직접 연결

### 권장 설정

**DisplayPort 케이블:**
- **버전:** DisplayPort 1.4 인증
- **길이:** 1-2m (긴 케이블은 문제 유발 가능)
- **품질:** 인증 케이블 사용 (VESA DP 인증)

**해상도 지원:**
- 1920x1080 (1080p) @ 144Hz+
- 2560x1440 (1440p) @ 144Hz+
- 3840x2160 (4K) @ 120Hz

!!!success "네이티브 DisplayPort 권장"
    모니터에 DisplayPort가 있으면 직접 사용하세요. 어댑터 호환성 문제를 피할 수 있습니다.

### DisplayPort 오디오

**상태:** 대부분의 사용자에게 작동

**작동 확인된 모니터:**
- MSI 27CQ6F (직접 DP 연결)
- 다양한 Dell/HP 모니터
- 대부분의 현대 DisplayPort 모니터

**구성:**
```bash
# Check audio devices
aplay -l

# Select HDMI/DisplayPort audio in system settings
# Usually appears as "HDMI/DisplayPort" or "AMD/ATI"
```

**오디오 문제 해결:**
- 일부 모니터는 오디오를 통과하지 않음
- 모니터 사양에서 오디오 지원 확인
- 모니터에서 스피커 활성화 확인
- 먼저 헤드폰/외부 스피커로 테스트

## DP to HDMI 어댑터

### 어댑터 유형

**패시브 어댑터 (권장):**
- **오디오:** 보통 안정적으로 작동
- **비용:** 저렴 ($5-10)
- **용례:** 대부분의 사용자, TV 연결
- **참고:** DP 1.2 최대 (1440p @60Hz, 일부 1440p @165Hz 지원)

**액티브 어댑터 (주의해서 사용):**
- **오디오:** 자주 손상되거나 불안정
- **비용:** 더 비쌈 ($15-30)
- **용례:** 4K @120Hz+가 필요한 경우만
- **이슈:** 오디오 호환성 문제 흔함

### 어댑터 알려진 이슈

!!!warning "어댑터 오디오 문제"
    많은 DP to HDMI 어댑터가 오디오 기능을 손상시킵니다. 알려진 제한 사항입니다.

**흔한 증상:**
- 디스플레이 작동, 오디오 없음
- 오디오 간헐적 작동
- 오디오 끊김/클릭

**우회 방법:**
1. USB 오디오 어댑터/DAC 사용
2. 3.5mm 오디오 케이블 사용 (BC-250에 오디오 출력 없음)
3. Bluetooth 오디오 사용
4. 다른 어댑터 브랜드 시도

### 테스트된 어댑터 호환성

| 어댑터 유형 | 디스플레이 작동 | 오디오 작동 | 참고 |
|--------------|---------------|-------------|-------|
| Generic Passive | 보통 | 때때로 | 운에 따라 |
| Cable Matters Active | 예 | 아니오 | 4K 작동, 오디오 없음 |
| Club3D Active | 예 | 때때로 | 간헐적 오디오 이슈 |
| StarTech Active | 예 | 아니오 | 안정적 디스플레이, 오디오 없음 |

!!!info "오디오 어댑터 제한"
    오디오가 필요하면 USB 오디오 어댑터 ($10-20)를 안정적인 솔루션으로 고려하세요.

## 일반적인 디스플레이 문제

### 부팅 시 디스플레이 없음

**증상:**
- 모니터에 "No Signal" 표시
- 시스템 실행 중으로 보임 (팬 회전)
- 보드 전원 LED 켜짐

**원인:**
1. GPU 드라이버 미설치
2. 잘못된 kernel 파라미터
3. 불량 케이블/어댑터
4. 모니터 비호환

**해결:**

**1단계: nomodeset으로 부팅**
```bash
# At GRUB, press 'e' to edit boot entry
# Find line starting with 'linux' or 'linuxefi'
# Add 'nomodeset' to end of line
# Press Ctrl+X to boot
```

**2단계: 케이블/어댑터 확인**
- 다른 DisplayPort 케이블 시도
- 다른 시스템에서 디스플레이 테스트
- 어댑터 사용 시 제거

**3단계: BIOS 설정 확인**
- 디스플레이 출력 활성화 확인
- BIOS를 기본값으로 리셋 시도

상세 단계는 [디스플레이 문제 해결 가이드](../troubleshooting/display.md)를 참고하세요.

### 로그인 후 검은 화면

**증상:**
- GRUB 메뉴 표시
- 로그인 화면 표시
- 로그인 후 검은 화면

**원인:** 데스크톱 환경 이슈, 보통 Wayland

**해결:**

**옵션 1: X11로 전환**
1. 로그인 화면에서 사용자 선택
2. 하단 오른쪽 톱니바퀴 아이콘 클릭
3. "GNOME on Xorg" 또는 "Plasma (X11)" 선택
4. 로그인

**옵션 2: Wayland 비활성화**
```bash
# Edit GDM config
sudo nano /etc/gdm/custom.conf

# Uncomment this line:
WaylandEnable=false

# Save and reboot
```

### 디스플레이 작동하지만 낮은 해상도

**증상:**
- 디스플레이 검출되지만 1024x768 또는 1920x1080에 고정
- 더 높은 해상도 사용 불가
- 재생 빈도 60Hz로 제한

**원인:**
- GPU 드라이버 미로드
- 소프트웨어 렌더링 사용 (llvmpipe)
- 대역폭을 제한하는 불량 케이블

**현재 드라이버 확인:**
```bash
glxinfo | grep "OpenGL renderer"
# Should show: AMD Radeon Graphics (RADV GFX1013)
# If shows: llvmpipe - drivers not working
```

**해결:**
1. Mesa 25.1+ 드라이버 설치
2. GRUB에서 nomodeset 제거
3. 인증 DisplayPort 케이블 사용
4. 모니터 펌웨어 업데이트

[Mesa 설치 가이드](../linux/mesa.md) 참고

### 깜빡임 또는 아티팩트

**증상:**
- 화면이 간헐적으로 깜빡임
- 시각적 아티팩트 (선, 블록)
- 색상 오류

**원인:**
- 불량 케이블
- 간섭
- 오버클럭 과도
- 쿨링 부족

**해결:**
1. DisplayPort 케이블 교체
2. GPU 오버클럭 감소
3. GPU 온도 확인
4. 다른 모니터 입력 시도

### HDMI 2.1 / 4K @120Hz 이슈

**제한:** DP to HDMI 어댑터는 HDMI 2.0으로 제한되는 경우가 많음

**HDMI 2.0 한계:**
- 4K @ 60Hz
- 4K @ 120Hz 없음
- HDR 제한

**HDMI 2.1 요구 사항:**
- 액티브 DP 1.4 to HDMI 2.1 어댑터 필요
- 여전히 호환성 이슈 가능

!!!tip "네이티브 DisplayPort 사용"
    고주사율 4K 게이밍에는 어댑터 대신 네이티브 DisplayPort 모니터를 사용하세요.

## 다중 디스플레이 지원

### 제한

**하드웨어:**
- 물리적 DisplayPort 출력 1개만
- 단일 보드에서 멀티 모니터 지원 없음

**다중 디스플레이 옵션:**

**옵션 1: USB DisplayLink 어댑터**
- USB to HDMI/DisplayPort 어댑터 추가
- 데스크톱 사용에 적합 (최상의 결과를 위해 부팅 후 연결)
- **게이밍에 부적합** — CPU 기반 압축으로 높은 지연, BC-250의 CPU가 병목
- Steam Deck 게임 모드에서 작동 안 함

**옵션 2: DisplayPort MST Hub**
- 단일 DP를 여러 디스플레이로 분할
- BC-250에서 MST로 **최대 2화면**
- 디스플레이 간 대역폭 공유
- 생산성에 적합
- 디스플레이당 해상도 제한

### 테스트된 MST Hub 호환성  
| 어댑터 | Display-out | DP Version | 디스플레이 작동 | 오디오 작동 | 참고 |
|------------------|-----------|---------|----------|-------|------------|
| StarTech MST14DP122DP | DP (2) | 1.4 | 예 | 예 | 다양한 모니터 및 DP 케이블로 일관되게 작동 |
| Monoprice 21972 | DP (2) | 1.2 | 미러만 | 예 | 디스플레이 미러링만 가능 |
| ENBUER | DP (2) | 1.2? | 미러만 | 예 | 디스플레이 미러링만 가능 |
| Generic | HDMI (2) | N/A | 아니오 | 아니오 | 오디오 또는 비디오 출력 없음 |

**옵션 3: 여러 BC-250 보드**
- 모니터당 별도 보드 사용
- 대부분의 사용자에게 비현실적

## 디스플레이 구성

### 해상도 및 재생 빈도 설정

**KDE Plasma:**
1. System Settings → Display and Monitor
2. 디스플레이 선택
3. 해상도 및 재생 빈도 선택
4. Apply

**GNOME:**
1. Settings → Displays
2. 드롭다운에서 해상도 선택
3. Apply 클릭

**명령줄 (xrandr):**
```bash
# List available modes
xrandr

# Set mode
xrandr --output DisplayPort-0 --mode 1920x1080 --rate 144
```

### 커스텀 해상도

일부 모니터는 커스텀 modeline이 필요할 수 있습니다:

```bash
# Generate modeline
cvt 2560 1440 144

# Add to xrandr
xrandr --newmode "2560x1440_144.00" ...
xrandr --addmode DisplayPort-0 "2560x1440_144.00"
```

### HDR 구성

Linux의 HDR 지원은 개선 중이지만 여전히 실험적입니다:

**HDR 지원 확인:**
```bash
# KDE Plasma 6+: HDR toggle in display settings
# GNOME: Limited HDR support
```

**참고:**
- HDR 지원은 데스크톱 환경에 따라 다름
- KDE Plasma 6+가 최고 HDR 지원
- Wayland 세션 필요할 수 있음
- 게임별 HDR는 작동하지 않을 수 있음

## 오디오 솔루션

HDMI 어댑터의 오디오가 불안정하므로 대안 솔루션:

### 옵션 1: USB 오디오 어댑터

**권장 어댑터:**
- Creative Sound Blaster Play! 4
- Sabrent USB Audio Adapter
- FiiO K3 DAC (오디오파일 옵션)

**설정:**
1. USB 오디오 어댑터를 BC-250 USB 포트에 연결
2. 어댑터에 스피커/헤드폰 연결
3. 시스템 설정에서 USB 오디오 디바이스 선택

### 옵션 2: Bluetooth 오디오

**요구 사항:**
- USB Bluetooth 어댑터
- Bluetooth 스피커/헤드폰

**설정:**
```bash
# Install Bluetooth tools
sudo dnf install bluez bluez-tools  # Fedora
sudo pacman -S bluez bluez-utils    # Arch

# Enable Bluetooth
sudo systemctl enable --now bluetooth

# Pair device (use GUI or bluetoothctl)
```

**지연 경고:** Bluetooth는 ~100-200ms 지연 추가, 게이밍에서 눈에 띄임

### 옵션 3: DisplayPort + 스피커 모니터

모니터에 DisplayPort 입력과 내장 스피커가 있는 경우:
- DisplayPort 오디오는 보통 작동
- 모니터가 오디오 입력을 지원하는지 확인
- 모니터 설정에서 스피커 활성화

## 문제 해결 체크리스트

### 도움 요청 전

1. **하드웨어 확인:**
   - 케이블이 양쪽 끝에 안전하게 연결
   - 모니터가 다른 디바이스에서 작동
   - 모니터 전원 LED 켜짐

2. **소프트웨어 확인:**
   ```bash
   # GPU detected?
   lspci | grep VGA

   # Driver loaded?
   lsmod | grep amdgpu

   # Mesa version?
   glxinfo | grep "OpenGL version"
   ```

3. **nomodeset으로 테스트:**
   - nomodeset으로 디스플레이 작동 시 드라이버 이슈
   - nomodeset으로도 디스플레이 없으면 하드웨어 이슈

4. **다른 케이블/어댑터 시도:**
   - 케이블은 고장 가능
   - 어댑터는 호환성 이슈

5. **로그 확인:**
   ```bash
   # Check for errors
   dmesg | grep -i amdgpu
   journalctl -b | grep -i drm
   ```

## 용례별 디스플레이 권장

### 1080p 144Hz 게이밍
- **디스플레이:** 1080p 144Hz+ DisplayPort 모니터
- **케이블:** DP 1.4 인증 케이블
- **예상:** 완벽하게 작동

### 1440p 144Hz 게이밍
- **디스플레이:** 1440p 144Hz+ DisplayPort 모니터
- **케이블:** DP 1.4 인증, <2m 길이
- **예상:** 잘 작동

### 4K @ 60Hz
- **디스플레이:** DisplayPort 또는 HDMI 4K 60Hz 모니터
- **케이블:** DP 1.4 케이블 또는 액티브 DP-to-HDMI 어댑터
- **오디오:** 어댑터 필요 시 USB 오디오 사용

### 4K @ 120Hz
- **디스플레이:** 4K 120Hz DisplayPort 모니터
- **케이블:** DP 1.4 인증 케이블
- **참고:** 설정에서 120Hz를 수동 설정해야 할 수 있음

### TV 연결 (거실 게이밍)
- **디스플레이:** HDMI 2.0+ 4K TV
- **어댑터:** 액티브 DP to HDMI 2.0 어댑터
- **오디오:** TV 스피커 사용 (어댑터가 오디오 지원 시) 또는 Bluetooth/USB 오디오
- **참고:** 영구 설정 전 어댑터 오디오 테스트

## 참고

- [디스플레이 문제 해결 (상세)](../troubleshooting/display.md)
- [하드웨어 사양](specifications.md)
- [BIOS 구성](../bios/flashing.md)
- [Mesa 드라이버 설치](../linux/mesa.md)
