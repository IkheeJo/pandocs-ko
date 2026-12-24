# `halt` {#halt}

`halt`는 실행하면 CPU를 일시 정지시키는 명령어입니다(그동안 [전력 소비가 줄어듭니다](<Reducing_Power_Consumption.md#using-the-halt-instruction>)).
CPU는 인터럽트가 대기 상태가 되는 즉시, 즉 [`IE`](<Interrupts.md#ffff--ie-interrupt-enable>)와
[`IF`](<Interrupts.md#ff0f--if-interrupt-flag>)의 비트 AND가 0이 아니게 되는 즉시 깨어납니다.

가장 흔한 경우는 [`IME`](<Interrupts.md#ime-interrupt-master-enable-flag-write-only>)가
설정되어 있는 경우입니다. 이때는 CPU가 깨어난 뒤, `halt` 다음의 명령어를 실행하기 전에
[인터럽트 핸들러가 평소처럼 호출](<Interrupts.md#interrupt-handling>)됩니다.

`IME`가 설정되어 있지 *않으면*, `halt` 명령어를 처음 실행하는 시점에
대기 중인 인터럽트가 있는지에 따라 두 가지 경우로 나뉩니다.

- 대기 중인 인터럽트가 없으면 `halt`는 평소처럼 실행되고, 인터럽트가
  대기 상태가 되는 즉시 CPU가 정상 실행을 재개합니다. 다만
  `IME`=0이므로 인터럽트는 처리되지 않습니다.
- 대기 중인 인터럽트가 있으면 예상대로 `halt`가 즉시 끝나지만,
  아래에서 설명하는 “`halt` 버그”가 발생합니다.

## `halt` 버그 {#halt-bug}

`IME = 0`이고 `[IE] & [IF] != 0`인 상태에서 `halt` 명령어를 실행하면, `halt` 명령어는 즉시 끝나지만 [`pc`가 정상적으로 증가하지 않습니다](https://github.com/nitro2k01/little-things-gb/tree/main/double-halt-cancel).

대부분의 경우 이 때문에 `halt` 다음의 바이트가 두 번 읽힙니다(그 바이트가 또 다른 `halt` 명령어를 실행하면 이 동작이 반복될 수 있습니다).
하지만 `halt` 바로 다음에 다른 곳으로 점프가 일어나면 동작이 조금 달라집니다. 이런 일은 다음 두 가지 경우에만 가능합니다.

- `halt`가 `ei` 명령어 바로 다음에 오는 경우(`ei`의 효과는 보통 한 명령어만큼 지연되므로, `halt` 시점에 `IME`가 아직 0입니다): 인터럽트가 처리되고 핸들러가 호출되지만, 인터럽트가 `halt`로 돌아오므로 `halt`가 다시 실행되어 또 다른 인터럽트를 기다립니다.
([출처](https://github.com/LIJI32/SameSuite/blob/master/interrupt/ei_delay_halt.asm))
- `halt` 바로 다음에 `rst` 명령어가 오는 경우: `rst` 명령어의 복귀 주소가 그다음 바이트가 아니라 `rst` 자신을 가리킵니다.
  특히 `ret`을 하면 `rst`로 돌아가서 다시 실행하게 됩니다.

버그가 발생하는 `halt` 앞에 `ei`가 있고 뒤에 `rst`가 있으면, 앞쪽이 “이깁니다”.
