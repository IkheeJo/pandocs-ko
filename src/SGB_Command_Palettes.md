# 팔레트 명령 {#palette-commands}

## SGB 명령 $00 — PAL01 {#sgb-command-00--pal01}

SGB 팔레트 0의 색상 0-3과 SGB 팔레트 1의 색상 1-3(별도의 색상 0은 없음)에 대한
색상 데이터를 전송합니다.

{{#bits 16 <
	"" 0:"헤더"
	   1-2:"팔레트 0, 1 색상 #0"
	   3-4:"팔레트 0 색상 #1"   5-6:"팔레트 0 색상 #2"   7-8:"팔레트 0 색상 #3"
	   9-10:"팔레트 1 색상 #1" 11-12:"팔레트 1 색상 #2" 13-14:"팔레트 1 색상 #3"
}}

**헤더** 바이트는 `$00 << 3 | $01` = $01입니다.

## SGB 명령 $01 — PAL23 {#sgb-command-01--pal23}

위의 `PAL01`과 같지만, 각각 팔레트 2와 3에 적용됩니다.
따라서 **헤더** 바이트는 $09입니다.

## SGB 명령 $02 — PAL03 {#sgb-command-02--pal03}

위의 `PAL01`과 같지만, 각각 팔레트 0과 3에 적용됩니다.
따라서 **헤더** 바이트는 $11입니다.

## SGB 명령 $03 — PAL12 {#sgb-command-03--pal12}

위의 `PAL01`과 같지만, 각각 팔레트 1과 2에 적용됩니다.
따라서 **헤더** 바이트는 $19입니다.

## SGB 명령 $0A — PAL_SET {#sgb-command-0a--pal_set}

미리 정의한 팔레트 데이터를 SGB 시스템 색상 팔레트에서 실제 SNES 팔레트로
복사하는 데 사용합니다.

:::warning

이 기능을 사용하기 전에 [`PAL_TRN`](<SGB_Command_Palettes.md#sgb-command-0b--pal_trn>) 명령으로 시스템 팔레트 데이터를 초기화해야 하며,
속성 파일(ATF, Attribute File) 데이터를 사용한다면
[`ATTR_TRN`](<SGB_Command_Attribute.md#sgb-command-15--attr_trn>)으로 초기화해야 합니다.

:::

{{#bits 16 <
	"" 0:"헤더"
	   1-2:"팔레트 #0의 ID"
	   3-4:"팔레트 #1의 ID"
	   5-6:"팔레트 #2의 ID"
	   7-8:"팔레트 #3의 ID"
	   9:"플래그"
}}

**헤더** 바이트는 `$0A << 3 | $01` = $51입니다.
모든 **팔레트 ID**는 리틀 엔디언입니다.

{{#bits 8 >
	"플래그" 7:"ATF 적용" 6:"MASK_EN 취소" 5-0:"ATF 번호"
}}

- **ATF 적용**: 이 비트가 설정되어 있을 때, 그리고 그때만, 비트 0–5로 지정한 ID의 ATF가 [`ATTR_SET`](<SGB_Command_Attribute.md#sgb-command-16--attr_set>)을 실행한 것처럼 적용됩니다.
- **`MASK_EN` 취소**: 이 비트가 설정되어 있으면 현재 적용 중인 [`MASK_EN`](<SGB_Command_System.md#sgb-command-17--mask_en>) “화면 정지”가 취소됩니다.
- **ATF 번호**: 전송할 ATF의 인덱스. $2C보다 큰 값은 유효하지 않습니다.

## SGB 명령 $0B — PAL_TRN {#sgb-command-0b--pal_trn}

SNES RAM에 있는 SGB 시스템 색상 팔레트를 초기화하는 데 사용합니다. 시스템 색상
팔레트 메모리에는 미리 정의된 팔레트 512개가 들어 있습니다. 이 팔레트들은
화면에 직접 영향을 주지 않지만, 나중에 `PAL_SET` 명령으로
이 “논리” 팔레트 중 네 개를 실제로 보이는
“물리” SGB 팔레트로 전송할 수 있습니다. 또한 `OBJ_TRN` 기능은
시스템 색상 팔레트 4개 묶음(4\*4색)을 SNES OBJ 팔레트(16색)로
사용합니다.

{{#bits 16 <
	"" 0:"헤더"
}}

**헤더** 바이트는 $59여야 합니다.

팔레트 데이터는 [VRAM 전송](<SGB_VRAM_Transfer.md#vram-transfers>)으로 보냅니다.

<div class=table-wrapper><table class=bit-descrs><thead><tr>
        <th></th><th>…0</th><th>…1</th><th>…2</th><th>…3</th><th>…4</th><th>…5</th><th>…6</th><th>…7</th><th>…8</th><th>…9</th><th>…A</th><th>…B</th><th>…C</th><th>…D</th><th>…E</th><th>…F</th>
</tr></thead><tbody><tr>
        <td>$800…</td><td colspan=2>팔레트 #0 색상 #0</td><td colspan=2>팔레트 #0 색상 #1</td><td colspan=2>팔레트 #0 색상 #2</td><td colspan=2>팔레트 #0 색상 #3</td><td colspan=2>팔레트 #1 색상 #0</td><td colspan=2>팔레트 #1 색상 #1</td><td colspan=2>팔레트 #1 색상 #2</td><td colspan=2>팔레트 #1 색상 #3</td>
</tr><tr>
        <td>$801…</td><td colspan=2>팔레트 #2 색상 #0</td><td colspan=2>팔레트 #2 색상 #1</td><td colspan=2>팔레트 #2 색상 #2</td><td colspan=2>팔레트 #2 색상 #3</td><td colspan=2>팔레트 #3 색상 #0</td><td colspan=2>팔레트 #3 색상 #1</td><td colspan=2>팔레트 #3 색상 #2</td><td colspan=2>팔레트 #3 색상 #3</td>
</tr><tr>
        <td>…</td><td colspan=16>…</td>
</tr><tr>
        <td>$8FF…</td><td colspan=2>팔레트 #510 색상 #0</td><td colspan=2>팔레트 #510 색상 #1</td><td colspan=2>팔레트 #510 색상 #2</td><td colspan=2>팔레트 #510 색상 #3</td><td colspan=2>팔레트 #511 색상 #0</td><td colspan=2>팔레트 #511 색상 #1</td><td colspan=2>팔레트 #511 색상 #2</td><td colspan=2>팔레트 #511 색상 #3</td>
</tr></tbody></table></div>

:::tip

데이터는 SNES 메모리의 3000-3FFF에 저장됩니다.

:::

## SGB 명령 $19 — PAL_PRI {#sgb-command-19--pal_pri}

플레이어가 활성 팔레트 세트를 (미리 정의된 것이나 직접 만든 것으로) 바꾸면, 스마일 얼굴을 다시 선택하거나 SNES 컨트롤러의 X 버튼을 누를 때까지 그 세트가 계속 적용됩니다.

하지만 `PAL_PRI`가 활성화되어 있으면, (`PAL_TRN`을 제외한 `PAL_*` 명령으로) 팔레트 세트를 변경할 때 게임이 새로 수정한 팔레트 세트가 활성 상태가 아니었더라도 그 세트로 다시 전환됩니다.

이 기능을 사용하는 것으로 보이는 알려진 게임으로는 *Donkey Kong* (1994)이 있습니다.

{{#bits 16 <
	"" 0:"헤더" 1:"우선순위"
}}

**헤더**는 $C9여야 합니다.

**우선순위** 바이트의 비트 0은 `PAL_PRI`를 활성화(`1`)하거나 비활성화(`0`)합니다.
