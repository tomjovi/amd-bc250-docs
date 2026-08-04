# 게임 호환성 및 성능

BC-250용 커뮤니티 테스트 게임, 성능 데이터, 알려진 문제.

## 성능 개요

BC-250은 1080p 게이밍에서 견고한 성능을 제공하며, RX 6600 또는 GTX 1660 Ti와 비슷합니다.

**일반적인 성능:**
- **1080p High 설정:** 대부분 타이틀 60–100+ FPS
- **1080p Medium 설정:** 80–120+ FPS
- **1440p:** FSR로 많은 타이틀에서 플레이 가능
- **레이 트레이싱:** 입문 수준 성능(타협 시 30–60 FPS)

## 테스트된 AAA 게임

### Cyberpunk 2077

**성능:**
- **1080p High + FSR:** 70–90 FPS(RT 없음)
- **1080p High + FSR + RT(조명만):** 50–60 FPS
- **1080p Ultra + FSR3.1:** 100+ FPS

**설정 권장:**
- FSR 2.0/3.1 Quality 모드 활성화
- 레이 트레이싱: 조명만(RT 그림자 비활성화)
- DLSS/FSR Frame Generation 동작 우수

**알려진 문제:**
- 최대 전력 draw 게임(최대 235W)
- 좋은 쿨링 필요

**벤치마크:**
- 스톡(2000 MHz @ 1000mV): 57.66 FPS
- OC(2230 MHz @ 1035mV): 60.82 FPS
- `mitigations=off` 사용: +18 FPS 향상

### The Last of Us Part I

**성능:**
- **1080p Medium-High:** 60 FPS(안정)

**설정 권장:**
- 60 FPS용 Medium-High 설정
- FSR이 프레임레이트 유지에 도움

**알려진 문제:**
- 열: 셰이더 컴파일 중 90–100°C
- 오디오 클릭 일부 보고

### Control

**성능:**
- **1080p + RT:** 40 FPS

**설정 권장:**
- RT 동작하지만 부담 큼
- 더 나은 FPS를 위해 RT 품질 낮춤

**메모:**
- 입문급 RT 하드웨어에 좋은 RT 성능

### Detroit: Become Human

**성능:**
- **1080p Medium:** 60 FPS(캡)

**설정 권장:**
- 최적 프레임 지연을 위해 Medium 설정
- 영화적 느낌을 위해 60 FPS로 캡

**메모:**
- 원활하게 동작, 문제 보고 없음

### Devil May Cry 5

**성능:**
- **1080p High:** 100 FPS

**설정 권장:**
- High 설정 쉽게 달성
- 테스트 게임 중 최저 프레임 지연(10ms)

**메모:**
- 최적화 우수, 매우 잘 동작

### Company of Heroes 3

**성능:**
- **플레이 가능**

**설정 권장:**
- 4GB VRAM 분할 사용(512MB는 아티팩트/크래시 유발)

**메모:**
- VRAM에 민감한 게임, 적절한 할당 필요

### Red Dead Redemption 2

**성능:**
- **벤치마크:** 최소 45+ FPS

**설정 권장:**
- `-useMaximumSettings` 실행 플래그 사용
- 소프트웨어 렌더링으로 감지될 수 있음 — 그래픽 설정에서 어댑터를 `vulkaninfo --summary` 출력과 일치하게 변경

**알려진 문제:**
- 잘못된 그래픽 어댑터 감지 가능

## 인기 게임

### Fortnite

!!! failure "동작하지 않음"
    Fortnite는 Easy Anti-Cheat를 사용하며 Linux를 지원하지 않습니다. **BC-250에서 실행 불가.**

### Apex Legends

**상태:** 광범위하게 테스트되지 않음
**예상:** 좋은 성능 예상

### Valorant

**상태:** Linux에서 안티치트 문제 가능
**예상:** 기술적 어려움

### CS2 (Counter-Strike 2)

**상태:** 잘 동작
**예상:** 1080p에서 100+ FPS

### Rocket League

**상태:** 잘 동작
**예상:** 1080p에서 120+ FPS

### Elden Ring

**상태:** 플레이 가능
**예상:** 설정 조정으로 60 FPS

## 에뮬레이션

### Ryujinx (Nintendo Switch)

**게임:** The Legend of Zelda: Tears of the Kingdom

**성능:**
- **일관적:** 여러 보드 및 배포판에서 20 FPS
- **이 특정 게임의 보드 한계로 보임**
- 특정 구성 사용자는 60+ FPS 보고

**메모:**
- 게임에 따라 성능 크게 다름
- 일부 게임은 60 FPS
- TOTK는 특히 문제적

### 다른 에뮬레이터

**상태:** 일반적으로 좋음
**PCSX2 (PS2):** 우수
**RPCS3 (PS3):** 가벼운 타이틀에 좋음
**Dolphin (GameCube/Wii):** 우수

## 레이 트레이싱 성능

### RT 테스트 게임

| 게임 | 해상도 | FPS | 메모 |
|------|--------|-----|------|
| Cyberpunk 2077 | 1080p | 50–60 | RT 조명만, FSR quality |
| Control | 1080p | 40 | 전체 RT |
| Portal 2 RTX | 720p | 40 | Mesa 25.2+ 소프트웨어 RT |
| Half-Life 2 RTX | 720p | 20–30 | 매우 부담 |

!!!info "실제 하드웨어 RT"
    BC-250은 실제 RDNA 2 하드웨어 RT를 사용합니다(Mesa 25.2+에서 소프트웨어 에뮬레이션 아님).

## FSR (FidelityFX Super Resolution)

**FSR 2.0/3.0 지원:** 우수

**성능 향상:**
- FSR Quality: +20–30% FPS
- FSR Balanced: +30–40% FPS
- FSR Performance: +40–60% FPS

**FSR Frame Generation:**
- 지원 게임에서 동작
- 프레임레이트 2배 가능
- 약간의 지연 추가

**Optiscaler와 FSR 4:**
- 커뮤니티 보고: Balance 모드가 FSR 3.1.5 Quality보다 나음
- 지원 게임에서 테스트 가치

## 알려진 게임 문제

### Magic: The Gathering Arena

**문제:** Fedora에서만 크래시/멈춤
**우회:** Manjaro 또는 Bazzite에서 더 잘 동작
**가능한 수정:** 다른 Proton 버전 시도

### Final Fantasy VII Rebirth

**문제:** "DX12 is not supported on your system"
**원인:** 게임이 특정 GPU 호환성 확인
**상태:** BC-250용 수정 아직 없음
**우회:** 현재 없음

### Black Myth Wukong

**문제:** Cleaned files 버전 — "CreateProcess() returned 2" 오류
**원인:** 안티탬퍼 감지
**우회:** 수정되지 않은 게임 파일 사용

## Proton 호환성

**권장 Proton 버전:**
- **Proton Experimental:** 최신 기능, 일부 불안정
- **Proton GE:** 커뮤니티 유지보수, 더 나은 호환성
- **Proton 8.0/9.0:** 안정 버전

**게임별 Proton 선택:**
- 일부 게임은 특정 Proton 버전에서 더 잘 동작
- 게임이 안 되면 다른 버전 테스트

**Proton GE 설치:**
```bash
# ProtonUp-Qt 설치
sudo dnf install protonup-qt  # Fedora
sudo pacman -S protonup-qt    # Arch

# 실행 후 Proton-GE 설치
protonup-qt
```

## 성능 최적화

### Steam 실행 옵션

**MangoHud (FPS 오버레이):**
```
mangohud %command%
```

**RADV 강제 및 glitch 수정:**
```
RADV_DEBUG=nohiz %command%
```

**GameMode (CPU 최적화):**
```
gamemoderun %command%
```

**결합:**
```
RADV_DEBUG=nohiz mangohud gamemoderun %command%
```

### 게임 내 설정

**그래픽 우선순위:**
1. **해상도:** 1080p 네이티브 또는 FSR
2. **텍스처 품질:** High(VRAM 충분)
3. **그림자:** Medium-High
4. **효과:** Medium
5. **후처리:** Medium
6. **레이 트레이싱:** 선택적(조명만, 또는 off)

**V-Sync:**
- 최저 지연을 위해 비활성화
- 화면 끊김이 거슬리면 활성화
- 모니터가 지원하면 FreeSync/G-Sync 사용

### 시스템 튜닝

**CPU Governor:**
```bash
# 게이밍용 performance 모드
sudo cpupower frequency-set -g performance
```

**컴포지팅 비활성화 (X11):**
- 지연 감소
- 전체화면 게임에서 대부분 자동

## 게임별 VRAM 요구사항

| VRAM 사용 | 게임 | 권장 분할 |
|-----------|------|-----------|
| < 2GB | 이스포츠, 인디 | 512MB |
| 2–4GB | 대부분 게임 | 4GB |
| 4–6GB | AAA | 4GB + mem params |
| 6GB+ | 최고 설정, RT | 4GB + mem params |

**더 많은 VRAM용 메모리 파라미터:**
```bash
# 커널 파라미터에 추가(Kernel 가이드 참고)
amdgpu.gttsize=14750 ttm.pages_limit=3959290 ttm.page_pool_size=3959290
```

## 벤치마크 점수

### Unigine Superposition (1080p Extreme)

| 구성 | 점수 | GPU 온도 |
|------|------|----------|
| 스톡(2000 MHz, 1000mV) | 3888 | 76°C |
| 패치(2230 MHz, 1035mV) | 4118 | 86°C |

### Furmark (스트레스 테스트)

**경고:** 비현실적 부하, 게이밍을 대표하지 않음

| 구성 | 전력 draw |
|------|-----------|
| 스톡(2000 MHz, 1000mV) | 250W |
| OC(2230 MHz, 1085mV) | 320W |

!!!danger "Furmark 전력 draw"
    Furmark는 어떤 게임보다 훨씬 많은 전력을 소모합니다. 현실적 테스트에는 게임 벤치마크를 사용하세요.

## 게임별 튜닝

### 스터터링 개선

**셰이더 캐싱 확인:**
- Steam이 셰이더 사전 컴파일
- 플레이 전 셰이더 컴파일 대기
- 초기 스터터링 유발 가능

**셰이더 캐시 크기 증가:**
```bash
# /etc/environment에 추가
__GL_SHADER_DISK_CACHE_SIZE=10737418240  # 10GB
```

### 오디오 클릭 수정

**일부 게임에 오디오 문제:**
- 다른 Proton 버전 시도
- Proton-GE 사용
- 게임별 ProtonDB 보고 확인

## 리소스

### ProtonDB

게임 호환성 확인: [protondb.com](https://www.protondb.com)

- Linux 호환성 커뮤니티 보고
- BC-250 전용 성능은 다를 수 있음
- 비슷한 AMD GPU 보고 참고

### Are We Anti-Cheat Yet

안티치트 호환성 확인: [areweanticheatyet.com](https://areweanticheatyet.com)

- 커널 수준 안티치트 게임은 Linux에서 동작 안 할 수 있음
- 상황은 시간이 지나며 개선

## 성능 기대치

### 데스크톱 GPU 대비

**대략적 동급:**
- 래스터화: RX 6600과 RX 6600 XT 사이
- 레이 트레이싱: RX 6600과 유사
- 메모리: 총 16GB(분할), vs 8GB 전용

## 최상의 경험을 위한 팁

1. **FSR 사용:** 지원 게임에서 무료 성능 향상
2. **Governor 설치:** 동적 주파수 스케일링에 필수
3. **Mesa 업데이트:** 최상 호환성을 위해 항상 Mesa 25.1.3+ 사용
4. **Proton-GE 시도:** 스톡 Proton보다 호환성 우수
5. **온도 모니터링:** 안정성을 위해 GPU < 85°C 유지
6. **적절한 VRAM:** AAA 게임은 4GB 분할 사용
7. **Mitigations 비활성화:** `mitigations=off`로 +10–15% FPS
8. **커널 최적화:** 6.18.18 LTS(권장), 6.19.x stable, 또는 6.17.11+ 사용, 6.15.0–6.15.6 및 6.17.8–6.17.10 회피

## 참고

- [시스템 설정](../system/governor.md)
- [BIOS VRAM 설정](../bios/vram.md)
- [Linux 배포판 권장](../linux/distributions.md)
- [성능 문제 해결](../troubleshooting/display.md)
