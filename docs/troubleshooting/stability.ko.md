# 안정성 문제 해결 가이드

BC-250의 시스템 크래시, 동결, 무작위 재부팅, 불안정 문제를 다룹니다. 이러한 문제는 서로 연관되어 있으며 하드웨어, BIOS 구성, 커널 호환성, 전원 공급 문제에서 비롯될 수 있습니다.

---

## 빠른 진단 체크리스트

특정 문제를 자세히 보기 전에 다음 흔한 원인을 확인하세요:

1. **커널 버전**: 커널 6.15.0-6.15.6 또는 6.17.8-6.17.10을 실행 중인가요? (GPU 크래시를 유발하는 것으로 알려짐)
2. **BIOS 설정**: BIOS 플래시 후 CMOS를 지웠나요?
3. **VRAM 할당**: ZRAM이 활성화된 상태에서 512MB 동적을 사용 중인가요?
4. **IOMMU**: BIOS에서 비활성화되어 있나요?
5. **Governor 전압**: 주파수에 대해 전압 설정이 안정적인가요?
6. **전원 공급**: PSU가 충분하고 안정적인가요?

---

## 시스템 크래시 및 동결

### GPU 관련 시스템 크래시

**증상**: GPU 부하 중 전체 시스템 동결 또는 크래시, 하드 재부팅 필요

**근본 원인**: BC-250에서 GPU와 CPU는 밀접하게 통합되어 있습니다. GPU가 크래시하면 드라이버가 GPU 리셋을 시도하지만 이 APU 아키텍처에서는 불가능하므로 전체 시스템이 크래시합니다.

**커뮤니티 인용**:
> "The GPU crashes, the whole system crashes, and requires a reboot. Unfortunately, since these chips are based on the GPU, when the GPU crashes, the whole system crashes."

**해결 방법**:

1. **커널 버전 확인** (가장 중요)
   ```bash
   uname -r
   ```
   - **커널 6.15.0-6.15.6 및 6.17.8-6.17.10 피하기** - 부하 시 무작위 GPU 크래시를 유발하는 것으로 알려짐
   - **권장**: 6.18.18 LTS(권장) 또는 6.17.11+
   - 문제 있는 버전이면 즉시 작동하는 커널 설치

2. **governor 전압 안정성 확인**
   - 벤치마크 실행: `vkmark` 또는 `superposition`
   - 크래시되면 주파수에 비해 전압이 너무 낮음
   - 전압을 10-15mV 올리고 다시 테스트
   - 인용: "Low voltage leads to a crash in almost every case, not an oberon fault"

3. **GPU 온도 스로틀링 확인**
   ```bash
   sensors
   ```
   - GPU는 부하 시 85°C 이하 유지
   - 90°C+ 도달 시 열 스로틀링 가능성
   - 냉각이 부족하면 일부 보드는 60-65°C에서 동결

4. **고정 주파수로 테스트**
   - governor 설정 편집 (예: `/etc/cyan-skillfish-governor-smu/config.toml`):
   ```toml
   min_frequency = 1500
   max_frequency = 1500
   min_voltage = 900
   max_voltage = 900
   ```
   - governor 재시작: `systemctl restart cyan-skillfish-governor-smu`
   - 고정 주파수에서 안정적이면 governor 튜닝 문제

### 열 관련 동결

**증상**: 온도가 특정 임계값을 넘으면 시스템 동결 또는 전원 차단

**커뮤니티 경험**:
> "Others told me their board simply turns off when overheated. Mine seems to have something above 60/65 degree (freeze, sometimes white screen). Maybe severe peaks or something?"

**해결 방법**:

1. **스트레스 중 온도 모니터링**
   ```bash
   watch -n 1 sensors
   ```
   - APU edge 온도: 85°C 이하 유지
   - 일부 보드는 온도에 더 민감

2. **냉각 개선**
   - 팬이 높은 정압인지 확인 (Arctic P12 Pro: 6.9mm H2O 권장)
   - APU 다이의 서멀 페이스트 도포 확인
   - 페이스트 대신 PTM7950 상변화 패드 고려
   - 히트싱크 접촉 압력 확인

3. **서멀 페이스트 건조 확인**
   - 증상: 급격한 온도 상승
   - 해결: 서멀 페이스트 재도포 (또는 PTM7950 사용)

### 오버클럭 불안정

**증상**: 벤치마크 또는 게임 중 크래시, 아티팩트, 시스템 동결

**진단 단계**:

1. **안정성 한계 찾기**
   - 인용: "Run benchmark until it crashes, then throw like 10-15 mV on top"
   - 보수적으로 시작: 2000MHz @ 1000mV
   - 50MHz 단계로 주파수 증가
   - 크래시 발생 시 10-15mV 전압 추가

2. **알려진 주파수 문제**
   - 1000MHz: "Sometimes wonky but give it more voltage or change loadline in BIOS"
   - 700mV: 하드 최소 전압 한계 — min 전압을 700mV 이하로 설정하면 GPU가 1500MHz에 고정
   - 2230MHz+: 대부분의 보드는 1050mV+ 필요, 일부는 1100mV 필요

3. **안정 구성 예시** (실리콘 lottery에 따라 다름):
   ```
   1000MHz @ 700mV (보수적)
   1500MHz @ 850mV (균형)
   2000MHz @ 1000mV (권장 최대)
   2230MHz @ 1050mV (오버클럭, 불안정할 수 있음)
   ```

4. **커뮤니티 테스트 안전 포인트** (한 사용자의 예시):
   ```
   MHz   mV
   350   570
   860   600
   1090  650
   1280  700
   1460  750
   1620  800
   1760  850
   1890  900
   2030  950
   2140  1000
   2230  1050
   ```
   참고: 이것은 보편적이지 않습니다 — 자신의 보드를 테스트하세요

### GPU 리셋 시 검은 화면 (Governor 실행 중)

**증상**: GPU 크래시, 화면 검게 됨, 시스템 복구 안 됨 — 하드 재부팅 필요

**원인**: governor(cyan-skillfish)가 실행 중일 때 GPU가 크래시하면, governor가 GPU 리셋 시도 중에도 sysfs에 계속 쓰여 복구를 방해합니다. GPU가 실패한 리셋 루프에 갇히고 화면이 검게 유지됩니다.

**우회 방법**:

1. **크래시가 잦은 게임 전에 governor 비활성화**
   ```bash
   sudo systemctl stop cyan-skillfish-governor-smu
   ```
   이후 다시 활성화: `sudo systemctl start cyan-skillfish-governor-smu`

2. **안정적인 전압/주파수 설정 사용**으로 GPU 크래시 가능성을 먼저 줄이기 — 아래 전압 관련 불안정 섹션 참조.

*출처: Discord 사용자 nohanmv, 2026년 2월 26일*

---

### Governor 관련 불안정

**증상**: 부하 변화 시 무작위 크래시, 주파수 스파이크, 전압 문제

**흔한 문제**:

1. **Governor가 제대로 시작되지 않음**
   - 상태 확인: `systemctl status cyan-skillfish-governor-smu`
   - 실패 시 governor가 잘못된 위치에 설치되었을 수 있음
   - 배포판별 가이드에 따라 재설치

2. **시작 시 전압이 너무 낮음**
   - 일부 보드는 "기본 governor 설정"에서 크래시
   - governor 설정을 편집하여 min 전압 증가
   - 인용: "Hey all, my board crashes on default governor settings. Did I loose the silicon lottery?"

3. **주파수/전압 불일치**
   - 증상: GPU 부하 증가/감소 시 크래시
   - 해결: 주파수 범위 줄이기 또는 전압 여유 증가
   - 수정 예시 (cyan-skillfish-governor-smu config.toml):
   ```toml
   min_frequency = 1000
   max_frequency = 2000
   min_voltage = 750
   max_voltage = 1000
   ```

---

## 무작위 재부팅

### 전원 공급 문제

**증상**: 특히 부하 시 시스템이 갑자기 꺼지고 재시작

**원인**:

1. **PSU 전력 부족**
   - BC-250은 게임 중 최대 235W 소비 (RT 포함 Cyberpunk)
   - 팬, 저장 장치, 주변기기에 20-30W 추가
   - **권장 최소**: 300W PSU
   - Meanwell LOP-300이 인기 선택

2. **PSU 전압 불안정**
   - 저렴한 PSU는 변동 부하에서 안정적인 12V를 공급하지 못할 수 있음
   - 가능하면 PSU 레일 전압 확인
   - 인용: "I have two. They run okay under 940 mV will heat up and shut off under load occasionally. Absolutely cannot handle the 1000 plus required to run the board at its full 2232 mhz"

3. **케이블 연결 불량**
   - 8핀 PCIe 전원 커넥터 느슨함
   - 커스텀 빌드에는 최소 16 AWG 배선 사용
   - 전원 레일의 깨끗한 솔더 조인트 확인

**해결 방법**:

1. 낮은 TDP로 테스트:
   - 최대 주파수를 1500MHz로 낮춤
   - 전압을 850mV로 낮춤
   - 안정적이면 전원 공급 문제

2. 실제 전력 소비 측정:
   - PSU 입력에 전력계 사용
   - PSU 한계에 가까우면 PSU 업그레이드

### 과열 자동 차단

**증상**: 온도가 임계값을 넘으면 깔끔하게 전원 차단

**해결**: 실제로는 보호 동작 — 비활성화하지 말고 냉각 개선

---

## 커널 패닉

### 문제 있는 커널 버전 - GPU 드라이버 실패

**증상**: 커널 패닉, dmesg의 GPU 오류, 6.15.0-6.15.6 또는 6.17.8-6.17.10에서 GPU 부하 시 시스템 크래시

**심각한 문제**: 커널 6.15.0-6.15.6 및 6.17.8-6.17.10은 BC-250의 GPU 드라이버 지원을 망가뜨립니다

**해결**:

1. **작동하는 커널 설치 (6.18.18 LTS, 6.17.11+, 또는 6.12-6.14 LTS)**

   **Arch/Manjaro**:
   ```bash
   # Option 1: Install working kernel (6.17.11+ or 6.18.x)
   sudo pacman -S linux  # Check version is 6.17.11+ or 6.18.x
   # Option 2: Install LTS kernel for guaranteed stability
   sudo pacman -S linux-lts linux-lts-headers

   # Set as default in bootloader
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

   **Fedora**:
   ```bash
   # Install older kernel
   sudo dnf install kernel-6.18.18-*

   # Set as default
   sudo grubby --set-default /boot/vmlinuz-6.18.*
   ```

   **CachyOS**: 설치 시 LTS 커널 옵션 사용

2. **GPU 오류용 dmesg 확인**
   ```bash
   dmesg | grep -i "amdgpu\|gpu\|drm"
   ```
   - 리셋 실패, 초기화 오류 확인
   - "GPU reset failed"가 보이면 커널 버전 문제

### 부팅 시 ACPI 오류

**증상**: 시스템이 부팅되지만 곧 크래시, 로그에 ACPI 오류

**사용자 인용**:
> "Live usb boots up most of the time but with ACPI errors. It stays on for a few seconds then crashes with black/green screen."

**해결 방법**:

1. CMOS 지우기 및 BIOS를 기본값으로 리셋
2. 손상이 의심되면 BIOS 재플래시
3. 가능하면 BIOS에서 ACPI 기능 비활성화
4. 다른 커널 부팅 파라미터 시도:
   ```
   acpi=off
   noapic
   ```

---

## 전압 관련 불안정

### 증상

- 게임에서 아티팩트 (텍스처가 검게/누락)
- 부하 시 무작위 크래시
- GPU 주파수 변경 시 시스템 동결

### 전압 요구 사항 찾기

**방법 1: 점진적 테스트**
1. 안전한 전압(1000mV)에서 시작
2. 25mV 단계로 낮춤
3. 30분 게임 세션 또는 벤치마크로 테스트
4. 크래시 발생 시 안전 여유를 위해 50mV 다시 추가

**방법 2: 이진 탐색**
1. 700mV(최소)에서 테스트
2. 크래시되면 850mV(중간)에서 테스트
3. 최소 안정 전압을 찾을 때까지 좁혀가기
4. 25-50mV 안전 여유 추가

### 전압 경고

**초과하지 마세요**:
- 일반 사용: 1100mV
- 절대 최대: 1150mV (수명 감소, 열 증가)

**커뮤니티 인용**:
> "I'd guess we are not super close to the voltage limit. If we're assuming it behaves similarly to other AMD APUs, I'd expect 1.1v and possibly 1.15v to be safe. Cooling just becomes harder the more voltage you push through."

### 전압 강하 문제

일부 보드는 부하 시 전압 강하로 불안정을 경험합니다:

**BIOS 수정** (가능한 경우):
> "A slightly adjusted bios gives the cpu/gpu a little more overhead when it comes to cpu/gpu droop, it now gives a little more voltage to stabilize."

**Governor 우회**:
- droop을 고려하여 더 높은 기본 전압 설정
- 예: 1000mV 효과가 필요하면 강하를 고려하여 1025mV로 설정

---

## 동적 VRAM과 ZRAM 충돌

### 문제

**중요한 발견**:
> "If anyone is having issues with games crashing. I was having issues with RDR2 crashing when using ZRAM with the 512MB VRAM (dynamic allocation) set. Going to a fixed allocation of 10/6 seems to have resolved that."

**설명**: ZRAM(RAM의 압축 스왑)은 동적 VRAM 할당(512MB 설정)과 충돌하여 메모리 할당 실패 및 크래시를 유발합니다.

### 해결 방법

**옵션 1: ZRAM 비활성화 (게임용 권장)**
```bash
# Systemd-based distros
sudo systemctl stop zram-swap
sudo systemctl disable zram-swap

# Or remove package
sudo dnf remove zram  # Fedora
sudo pacman -R zram-generator  # Arch
```

**옵션 2: 고정 VRAM 할당 사용**
- BIOS 진입 (보통 부팅 시 Delete 또는 F2)
- AMD CBS → UMA Frame Buffer Size로 이동
- "Auto"(512MB)에서 고정 할당으로 변경:
  - 10GB CPU / 6GB GPU (게임)
  - 12GB CPU / 4GB GPU (일반 사용)
  - 8GB CPU / 8GB GPU (균형)

**옵션 3: ZRAM 크기 줄이기**
```bash
# If you must use both, limit ZRAM
# Edit /etc/systemd/zram-generator.conf
[zram0]
zram-size = 4096  # 4GB instead of 8GB
```

**성공적인 수정 인용**:
> "Never mind I applied the setting and it works wonders so far no crashing anymore set the zram swap to 8gb"

---

## 메모리 오류 및 RAM 문제

### RAM 부족 크래시

**증상**:
- "low system RAM" 오류로 게임 크래시
- 메모리가 가득 차면 시스템 응답 없음
- OOM(Out of Memory) killer 활성화

**원인**:

1. **BIOS 설정이 유지되지 않음**
   - 인용: "BIOS settings don't stick after flashing via USB if CMOS isn't cleared"
   - 512MB 동적 설정이 4GB 또는 8GB 고정으로 되돌아갈 수 있음
   - 시스템 RAM에 8-12GB만 남음

2. **스왑이 제대로 작동하지 않음**
   - 일부 사용자는 스왑 활성화 실패 보고
   - ZRAM 충돌 (위 섹션 참조)

**해결 방법**:

1. **실제 RAM 할당 확인**
   ```bash
   free -h
   ```
   - 512MB 동적 VRAM으로 ~15-15.5GB 총 RAM 표시해야 함
   - 10-12GB만 표시되면 BIOS 설정 미적용

2. **BIOS 플래시 후 CMOS 지우기** (중요 단계)
   - 완전히 전원 차단
   - CMOS 점퍼 찾기 또는 배터리 30초간 제거
   - 점퍼/배터리 복원
   - BIOS로 부팅하여 설정 재구성
   - 인용: "For anyone wondering, I would just like to reiterate the importance of clearing cmos after flashing the bios. I've just spent half a day diagnosing black screen issue, which ended up being caused by the non-clearance of cmos"

3. **재부팅 후 BIOS 설정 재확인**
   - 설정이 저장된 것처럼 보이지만 실제로 적용되지 않을 수 있음
   - 재부팅 후 BIOS에서 512MB가 여전히 선택되었는지 확인
   - "유지"되려면 2-3회 CMOS 지우기가 필요할 수 있음

4. **적절한 스왑 활성화**
   - ZRAM을 사용하지 않는 경우 전통적인 스왑 생성:
   ```bash
   # Create 8GB swap file
   sudo dd if=/dev/zero of=/swapfile bs=1G count=8
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile

   # Make permanent
   echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab
   ```

### RAM 타이밍/주파수 문제

**경고**: 불안정한 RAM 설정은 BIOS를 영구적으로 손상시킬 수 있습니다

**인용**:
> "Its not actually 450, its like 1750, but you can modify it. I wouldn't recommend it though, ppl over in the russian BC250 chat reported that unstable ram settings would frequently result in BIOS corruption, requiring the BIOS to be reflashed"

!!!danger "메모리 타이밍 위험"
    **P3.00 BIOS**는 잘못된 메모리 타이밍에서 일반적으로 watchdog 리셋을 발생시킵니다. 튜닝할 가치가 가장 큰 타이밍은 tREF이며, 다른 UDIMM 타이밍은 최소한의 이득만 제공합니다. BC-250의 GDDR6 IC는 오버클럭 여지가 제한된 하위 등급 Micron 부품입니다.

**RAM 오버클럭이 필요한 경우**:
1. 하드웨어 플래셔 준비 (CH341A 또는 Raspberry Pi Pico)
2. 먼저 작동하는 BIOS 백업
3. 점진적으로 테스트
4. 시스템이 부팅되지 않으면 CMOS 지우기로는 부족할 수 있음 — 재플래시 필요

---

## 오디오/영상 동결

### 게임 오디오 스터터링

**증상**: 게임플레이 중 오디오 클릭, 팝, 또는 스터터

**해결 방법**:

1. **오디오 샘플 레이트 변경**
   - 문제: 일부 게임은 44.1kHz가 48kHz보다 더 잘 작동
   - 인용: "I changed alsa and pulseaudio settings to make the sample rate 44.1khz rather than 48khz and all of a sudden sound worked fine - it wasn't choppy anymore - but all audio was pitched down"
   - 권장: 특정 게임이 요구하지 않으면 48kHz 유지

2. **올바른 오디오 출력 사용**
   - 패시브 DisplayPort to HDMI: 오디오 작동
   - 액티브 DP to HDMI 어댑터: 오디오가 자주 고장
   - USB 오디오: 품질 오디오에 가장 신뢰할 수 있음

3. **오디오 관련 성능 문제**
   - 인용: "I saw someone on reddit saying to get better performance in linux to change the audio thing. Usually the menu was locked at 30 fps but after changing audio settings it was more than 90"
   - PulseAudio와 PipeWire 전환 시도
   - 오디오 버퍼 크기 조정

### 영상 동결 후 크래시

**증상**: 화면이 멈춘 후 10초 뒤 검게 됨

**인용**: "Sadly it did not work for me once I execute koboldcpp screen freeze and 10 seconds after screen goes black"

**해결 방법**:
1. GPU 메모리 할당 확인 (VRAM 섹션 참조)
2. governor가 활성이고 응답하는지 확인
3. 동결 중 GPU 온도 모니터링
4. 낮은 해상도/설정으로 테스트

---

## BIOS 관련 안정성 문제

### IOMMU 불안정

**중요**: BC-250에서 IOMMU는 고장 상태이며 크래시를 유발합니다

**인용**:
> "Make sure IOMMU is disabled in bios. Having it enabled can cause weird crashes and problems like this"

**비활성화 방법**:
1. BIOS 진입
2. Advanced → NB Configuration으로 이동
3. IOMMU 옵션 찾기
4. **Disabled**로 설정
5. 저장 후 종료

**IOMMU 옵션이 보이지 않는 경우**: modded BIOS 플래시로 고급 설정 잠금 해제

### BIOS 설정이 유지되지 않음

**증상**:
- 설정이 저장된 것처럼 보이지만 재부팅 시 되돌아감
- "올바른" BIOS 구성에도 시스템 불안정
- VRAM 할당이 실제로 적용되지 않음

**근본 원인**: USB BIOS 플래시 후 CMOS 지우기 필요

**완전한 수정 절차**:

1. **CMOS를 제대로 지우기**
   - 완전히 종료 (재부팅만이 아님)
   - 전원 분리
   - BIOS 칩 근처 CLR_CMOS 점퍼 찾기
   - 핀을 10초간 단락하거나 CR2032 배터리 30초간 제거
   - 점퍼/배터리 복원
   - 전원 재연결

2. **BIOS 재구성**
   - BIOS로 부팅 (보통 Delete 키)
   - UMA Frame Buffer Size: 512MB (Auto) 설정
   - IOMMU 비활성화
   - 팬 프로필 설정 (테스트용 Full Speed 권장)
   - 사용하지 않는 기능 비활성화
   - 저장 후 종료

3. **설정 유지 확인**
   - 즉시 BIOS로 재부팅
   - 512MB가 여전히 선택되었는지 확인
   - 되돌아갔으면 CMOS 지우기 반복
   - 2-3회 시도가 필요할 수 있음

4. **OS에서 확인**
   ```bash
   # Check total RAM (should be ~15.5GB with 512MB VRAM)
   free -h

   # Check VRAM allocation
   glxinfo | grep "Video memory"
   # or
   vulkaninfo | grep -i memory
   ```

### 불안정한 설정으로 인한 BIOS 손상

**증상**: RAM 타이밍 또는 전압 변경 후 보드가 부팅되지 않음

**예방**:
- 하드웨어 플래셔 없이 RAM 타이밍/주파수 변경 금지
- 오버클럭 변경은 한 파라미터씩 테스트
- 작동하는 구성 메모

**복구**:
1. CMOS 지우기 시도 (손상에는 작동하지 않을 수 있음)
2. CMOS 지우기가 실패하면 하드웨어 재플래시 필요:
   - CH341A 프로그래머 또는 Raspberry Pi Pico 사용
   - 정상 BIOS 플래시 (P3.00 modded 권장)
   - 자세한 단계는 BIOS 복구 가이드 참조

---

## 전원 상태 및 절전 문제

### 절전 시 시스템 "동결"

**증상**: 화면이 검게 되고 멈춘 것처럼 보이지만 전원 버튼으로 깨어남

**인용**:
> "Bazzite freezes when its about to sleep, had to hard reset everytime. That's interesting, mine 'freezes' when it sleeps, but hitting the power button wakes it up."

**설명**: 보드에 적절한 절전 상태가 없어 동결처럼 보이는 의사 절전 상태로 진입

**해결 방법**:
1. 전원 설정에서 절전/슬립 비활성화
2. "전원 버튼으로 깨우기"를 의도된 동작으로 사용
3. 시스템 절전 대신 화면 꺼짐 구성

### 절전 상태 전력 문제

**인용**:
> "Yes, I've tried. I made CPU fall into idle states, unfortunately it doesn't save more than 2-3W. Best result that I've got is around 65W. Without proper sleep states on GPU, there is no way."

**현실**: BC-250은 Linux에서 적절한 전원 상태 지원이 부족합니다
- 유휴 전력: 65-85W (governor 사용 시)
- 저전력 절전 상태 달성 불가
- SMU(System Management Unit)가 Linux 절전을 제대로 지원하지 않음

---

## 체계적인 안정성 테스트

### 단계별 진단 프로세스

일반적인 불안정을 경험하는 경우 이 프로세스를 따르세요:

**1단계: 기준선 (안전 구성)**
1. 커널 6.12-6.14 LTS 사용
2. BIOS 설정: 512MB VRAM, IOMMU 비활성화
3. CMOS 지우기, 설정 유지 확인
4. Governor: 1500MHz @ 900mV 고정 (min=max)
5. ZRAM 비활성화
6. 1시간 게임 테스트

**2단계: 기준선이 안정적인 경우**
- governor 주파수 스케일링 활성화
- 1000-2000MHz 범위, 750-1000mV에서 시작
- 각 증가분을 30분 테스트
- 점진적으로 최대 주파수 증가

**3단계: 기준선이 불안정한 경우**
- 먼저 커널 버전 확인
- 스트레스 중 온도 모니터링
- 부하 시 멀티미터로 PSU 테스트
- BIOS 플래시 성공 확인
- 하드웨어 문제 고려

### 스트레스 테스트 도구

**GPU 스트레스**:
```bash
# Benchmark tools
vkmark
superposition  # Unigine Superposition benchmark

# Continuous load
furmark  # Extreme stress test
```

**CPU 스트레스**:
```bash
stress-ng --cpu 6 --timeout 300s
```

**복합 스트레스**:
```bash
# Run game for 1 hour
# Monitor with:
watch -n 1 'sensors; echo "---"; free -h'
```

### 테스트 중 모니터링

**터미널 1 - 온도**:
```bash
watch -n 1 sensors
```

**터미널 2 - 주파수 및 전압**:
```bash
watch -n 1 'cat /sys/class/drm/card0/device/pp_od_clk_voltage'
```

**터미널 3 - 메모리**:
```bash
watch -n 1 'free -h'
```

**터미널 4 - 시스템 로그**:
```bash
journalctl -f | grep -i "error\|fail\|crash\|amdgpu"
```

---

## 흔한 오류 메시지

### "GPU reset failed"
- **원인**: 커널 6.15.0-6.15.6 또는 6.17.8-6.17.10, 오버클럭 불안정, 또는 GPU 크래시
- **해결**: 작동하는 커널 설치 (6.18.18 LTS, 6.17.11+, 또는 6.12-6.14 LTS), 주파수 낮추기/전압 올리기

### "Out of memory"
- **원인**: VRAM 소진, BIOS 설정 미적용, ZRAM 충돌
- **해결**: 512MB VRAM 설정 확인, ZRAM 비활성화, `free -h`로 확인

### "Low system RAM"
- **원인**: 고정 VRAM 할당이 너무 많이 사용, BIOS 설정 되돌아감
- **해결**: 512MB 동적 할당 설정, CMOS 지우기

### 부팅 시 ACPI 오류
- **원인**: BIOS 손상, 호환되지 않는 커널, 하드웨어 문제
- **해결**: BIOS 재플래시, 다른 커널 시도, CMOS 지우기

### "Adapter not found" / "Unknown graphics adapter"
- **원인**: Mesa 버전이 너무 오래됨, 드라이버 미설치, VRAM 미할당
- **해결**: Mesa 25.1.3+ 설치, RADV 드라이버 확인, BIOS에서 VRAM 확인

---

## 하드웨어 고장 징후

### 하드웨어 문제를 의심해야 할 때

**실제 하드웨어 고장의 징후**:
1. 모든 BIOS/커널 조합에서 불안정 지속
2. 스톡 1500MHz @ 900mV에서도 보드 크래시
3. 낮은 온도와 안전한 전압에서도 아티팩트 발생
4. memtest86+에서 메모리 오류
5. 정상 PSU로도 무작위 차단

**하드웨어 문제 테스트**:
1. **Memtest86+**: RAM/메모리 컨트롤러 테스트
2. **PSU 교체**: 정상 PSU를 빌려 테스트
3. **마이닝 BIOS에서 테스트**: 일부 보드는 원본 P2.00/P4.00에서 더 안정적
4. **육안 검사**: 손상된 부품, 그을음 자국 확인
5. **두 번째 보드와 비교**: 가능한 경우

**하드웨어 편차에 대한 인용**:
> "I find that BC-250s come in two flavors those that achieve 27 tok/s and those that crank 34 tok/s on the model above."

실리콘 lottery는 현실입니다 — 일부 보드는 다른 보드보다 불안정합니다.

---

## 예방 모범 사례

### 설정 권장 사항

1. **BIOS 플래시 후 항상 CMOS 지우기**
2. **매 재부팅 후 설정 확인** (처음 몇 번의 부팅)
3. **게임 전 안정성 테스트** (먼저 벤치마크 실행)
4. **보수적으로 시작, 점진적으로 증가** (주파수/전압)
5. **처음 몇 게임 세션에서 온도 모니터링**
6. **하드웨어 플래셔 준비** (CH341A AliExpress에서 약 $5)

### 유지보수

1. **6개월마다 서멀 페이스트 확인** (또는 PTM7950 사용)
2. **히트싱크 핀의 먼지 제거**
3. **팬 작동을 정기적으로 확인**
4. **커널 업데이트 모니터링** (6.15.0-6.15.6 및 6.17.8-6.17.10 피하기)
5. **작동하는 구성 백업** (BIOS 설정, governor 설정)

### 문서화

다음을 기록:
- 작동하는 주파수/전압 조합
- BIOS 버전 및 설정
- 안정적일 때의 커널 버전
- Governor 설정 파일
- 커스텀 수정 사항

---

## 빠른 참조: 안정적인 구성

### 보수적 (최대 안정성)
- 커널: 6.12 LTS
- Governor: 1500MHz @ 900mV (고정)
- VRAM: 512MB 동적
- ZRAM: 비활성화
- 예상 온도: 게임 시 65-75°C

### 균형 (권장)
- 커널: 6.13 또는 6.14
- Governor: 1000-2000MHz, 750-1000mV
- VRAM: 512MB 동적
- ZRAM: 비활성화 또는 최대 4GB
- 예상 온도: 게임 시 70-80°C

### 성능 (좋은 냉각 필요)
- 커널: 6.14 패치
- Governor: 700-2230MHz, 커스텀 전압 곡선
- VRAM: 512MB 동적
- ZRAM: 비활성화
- 예상 온도: 게임 시 75-85°C
- 필요: 높은 정압 팬 (Arctic P12 Pro 이상)

---

## 도움 받기

이 해결 방법을 시도한 후에도 문제가 지속되는 경우:

1. **정보 수집**:
   ```bash
   # Create diagnostic report
   {
     echo "=== System Info ==="
     uname -a
     echo "=== GPU Info ==="
     lspci | grep VGA
     echo "=== Memory ==="
     free -h
     echo "=== Temperatures ==="
     sensors
     echo "=== Governor Status ==="
     systemctl status cyan-skillfish-governor-smu
     echo "=== Recent Errors ==="
     journalctl -p err -n 50
   } > bc250-diagnostic.txt
   ```

2. **Discord** #bc250-chat 채널 확인
3. **GitHub issues 검색** mothenjoyer69/bc250-documentation
4. **구체적인 세부 정보 제공**: 정확한 오류 메시지, 커널 버전, BIOS 버전, 구성

---

## 요약: 가장 흔한 수정

| 문제 | 가장 가능성 높은 해결 |
|---------|----------------|
| 무작위 GPU 크래시 | 작동하는 커널 설치 (6.18.18 LTS, 6.17.11+, 또는 6.12-6.14 LTS) |
| BIOS 설정이 유지되지 않음 | 플래시 후 CMOS 지우기 |
| ZRAM 사용 시 게임 크래시 | ZRAM 비활성화 또는 고정 VRAM 할당 사용 |
| 일반적인 불안정 | BIOS에서 IOMMU 비활성화 |
| 오버클럭 크래시 | 전압 10-15mV 증가 |
| BIOS 플래시 후 부팅 안 됨 | CMOS 지우기, 하드웨어 재플래시 필요할 수 있음 |
| 열 차단 | 냉각 개선, 서멀 페이스트 확인 |
| 메모리 부족 크래시 | 512MB VRAM 적용 확인, `free -h`로 확인 |

**기억하세요**: BC-250은 인내와 체계적인 문제 해결이 필요합니다. 안전한 설정으로 시작하고 점진적으로 최적화하세요. 작동하는 구성을 기록하고 백업하세요.
