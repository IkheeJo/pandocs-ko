# 타이머의 잘 알려지지 않은 동작 {#timer-obscure-behaviour}

:::tip 시스템 카운터

DIV는 **시스템 카운터**에서 눈에 보이는 부분일 뿐입니다.

**시스템 카운터**는 CPU가 [STOP 모드](<Reducing_Power_Consumption.md#using-the-stop-instruction>)에 있지 않은 한 매 M-사이클마다 계속 증가합니다.

:::

<style>
	text { fill: var(--fg, #000); dominant-baseline: middle; }
	.small { font-size: .75em; }
	.centered { text-anchor: middle; }
	.right    { text-anchor: end; }
	.diagram path,
	.diagram circle,
	.diagram rect, #reg rect,
	.diagram line,
	.diagram polyline                             { stroke: var(--fg, #000); fill: none; }
	#arrow-head                                   { stroke: none;            fill: var(--fg, #000); }
	.diagram polygon, #reg polygon, .diagram .reg { stroke: var(--fg, #000); fill: var(--quote-bg, #ccc); }
	.diagram .inverted                            { stroke: var(--bg, #fff); fill: var(--bg, #fff); }
	.diagram .placeholder               { fill: #40ffff30; stroke-dasharray: 5 3 2 0; }
	circle.event, polygon.event, #event { fill: #00ff0020; stroke: var(--fg, #000); }
	polygon.mux                         { fill: #10e8e850; }
</style>

## 타이머 전체 회로 {#timer-global-circuit}

{{#include imgs/src/timer_simplified.svg:2:}}

## 타이머와 디바이더 레지스터의 관계 {#relation-between-timer-and-divider-register}

다음은 TAC와 DIV가 관련된 회로의 도식입니다.

<figure><figcaption>

**DMG**의 경우:

</figcaption>
{{#include imgs/src/timer_tac_bug_dmg.svg:2:}}
</figure>

<figure><figcaption>

**CGB**의 경우:

</figcaption>
{{#include imgs/src/timer_tac_bug_gbc.svg:2:}}
</figure>

비트 자체가 멀티플렉서에 연결되고 이어서 하강 에지 감지기에 연결된다는 점을 눈여겨보세요. 이 때문에 몇 가지 이상한 동작이 생깁니다.

- (`DIV`에 써서) 시스템 카운터 전체를 리셋하면 멀티플렉서가 현재 선택한 비트도 리셋될 수 있으므로, “타이머 틱” 및/또는 “[DIV-APU 이벤트](<Audio_details.md#div-apu>)” 펄스가 일찍 나갈 수 있습니다.
- ([`TAC`]의 “클럭 선택” 비트를 바꿔서) 선택된 시스템 카운터 비트를 현재 1인 비트에서 현재 0인 다른 비트로 바꾸면 “타이머 틱” 펄스가 나갑니다.
  (예: 시스템 카운터가 \$3FF0이고 `TAC`가 \$FC일 때, `TAC`에 \$05나 \$06을 쓰면 즉시 “타이머 틱”이 나가지만, \$04나 \$07을 쓰면 나가지 않습니다.)
- 흑백 기종에서는, 현재 선택된 비트가 1일 때 타이머를 비활성화하면 “타이머 틱”이 한 번 나갑니다.
  컬러 모델에서는 이런 일이 일어나지 않습니다.
- 컬러 모델에서는, 바로 앞 항목의 조건을 충족하면서 *동시에* (이전에 비활성화되어 있던) 타이머를 켜는 `TAC` 쓰기가 “타이머 틱”을 내보낼 수도 있고 그렇지 않을 수도 있습니다.
  정확한 동작은 기기마다 다릅니다.

## 타이머 오버플로 동작 {#timer-overflow-behavior}

`TIMA`가 오버플로되면 `TMA`의 값이 복사되고 [`IF`]의 타이머 플래그가 설정되지만, 이는 **한 M-사이클 뒤**에 일어납니다.
즉 오버플로된 직후의 M-사이클 동안 `TIMA`는 \$00입니다.

이는 `TIMA`가 증가하다가 오버플로될 때만 일어나며, `TIMA`에 직접 써서 일으킬 수는 없습니다.

다음은 한 예입니다. `SYS`는 시스템 카운터의 하위 8비트를 나타내고, `TAC`는 \$FD입니다(타이머 활성화, `SYS`의 비트 1을 소스로 선택).

<figure><figcaption>

`TIMA`는 사이클 <var>A</var>에서 오버플로되지만, 인터럽트는 사이클 <var>B</var>가 되어서야 요청됩니다.

</figcaption>

M-사이클 |    |    |    |    ||<var>A</var>|<var>B</var>|&#8203;
--------|----|----|----|----|----|--------|----|----
`SYS`   | 2B | 2C | 2D | 2E | 2F |   30   | 31 | 32
`TIMA`  | FE | FF | FF | FF | FF | **00** | 23 | 23
`TMA`   | 23 | 23 | 23 | 23 | 23 |   23   | 23 | 23
`IF`    | E0 | E0 | E0 | E0 | E0 | **E0** | E4 | E4

</figure>

다음은 예상하기 어려운 동작들입니다.

1. 사이클 <var>A</var> 동안 `TIMA`에 쓰면 마치 오버플로가 **일어나지 않은** 것처럼 동작합니다!
   `TMA`가 `TIMA`로 복사되지 않으므로(따라서 쓴 값이 그대로 유지됨) `IF`의 비트 2도 설정되지 않습니다.
   `DIV`, `TAC`나 다른 레지스터에 쓰는 것으로는 `IF` 플래그가 설정되거나 `TIMA`가 다시 로드되는 것을 막을 수 없습니다.
2. 사이클 <var>B</var> 동안 `TIMA`에 쓰는 것은 무시됩니다. 어차피 사이클이 끝날 때 `TIMA`는 `TMA`와 같아집니다.
3. 사이클 <var>B</var> 동안 `TMA`에 쓰면, 같은 사이클에 같은 값이 `TIMA`에도 복사됩니다.

`TIMA`와 `TMA`는 다음과 같이 상호 작용합니다.

{{#include imgs/src/timer_tima_tma_detailed.svg:2:}}

<details><summary>위 동작들에 대한 설명:</summary>

1. `TIMA`에 쓰면 증가로 인한 하강 에지가 감지되지 않도록 차단됩니다(`AND` 게이트 참조)[^write_edge].
2. “로드” 신호는 사이클 <var>B</var> 내내 활성화된 상태로 유지되며, `TIMA`는 <abbr title="비동기 로드 기능이 있는 T 플립플롭">TAL</abbr> 셀로 만들어져 있으므로 입력을 계속 복사합니다.
   하지만 “TIMA에 쓰기” 신호는 사이클 중간에 리셋되므로, 멀티플렉서가 다시 `TMA`의 값을 내보냅니다. 요컨대 CPU가 `TIMA`에 쓴 값은 실제로 *반영되지만*, 바로 다음에 덮어써집니다.
3. 앞 항목에서 언급했듯이 `TIMA`는 입력을 계속 복사하므로 `TMA`와 함께 갱신됩니다.
   이것과 앞 항목은 사이클의 맨 끝에 `TMA`가 `TIMA`로 복사되는 것처럼 에뮬레이션할 수 있지만, 하드웨어에서 정확히 그렇게 일어나는 것은 아닙니다.

[^write_edge]: 이것은 꼭 필요합니다. 그렇지 않으면 `TIMA`의 비트 7이 1일 때 (CPU에서든 `TMA`에서든) 비트 7이 0인 숫자를 쓸 경우 비트 7의 하강 에지 감지기가 작동해 의도하지 않은 인터럽트가 예약되기 때문입니다.

</details>

[`TAC`]: <Timer_and_Divider_Registers.md#ff07--tac-timer-control>
[`IF`]: <Interrupts.md#ff0f--if-interrupt-flag>
