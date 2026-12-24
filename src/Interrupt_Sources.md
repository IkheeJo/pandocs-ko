# 인터럽트 소스 {#interrupt-sources}

## INT $40 — VBlank 인터럽트 {#int-40--vblank-interrupt}

이 인터럽트는 게임보이가 VBlank([모드 1](<Rendering.md#ppu-modes>))에 들어갈 때마다 [요청됩니다][is requested].

VBlank 인터럽트는 휴대용 게임보이(DMG 또는 CGB)나 게임보이 플레이어에서는
초당 약 59.7회, 슈퍼 게임보이(SGB)에서는 초당 약 61.1회 발생합니다.
이 인터럽트는 VBlank 기간이 시작될 때(LY=144) 발생합니다.
이 기간에는 비디오 하드웨어가 VRAM을 사용하지 않으므로
자유롭게 접근할 수 있습니다. 이 기간은 약 1.1밀리초 동안
지속됩니다.

## INT $48 — STAT 인터럽트 {#int-48--stat-interrupt}

[STAT 레지스터(\$FF41)](<STAT.md#ff41--stat-lcd-status>)에서 설명한 대로,
이 인터럽트를 발생시킬 수 있는 소스는 여러 가지입니다.

여러 STAT 인터럽트 소스(모드 0-2와 LYC=LY)는 각각의 활성화 비트가 켜져 있으면
그 상태(비활성=low, 활성=high)가 논리 OR로 합쳐져
공유 “STAT 인터럽트 라인”으로 들어갑니다.

STAT 인터럽트는 STAT 인터럽트 라인의 상승 에지(low에서 high로의 전환)에서
[발생합니다][is requested].

:::warning STAT 블로킹

어떤 STAT 인터럽트 소스가 인터럽트 라인을 high로 만들 때, 다른 소스가 이미
라인을 high로 만들어 둔 상태라면(또는 그 직후라면) low에서 high로의 전환이 없으므로
인터럽트가 발생하지 않습니다.
이 현상을 “STAT 블로킹”이라고 합니다([테스트 ROM 예시](https://github.com/Gekkio/mooneye-gb/blob/2d52008228557f9e713545e702d5b7aa233d09bb/tests/acceptance/ppu/stat_irq_blocking.s#L21-L22)).

[STAT 레지스터](<STAT.md#ff41--stat-lcd-status>) 설명에서 언급했듯이,
PPU는 정해진 순서로 여러 모드를 순환합니다. 그래서 예를 들어
모드 0과 모드 1처럼 연속된 두 모드의 인터럽트를 모두 활성화하면,
그 사이에 STAT 인터럽트 라인이 low로 내려갈 틈이 없으므로
모드 1에서는 인터럽트가 발생하지 않습니다.

:::

### STAT 인터럽트 사용하기 {#using-the-stat-interrupt}

아주 널리 쓰이는 용도는 비디오 하드웨어가 특정 LCD 라인을
곧 그릴 참이라는 것을 알리는 것입니다. 이는 SCX/SCY 레지스터($FF43/$FF42)를
동적으로 제어해 [특수한 화면 효과를 내는](https://github.com/gb-archive/DeadCScroll)
데 유용합니다.

응용 예: LYC를 WY로 설정하고, LY=LYC 인터럽트를 활성화한 뒤,
핸들러에서 오브젝트를 비활성화합니다. 윈도우를 (화면 아래쪽의) 텍스트 상자로 사용하면서
오브젝트(스프라이트)가 텍스트 상자에 가려지게 하고 싶을 때
쓸 수 있습니다.

[라인 153 도중에 LY가 일찍 리셋](<STAT.md#ff44--ly-lcd-y-coordinate-read-only>)되므로,
LYC = 0인 LY=LYC 인터럽트는 라인 0이 시작될 때가 아니라, 아직 VBlank인
라인 153이 시작된 직후에 요청된다는 점에 주의하세요.

## INT $50 — 타이머 인터럽트 {#int-50--timer-interrupt}

타이머 인터럽트는 타이머가 오버플로될 때마다(즉 [TIMA](<Timer_and_Divider_Registers.md#ff05--tima-timer-counter>)가 $FF를 초과할 때마다) [요청됩니다][is requested].

## INT $58 — 시리얼 인터럽트 {#int-58--serial-interrupt}

시리얼 인터럽트는 시리얼 데이터 전송이 완료되면 [요청됩니다][is requested].
다시 말해 ([SC](<Serial_Data_Transfer_(Link_Cable).md#ff02--sc-serial-transfer-control>) 비트 7을 설정해) 전송을 시작한 뒤 시리얼 클럭 8사이클이 지나면, 들어온 데이터가 [SB](<Serial_Data_Transfer_(Link_Cable).md#ff01--sb-serial-transfer-data>)에 있게 되고 인터럽트가 요청됩니다.

## INT $60 — 조이패드 인터럽트 {#int-60--joypad-interrupt}

조이패드 인터럽트는 눌린 버튼의 수가 0이 아니게 될 때 [요청됩니다][is requested].
현재 [`JOYP`]의 하위 니블로 연결된 버튼만 고려합니다. 특히 마지막으로 \$30을 썼다면 이 인터럽트는 요청될 수 없습니다.
또한 버튼을 누르고 있는 상태에서 해당 `JOYP` 선택 비트를 `0`으로 바꿔도 인터럽트가 발생한다는 뜻이기도 합니다.

### 조이패드 인터럽트 사용하기 {#using-the-joypad-interrupt}

누르고 있는 버튼 때문에 의도하지 않은 인터럽트가 발생하지 않도록, 인터럽트를 활성화하기 전에 `JOYP` 비트 4-5를 설정하세요.

버튼과 방향키를 함께 선택하면(`JOYP`에 \$00 쓰기) “아무 키나” 받는 용도로 쓸 수 있지만, 방향키 하나와 버튼 하나가 같은 비트를 공유한다는 점을 염두에 두세요.
이 인터럽트는 버튼과 방향키 중 하나만 선택했을 때만 안정적으로 동작합니다.

스위치 바운스나 더러워진 접점 등으로 버튼 상태 전환에 잡음이 끼면, 사용자가 버튼을 한 번 누르는 동안 인터럽트 요청이 여러 번 발생할 수 있습니다.

GBA SP는 다른 종류의 버튼을 사용하기 때문에 스위치 바운스의 영향을 받지 않는 것으로 보입니다.

[is requested]: <Interrupts.md#ff0f--if-interrupt-flag>
[reading the joypad state]: <Joypad_Input.md#joypad-input>
