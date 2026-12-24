
# OAM DMA 전송 {#oam-dma-transfer}

## FF46 — `DMA`: OAM DMA 원본 주소 및 시작 {#ff46--dma-oam-dma-source-address--start}

이 레지스터에 쓰면 ROM이나 RAM에서 OAM(Object Attribute Memory)으로의
DMA 전송이 시작됩니다. 쓰는 값은 전송 원본 주소를 $100으로 나눈 값입니다.
즉 원본과 대상은 다음과 같습니다.

```
원본: $XX00-$XX9F   ;XX = $00부터 $DF까지
대상: $FE00-$FE9F
```

전송에는 160 M-사이클이 걸립니다. 일반 속도에서는 640도트(1.4라인),
CGB 2배속 모드에서는 320도트(0.7라인)입니다.
이는 CPU로 복사하는 것보다 훨씬 빠릅니다.

## OAM DMA 버스 충돌 {#oam-dma-bus-conflicts}

DMG에서는 OAM DMA가 진행되는 동안 CPU가 HRAM($FF80-$FFFE의 메모리)에만 접근할 수 있습니다.
따라서 프로그래머는 짧은 프로시저(아래 참조)를 HRAM에 복사해 두고,
그 프로시저를 사용해 **HRAM 안에서** 전송을 시작하고
전송이 끝날 때까지 기다려야 합니다.

CGB에서는 카트리지와 WRAM이 서로 다른 버스에 있습니다.
즉 WRAM으로부터 OAM DMA를 하는 동안 CPU가 ROM이나 카트리지 SRAM에 접근할 수 있고, ROM이나 SRAM으로부터 OAM DMA를 하는 동안에는 WRAM에 접근할 수 있습니다.
하지만 `call`은 스택에 복귀 주소를 쓰고, 스택과 변수는 보통 WRAM에 있으므로,
CGB에서도 HRAM에서 바쁜 대기(busy-wait)로 DMA가 끝나기를 기다리는 것이 좋습니다.

:::warning 인터럽트

인터럽트는 스택에 복귀 주소를 쓰고 ROM에서 인터럽트 핸들러의 명령어를 가져옵니다.
그러므로 OAM DMA 중에는 인터럽트를 막는 것이 매우 중요합니다. 특히 타이머, 시리얼, 조이패드 인터럽트는 LCD와 동기화되어 있지 않으므로, 이를 사용하는 프로그램에서는 더욱 그렇습니다.
VBlank 인터럽트 핸들러 안에서 DMA를 실행하거나 `di` 명령어를 사용하면 됩니다.

:::

OAM DMA가 진행되는 동안에는 PPU도 OAM을 제대로 읽을 수 없습니다.
그래서 대부분의 프로그램은 VBlank 핸들러 안이나 그 직후인 [모드 1](<Rendering.md#ppu-modes>) 동안 DMA를 실행합니다.
하지만 화면을 그리는 도중(모드 2와 3)에 실행하는 것도 가능하며,
이렇게 하면 오브젝트가 빠진 라인이 두어 개 생기는 대신
화면에 40개보다 많은 오브젝트를 표시할 수 있습니다(예를 들어
화면 위쪽 절반에 40개, 아래쪽 절반에 또 다른 40개).
모드 3 중에 전송을 시작하면 그래픽 글리치가 생길 수 있습니다.

자세한 내용은 다음과 같습니다.

* OAM 스캔(모드 2) 중에 OAM DMA가 진행 중이면, 대부분의 PPU 리비전은 각 오브젝트를
  화면 밖에 있는 것으로 읽으므로 그 라인에서 오브젝트가 숨겨집니다.
* 렌더링(모드 3) 중에 OAM DMA가 진행 중이면, PPU는 오브젝트를 가져오는 시점에
  DMA 유닛이 OAM에 쓰고 있는 16비트 워드를 그대로 읽습니다.
  그 결과 이미 범위 안에 있다고 판정된 오브젝트의 타일 번호와 속성이 잘못됩니다.

<!-- TODO: find Hacktix test ROM -->
<!-- TODO: keep working on "Red from OAM", a reproducer that races the beam to overwrite tile number and attributes of objects previously seen in Mode 2 -->

## 모범 사례 {#best-practices}

다음 10바이트 루틴은 전송을 시작하고 끝날 때까지 기다립니다.
많은 게임이 이런 루틴을 HRAM에 복사해 두고 모드 1 중에 호출합니다.

```rgbasm
run_dma:
    ld a, HIGH(시작 주소)
    ldh [$FF46], a  ; DMA 전송 시작 (명령어 직후에 시작됨)
    ld a, 40        ; 총 4×40 = 160 M-사이클 동안 지연
.wait
    dec a           ; 1 M-사이클
    jr nz, .wait    ; 3 M-사이클
    ret
```

HRAM이 부족하다면, 다음의 더 작은 프로시저로 HRAM을 5바이트 절약할 수 있습니다.
대신 HRAM에 있는 뒷부분으로 점프하는 데 몇 M-사이클이 듭니다.

```rgbasm
run_dma:          ; 이 부분은 ROM에 있어야 한다.
    ld a, HIGH(시작 주소)
    ld bc, $2846  ; B: 대기 시간; C: LOW($FF46)
    jp run_dma_tail


run_dma_tail:     ; 이 부분은 HRAM에 있어야 한다.
    ldh [c], a
.wait
    dec b
    jr nz, .wait
    ret z         ; 조건부 `ret`은 1 M-사이클 더 느리므로,
                  ; DMA의 마지막 M-사이클에 스택을 읽는 것을 피할 수 있다.
```

프레임 도중에 전송을 시작한다면, 먼저 모드 0을 기다리세요.
그러면 전송이 다음 두 라인의 모드 2와 깔끔하게 겹쳐서
그 라인들에서 오브젝트가 보이지 않게 됩니다.
