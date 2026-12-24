# 타이머와 디바이더 레지스터 {#timer-and-divider-registers}

:::tip 참고

아래에서 설명하는 타이머는 게임보이에 내장된 타이머입니다.
MBC3의 배터리 백업 실시간 시계(RTC)와는 아무 관련이 없습니다.
그것은 완전히 다른 것으로, [메모리 뱅크 컨트롤러](<MBCs.md#mbcs>)에서 설명합니다.

:::

## FF04 — `DIV`: 디바이더 레지스터 {#ff04--div-divider-register}

이 레지스터는 16384Hz(SGB에서는 \~16779Hz)의 속도로 증가합니다.
이 레지스터에 어떤 값이든 쓰면 $00으로 리셋됩니다.
또한 `stop` 명령어를 실행하면 이 레지스터가 리셋되며,
`stop` 모드가 끝나야 다시 증가하기 시작합니다. 이는
[속도 전환](<CGB_Registers.md#ff4d--spd-cgb-mode-only-prepare-speed-switch>) 중에도 일어납니다.
(TODO: 속도 전환 후의 대기 시간에는 어떤 영향을 받는가?)

참고: 디바이더는 CGB 2배속 모드의 영향을 받으며,
2배속에서는 32768Hz로 증가합니다.

## FF05 — `TIMA`: 타이머 카운터 {#ff05--tima-timer-counter}

이 타이머는 TAC 레지스터(\$FF07)가 지정한 클럭 주파수로 증가합니다.
값이 오버플로되면($FF를 초과하면)
TMA(FF06)에 지정된 값으로 리셋되고, 아래 설명처럼 [인터럽트](<Interrupt_Sources.md#int-50--timer-interrupt>)가
요청됩니다.

## FF06 — `TMA`: 타이머 모듈로 {#ff06--tma-timer-modulo}

TIMA가 오버플로되면 이 레지스터의 값으로 리셋되고 [인터럽트](<Interrupt_Sources.md#int-50--timer-interrupt>)가 요청됩니다.
사용 예: TMA를 $FF로 설정하면 증가할 때마다 오버플로가 일어나므로, TAC에서 선택한 클럭 주파수로
인터럽트가 요청됩니다. 하지만 TMA를 $FE로 설정하면 두 번 증가할 때마다 한 번만
인터럽트가 요청되므로, 사실상 선택한 클럭을 2로 나누는 셈입니다.
TMA를 $FD로 설정하면 클럭을 3으로 나누게 되고, 그 아래도 마찬가지입니다.

타이머 오버플로로 TMA의 내용이 TIMA로 전송되는 것과 같은 M-사이클에 TMA 쓰기가 실행되면,
이전 값이 TIMA로 전송됩니다.

## FF07 — `TAC`: 타이머 제어 {#ff07--tac-timer-control}

{{#bits 8 >
	"TAC" 2:"활성화" 1-0:"클럭 선택"
}}

- **활성화**: `TIMA`를 증가시킬지 제어합니다.
  `DIV`는 이 비트와 관계없이 **항상** 증가한다는 점에 주의하세요.
- **클럭 선택**: `TIMA`가 증가하는 주파수를 다음과 같이 제어합니다.
  
  <div class="table-wrapper"><table>
    <thead>
      <tr><th rowspan=2>클럭 선택</th><th rowspan=2>증가 주기</th><th colspan=3>주파수 (Hz)</th></tr>
      <tr><th>DMG, SGB2, 일반 속도 모드의 CGB</th><th>SGB1</th><th>2배속 모드의 CGB</th></tr>
    </thead><tbody>
      <tr><td>00</td><td>256 M-사이클 </td><td>  4096</td><td>  ~4194</td><td>  8192</td></tr>
      <tr><td>01</td><td>4 M-사이클   </td><td>262144</td><td>~268400</td><td>524288</td></tr>
      <tr><td>10</td><td>16 M-사이클  </td><td> 65536</td><td> ~67110</td><td>131072</td></tr>
      <tr><td>11</td><td>64 M-사이클  </td><td> 16384</td><td> ~16780</td><td> 32768</td></tr>
    </tbody>
  </table></div>

이 레지스터에 쓰면 [`TIMA`가 한 번 증가할 수 있다](<Timer_Obscure_Behaviour.md#relation-between-timer-and-divider-register>)는 점에 주의하세요!
