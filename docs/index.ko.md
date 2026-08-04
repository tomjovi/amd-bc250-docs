# AMD BC250 문서

**AMD BC250** 보드 문서 — 축소된 PlayStation 5 APU를 탑재한 채굴용 보드입니다.

## BC250이란?

AMD BC250은 AMD의 "Cyan Skillfish" APU를 기반으로 한 컴팩트 마더보드로, 원래 암호화폐 채굴용으로 설계되었습니다. 커뮤니티는 이 하드웨어를 Linux 게이밍 및 데스크톱 시스템으로, 그리고 최근에는 저비용 홈 AI 서버(Ollama + Vulkan 추론, 최대 35B MoE 모델)로 활용해 왔습니다. 해당 용례는 [akandr/bc250](https://github.com/akandr/bc250)을 참고하세요.

### 주요 사양

- **CPU:** 6x AMD Zen 2 코어 @ ~3.5GHz
- **GPU:** 24 RDNA2 Compute Units (1536 shaders)
- **메모리:** 16GB GDDR6 공유 메모리
- **TDP:** 220W (유휴 50W - 최대 부하 235W)
- **OS 지원:** Linux 전용 (Windows GPU 드라이버 없음)

!!! warning "중요"
    BC250은 GPU 기능을 위해 **Linux**가 필요합니다. Windows 드라이버는 GPU를 지원하지 않아 Windows에서는 CPU만 사용할 수 있습니다.

## 빠른 링크

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } __시작하기__

    ---

    BC250이 처음이신가요? 보드 소개, 사전 준비 사항, 빠른 설정 가이드부터 시작하세요.

    [:octicons-arrow-right-24: 시작하기](getting-started/introduction.md)

-   :fontawesome-solid-microchip:{ .lg .middle } __하드웨어__

    ---

    상세 하드웨어 사양, 전원 요구 사항, 쿨링 솔루션, 핀아웃.

    [:octicons-arrow-right-24: 하드웨어 가이드](hardware/specifications.md)

-   :material-linux:{ .lg .middle } __Linux 설정__

    ---

    Fedora, Bazzite, Arch, Alpine 등 배포판 가이드, kernel 설정, Mesa 설치.

    [:octicons-arrow-right-24: Linux 설정](linux/distributions.md)

-   :material-flash:{ .lg .middle } __BIOS & 펌웨어__

    ---

    BIOS 플래싱 절차, VRAM 구성, 오버클럭, 복구.

    [:octicons-arrow-right-24: BIOS 가이드](bios/flashing.md)

-   :material-gamepad-variant:{ .lg .middle } __게이밍 & 성능__

    ---

    게임 호환성 데이터베이스, 성능 팁, 벤치마크, FSR 설정.

    [:octicons-arrow-right-24: 게이밍 가이드](gaming/compatibility.md)

-   :material-wrench:{ .lg .middle } __문제 해결__

    ---

    디스플레이, 부팅, 성능, 안정성 문제의 일반적인 이슈와 해결 방법.

    [:octicons-arrow-right-24: 문제 해결](troubleshooting/display.md)

</div>

## 필수 요구 사항

시작하기 전에 다음 필수 요구 사항을 확인하세요:

!!! danger "Kernel 버전"
    **Linux kernel 6.15.0-6.15.6 및 6.17.8-6.17.10은 사용하지 마세요** — GPU 드라이버 오류가 알려져 있습니다. 최상의 성능을 위해 **6.18.18 LTS**(권장), **6.19.x stable**, 또는 **6.17.11+**를 사용하세요.

!!! warning "Mesa 버전"
    적절한 RADV 드라이버 지원을 위해 **Mesa 25.1.3+ 최소**, 25.1.5+ 권장.

!!! info "BIOS 구성"
    대부분의 용례에서 **P3.00 BIOS**와 **512MB dynamic VRAM 할당**이 권장 구성입니다.

!!! tip "설치 부팅 파라미터"
    OS 설치 중 kernel 부팅 파라미터로 `nomodeset`을 사용하세요. 드라이버 설치 후 제거합니다.

## 권장 Linux 배포판

광범위한 커뮤니티 테스트 기반:

1. **Fedora 43** - 가장 많이 테스트됨, 초보자 친화적, Mesa 25.x 포함 (Fedora 42는 EOL)
2. **Bazzite** - 게이밍 특화, 즉시 사용 가능
3. **CachyOS** - 고급 사용자를 위한 최고 성능
4. **Arch Linux** - 최대 제어 및 유연성
5. **Debian/PikaOS** - 안정적이고 전력 소비가 낮음

## 커뮤니티

이 문서는 BC250 커뮤니티의 집단 지식을 바탕으로 구축되었으며, 다음을 포함합니다:

- **활발한 Discord 커뮤니티** — 실제 테스트 및 문제 해결 공유
- **배포판별 설정 가이드**

### 참여하기

이것은 커뮤니티 프로젝트이며, 누군가 수정, 벤치마크, 빌드 사진, 또는 섹션을 더 명확하게 만드는 질문을 가져올 때마다 더 나아집니다. 도움이 되는 간단한 방법:

<div class="grid cards" markdown>

-   :material-star:{ .lg .middle } __저장소에 Star__

    ---

    Discord를 뒤지며 몇 시간을 절약했다면, Star는 다른 사람들이 찾는 데도 도움이 됩니다.

    [:octicons-arrow-right-24: GitHub](https://github.com/elektricM/amd-bc250-docs)

-   :material-forum:{ .lg .middle } __Discussions 참여__

    ---

    작동하는 쿨링 설정, 벤치마크, 이상한 이슈, 또는 이슈에 딱 맞지 않는 질문이 있으신가요? Discussions에 올려주세요. Discord 스크롤백보다 나중에 찾기 훨씬 쉽습니다.

    [:octicons-arrow-right-24: Discussions](https://github.com/elektricM/amd-bc250-docs/discussions)

-   :material-source-pull:{ .lg .middle } __PR 열기__

    ---

    오타, 잘못된 명령, 누락된 배포판 가이드, 또는 문서화해야 할 하드웨어 특이점을 발견했나요? 작은 PR도 환영합니다.

    [:octicons-arrow-right-24: 기여하기](https://github.com/elektricM/amd-bc250-docs/pulls)

-   :material-bug:{ .lg .middle } __이슈 보고__

    ---

    문서에 잘못된, 오래된, 또는 오해를 유발하는 내용이 있나요? 이슈를 등록하면 수정됩니다.

    [:octicons-arrow-right-24: Issues](https://github.com/elektricM/amd-bc250-docs/issues)

</div>

## 빠른 시작 체크리스트

바로 시작하고 싶은 분들을 위한 최소 체크리스트:

- [ ] 적절한 쿨링 확인 (고정압 팬 권장)
- [ ] 8-pin PCIe 커넥터가 있는 300W+ 12V 전원 공급 장치 확보
- [ ] Linux 배포판 ISO 다운로드 (초보자에게 Fedora 43 또는 Bazzite 권장)
- [ ] 512MB dynamic VRAM 할당으로 BIOS를 P3.00으로 플래시
- [ ] `nomodeset` 부팅 파라미터로 Linux 설치
- [ ] Mesa 25.1.5+ 및 RADV 드라이버 설치
- [ ] 최적 성능을 위한 GPU governor 설치
- [ ] 부팅 파라미터에서 `nomodeset` 제거

상세한 단계별 지침은 [빠른 시작 가이드](getting-started/quick-start.md)를 참고하세요.
