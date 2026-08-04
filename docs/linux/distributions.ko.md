# Linux 배포판 권장 사항

BC-250에 적합한 Linux 배포판을 선택하는 것은 원활한 사용 경험을 위해 중요합니다. 이 가이드에서는 테스트된 배포판과 각각의 장단점, 적합한 사용 사례를 다룹니다.

## 빠른 권장 사항

| 사용자 유형 | 권장 배포판 | 이유 |
|-----------|-------------------|--------|
| **초보자** | Fedora 43 또는 Bazzite | 쉬운 설정, 즉시 사용 가능, 문서화 우수 |
| **게임 중심** | Bazzite | Steam Deck 경험, 게임용 사전 구성 |
| **성능** | CachyOS | 최적화된 패키지, 최상의 프레임 타임 |
| **고급 사용자** | Arch Linux | 완전한 제어, 최신 패키지 |
| **안정성** | Debian/PikaOS | 매우 안정적, 프로덕션 작업에 적합 |
| **최소 / DIY** | Alpine Linux | 고급 수동 설정용 초소형 OpenRC 기반 시스템 |

## 커뮤니티 설정 툴킷

여러 커뮤니티 프로젝트가 공통 설치 후 단계(거버너, 오버클럭, 스왑, 컴퓨트 유닛 잠금 해제)를 하나의 스크립트 또는 메뉴로 묶어 제공합니다. 이들은 빠르게 변화하며 여기서 유지보수되지 않으므로, 실행하기 전에 어떤 작업을 수행하는지 확인하세요. 아래 배포판별 가이드는 각 단계가 실제로 무엇을 하는지에 대한 참고 자료입니다.

- **Bazzite:** [NexGen-3D-Printing/SteamMachine](https://github.com/NexGen-3D-Printing/SteamMachine)은 일괄 튜닝 스크립트와 3D 프린트 케이스를 제공합니다. [samedayhurt/bc250-buddy](https://github.com/samedayhurt/bc250-buddy)는 되돌리기 스크립트가 포함된 모듈형 설정입니다. [NeOdYmS/bazzite-bc250-toolkit](https://github.com/NeOdYmS/bazzite-bc250-toolkit)은 nct6683을 nct6687 센서로 전환하는 메뉴 기반 설정입니다.
- **CachyOS:** [redbeard1083/bc250-toolkit](https://github.com/redbeard1083/bc250-toolkit)은 거버너, 스왑, 즉시 오버클럭, 컴퓨트 유닛 잠금 해제를 다루는 메뉴 기반 설정입니다. Limine 부트로더가 필요합니다.
- **Arch:** [pnbarbeito/bc250-arch](https://github.com/pnbarbeito/bc250-arch)는 oberon-governor와 mesa-git을 설치합니다. [Boundbygravity/bc250-arch-setup](https://github.com/Boundbygravity/bc250-arch-setup)은 설치 후 설정 스크립트입니다.

## Fedora 43 (초보자에게 가장 권장)

!!!warning "Fedora 42는 지원 종료"
    Fedora 42는 EOL에 도달했습니다. Fedora 43으로 업그레이드하세요.

### 개요

**상태:** 매우 권장, 가장 많이 테스트됨
- **데스크톱:** GNOME 또는 KDE Plasma
- **커널:** 6.18.18 LTS (현재 LTS, 권장), 6.17.11+ 동작 (2025년 12월 이후)
- **Mesa:** 메인라인 저장소의 25.x (Fedora 43)

### 장점

- 자동화 스크립트로 가장 쉬운 설정
- Mesa 25.1이 공식 저장소에 포함 (COPR 불필요)
- 광범위한 커뮤니티 문서
- 우수한 전력 효율 (일부 배포판 대비 유휴 시 약 10W 절감)
- 강력한 하드웨어 지원

### 단점

- 커널 6.15.0-6.15.6 및 6.17.8–6.17.10은 BC-250에서 동작하지 않음 (6.18.18 LTS 또는 6.17.11+ 사용)
- 일부 사용자가 Fedora에서 MTG Arena 충돌을 보고
- 주의하지 않으면 자동 업데이트로 문제 발생 가능

!!!info "거버너 설치 명령"
    `sudo dnf copr enable filippor/bazzite && sudo dnf install cyan-skillfish-governor-smu`를 사용하세요 (2026년 3월 확인).

### 설정 리소스

- 자동화 스크립트: [mothenjoyer69/bc250-documentation](https://github.com/mothenjoyer69/bc250-documentation)
- 거버너 COPR: `filippor/bazzite`
- [Fedora 상세 설정 가이드](fedora.md)

### 설치 참고 사항

!!!warning "기본 그래픽 모드 사용"
    설치 중 "문제 해결" → "기본 그래픽 모드로 설치"를 선택하여 블랙 스크린 문제를 방지하세요.

## Bazzite (게임에 최적)

### 개요

**상태:** Steam Deck과 유사한 경험, 즉시 사용 가능
- **기반:** Fedora Atomic (불변 시스템)
- **데스크톱:** Deck UI 또는 데스크톱 모드 (GNOME/KDE)
- **커널:** BC-250 패치가 포함된 커스텀 커널
- **Mesa:** 25.1+ 즉시 사용 가능

### 장점

- 최신 ISO로 즉시 사용 가능
- GPU 주파수 패치 기본 포함 (최대 2230MHz)
- 불변 시스템 (손상하기 어려움)
- 거버너 설치 스크립트 제공
- 소파 게임용 Steam Deck UI
- 게임용 사전 구성

### 단점

- 불변 시스템은 커스터마이징이 어려움
- 일부 사용자가 절전/깨우기 문제 보고
- 패키지 설치가 더 복잡 (rpm-ostree)
- 업데이트가 가끔 문제를 일으킬 수 있음 (고정 사용 권장)

### 설정

```bash
# After installation, install governor:
sudo dnf copr enable filippor/bazzite
rpm-ostree install cyan-skillfish-governor-smu
systemctl reboot
sudo systemctl enable --now cyan-skillfish-governor-smu.service

# Pin working version after successful boot:
rpm-ostree pin 0
```

### 복구

업데이트로 시스템이 손상된 경우:

```bash
# Rollback to previous version
rpm-ostree rollback
systemctl reboot
```

## CachyOS (최고 성능)

### 개요

**상태:** 최고 게임 성능, 고급 설정 필요
- **기반:** 최적화 저장소가 있는 Arch Linux
- **커널:** 6.12 LTS (cachyos-lts)
- **스케줄러:** 더 나은 프레임 타임을 위한 BORE 스케줄러
- **Mesa:** 기본 25.1+

### 장점

- 전반적으로 최고의 게임 성능
- BORE 스케줄러로 프레임 지연 시간 개선
- 최적화된 패키지 (v3/v4 CPU 명령어)
- 쉬운 패치를 위한 커널 관리자 GUI
- 최신 소프트웨어

### 단점

- 표준 ISO가 실패하면 Arch 마이그레이션이 필요할 수 있음
- SMU 거버너는 이제 사전 패치된 커널 없이 AUR 패키지로 제공
- 커널 6.15.0-6.15.6 및 6.17.8–6.17.10은 패닉 유발 (6.18.18 LTS 또는 6.17.11+ 사용)
- 더 복잡한 설정

!!!success "SMU 거버너 대안"
    AUR에서 cyan-skillfish-governor-smu 또는 cyan-skillfish-governor-tt 패키지를 설치하세요. 커널 패치는 더 이상 필요하지 않으며, 거버너가 주파수/전압을 직접 제어합니다.

### 설치 방법

**옵션 1: Arch + 마이그레이션 (권장)**

1. [Arch 설치 가이드](https://wiki.archlinux.org/title/Installation_guide)에 따라 Arch Linux 설치
2. `linux-lts` 커널 사용 (6.12.x - 6.14.x 또는 6.18.18 LTS)
3. 필요 시 `nomodeset`으로 부팅 (드라이버 설치 후 제거)
4. CachyOS 문서의 마이그레이션 스크립트 사용
5. 마이그레이션 중 CachyOS LTS 커널 설치
6. 커널 관리자 설치: `pacman -S cachyos-kernel-manager`
7. LTS 커널 선택 (6.12.x)

**옵션 2: 커스텀 ISO (고급)**

LTS 커널로 CachyOS ISO 빌드:

```bash
git clone https://github.com/CachyOS/CachyOS-Live-ISO
cd CachyOS-Live-ISO
# Replace stable kernel with LTS
grep -rl 'linux-cachyos' ./ | xargs sed -i 's/linux\-cachyos/linux\-cachyos\-lts/g'
# Build ISO (follow repo instructions)
```

## Arch Linux (최대 제어)

### 개요

**상태:** 잘 동작, 수동 구성 필요
- **데스크톱:** 선택 가능
- **커널:** 6.12-6.14 LTS 권장
- **Mesa:** 공식 저장소의 25.1+

### 장점

- 롤링 릴리스 (최신 패키지)
- 시스템에 대한 완전한 제어
- 우수한 문서 (Arch Wiki)
- bc250-arch 자동화 스크립트와 호환
- AUR로 방대한 소프트웨어 라이브러리

### 단점

- 수동 설정 필요
- 더 많은 유지보수 필요
- 주의하지 않으면 손상하기 쉬움
- 학습 곡선이 가파름

### 설치

**옵션 1: 자동화 스크립트**

```bash
# Clone and run bc250-arch script
git clone https://github.com/pnbarbeito/bc250-arch
cd bc250-arch
./install.sh
```

**옵션 2: 수동 설치**

[Arch 설치 가이드](https://wiki.archlinux.org/title/Installation_guide)를 따른 후:

```bash
# Install required packages after base installation:
pacman -S base-devel cmake git mesa vulkan-radeon

# Install governor (see system/governor.md)
```

## Debian / PikaOS (안정적인 선택)

### 개요

**상태:** 매우 안정적, 일부 수동 작업 필요
- **커널:** 6.12-6.14 (Xanmod 권장)
- **Mesa:** experimental 저장소의 25.1.3+
- **데스크톱:** GNOME 또는 KDE Plasma

### 장점

- 매우 안정적
- 빠르고 안전
- 낮은 전력 소비 (Plasma에서 유휴 55W)
- 프로덕션/작업용에 적합
- 성숙한 생태계

### 단점

- 일부 구성 요소 수동 컴파일 필요
- 게임 특화 최적화가 적음
- experimental 저장소의 Mesa
- Plasma가 제대로 동작하려면 Qt 6.83+ 필요

### PikaOS (Debian 기반 게임 배포판)

**특징:**
- 게임 중심 Debian 기반
- Mesa 25.1+ 즉시 사용 가능
- GPU 주파수 패치 기본 포함
- 순수 Debian보다 게임이 쉬움

**설정:**
- PikaOS 다운로드 및 설치
- 대부분 즉시 사용 가능
- 거버너 수동 설치

## Alpine Linux (최소 고급 옵션)

### 개요

**상태:** 사용 가능하지만 가볍게 테스트되고 완전 수동
- **기반:** Alpine Linux
- **Init:** OpenRC
- **커널:** `linux-lts` 권장 (Alpine 표준 커널 패키지)
- **Mesa:** Mesa 25.1+를 제공하는 브랜치 사용

### 장점

- 매우 작은 기본 설치
- 깔끔한 패키지 관리
- 커스텀 어플라이언스 또는 경량 데스크톱에 적합
- 무거운 데스크톱 배포판보다 낮은 백그라운드 부하

### 단점

- 초보자에게 친화적이지 않음
- Fedora/Bazzite/Arch/Debian보다 BC-250 테스트가 훨씬 적음
- 수동 거버너 통합
- 데스크톱 스택 및 펌웨어 설정에 추가 작업 필요

### 설정

```bash
# Install graphics stack and firmware
sudo apk add linux-lts linux-firmware-amdgpu mesa-dri-gallium mesa-vulkan-ati mesa-gl

# Add BC-250-safe kernel parameter
# /etc/update-extlinux.conf
default_kernel_opts="quiet amdgpu.sg_display=0 mitigations=off"

sudo update-extlinux
```

[Alpine 상세 설정 가이드](alpine.md)를 참조하세요.

## Manjaro (쉬운 Arch 대안)

### 개요

**상태:** 즉시 사용 가능
- **기반:** Arch Linux (사용자 친화적)
- **데스크톱:** KDE Plasma 또는 GNOME (GNOME이 더 안정적)
- **커널:** 6.14+

### 장점

- USB에서 문제 없이 부팅
- 최신 KDE Plasma가 잘 동작
- GPU 거버너 쉽게 설치
- 우수한 하드웨어 감지
- 초보자에게 Arch보다 쉬움

### 단점

- 일부 사용자에게 부팅 문제 (IOMMU 비활성화 확인)
- Fedora/Bazzite보다 테스트가 적음
- Arch 대비 지연된 패키지 업데이트

### 참고 사항

- KDE + Wayland에서 잘 동작
- 일부 게임이 Fedora보다 잘 동작 (예: MTG Arena)

## 잘 동작하는 다른 배포판

### Ubuntu

**상태:** 업데이트된 Mesa로 동작
- **Mesa:** PPA로 25.1.5 제공. Ubuntu 26.04 daily server ISO는 Mesa 25+ 및 커널 6.17/6.18을 포함하여 BC-250 즉시 지원.
- **커널:** 6.18.x LTS 권장
- **데스크톱:** 기본 GNOME

**장점:**
- 큰 사용자 기반
- 광범위한 문서
- 장기 지원 (LTS) 버전

**단점:**
- 최신 Mesa를 위해 PPA 추가 필요
- BC-250에서 Fedora/Bazzite보다 테스트가 적음
- 수동 구성이 필요할 수 있음

**설정:**
```bash
# Add PPA for Mesa 25.1.5+
sudo add-apt-repository ppa:kisak/kisak-mesa
sudo apt update && sudo apt upgrade

# Install governor (build from source)
```

### SteamOS

**상태:** 지금은 동작 — Mesa 업데이트됨
- **기반:** Arch 기반 불변 시스템
- **Mesa:** 최근 업데이트에 25.1+ 포함
- **데스크톱:** Steam Deck UI가 있는 KDE Plasma

**장점:**
- Steam Deck 경험
- 게임 최적화
- 불변 시스템

**단점:**
- 일반 배포판보다 유연성 낮음
- Valve의 업데이트 일정
- BC-250에서 제한된 테스트

**참고:** 이전 Mesa 버전으로 권장하지 않았지만, 최근 업데이트로 이 문제가 해결되었습니다.

### 커널 호환성

!!!danger "손상된 커널 버전 피하기"
    커널 6.15.0-6.15.6 및 6.17.8–6.17.10은 BC-250에서 커널 패닉과 GPU 초기화 실패를 유발합니다. **최상의 성능을 위해 6.18.18 LTS (권장) 또는 6.17.11+를 사용하세요.**

!!!warning "GPU 안정성 테스트"
    CLI 스트레스 테스트(Furmark 등)는 GPU 불안정을 신뢰성 있게 감지하지 못할 수 있습니다. BC-250 설계상 아티팩트 없이 불안정한 전압에서 전체 시스템 충돌이 발생합니다. 주파수 튜닝을 시도하는 사용자는 데이터 손실을 방지하기 위해 이 경고가 필요합니다. 작은 전압 단계로 점진적 튜닝이 필요하며, 테스트 시 항상 작업을 자주 저장하세요.

## 배포판 비교표

| 기능 | Fedora | Bazzite | CachyOS | Arch | Debian | Alpine |
|---------|--------|---------|---------|------|--------|--------|
| **설정 용이성** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐ |
| **게임 성능** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **안정성** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **문서** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| **전력 효율** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **커스터마이징** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

## 데스크톱 환경 권장 사항

### GNOME (안정성 권장)

**동작 배포판:** Fedora, Bazzite, Arch, Debian
- 현대적이고 깔끔한 인터페이스
- 우수한 Wayland 지원
- 리소스 효율적
- **BC-250에서 가장 안정적인 선택**
- 알려진 주요 문제 없음

### KDE Plasma

**동작 배포판:** Fedora, Manjaro, Arch, Debian
- 높은 커스터마이징
- Wayland 지원 개선 중 (Plasma 6+)
- 기능이 풍부
- **과거 문제:** Qt RDSEED 버그 충돌 (2025년 중반 수정)
- **현재 상태:** 지금은 동작하지만 GNOME이 더 나은 실적

### Cinnamon

**동작 배포판:** Fedora, Debian
- 전통적인 데스크톱
- X11 기반 (매우 안정적)
- 경량
- 안정성을 위한 좋은 선택

## 설치 흐름 비교

### Fedora (가장 쉬움)

1. Fedora 43 Workstation ISO 다운로드
2. USB에 플래시
3. "기본 그래픽 모드"로 부팅
4. 일반 설치
5. 설정 스크립트 실행
6. 완료

### Bazzite (게임 중심)

1. Bazzite ISO 다운로드 (Desktop 또는 Deck 변형)
2. USB에 플래시
3. 부팅 및 설치
4. 거버너 설치 스크립트 실행
5. 선택: Deck UI 구성
6. 완료

### CachyOS (성능)

1. Arch ISO 다운로드
2. [Arch 설치 가이드](https://wiki.archlinux.org/title/Installation_guide)에 따라 Arch 설치
3. 설치 중 `linux-lts` 커널 사용
4. Arch 부팅
5. CachyOS 마이그레이션 스크립트 실행
6. CachyOS LTS 커널 설치
7. 시스템 구성
8. 거버너 설치

## 배포판별 일반적인 문제

### Fedora

- **문제:** 커널 6.15.0-6.15.6 및 6.17.8-6.17.10이 GPU를 손상시킴
- **해결:** 커널을 6.18 LTS로 고정

### Bazzite

- **문제:** 업데이트가 가끔 시스템을 손상시킴
- **해결:** `rpm-ostree pin 0` 사용 및 필요 시 롤백

### CachyOS/Arch

- **문제:** 거버너가 부팅 시 자동 시작되지 않음
- **해결:** 게임을 한 번 실행하여 활성화하거나 서비스 상태 확인

### Debian

- **문제:** Mesa 수동 컴파일 필요
- **해결:** experimental 저장소 사용 또는 stable 업데이트 대기

## 배포판 전환

다른 배포판을 시도하려면:

1. **데이터 백업** (M.2 SSD 내용)
2. **새 배포판을 USB에 플래시**
3. **부팅 및 설치** (이전 설치를 덮어씀)
4. **필요 시 BIOS 재구성**
5. **소프트웨어 재설치** 및 데이터 복원

!!!tip "설치 전 테스트"
    하드웨어 호환성을 확인하기 위해 설치 전 라이브 USB로 배포판을 시험해 보세요.

## 참고

- [Fedora 상세 설정 가이드](fedora.md)
- [Alpine 설정 가이드](alpine.md)
- [커널 요구 사항](kernel.md)
- [Mesa 드라이버 설치](mesa.md)
- [시작하기 가이드](../getting-started/quick-start.md)
