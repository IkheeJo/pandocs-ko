# LCD 상태 레지스터 {#lcd-status-registers}

:::tip 용어

*도트*(dot)는 PPU가 픽셀 하나를 출력할 수 있는 가장 짧은 시간입니다. DMG나 CGB 일반 속도 모드에서는 1 T-사이클, CGB 2배속 모드에서는 2 T-사이클과 같습니다. 모드 3에서는 매 도트마다 PPU가 픽셀을 출력하거나, 페처가 [FIFO](<pixel_fifo.md#pixel-fifo>)를 멈춰 세웁니다.

:::

## FF44 — `LY`: LCD Y 좌표 \[읽기 전용\] {#ff44--ly-lcd-y-coordinate-read-only}

LY는 현재 수평 라인을 나타냅니다. 이 라인은 곧 그려질 예정이거나,
그려지는 중이거나, 방금 그려진 라인일 수 있습니다. LY는 0부터 153까지의 값을 가질 수 있으며,
144부터 153까지는 VBlank 기간을 나타냅니다(라인 153에 대해서는 아래 참조).

### 라인 153 {#line-153}

프레임의 마지막 스캔라인인 라인 153은 평소처럼 456도트 동안 지속되지만, `LY`는 시작한 지 겨우 몇 도트 만에 `$00`을 보고하기 시작합니다.

특히, 흔히 쓰이는 다음 대기 루프는 VBlank가 실제로 끝나기 최소 110사이클 전에 반환되는 것이 보장됩니다.

```rgbasm
.waitVBlank
    ldh a, [rLY]
    cp SCREEN_HEIGHT ; 144
    jr c, .waitVBlank ; [LY] < 144이면 계속 대기
; 인터럽트가 비활성화되어 있으면, VBlank는 최소한 다음
; 110 - (2 + 2) = 106사이클 동안 계속되는 것이 보장된다(`cp`와 `jr`의 오버헤드 때문).
```

## FF45 — `LYC`: LY 비교 {#ff45--lyc-ly-compare}

게임보이는 LYC 레지스터와 LY 레지스터의 값을 계속 비교합니다.
두 값이 같으면 STAT 레지스터의 “LYC=LY” 플래그가 설정되고,
(활성화되어 있다면) STAT 인터럽트가 요청됩니다.

비교에는 LY의 값이 사용되므로, LYC = 0과의 일치는
라인 0이 시작될 때가 아니라 그보다 일찍,
[라인 153 도중](<STAT.md#line-153>)에(아직 VBlank일 때) 일어납니다.

## FF41 — `STAT`: LCD 상태 {#ff41--stat-lcd-status}

{{#bits 8 >
	""  6:"LYC int 선택" 5:"모드 2 int 선택" 4:"모드 1 int 선택" 3:"모드 0 int 선택" 2:"LYC == LY" 1-0:"PPU 모드";
}}

- **LYC int 선택** (*읽기/쓰기*): 설정하면 [STAT 인터럽트](<Interrupt_Sources.md#int-48--stat-interrupt>)의 조건으로 `LYC` == `LY`를 선택합니다.
- **모드 2 int 선택** (*읽기/쓰기*): 설정하면 [STAT 인터럽트](<Interrupt_Sources.md#int-48--stat-interrupt>)의 조건으로 모드 2를 선택합니다.
- **모드 1 int 선택** (*읽기/쓰기*): 설정하면 [STAT 인터럽트](<Interrupt_Sources.md#int-48--stat-interrupt>)의 조건으로 모드 1을 선택합니다.
- **모드 0 int 선택** (*읽기/쓰기*): 설정하면 [STAT 인터럽트](<Interrupt_Sources.md#int-48--stat-interrupt>)의 조건으로 모드 0을 선택합니다.
- **LYC == LY** (*읽기 전용*): [LY](<STAT.md#ff44--ly-lcd-y-coordinate-read-only>)와 [LYC](<STAT.md#ff45--lyc-ly-compare>)의 값이 같으면 설정됩니다. 계속 갱신됩니다.
- **PPU 모드** (*읽기 전용*): [PPU의 현재 상태](<Rendering.md#ppu-modes>)를 나타냅니다. [PPU가 비활성화](<LCDC.md#lcdc7--lcd-enable>)되어 있으면 0을 보고합니다.
  
### 가짜 STAT 인터럽트 {#spurious-stat-interrupts}

흑백 게임보이에는 하드웨어 특이 동작이 있어서, OAM 스캔, HBlank, VBlank 중이거나
LY=LYC일 때 STAT에 쓰면(\$00을 쓰는 경우도 포함) LCD 인터럽트가 발생하는 경우가 있습니다.
마치 한 M-사이클 동안 \$FF가 쓰이고, 그다음 M-사이클에
원래 쓰려던 값이 쓰인 것처럼 동작합니다. DMG 모드의 GBC에는
이 특이 동작이 없기 때문에, 여기에 의존하는 두 게임
(Ocean의 *Road Rash*와 Vic Tokai의 *Xerd no Densetsu*)은
GBC에서 실행되지 않습니다.
