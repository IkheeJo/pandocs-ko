# 팔레트 {#palettes}

## LCD 흑백 팔레트 {#lcd-monochrome-palettes}

컬러가 아닌 게임은 배경(과 윈도우)용 팔레트 하나와 OBJ용 팔레트 두 개를 사용할 수 있습니다.

CGB 모드에서는 그 대신 [CGB 팔레트 메모리](<Palettes.md#lcd-color-palettes-cgb-only>)에서
색상 팔레트를 가져옵니다.

### FF47 — `BGP` (비 CGB 모드 전용): BG 팔레트 데이터 {#ff47--bgp-non-cgb-mode-only-bg-palette-data}

이 레지스터는 BG와 윈도우 타일의 [색상 인덱스](<Tile_Data.md#data-format>)에 회색 음영을 지정합니다.

{{#bits 8 >
	"대상 색상"  7-6:"ID 3" 5-4:"ID 2" 3-2:"ID 1" 1-0:"ID 0";
}}

각 2비트 값은 다음과 같이 색에 대응합니다.

값 | 색상
------|-------
  0   | 흰색
  1   | 밝은 회색
  2   | 어두운 회색
  3   | 검은색

### FF48–FF49 — `OBP0`, `OBP1` (비 CGB 모드 전용): OBJ 팔레트 0, 1 데이터 {#ff48ff49--obp0-obp1-non-cgb-mode-only-obj-palette-0-1-data}

이 레지스터들은 해당 팔레트를 사용하는 OBJ의 색상 인덱스에 회색 음영을 지정합니다.
[`BGP`](<Palettes.md#ff47--bgp-non-cgb-mode-only-bg-palette-data>)와 똑같이 동작하지만, OBJ에서는 색상 인덱스 0이 투명하므로 하위 2비트가 무시됩니다.

## LCD 컬러 팔레트 (CGB 전용) {#lcd-color-palettes-cgb-only}

GBC는 배경(과 윈도우)용 팔레트 8개와 OBJ용 팔레트 8개를 제공합니다. 각각 [속성 맵](<Tile_Maps.md#bg-map-attributes-cgb-mode-only>)과 [OAM 속성](<OAM.md#byte-3--attributesflags>)으로 선택합니다.

:::tip 참고

모든 배경색은 [부트 ROM이](<Power_Up_Sequence.md#power-up-sequence>) 흰색으로 초기화합니다.

:::

게임보이 컬러의 색상은 RGB555로 저장됩니다. 즉 색 하나가 빨강, 초록, 파랑에 각각 하나씩, 5비트 성분 세 개로 이루어집니다.
각 15비트 색상은 16비트 워드의 하위 부분을 차지합니다[^bit15]:

{{#include imgs/src/rgb555.svg}}

색상 팔레트는 각각 64바이트인[^cram_size] 두 개의 전용 팔레트 RAM 뱅크(*컬러 RAM*을 줄여 <abbr title="Color RAM">CRAM</abbr>)에 저장됩니다. 하나는 배경/윈도우 팔레트용, 다른 하나는 OBJ 팔레트용입니다.

각 색상의 두 바이트는 **리틀 엔디언** 바이트 순서로, 즉 하위 바이트가 먼저 오도록 저장됩니다.
예를 들어 앞의 그림에 나온 두 팔레트는 다음과 같이 저장됩니다.

{{#include imgs/src/color_ram.svg}}

VRAM, OAM, 웨이브 RAM과 달리 CRAM은 메모리 맵에 나타나지 않으며 직접 접근할 수 없습니다.
대신 각 CRAM 뱅크는 레지스터 한 쌍을 통해 접근합니다. 한 레지스터로 CRAM 주소를 선택하고, 다른 레지스터로 그 주소의 바이트를 읽고 씁니다.
VRAM과 마찬가지로, PPU가 CRAM을 읽고 있을 때, 즉 [모드 3](<Rendering.md#ppu-modes>) 동안에는 CRAM 데이터 레지스터에 접근할 수 없습니다. 쓰기는 무시되고 읽기는 $FF를 반환합니다.

[^bit15]: 16번째 비트인 비트 15는 렌더링 과정에서 **무시됩니다**.
          관례상 이 비트는 보통 0이지만(예: 표준적인 순백색은 `$FFFF`가 아니라 `$7FFF`), 하드웨어는 둘을 똑같이 취급합니다. 따라서 컬러 RAM을 $FF 바이트로 채워 전부 흰색으로 만들어도 괜찮습니다.

[^cram_size]: 2바이트/색 × 4색/팔레트 × 8팔레트 = 64바이트.

### FF68 — `BGPI` (CGB 모드 전용): 배경 팔레트 인덱스 {#ff68--bgpi-cgb-mode-only-background-palette-index}

*과거에는 `BCPS`로 알려져 있었습니다.*

{{#bits 8 >
	"BGPI"  7:"자동 증가" 5-0:"주소";
}}

- **자동 증가**: `0` = 비활성화; `1` = 활성화
- **주소**: BG 팔레트 메모리의 어느 바이트를
  [`BGPD`](<Palettes.md#ff69--bgpd-cgb-mode-only-background-palette-data>)로 접근할지 지정합니다.

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

`BGPD`와 달리, 이 레지스터는 VBlank와 HBlank가 아닐 때에도 자유롭게 접근할 수 있습니다.

### FF69 — `BGPD` (CGB 모드 전용): 배경 팔레트 데이터 {#ff69--bgpd-cgb-mode-only-background-palette-data}

*과거에는 `BCPD`로 알려져 있었습니다.*

색 하나의 크기가 2바이트이므로, 색 전체에 접근하려면 이 레지스터를 *두 번* 읽거나 써야 합니다.

주소 자동 증가를 사용하면 이 작업이 훨씬 쉬워집니다. 이 레지스터에 쓸 때마다, CRAM에 접근할 수 없어 쓰기가 실패하더라도, `BGPI`의 “주소” 필드가 자동으로 증가합니다(63 다음에는 0으로 되돌아감).
하지만 읽기는 자동 증가를 일으키지 않습니다.

비 CGB 모드에서도 이 레지스터는 정상적으로 동작하지만, 자동 증가는 비활성화됩니다.

### FF6A–FF6B — `OBPI`, `OBPD` (CGB 모드 전용): OBJ 팔레트 인덱스, OBJ 팔레트 데이터 {#ff6aff6b--obpi-obpd-cgb-mode-only-obj-palette-index-obj-palette-data}

*과거에는 각각 `OCPS`와 `OCPD`로 알려져 있었습니다.*

이 레지스터들은 각각 BGPI, BGPD와 똑같이 동작합니다. 64바이트의 OBJ 팔레트 메모리는 배경 팔레트 메모리와 완전히 별개이지만, 동작 방식은 같습니다.

OBJ 팔레트마다 4색이 저장되지만, 색상 #0은 항상 투명하므로 절대 사용되지 않습니다. 따라서 쓰레기 값을 쓰거나 초기화하지 않은 채로 두어도 괜찮습니다.

:::tip 참고

CGB 모드에서 부트 ROM은 OBJ0 색상 #0의 첫 바이트를 $00으로 설정하는 것을 제외하고(이 색은 사용되지 않음), 모든 오브젝트 색상을 초기화하지 않은 상태로(따라서 다소 무작위적이고 믿을 수 없는 상태로) 남겨 둡니다.

DMG 호환 모드에서는 [여기에 설명한 대로](<Power_Up_Sequence.md#compatibility-palettes>) 부트 ROM이 OBP0/OBP1에서 사용하는 처음 2개의 오브젝트 팔레트를 설정합니다.

:::

### CGB의 RGB 변환 {#rgb-translation-by-cgbs}

![sRGB와 CGB의 색 혼합 비교](imgs/VGA_versus_CGB.png)

PC에서 그래픽을 개발할 때는, RGB 값이 CGB 화면과 sRGB로 보정된
VGA/HDMI 모니터에서 다르게 보인다는 점에 주의하세요.
GBC에는 조명이 없으므로 가장 높은 강도도 흰색이 아니라
밝은 회색으로 보입니다. 강도는 선형적이지
않습니다. $10-$1F 값은 모두 매우 밝게 보이고,
중간 색과 어두운 색은 $00-0F 범위에 몰려 있습니다.

CGB 화면의 색소는 완벽하게 포화되어 있지 않습니다. 그래서
색이 꽤 이상하게 섞입니다. R/G/B 중 한 색의 강도만 높여도
나머지 두 색에 영향을 줍니다. 예를 들어 색상 설정
$03EF(파랑=$00, 초록=$1F, 빨강=$0F)는 VGA 화면에서는
형광 초록으로 보이지만, CGB에서는 상당히 물 빠진 노란색으로
보입니다. 위의 이미지를 참조하세요.

### GBA의 RGB 변환 {#rgb-translation-by-gbas}

GBA는 CGB 게임과 호환된다고 하지만, 대부분의 색이 보이지 않기(검게 보이기)
때문에 구형 GBA에서는 대부분의 CGB 게임을 전혀 플레이할 수
없습니다. 물론 검은색이나 흰색 같은 색은 CGB와 GBA에서
똑같이 보이지만, 중간 강도는 완전히 다르게
배치되어 있습니다. $00–07 범위의 강도는 보이지 않거나 검게 보입니다
(아주 밝은 햇빛 아래에서 화면을 특이한 각도로 들여다보는 경우라면
혹시 모르지만). 안타깝게도 기존 CGB 게임 대부분이
중간 색과 어두운 색에 이 강도를
자주 사용합니다.

:::tip 해결 방법

새로 만드는 CGB 게임은 [GBA 하드웨어를 감지했을 때][detecting GBA hardware]
팔레트 데이터를 바꾸어 이 현상을 피할 수 있습니다.
[144p Test Suite](https://github.com/pinobatch/240p-test-mini/tree/master/gameboy)로
GBC와 GBA의 팔레트를 측정한 결과에 따르면,
각 R/G/B 성분에 대해 `GBA = GBC × 3/4 + $08`이 꽤 가까운
근사식입니다. 결과가 완벽하지는 않고 색 혼합 방식도
다를 수 있지만, 어쨌든 변환하지 않는 것보다는
훨씬 낫습니다.

:::

낮은 밝기에서의 이 문제는 이후의 GBA SP 기기와
게임보이 플레이어에는 영향을 주지 않습니다. 따라서 이상적으로는
플레이어가 이 밝기 보정을 직접 제어할 수 있어야 합니다.

[detecting GBA hardware]: <CGB_Registers.md#detecting-gba>
