# GBC 확장 기능 {#gbc-enhancements}

GBC는 흑백 게임기보다 향상된 기능을 제공하도록 설계되었습니다. 대표 기능인 컬러는 [다른 곳에서 설명](<Palettes.md#lcd-color-palettes-cgb-only>)하지만, 그 밖의 확장 기능도 있습니다.
기존 레지스터 중 일부는 새 기능을 얻었고(예: [`SC`]의 속도 향상), 일부는 의미가 바뀌었으며(예: [`LCDC`의 비트 0][`LCDC`'s bit 0]), 이전에 쓰이지 않던 일부 주소에는 새 레지스터가 추가되었습니다. 이 장에서는 이 새 레지스터들을 설명합니다.

## 확장 기능 잠금 해제 / 호환 모드 {#unlocking-enhancements--compatibility-mode}

GBC를 염두에 두지 않고 만든 게임은 확장 기능이 켜져 있으면 오작동합니다. 그래서 GBC에는 하위 호환 모드가 있으며, 게임이 [호환된다고 표시](<The_Cartridge_Header.md#0143--cgb-flag>)하지 않는 한 이 모드가 활성화됩니다.
이 문서에서는 DMG 호환 모드를 **비 CGB 모드**(Non-CGB Mode), 확장 모드를 **CGB 모드**라고 부릅니다.

호환 모드의 GBC도 여러 면에서 흑백 게임기와 다르며, 이 때문에 [최소 두 개의 정식 라이선스 게임이 제대로 동작하지 않는다](<STAT.md#spurious-stat-interrupts>)고 알려져 있습니다.

또한 흑백 게임기는 아무런 검증도 하지 *않으므로*, GBC 확장 기능 없이는 동작하지 않도록 만든 게임도 그대로 부팅합니다.
그런 공식 게임은 모두 GBC에서 실행 중이 아님을 감지해(아래 참조) [메시지를 표시](https://www.vgmuseum.com/features/warn/)하며, 특별한 그림이 함께 나오기도 합니다. 일부 홈브루는 더 창의적으로 음악 플레이어 같은 추가 기능을 제공하기도 했습니다.

([채색 과정에 관한 여담][trivia about the colorisation process]도 참조하세요.)

## GBC 감지 {#detecting-gbc}

GBC를 감지하는 공식적인 방법은 [부트 ROM이 남긴][left by the boot ROM] CPU 누산기(`a`)의 값을 확인하는 것입니다. $11이면 GBC(또는 GBC 호환 모드의 GBA)입니다.

이 방법에는 두 가지 단점이 있습니다. 어떤 게임기에서 게임이 실행 중인지만 알려 줄 뿐 확장 기능을 실제로 사용할 수 있는지는 알려 주지 않으며, 부팅 시에만 확인할 수 있어서 결과를 메모리 어딘가에 저장해 두어야 합니다.
대신 확장 기능이 활성화되어 있는지를 감지할 수도 있습니다. 호환 모드에서는 대부분의 레지스터의 추가 비트에 쓸 수 없기 때문입니다.

### GBA 감지 {#detecting-gba}

GBA에도 자체적인 GBC 하위 호환 모드가 있습니다(여기에는 GBC의 DMG 호환 모드*까지* 포함되어 있으니 헷갈리지 마세요!). 공식적으로는 마찬가지로 `b`의 값을 확인해 구별할 수 있습니다. 비트 0이 GBC에서는 0이고 GBA에서는 1입니다.

GBA의 하위 호환 모드에는 몇 가지 고유한 특이점이 있으므로, 이를 보정하기 위해 감지하는 것이 유용할 수 있습니다. 가장 흔한 차이는 [LCD의 차이][LCD differences] 때문에 다른 색을 사용하는 것이지만, 일부 공식 게임에는 홍보용 보너스로 GBA 전용 특별 기능이 있었습니다(예: [*Shantae*의 Tinkerbat 형태](https://shantae.fandom.com/wiki/Forms#Tinkerbat)).

## 문서화된 레지스터 {#documented-registers}

### VRAM 뱅크 {#vram-banks}

CGB의 VRAM은 DMG의 두 배이지만, 뱅크로 나뉘어 있고
각 뱅크의 용도가 다릅니다.

#### FF4F — `VBK` (CGB 모드 전용): VRAM 뱅크 {#ff4f--vbk-cgb-mode-only-vram-bank}

이 레지스터에 써서 VRAM 뱅크를 바꿀 수 있습니다. 비트 0만
의미가 있으며, 나머지 비트는 모두 무시됩니다.

(비 CGB 모드에서 이 레지스터는 항상 \$FE로 읽힙니다.)

#### VRAM 뱅크 1 {#vram-bank-1}

VRAM 뱅크 1은 VRAM 뱅크 0처럼 나뉘어 있습니다. 8000-97FF에는
(뱅크 0에서와 마찬가지로) 타일이 저장되며, 뱅크 0의 타일과 같은 방식으로(그리고
동시에) 접근할 수 있습니다. 9800-9FFF에는 해당 타일맵의
속성이 들어 있습니다.

이 레지스터를 읽으면 비트 0에 현재 로드된 VRAM 뱅크의 번호가 반환되며,
나머지 비트는 모두 1로 설정됩니다.

### FF4D — `SPD` (CGB 모드 전용): 속도 전환 준비 {#ff4d--spd-cgb-mode-only-prepare-speed-switch}

*과거에는 `KEY1`로 알려져 있었습니다.*

{{#bits 8 >
	"SPD" 7:"현재 속도" 0:"전환 준비됨"
}}

- **현재 속도** (*읽기 전용*): `0` = 일반 속도 모드, `1` = 2배속 모드
- **전환 준비됨** (*읽기/쓰기*): `0` = 아니요, `1` = 준비됨

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

이 레지스터는 게임보이가 CGB 2배속 모드와 일반 속도 모드 사이를
전환하도록 준비하는 데 사용합니다. 실제 속도 전환은
비트 0을 설정한 뒤 `stop` 명령어를 실행하면 이루어집니다.
그러면 비트 0이 자동으로 0이 되고, 게임보이는
“다른 쪽” 속도로 동작합니다. 권장되는 속도 전환 절차를
의사 코드로 나타내면 다음과 같습니다.

```
IF SPD.7 != DESIRED_SPEED THEN
   IE = $00       ; [$FFFF] = $00
   JOYP = $30     ; [$FF00] = $30
   SPD = $01      ; [$FF4D] = $01
   STOP
ENDIF
```

CGB는 처음 켜졌을 때 일반 속도 모드로 동작합니다. 2배속 모드를
사용하면 전력 소비가 늘어나므로, 가능하면 항상 일반 속도를
사용하는 것이 좋습니다.

2배속 모드에서는 다음 항목이 평소보다 두 배 빠르게 동작합니다.

- CPU (2.10 MHz, 따라서 1 M-사이클 = 약 0.5 µs)
- 타이머와 디바이더 레지스터
- 시리얼 포트 (링크 케이블)
- OAM으로의 DMA 전송

다음 항목은 평소와 같은 속도로 동작합니다.

- LCD 비디오 컨트롤러
- VRAM으로의 HDMA 전송
- 모든 사운드 타이밍과 주파수

`stop` 명령어를 실행하면 CPU가 2050 M-사이클(= 8200 T-사이클) 동안 멈춥니다.
이 동안 CPU는 이상한 상태에 있습니다. `DIV`가 증가하지 않으므로 *일부* 오디오 이벤트가
처리되지 않습니다. 또한 VRAM/OAM/... 잠금이 “얼어붙어”, 시작된 시점의
[PPU 모드](<Rendering.md#ppu-modes>)에 따라 결과가 달라집니다.

- HBlank / VBlank (모드 0 / 모드 1): PPU가 비디오 메모리에 전혀 접근할 수 없어 검은 픽셀을 출력합니다.
- OAM 스캔 (모드 2): PPU가 VRAM에는 문제없이 접근하지만 OAM에는 접근할 수 없어, 배경은 렌더링되지만 오브젝트(스프라이트)는 렌더링되지 않습니다.
- 렌더링 (모드 3): PPU가 모든 것에 올바르게 접근할 수 있으므로 렌더링에 영향이 없습니다.

TODO: 정지 중에 인터럽트가 발생할 수 있는지(조이패드 인터럽트만?), 그렇다면 어떤 결과가 생기는지 확인할 것

### FF56 — `RP` (CGB 모드 전용): 적외선 통신 포트 {#ff56--rp-cgb-mode-only-infrared-communications-port}

이 레지스터로 CGB에 내장된 적외선 포트를 통해 데이터를 입력하고 출력할 수
있습니다. 데이터를 읽을 때는 비트 6과 7을 1로 설정해야 합니다(그리고 자기 자신의
게임보이가 내보내는 IR 신호를 받고 싶지 않다면 당연히 비트 0은 0이어야 합니다).
데이터를 보내거나 받은 후에는 배터리 소모를 다시 줄이기 위해 레지스터를
$00으로 리셋해야 합니다.

{{#bits 8 >
	"RP" 7-6:"읽기 활성화" 1:"수신" 0:"송신"
}}

- **읽기 활성화** (*읽기/쓰기*): `0` = 비활성화 (비트 1은 `1`로 읽힘), `3` = 활성화
- **수신** (*읽기 전용*): `0` = IR 신호 수신 중, `1` = 보통
- **송신** (*읽기/쓰기*): `0` = LED 꺼짐, `1` = LED 켜짐

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

수신기는 공기 중에 있는 평소의 IR 잡음 수준에 스스로 적응합니다.
따라서 LED ON 신호를 오랫동안 보내면, 수신기는 잠시 후
그것을 보통 상태(=OFF)로 취급하게 됩니다.
예를 들어 필립스 TV 리모컨은 880us 동안 계속 LED ON 신호를 보내는 대신,
LED ON/OFF 펄스 32개(각각 ON 10us, OFF 17.5us)를
연속으로 보냅니다. GBA는 전반적으로 CGB와 호환되지만
적외선 포트는 없습니다.

### FF4C — `SYS` (CGB 모드 전용): CPU 모드 선택 {#ff4c--sys-cgb-mode-only-cpu-mode-select}

*과거에는 `KEY0`로 알려져 있었습니다.*

이 GBC 전용 레지스터(공식적으로 문서화되지 않음)에는 CGB 부트 ROM만 씁니다.
부트 ROM의 실행이 끝나면 ([BANK 레지스터](<Power_Up_Sequence.md#monochrome-models-dmg0-dmg-mgb>)에 쓰는 순간) 잠기기 때문입니다.

한번 잠기면 리셋하지 않고는 시스템의 동작을 바꿀 수 없습니다(이 동작은 [이 테스트 ROM](https://github.com/alloncm/MagenTests?tab=readme-ov-file#key0-cpu-mode-register-lock-after-boot)으로 관찰할 수 있습니다).

이 때문에 하드웨어를 조작하지 않고는 대부분의 동작을 직접 테스트할 수 없습니다.
직접 테스트할 수는 없지만, CGB 부트 ROM의 디스어셈블리를 살펴보면 다음과 같이 추론할 수 있습니다.

{{#bits 8 >
	"SYS" 2:"DMG 호환 모드"
}}

- **DMG 호환 모드**: `0` = 비활성화 (완전한 CGB 모드, 일반 CGB 카트리지용), `1` = 활성화 (DMG 전용 카트리지용)

#### PGB 모드 {#pgb-mode}

:::tip 조사 필요

비트 3을 설정하는 것은 외부에서 LCD를 제어하기 위한 “PGB”라는 특수 모드와 관련이 있을 것으로 추측됩니다.

이 모드는 아직 제대로 조사되거나 문서화되지 않았습니다. [여기](https://github.com/gbdev/pandocs/issues/581)에서 도움을 주시면 환영합니다!

:::

### FF6C — `OPRI` (CGB 모드 전용): 오브젝트 우선순위 모드 {#ff6c--opri-cgb-mode-only-object-priority-mode}

이 레지스터는 어떤 오브젝트 우선순위 모드를 사용할지 나타내는 플래그입니다.
DMG는 X 좌표로 오브젝트의 우선순위를 정하지만, CGB는 OAM에서의 위치로
정합니다. 이 플래그는 CGB BIOS가 게임의 CGB 호환성을 확인한 후 설정합니다.

[`SYS`](<CGB_Registers.md#ff4c--sys-cgb-mode-only-cpu-mode-select>)에 [PGB](<CGB_Registers.md#pgb-mode>) 값(`0xX8`, `0xXC`)이 써졌지만 아직 STOP이 실행되지 않았다면 `OPRI`가 효과를 가지며, 쓰는 즉시 적용됩니다.

:::warning 검증 필요

부트 ROM의 매핑이 해제된 후 CGB 모드나 DMG 모드에서 쓰면 효과가 없으며, 적어도 즉각적인 효과는 없습니다.
부트 ROM을 다시 매핑하는 PSM NMI를 발생시키는 것이 이 레지스터의 동작에 영향을 주는지는 알려져 있지 않습니다.

:::

{{#bits 8 >
	"OPRI" 0:"우선순위 모드"
}}

- **우선순위 모드** (*읽기/쓰기*): `0` = CGB 방식 우선순위, `1` = DMG 방식 우선순위

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

### FF70 — `WBK` (CGB 모드 전용): WRAM 뱅크 {#ff70--wbk-cgb-mode-only-wram-bank}

*과거에는 `SVBK`로 알려져 있었습니다.*

CGB 모드에서는 32 KiB의 내부 RAM을 사용할 수 있습니다.
이 메모리는 각각 4 KiB인 8개의 뱅크로 나뉩니다.
뱅크 0은 항상 메모리 C000–CFFF에서 사용할 수 있고, 뱅크 1–7은 D000–DFFF 주소 공간에 선택해 넣을 수 있습니다.

{{#bits 8 >
	"WBK" 2-0:"WRAM 뱅크"
}}

- **WRAM 뱅크** (*읽기/쓰기*): 값을 쓰면 해당 뱅크가 [D000–DFFF](<Memory_Map.md#memory-map>)에 매핑됩니다. 단, 0을 쓰면 뱅크 1이 매핑됩니다.

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

## 문서화되지 않은 레지스터 {#undocumented-registers}

다음은 문서화되지 않은 CGB 레지스터입니다. (용도가 있다면) 그 용도는
알려져 있지 않습니다. 소프트웨어에서 사용하는 것은 권장하지 않지만,
예를 들어 에뮬레이터나 DMG 하드웨어에서 실행 중인지
확인하는 데 쓸 수는 있습니다.

### FF72–FF73 — 비트 0–7 (CGB 전용) {#ff72ff73--bits-07-cgb-only}

이 두 레지스터는 비 CGB 모드에서도 모두 완전히 읽고 쓸 수 있습니다.
초깃값은 $00입니다.

### FF74 — 비트 0–7 (CGB 모드 전용) {#ff74--bits-07-cgb-mode-only}

CGB 모드에서 이 레지스터는 완전히 읽고 쓸 수 있습니다.
초깃값은 $00입니다.

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

### FF75 — 비트 4–6 (CGB 전용) {#ff75--bits-46-cgb-only}

이 레지스터는 비 CGB 모드에서도 비트 4, 5, 6만 읽고 쓸 수 있습니다.
초깃값은 0입니다.

[`SC`]: <Serial_Data_Transfer_(Link_Cable).md#ff02--sc-serial-transfer-control>
[`LCDC`'s bit 0]: <LCDC.md#lcdc0--bg-and-window-enablepriority>
[trivia about the colorisation process]: <GBC_Approval_Process.md#gbc-approval-process>
[left by the boot ROM]: <Power_Up_Sequence.md#cpu-registers>
[LCD differences]: <Palettes.md#rgb-translation-by-gbas>
