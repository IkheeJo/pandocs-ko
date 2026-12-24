# 비디오 메모리에 접근하기 {#accessing-video-memory}

PPU는 [화면을 그리는](<Rendering.md#rendering-overview>) 동안 비디오 메모리(VRAM)와 오브젝트 속성 메모리(OAM)를 직접 읽는 경우가 많습니다.
이런 기간에는 게임보이 CPU가 VRAM과 OAM에 접근할 수 없습니다.

즉 VRAM이나 OAM에 쓰려는 시도는 모두 무시되고(데이터는 바뀌지 않음),
VRAM이나 OAM을 읽으려는 시도는 정의되지 않은 데이터(보통 $FF)를 반환합니다.

그러므로 프로그램은 VRAM/OAM을 실제로 읽거나 쓰기 전에 접근할 수 있는지 확인해야 합니다.
보통은 [STAT 레지스터](<STAT.md#ff41--stat-lcd-status>)의 모드 비트를 읽어서 확인합니다.
이때(아래 예에서 설명하는 것처럼) **대기 루프와 그다음 메모리 접근 사이에 인터럽트가 발생하지 않도록** 주의해야 합니다.
대기 루프가 끝난 직후 몇 사이클(모드 2의 길이보다 짧음) 동안만 메모리 접근이 보장되기 때문입니다.

:::important 메모리 접근 타이밍

모든 `ld`[^stack_timing] 명령어는 마지막 사이클에 메모리에 접근한다는 점을 염두에 두세요.

:::

가장 간단한 해결책은 [LCD를 끄는][turn the LCD off] 것입니다. 그러면 PPU도 꺼져서 CPU가 비디오 메모리에 접근하려고 더 이상 경쟁하지 않아도 됩니다.
하지만 여기에는 몇 가지 단점이 있습니다.

- LCD가 꺼져 있는 동안, *그리고 다시 켠 후 첫 프레임 내내* 화면이 (흰색보다 더 흰 색으로) 비워집니다.
  특히 화면을 흰색으로 페이드해 두었다면 흰색 섬광이 보이게 됩니다.
- LCD가 꺼져 있는 동안에는 LCD에 묶인 인터럽트([VBlank](<Interrupt_Sources.md#int-40--vblank-interrupt>)와 [STAT](<Interrupt_Sources.md#int-48--stat-interrupt>))가 발생하지 않습니다. 특히 음악 재생을 VBlank 인터럽트에 연결해 두었다면(여러 이유로 바람직한 방식입니다), 이를 어떻게든 직접 보정하지 않는 한 음악이 끊깁니다.

## VRAM 또는 GBC 팔레트에 접근하기 {#accessing-vram-or-gbc-palettes}

:::tip

GBC 모드에서는 [VRAM DMA] 사용을 고려해 보세요!

:::

이들은 모드 3(렌더링) 동안에만 잠깁니다.
[흑백 팔레트][monochrome palettes]는 영향을 받지 않으며 렌더링 도중에도 *변경할 수 있습니다*. [*Prehistorik Man*은 이를 이용해](https://eldred.fr/blog/prehistorik/#intro-text) 타이틀 화면 전에 나오는 스크롤 텍스트를 그립니다.

많은 게임이 VBlank 중에만 접근하도록 스스로 제한하지만, 이는 매우 낭비적입니다.

최선의 경우 | 최악의 경우
----------|------------
<svg viewBox="0 0 456 154"><rect x=0 y=0 width=80 height=144 fill="#ffd966"/><rect x=80 y=0 width=172 height=144 fill="#ff8000"/><rect x=252 y=0 width=204 height=144 fill="#97d077"/><rect x=0 y=144 width=456 height=10 fill="#00ffff"/></svg> HBlank(초록)는 총 29376도트 = 일반 속도 **7344** M-사이클 | <svg viewBox="0 0 456 154"><rect x=0 y=0 width=80 height=144 fill="#ffd966"/><rect x=80 y=0 width=289 height=144 fill="#ff8000"/><rect x=369 y=0 width=87 height=144 fill="#97d077"/><rect x=0 y=144 width=456 height=10 fill="#00ffff"/></svg> HBlank(초록)는 총 12528도트 = 일반 속도 **3132** M-사이클

이에 비해 VBlank(청록)는 항상 4560도트 = 일반 속도 **1140** M-사이클입니다.
최악의 경우가 되려면 *모든* 스캔라인에 [OBJ][OBJs] 10개 + 윈도우가 있어야 하므로 매우 비현실적이라는 점에도 주목하세요. 실제로 HBlank가 프레임당 20000도트 = 일반 속도 **5000** M-사이클 아래로 떨어지는 일은 드뭅니다.
또한 OAM 스캔(노랑)이 HBlank에 더해 프레임당 11520도트 = 일반 속도 **2880** M-사이클을 추가로 제공한다는 점도 기억하세요!

VBlank와 HBlank 다음에는 모두 OAM 스캔이 오므로, *현재* 둘 중 어느 한 블랭킹 기간에 있는지 확인하면 됩니다. 최악의 경우는 하필 그 기간의 맨 마지막 사이클에 확인해서 바로 20사이클의 OAM 스캔으로 들어가는 것입니다.

HBlank는 모드 `%00`, VBlank는 모드 `%01`이므로, `STAT` 모드의 상위 비트를 확인하면 둘을 동시에 검사할 수 있습니다.

```rgbasm
.waitBlank
    ldh a, [rSTAT] ; $FF41
    and STAT_BUSY ; %0000_0010
    jr nz, .waitBlank ; 두 블랭킹 모드 중 어느 것도 아니면 다시 시도.
```

...최악의 경우 `STAT`를 두 기간 중 하나의 마지막 사이클에 읽게 되므로, OAM 스캔의 처음 4 M-사이클이 `and`와 (분기하지 않은) `jr`에 소비되고, VRAM / CRAM에 안전하게 접근할 수 있는 **16** M-사이클(2배속 모드에서는 **36**)이 남습니다.

:::tip 다른 방법

더 드물기는 하지만, `hl`을 이용한 루프를 대신 사용할 수도 있습니다.

```rgbasm
    ld hl, rSTAT
.waitBlank
    bit B_STAT_BUSY, [hl] ; bit 1, [hl]
    jr nz, .waitBlank
```

이 루프가 더 짧지만(안전한 M-사이클 **18**개, 2배속 모드에서는 **38**개), `hl`을 바로 다음에 쓰지 않는 경우는 흔치 않고, `pop hl`은 3사이클을 낭비해 `a`를 이용한 루프보다 못하게 됩니다.

:::

### 니트로카피 (Nitrocopy) {#nitrocopy}

“니트로카피”(고안자인 nitro2k01의 이름을 땀)는 “들어가기 전에 노크하기”라는 방식을 뒤집어 “성공을 확인할 때까지 시도하기”로 바꾼 것입니다.
요점은 다음과 같은 코드입니다.

```rgbasm
.retry
    ld [hl], a ; 쓰기를 시도하고...
    cp [hl] ; ...제대로 써졌는지 확인하고...
    jr nz, .retry ; ...확인되지 않으면 계속 시도.
```

이 방법은 더 간단하고 안정적이지만(인터럽트와 관계없이 동작함), 몇 가지 주의할 점도 있습니다.

- 시도가 실패할 때마다 디버깅 에뮬레이터에서 “VRAM 접근 시도가 차단됨”이라는 거짓 양성 경고가 한두 번 발생해, 그 경고의 유용성이 크게 떨어집니다.
- 잠겨 있는 OAM에 쓰면 [OAM 손상][OAM corruption]이 발생하므로, 취약한 기종에서 OAM에 쓸 때는 이 방법을 사용하면 안 됩니다.
- 이 방법은 쓰기 동작을 여러 번 해도 결과가 같기(멱등성) 때문에 통하는 것이므로, 주소 자동 증가가 활성화된 상태에서 [`BGPD`/`OBPD`]에 쓸 때는 사용할 수 없습니다.
- 잠긴 상태의 읽기는 \$FF를 반환하므로, 바이트 \$FF를 확실하게 쓰는 데에는 사용할 수 없습니다.
- 이 방법은 한 번의 쓰기에만 동작하지만, “잠금” 확인 루프는 보통 쓰기를 세 번 정도 담을 수 있습니다.

## OAM에 접근하기 (\$FExx) {#accessing-oam-fexx}

:::tip

[OAM DMA] 사용을 고려해 보세요!
(HRAM으로 점프했다가 돌아오는 오버헤드를 포함하더라도) CPU보다 빠르게 OAM 전체를 복사합니다.

다만 스캔라인 도중에 OAM DMA를 시작하면 PPU가 \$FF를 읽게 되어 화면에 문제가 생길 수 있다는 점을 염두에 두세요.

:::

다른 메모리와 달리 OAM은 OAM 스캔 중에도 *잠기므로* 다른 전략이 필요합니다.
권장되는 방법은 블랭킹 기간의 *시작*에 동기화하는 것입니다(다만 VBlank에서 할 일은 일반적으로 VBlank [인터럽트 핸들러][interrupt handler]에 맡기는 것이 좋습니다).

```rgbasm
    ld hl, rSTAT ; $FF41
.waitNotBlank
    bit B_STAT_BUSY, [hl]
    jr z, .waitNotBlank
.waitBlank
    bit B_STAT_BUSY, [hl]
    jr nz, .waitBlank
    ; 이 시점은 HBlank가 시작된 지 최대 6사이클 지난 때이다.
```

:::note 영향을 받는 주소 범위

\$FExx 메모리 범위 전체가 이렇게 잠기므로, PPU가 접근하지 않는데도 OAM 바로 다음에 있는 [사용할 수 없는 메모리 범위][unusable memory range]도 영향을 받습니다.

:::

## LCD에 동기화하기 {#syncing-to-the-lcd}

STAT 인터럽트가 필요하지 않다면, 모드 0의 시작에 동기화하는 또 다른 방법은
모드 0(STAT 비트 3)을 제외한 개별 STAT 인터럽트를 모두 비활성화하고,
STAT 인터럽트(IE 비트 1)를 활성화하고, (`di`를 실행해) IME를 비활성화한 다음,
`halt` 명령어를 사용하는 것입니다. 이렇게 하면
한 라인의 모드 0 전체와 다음 라인의 모드 2를 사용할 수 있으며,
합하면 165~288도트입니다. 참고로 일반 속도(머신 사이클당 4도트)에서
2바이트당 9사이클이 걸리는 스택 복사는
144도트 동안 8바이트(타일 절반)를 푸시할 수 있으므로,
모드 0+2의 최악의 타이밍에도 들어맞습니다.

[^stack_timing]: `push`와 `pop`의 메모리 접근 타이밍은 더 복잡합니다. M-사이클 안의 다른 도트에서도 메모리에 접근하기 때문이기도 합니다.

[monochrome palettes]: <Palettes.md#lcd-monochrome-palettes>
[OBJs]: <OAM.md#object-attribute-memory-oam>
[turn the LCD off]: <LCDC.md#lcdc7--lcd-enable>
[VRAM DMA]: <VDMA.md#dma-transfers-to-vram>
[OAM corruption]: <OAM_Corruption_Bug.md#oam-corruption-bug>
[OAM DMA]: <OAM_DMA_Transfer.md#oam-dma-transfer>
[interrupt handler]: <Interrupts.md#interrupt-handling>
[`BGPD`/`OBPD`]: <Palettes.md#lcd-color-palettes-cgb-only>
[unusable memory range]: <Memory_Map.md#fea0feff-range>
