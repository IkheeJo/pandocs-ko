# VRAM 타일 데이터 {#vram-tile-data}

타일 데이터는 VRAM의 \$8000-$97FF 메모리 영역에 저장됩니다. 타일 하나가
16바이트를 차지하므로, 이 영역에는 타일 384개의 데이터가 들어갑니다. CGB 모드에서는
VRAM 뱅크가 두 개이므로 두 배(타일 768개)가 됩니다.

각 타일(또는 캐릭터)은 8×8픽셀이고 색 깊이는 픽셀당 2비트이므로,
각 픽셀은 4가지 색 또는 회색 음영 중 하나를 사용할 수 있습니다.
타일은 배경/윈도우 맵의 일부로, 그리고/또는 오브젝트(움직일 수 있는 스프라이트)로
표시할 수 있습니다. 색상 0은 오브젝트에서 특별한 의미를 가집니다.
투명하기 때문에 뒤에 있는 배경이나 다른 오브젝트가 비쳐 보입니다.

타일 128개로 이루어진 “블록”이 세 개 있습니다.

<div class="table-wrapper" style="text-align: center;"><table><thead>
  <tr>
    <th rowspan=2>타일 ID 용도</th>
    <th>블록 0</th>
    <th>블록 1</th>
    <th>블록 2</th>
  </tr>
  <tr>
    <th>$8000–87FF</th>
    <th>$8800–8FFF</th>
    <th>$9000–97FF</th>
  </tr>
</thead><tbody>
  <tr>
    <td><strong>오브젝트</strong></td>
    <td>0–127</td>
    <td>128–255</td>
    <td>—</td>
  </tr>
  <tr>
    <td><strong>BG/윈도우</strong>, LCDC.4=1일 때</td>
    <td>0–127</td>
    <td>128–255</td>
    <td>—</td>
  </tr>
  <tr>
    <td><strong>BG/윈도우</strong>, LCDC.4=0일 때</td>
    <td>—</td>
    <td>128–255</td>
    <td>0–127</td>
  </tr>
</tbody></table></div>

타일은 항상 8비트 정수로 지정하지만, 주소 지정 방식은 다를 수 있습니다.

- “**$8000 방식**”은 \$8000을 기준 포인터로 쓰고 부호 없는 주소 지정을 사용합니다. 즉 타일 0-127은 블록 0에, 타일 128-255는 블록 1에 있습니다.
- “**$8800 방식**”은 \$9000을 기준 포인터로 쓰고 부호 있는 주소 지정을 사용합니다. 즉 타일 0-127은 블록 2에, 타일 -128부터 -1까지는 블록 1에 있습니다. 달리 말하면, “$8800 주소 지정”은 타일 0-127을 블록 2에서, 타일 128-255를 블록 1에서 가져옵니다.

(두 주소 지정 방식이 블록 1을 공유한다는 것을 알 수 있습니다.)

오브젝트는 항상 “$8000 주소 지정”을 사용하지만, BG와 윈도우는 [LCDC 비트 4](<LCDC.md#lcdc4--bg-and-window-tile-data-area>)로 제어해 어느 쪽이든 사용할 수 있습니다.

## 데이터 형식 {#data-format}

각 타일은 16바이트를 차지하며, 각 라인은 2바이트로 표현됩니다.

<table>
  <thead>
    <tr><th>바이트</th><th>1번째</th><th>2번째</th><th>3번째</th><th>4번째</th><th>...</th></tr>
  </thead>
  <tbody>
    <tr><td>설명</td><td colspan="2">맨 윗줄 (위쪽 8픽셀)</td><td colspan="2">둘째 줄</td><td>이하 동일</td></tr>
  </tbody>
</table>

각 라인에서 첫 번째 바이트는 각 픽셀 색상 ID의 하위 비트를,
두 번째 바이트는 상위 비트를 지정합니다. 두 바이트 모두에서
비트 7은 가장 왼쪽 픽셀, 비트 0은 가장 오른쪽 픽셀을 나타냅니다.
예를 들어 타일 데이터 `$3C $7E $42 $42 $42 $42 $42 $42 $7E $5E $7E $0A $7C $56 $38 $7C`는
다음과 같이 보입니다.

<figure>
{{#include imgs/src/sprite.svg:2:}}
<figcaption>타일 데이터 예시</figcaption>
</figure>

첫 번째 행의 값 `$3C $7E`는 이진수로 `00111100`과 `01111110`입니다.
가장 왼쪽 비트는 0과 0이므로 [색상 인덱스](<Tile_Data.md#data-format>)는 이진수 `00`, 즉 0입니다.
다음 비트는 0과 1이므로 [색상 인덱스](<Tile_Data.md#data-format>)는 이진수 `10`, 즉 2입니다(비트 순서를
뒤집는 것을 잊지 마세요!). 8픽셀 행 전체를 계산하면 0 2 3 3 3 3 2 0이 됩니다.

타일을 볼 수 있는 도구는
[여기](https://www.huderlem.com/demos/gameboy2bpp.html)에 있습니다.

따라서 각 픽셀은 0부터 3까지의 [색상 인덱스](<Tile_Data.md#data-format>)를 가집니다.
색상 번호는 현재 팔레트에 따라 실제 색(또는 회색 음영)으로 변환되며,
타일이 OBJ에 사용될 때만 예외적으로
[색상 인덱스](<Tile_Data.md#data-format>) 0이 투명을 의미합니다. 팔레트는 다음 레지스터로 정의합니다:
[`BGP`](<Palettes.md#ff47--bgp-non-cgb-mode-only-bg-palette-data>),
[`OBP0`과 `OBP1`](<Palettes.md#ff48ff49--obp0-obp1-non-cgb-mode-only-obj-palette-0-1-data>),
그리고 CGB 모드의 [`BGPI`](<Palettes.md#ff68--bgpi-cgb-mode-only-background-palette-index>),
[`BGPD`](<Palettes.md#ff69--bgpd-cgb-mode-only-background-palette-data>),
[`OBPI`와 `OBPD`](<Palettes.md#ff6aff6b--obpi-obpd-cgb-mode-only-obj-palette-index-obj-palette-data>).
