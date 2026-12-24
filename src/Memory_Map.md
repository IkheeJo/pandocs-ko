# 메모리 맵 {#memory-map}

게임보이에는 16비트 주소 버스가 있으며, 이를 통해 ROM, RAM, I/O의 주소를 지정합니다.

시작       | 끝       | 설명                                                      | 비고
------------|-----------|------------------------------------------------------------------|----------
0000        | 3FFF      | 16 KiB ROM 뱅크 00                                               | 카트리지에 있음, 보통 고정 뱅크
4000        | 7FFF      | 16 KiB ROM 뱅크 01–NN                                            | 카트리지에 있음, [매퍼](<MBCs.md#mbcs>)(있는 경우)로 전환 가능한 뱅크
8000        | 9FFF      | 8 KiB 비디오 RAM (VRAM)                                           | CGB 모드에서는 전환 가능한 뱅크 0/1
A000        | BFFF      | 8 KiB 외부 RAM                                               | 카트리지에 있음, 있는 경우 전환 가능한 뱅크
C000        | CFFF      | 4 KiB 작업 RAM (WRAM0)                                           |
D000        | DFFF      | 4 KiB 작업 RAM (WRAMX)                                           | CGB 모드에서는 전환 가능한 뱅크 1–7
E000        | FDFF      | [에코 RAM](<Memory_Map.md#echo-ram>) (C000–DDFF의 미러)                    | 닌텐도는 이 영역의 사용을 금지함.
FE00        | FE9F      | [오브젝트 속성 메모리 (OAM)](<OAM.md#object-attribute-memory-oam>) |
FEA0        | FEFF      | [사용 불가](<Memory_Map.md#fea0feff-range>)                                 | 닌텐도는 이 영역의 사용을 금지함.
FF00        | FF7F      | [I/O 레지스터](<Memory_Map.md#io-registers>)                                |
FF80        | FFFE      | 하이 RAM (HRAM)                                                  |
FFFF        | FFFF      | [인터럽트](<Interrupts.md#interrupts>) 활성화 레지스터 (IE)                    |

## I/O 레지스터 {#io-registers}

주소 범위 \$FF00–FF7F에는 다음 레지스터(그룹)가 있습니다.

시작   | 끝    | 처음 등장 | 그룹
-------:|:-------|:--------------:|-------------
 \$FF00 |        |       DMG      | [조이패드 입력](<Joypad_Input.md#ff00--joyp-joypad>)
 \$FF01 | \$FF02 |       DMG      | [시리얼 전송](<Serial_Data_Transfer_(Link_Cable).md#serial-data-transfer-link-cable>)
 \$FF04 | \$FF07 |       DMG      | [타이머와 디바이더](<Timer_and_Divider_Registers.md#timer-and-divider-registers>)
 \$FF0F |        |       DMG      | [인터럽트](<Interrupts.md#ff0f--if-interrupt-flag>)
 \$FF10 | \$FF26 |       DMG      | [오디오](<Audio_Registers.md#audio-registers>)
 \$FF30 | \$FF3F |       DMG      | [웨이브 패턴](<Audio_Registers.md#ff30ff3f--wave-pattern-ram>)
 \$FF40 | \$FF4B |       DMG      | LCD [제어](<LCDC.md#lcd-control>), [상태](<STAT.md#lcd-status-registers>), [스크롤](<Scrolling.md#viewport-position-scrolling>), [윈도우](<Window.md#window-behavior>), [DMG 팔레트](<Palettes.md#lcd-monochrome-palettes>)
 \$FF46 |        |       DMG      | [OAM DMA 전송](<OAM_DMA_Transfer.md#oam-dma-transfer>)
 \$FF4C | \$FF4D |       CGB      | [`SYS`](<CGB_Registers.md#ff4c--sys-cgb-mode-only-cpu-mode-select>), [`SPD`](<CGB_Registers.md#ff4d--spd-cgb-mode-only-prepare-speed-switch>)
 \$FF4F |        |       CGB      | [VRAM 뱅크 선택](<CGB_Registers.md#ff4f--vbk-cgb-mode-only-vram-bank>)
 \$FF50 |        |       DMG      | [부트 ROM 매핑 제어](<Power_Up_Sequence.md#power-up-sequence>)
 \$FF51 | \$FF55 |       CGB      | [VRAM DMA](<VDMA.md#dma-transfers-to-vram>)
 \$FF56 |        |       CGB      | [IR 포트](<CGB_Registers.md#ff56--rp-cgb-mode-only-infrared-communications-port>)
 \$FF68 | \$FF6B |       CGB      | [BG / OBJ 팔레트](<Palettes.md#lcd-color-palettes-cgb-only>)
 \$FF6C |        |       CGB      | [오브젝트 우선순위 모드](<CGB_Registers.md#ff6c--opri-cgb-mode-only-object-priority-mode>)
 \$FF70 |        |       CGB      | [WRAM 뱅크 선택](<CGB_Registers.md#ff70--wbk-cgb-mode-only-wram-bank>)
 \$FF72 | \$FF75 |       CGB      | [문서화되지 않은 레지스터](<CGB_Registers.md#undocumented-registers>)
 
여기에 없는 주소를 읽으면 \$FF가 반환되고, 쓰기는 무시됩니다.
마찬가지로 레지스터에서 문서화되지 않은 비트는 `1`로 읽히며 쓸 수 없습니다.

## VRAM 메모리 맵 {#vram-memory-map}

VRAM 자체는 일반적인 RAM이므로 그렇게 사용할 수도 있지만, PPU는 이를 특정한 방식으로 해석합니다.

뱅크 1은 CGB에만 있으며, CGB에서는 (CGB 모드에서만) [`VBK` 레지스터](<CGB_Registers.md#ff4f--vbk-cgb-mode-only-vram-bank>)로 전환할 수 있습니다.

각 뱅크에는 먼저 16바이트짜리 타일 384개가 있습니다.
이 타일들은 보통 128개씩 묶인 세 “블록”으로 나누어 생각합니다. 자세한 내용은 [이 상세 설명](<Tile_Data.md#vram-tile-data>)을 참조하세요.

:::tip

타일의 ID는 주소로부터 다음 식을 사용해 구할 수 있습니다.  
<var>ID</var> = <var>주소</var> / 16 mod 256.

이는 주소의 16진수 자릿수 중 가운데 두 자리만 보는 것과 같습니다.

:::

타일 다음에는 각 뱅크에 32×32(= 1024)바이트 크기의 맵이 두 개씩 있습니다.
다만 여기서는 두 뱅크가 서로 다릅니다. 뱅크 0에는 [타일맵](<Tile_Maps.md#vram-tile-maps>)이, 뱅크 1에는 그에 대응하는 [속성 맵](<Tile_Maps.md#bg-map-attributes-cgb-mode-only>)이 있습니다.

:::tip

각 항목은 주소와 연결된 한 쌍의 좌표에 대응합니다.

- <var>X</var> = <var>주소</var> mod 32
- <var>Y</var> = <var>주소</var> / 32 mod 32

사실 모든 항목의 주소는 비트 필드로 생각할 수 있습니다.

{{#bits 16 >
	""  15:"1" 14:"0" 13:"0" 12:"1"  11:"1" 10:"<var>타일맵</var>" 9-5:"<var>Y</var>" 4-0:"<var>X</var>"
}}

:::

다음은 VRAM의 배치를 시각적으로 나타낸 것입니다. 각 요소에 마우스를 올리면 자세한 내용을 볼 수 있습니다.

<noscript>

:::warning 대화형 그림

JavaScript가 비활성화되어 있으면 일부 정보가 표시되지 않습니다.

:::

</noscript>

{{#include imgs/src/vram_map.svg}}

<small>
이 그림은 실제 비율과 다릅니다. 각 맵은 그림에서 타일 “블록”보다 두 배 높게 보이지만, 메모리는 절반만 차지합니다.
</small>

## 첫 번째 ROM 뱅크의 점프 벡터 {#jump-vectors-in-first-rom-bank}

다음 주소들은 점프 벡터로 사용하도록 되어 있습니다.

-   RST 명령어: 0000, 0008, 0010, 0018, 0020, 0028, 0030, 0038
-   인터럽트: 0040, 0048, 0050, 0058, 0060

하지만 프로그램이 [`rst`](https://rgbds.gbdev.io/docs/gbz80.7#RST_vec) 명령어나 인터럽트를 전혀(또는 일부만) 사용하지
않는다면, 이 메모리 영역(0000-00FF)을 다른 용도로 사용해도 됩니다. `rst`는
3바이트인 `call` 명령어와 비슷하게 동작하는 1바이트 명령어로,
대상 주소가 제한된다는 점이 다릅니다. 크기가 1바이트이므로
조금 더 빠르기도 합니다.

## 첫 번째 ROM 뱅크의 카트리지 헤더 {#cartridge-header-in-first-rom-bank}

0100-014F의 메모리 영역에는 [카트리지 헤더](<The_Cartridge_Header.md#the-cartridge-header>)가
있습니다. 이 영역에는 프로그램에 대한 정보, 진입점, 체크섬,
사용한 MBC 칩에 대한 정보, ROM 및 RAM 크기 등이
들어 있습니다. 이 영역의 바이트는 대부분
올바르게 지정해야 합니다.

## 외부 메모리와 하드웨어 {#external-memory-and-hardware}

0000-7FFF 영역과 A000-BFFF 영역은 카트리지에 있는 외부 하드웨어를
가리킵니다. 카트리지는 본질적으로 확장 보드입니다. 보통은
ROM과 SRAM이지만, 더 흔하게는 [메모리 뱅크 컨트롤러(MBC)](<MBCs.md#mbcs>)입니다.
RAM 영역은 평소처럼 읽고 쓸 수 있으며,
ROM 영역에 쓰면 MBC를 제어합니다.
일부 MBC에서는 이런 방식으로 다른 하드웨어를 RAM 영역에
매핑할 수 있습니다.

카트리지 RAM은 게임보이가 꺼져 있을 때도 저장된 게임 위치,
최고 점수표, 기타 정보를 보존할 수 있도록 배터리로 백업되는 경우가
많습니다. 구체적인 정보는 [메모리 뱅크 컨트롤러](<MBCs.md#mbcs>)
장을 읽어 보세요.

## 에코 RAM {#echo-ram}

E000-FDFF 범위는 WRAM에 매핑되지만, 주소선의 하위 13비트만
연결되어 있고 상위 비트는 메모리 컨트롤러 내부의 뱅크 전환
레지스터가 상위 뱅크로 설정합니다. 그 결과
주소가 사실상 순환합니다. 이 범위에 대한 모든 읽기와 쓰기는
C000-DDFF에 대한 읽기, 쓰기와 효과가 같습니다.

닌텐도는 개발자가 이 메모리 범위를 사용하는 것을 금지합니다.
이 동작은 모든 공식 하드웨어에서 확인되었습니다. 일부 에뮬레이터
(VisualBoyAdvance \<1.8 등)는 에코 RAM을 에뮬레이션하지 않습니다. 일부 플래시 카트리지에서는
에코 RAM이 보통 A000-BFFF에 있는 SRAM을 방해합니다. 소프트웨어는
RAM에 값을 쓰고(00과 FF는 피할 것), 그 값이 카트리지 SRAM이 아니라 에코 RAM에
미러링되는지 확인해서 에코 RAM이 제대로 에뮬레이션되는지 검사할 수 있습니다.

## FEA0–FEFF 범위 {#fea0feff-range}

닌텐도는 이 영역의 사용을 금지한다고 밝히고 있습니다. 이 영역은
OAM이 차단되어 있을 때 $FF를 반환하며, 그 외의 동작은
하드웨어 리비전에 따라 다릅니다.

- DMG, MGB, SGB, SGB2에서는 OAM이 차단된 동안 읽으면 [OAM 손상](<OAM_Corruption_Bug.md#oam-corruption-bug>)이 발생합니다.
그 외의 경우 읽기는 $00을 반환합니다.

- CGB 리비전 0-D에서 이 영역은 고유한 RAM 영역이지만,
리비전별로 다른 값으로 마스크됩니다.

- CGB 리비전 E, AGB, AGS, GBP에서는 하위 주소 바이트의 상위 니블을
두 번 반복한 값을 반환합니다. 예를 들어 FFAx는 $AA, FFBx는 $BB를
반환하는 식입니다.
