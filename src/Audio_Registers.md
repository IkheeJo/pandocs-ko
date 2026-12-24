# 오디오 레지스터 {#audio-registers}

오디오 레지스터의 이름은 `AUDx<prop>` 형식을 따르며, 여기서 `x`는 채널 번호입니다(“전역” 레지스터에서는 생략).
많은 레지스터가 공통된 속성을 가지므로, 간단히 하기 위해 예컨대 `AUD*ENV`로 `AUD1ENV`, `AUD2ENV`, `AUD4ENV`를 한꺼번에 가리키는 표기를 자주 사용합니다.

흥미롭게도 각 채널의 제어 레지스터는 다음을 담은 5바이트 `struct`(구조체)로 생각할 수 있습니다.

- `<base> + 0`은 채널별 고유 기능(있는 경우),
- `<base> + 1`은 길이 타이머를 제어,
- `<base> + 2`는 볼륨과 엔벌로프(있는 경우)를 제어,
- `<base> + 3`은 주기를 제어(일부만 제어하는 경우도 있음),
- `<base> + 4`에는 채널의 트리거 비트와 길이 타이머 활성화 비트, 그리고 주기의 나머지 비트가 있음

...하지만 몇 가지 예외가 있습니다.

## 전역 제어 레지스터 {#global-control-registers}

### FF26 — `AUDENA`: 오디오 마스터 제어 {#ff26--audena-audio-master-control}

*과거에는 `NR52`로 알려져 있었습니다.*

{{#bits 8 >
	"AUDENA" 7:"오디오 켜기/끄기" 3:"CH4 켜짐?" 2:"CH3 켜짐?" 1:"CH2 켜짐?" 0:"CH1 켜짐?"
}}

- **오디오 켜기/끄기** (*읽기/쓰기*): APU에 전원을 넣을지를 제어합니다([`LCDC` 비트 7](<LCDC.md#lcdc7--lcd-enable>)과 비슷함).
  APU를 끄면 전력 소비가 줄지만(약 16%), `AUDENA`를 제외한 모든 APU 레지스터가 지워지고 다시 켤 때까지 읽기 전용이 됩니다[^dmg_apu_off].
  하지만 APU를 꺼도 항상 읽고 쓸 수 있는 [웨이브 RAM](<Audio_Registers.md#ff30ff3f--wave-pattern-ram>)이나 [DIV-APU](<Audio_details.md#div-apu>) 카운터에는 영향을 주지 않습니다.

- **CH<var>n</var> 켜짐?** (*읽기 전용*): 이 네 비트로 각 채널이 활성 상태인지 확인할 수 있습니다[^audena_dac].
  많은 에뮬레이터가 그런 것처럼 동작하지만, 이 비트에 써도 채널이 활성화되거나 비활성화되지 **않습니다**.

  채널은 트리거하면 켜집니다[^dac_off].
  다음 중 하나라도 일어나면 채널이 꺼집니다.
    - 채널의 [길이 타이머](<Audio.md#length-timer>)가 활성화되어 있고 만료됨
    - *CH1만 해당*: [주기 스위프](<Audio_Registers.md#ff10--aud1sweep-channel-1-sweep>)가 오버플로됨[^freq_sweep_underflow]
    - [채널의 DAC](<Audio_details.md#dacs>)가 꺼짐

  엔벌로프가 볼륨 0에 도달해도 채널이 꺼지지는 않습니다!

[^dmg_apu_off]: ...그리고 흑백 모델에서는 (`AUD*LEN`의) 길이 타이머도 제외됩니다.
[^audena_dac]: 실제로는 채널의 *생성* 회로 상태만 보고되며, [DAC](<Audio_details.md#dacs>)의 상태는 보고되지 않습니다.
               다만 채널은 해당 DAC가 켜져 있을 때만 켜질 수 있습니다.
[^dac_off]: [채널의 DAC](<Audio_details.md#dacs>)가 꺼져 있으면 트리거하려고 해도 효과가 없으며 채널이 켜지지 않습니다.
[^freq_sweep_underflow]: 주기 스위프는 정상적으로는 언더플로될 수 없으므로, “감소하는” 스위프(`AUD1SWEEP` 비트 3이 1)는 채널을 끌 수 없습니다.

### FF25 — `AUDTERM`: 사운드 패닝 {#ff25--audterm-sound-panning}

*과거에는 `NR51`로 알려져 있었습니다.*

각 채널을 완전히 왼쪽, 가운데, 완전히 오른쪽으로 보내거나 아예 무시할 수 있습니다.

{{#bits 8 >
	"AUDTERM" 7:"CH4 왼쪽" 6:"CH3 왼쪽" 5:"CH2 왼쪽" 4:"CH1 왼쪽" 3:"CH4 오른쪽" 2:"CH3 오른쪽" 1:"CH2 오른쪽" 0:"CH1 오른쪽"
}}

비트를 1로 설정하면 그 채널이 선택한 출력으로 나갑니다.

[DAC](<Audio_details.md#dacs>)가 활성화된 채널을 선택하거나 선택 해제하면 [팝 노이즈가 발생합니다](<Audio_details.md#mixer>).

### FF24 — `AUDVOL`: 마스터 볼륨 및 VIN 패닝 {#ff24--audvol-master-volume--vin-panning}

*과거에는 `NR50`으로 알려져 있었습니다.*

{{#bits 8 >
	"AUDTERM" 7:"VIN 왼쪽" 6-4:"왼쪽 볼륨" 3:"VIN 오른쪽" 2-0:"오른쪽 볼륨"
}}

- **VIN 왼쪽/오른쪽**: [`AUDTERM`](<Audio_Registers.md#ff25--audterm-sound-panning>)의 비트와 똑같이 동작합니다. 외부 사운드 하드웨어를 사용하지 않는다면 0으로 설정해야 합니다.
- **왼쪽/오른쪽 볼륨**: 마스터 볼륨, 즉 각 출력을 얼마나 증폭할지 지정합니다.

  값 0은 볼륨 1(아주 작음)로, 값 7은 볼륨 8(볼륨 감소 없음)로 취급됩니다.
  중요한 점은 증폭기가 무음이 아닌 입력을 **절대 완전히 음소거하지 않는다**는 것입니다.

## 사운드 채널 1 — 주기 스위프가 있는 펄스 {#sound-channel-1--pulse-with-period-sweep}

### FF10 — `AUD1SWEEP`: 채널 1 스위프 {#ff10--aud1sweep-channel-1-sweep}

*과거에는 `NR10`으로 알려져 있었습니다.*

이 레지스터는 CH1의 주기 스위프 기능을 제어합니다.

{{#bits 8 >
	"AUD1SWEEP"  6-4:"속도" 3:"방향" 2-0:"개별 스텝";
}}

- **속도**(pace): 스위프 “반복”이 얼마나 자주 일어날지를 128 Hz 틱[^div_apu](7.8 ms) 단위로 정합니다.
  이 필드에 쓴 값은 스위프 반복이 완료되거나 채널이 [(다시) 트리거](<Audio.md#triggering>)될 때까지 하드웨어가 다시 읽지 않습니다.

  하지만 이 필드에 `0`을 쓰면 반복이 즉시 비활성화되며(아래 참조), 다른 값으로 설정하는 즉시 다시 로드됩니다.
- **방향**: `0` = 더하기(주기 증가); `1` = 빼기(주기 감소)
- **개별 스텝**: 반복할 때마다 현재 주기 <math><msub><mi>L</mi><mi>t</mi></msub></math>로부터 새 주기 <math><msub><mi>L</mi><mrow><mi>t</mi><mo>+</mo><mn>1</mn></mrow></msub></math>을 다음과 같이 계산합니다.

  <math display="block">
    <msub><mi>L</mi><mrow><mi>t</mi><mo>+</mo><mn>1</mn></mrow></msub> <mo>=</mo> <msub><mi>L</mi><mi>t</mi></msub> <mo>±</mo> <mfrac><msub><mi>L</mi><mi>t</mi></msub><msup><mn>2</mn><mi>step</mi></msup></mfrac>
  </math>

스위프가 반복될 때마다 [`AUD1LOW`](<Audio_Registers.md#ff13--aud1low-channel-1-period-low-write-only>)와 [`AUD1HIGH`](<Audio_Registers.md#ff14--aud1high-channel-1-period-high--control>)의 주기가 변경되어 다시 써집니다.

더하기 모드에서 주기 값이 오버플로되면(즉 <math><msub><mi>L</mi><mrow><mi>t</mi><mo>+</mo><mn>1</mn></mrow></msub></math>이 $7FF보다 크면) 대신 채널이 꺼집니다.
<var>속도</var>가 0이어서 **스위프 반복이 비활성화되어 있어도 이 일은 일어납니다**.

주기가 한 번이라도 0이 되면 주기 스위프로는 결코 바꿀 수 없다는 점에 주의하세요.
같은 이유로 주기 스위프는 주기를 언더플로시킬 수 없습니다(언더플로되면 채널이 꺼질 것입니다).

[^div_apu]: [`DIV`에 쓰지 않는 한](<Audio_details.md#div-apu>) 그렇습니다.

### FF11 — `AUD1LEN`: 채널 1 길이 타이머 및 듀티 사이클 {#ff11--aud1len-channel-1-length-timer--duty-cycle}

*과거에는 `NR11`로 알려져 있었습니다.*

이 레지스터는 채널의 [길이 타이머](<Audio.md#length-timer>)와 [듀티 사이클](https://en.wikipedia.org/wiki/Duty_cycle)(low인 시간과 high인 시간의 비율)을 제어합니다.
선택한 듀티 사이클은 위상도 바꾸지만, 다른 채널과 함께 사용하는 경우를 제외하면 그 효과는 거의 느껴지지 않습니다.

<style>
.waveform {
  display: block;
  width: 16rem;
  background-image: repeating-linear-gradient(to right, var(--bg), var(--bg) 1rem, var(--table-alternate-bg) 1rem, var(--table-alternate-bg) 2rem);
  border: 1px solid var(--table-header-bg);
}
.waveform polyline {
  stroke-width: 1px;
  stroke: var(--inline-code-color);
  fill: none;
}
</style>

{{#bits 8 >
	"AUD1LEN"  7-6:"파형 듀티" 5-0:"초기 길이 타이머"
}}

- **듀티 사이클** (*읽기/쓰기*): 출력 파형을 다음과 같이 제어합니다.

  값 (이진수) | 듀티 사이클 | 파형
  --------------:|:----------:|--------------------------
   00            |   12.5 %   | <svg viewBox="0 -1 80 12" preserveAspectRatio="xMidYMid meet" class="waveform"><polyline points="0,0 35,0 35,10 40,10 40,0 75,0 75,10 80,10 80,0"/></svg>
   01            |   25 %     | <svg viewBox="0 -1 80 12" preserveAspectRatio="xMidYMid meet" class="waveform"><polyline points="0,10 5,10 5,0 35,0 35,10 45,10 45,0 75,0 75,10 80,10"/></svg>
   10            |   50 %     | <svg viewBox="0 -1 80 12" preserveAspectRatio="xMidYMid meet" class="waveform"><polyline points="0,10 5,10 5,0 25,0 25,10 45,10 45,0 65,0 65,10 80,10"/></svg>
   11            |   75 %     | <svg viewBox="0 -1 80 12" preserveAspectRatio="xMidYMid meet" class="waveform"><polyline points="0,0 5,0 5,10 35,10 35,0 45,0 45,10 75,10 75,0 80,0"/></svg>

  참고로 듀티 사이클 25 %와 75 % 설정은 귀로 구별할 수 없습니다.
- **초기 길이 타이머** (*쓰기 전용*): 이 필드의 값이 클수록 [채널이 끊기기까지의 시간이 짧아집니다](<Audio.md#length-timer>).

### FF12 — `AUD1ENV`: 채널 1 볼륨 및 엔벌로프 {#ff12--aud1env-channel-1-volume--envelope}

*과거에는 `NR12`로 알려져 있었습니다.*

이 레지스터는 펄스의 “high” 부분의 디지털 진폭과, 그 설정에 적용되는 스위프를 제어합니다.

{{#bits 8 >
	"AUD1ENV" 7-4:"초기 볼륨" 3:"엔벌로프 방향" 2-0:"스위프 속도"
}}

- **초기 볼륨**: 채널이 처음에 얼마나 큰 소리를 내는지 정합니다. 이 비트들은 읽을 수 있지만, 엔벌로프 기능이 이 값을 갱신하지는 **않는다**는 점에 주의하세요!
- **엔벌로프 방향**: 엔벌로프의 방향. `0` = 시간이 지나면서 볼륨 감소, `1` = 시간이 지나면서 볼륨 증가.
- **스위프 속도**: 엔벌로프는 64 Hz로 틱이 발생하며, <var>스위프 속도</var>만큼의 틱마다 채널의 엔벌로프가 (비트 3에 따라) 증가하거나 감소합니다. 0으로 설정하면 엔벌로프가 비활성화됩니다.

이 레지스터의 비트 3-7을 모두 0으로 설정하면(초기 볼륨 = 0, 엔벌로프 = 감소) DAC가 꺼지고(따라서 채널도 꺼짐), [팝 노이즈가 발생할 수 있습니다](<Audio_details.md#mixer>).

:::warning

채널이 켜져 있는 동안 이 레지스터에 쓰면, 그 후 채널을 다시 트리거해야 합니다.
쓰기로 채널이 꺼지는 경우에는 다시 트리거할 필요가 없습니다(해도 아무 일도 일어나지 않습니다).

:::

### FF13 — `AUD1LOW`: 채널 1 주기 하위 \[쓰기 전용\] {#ff13--aud1low-channel-1-period-low-write-only}

*과거에는 `NR13`으로 알려져 있었습니다.*

이 레지스터는 채널의 11비트 “[주기 값](<Audio.md#frequency>)” 중 하위 8비트를 저장합니다.
상위 3비트는 `AUD1HIGH`의 하위 3비트에 저장됩니다.

펄스 채널과 웨이브 채널의 주기 디바이더는 증가하는 카운터입니다.
클럭될 때마다 값이 1씩 증가하며, **오버플로되면**(이미 2047, 즉 $7FF일 때 클럭되면) **`AUD1LOW`와 `AUD1HIGH`의 내용으로 값이 설정됩니다**.
즉 주기의 값을 11비트 2의 보수로 나타낸 *음수*로 취급합니다.
레지스터의 주기 값이 클수록 실제 주기는 짧아지고 주파수는 높아집니다.
예를 들면 다음과 같습니다.

- 주기 값 $500은 -$300, 즉 입력 768사이클당 샘플 1개를 의미합니다.
- 주기 값 $740은 -$C0, 즉 입력 192사이클당 샘플 1개를 의미합니다.

펄스 채널의 주기 디바이더는 1048576 Hz, 즉 4도트마다 한 번 클럭되며, 파형의 길이는 8샘플입니다.
따라서 샘플 레이트는 <math><mfrac><mn>1048576</mn><mrow><mn>2048</mn><mo>-</mo><mi>주기_값</mi></mrow></mfrac></math> Hz이고,
그 결과 음의 주파수는 <math><mfrac><mn>131072</mn><mrow><mn>2048</mn><mo>-</mo><mi>주기_값</mi></mrow></mfrac></math> Hz가 됩니다.

- 주기 값 $500은 -$300, 즉 입력 768사이클당 샘플 1개  
  즉 (1048576 ÷ 768) = 1365.3 Hz 샘플 레이트  
  즉 (1048576 ÷ 768 ÷ 8) = 170.67 Hz 음 주파수
- 주기 값 $740은 -$C0, 즉 입력 192사이클당 샘플 1개  
  즉 (1048576 ÷ 192) = 5461.3 Hz 샘플 레이트  
  즉 (1048576 ÷ 192 ÷ 8) = 682.67 Hz 음 주파수

주기 값 $740은 $500보다 높은 주파수를 만듭니다.
주기 값 $740이 $500의 네 배는 아니지만, ($800 - $740) 즉 192가 ($800 - $500) 즉 768의 4분의 1이므로, $740의 주파수는 $500의 네 배, 즉 두 옥타브 높습니다.

:::warning 지연

(`AUD1LOW`나 `AUD1HIGH`에 써서) 주기를 바꾸면 현재 “샘플”이 끝난 후에야 적용됩니다. 위의 설명을 참조하세요.
([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_1/channel_1_freq_change.asm))

:::

### FF14 — `AUD1HIGH`: 채널 1 주기 상위 및 제어 {#ff14--aud1high-channel-1-period-high--control}

*과거에는 `NR14`로 알려져 있었습니다.*

{{#bits 8 >
	"AUD1HIGH" 7:"트리거" 6:"길이 활성화" 2-0:"주기"
}}

- **트리거** (*쓰기 전용*): 이 비트가 1인 값을 `AUD1HIGH`에 쓰면 채널이 [트리거](<Audio.md#triggering>)되어
  다음과 같은 일이 일어납니다.
  * Ch1이 활성화됩니다.
  * 길이 타이머가 만료되었다면 리셋됩니다.
  * 주기 디바이더가 `AUD1LOW`와 `AUD1HIGH`의 내용으로 설정됩니다.
  * 엔벌로프 타이머가 리셋됩니다.
  * 볼륨이 `AUD1ENV`의 초기 볼륨으로 설정됩니다.
  * 스위프가 [몇 가지 일](<Audio_details.md#pulse-channel-with-sweep-ch1>)을 수행합니다.

- **[길이](<Audio.md#length-timer>) 활성화** (*읽기/쓰기*): 이 레지스터에 쓰는 즉시 적용됩니다.
- **주기** (*쓰기 전용*): 주기 값의 상위 3비트. 하위 8비트는 [`AUD1LOW`](<Audio_Registers.md#ff13--aud1low-channel-1-period-low-write-only>)에 저장됩니다.

## 사운드 채널 2 — 펄스 {#sound-channel-2--pulse}

이 사운드 채널은 채널 1과 똑같이 동작하지만, 주기 스위프가 없습니다(따라서 [`AUD1SWEEP`](<Audio_Registers.md#ff10--aud1sweep-channel-1-sweep>)에 해당하는 레지스터도 없음).
해당하는 CH1 레지스터를 참조하세요.
- `AUD2LEN` (\$FF16) → [`AUD1LEN`](<Audio_Registers.md#ff11--aud1len-channel-1-length-timer--duty-cycle>)
- `AUD2ENV` (\$FF17) → [`AUD1ENV`](<Audio_Registers.md#ff12--aud1env-channel-1-volume--envelope>)
- `AUD2LOW` (\$FF18) → [`AUD1LOW`](<Audio_Registers.md#ff13--aud1low-channel-1-period-low-write-only>)
- `AUD2HIGH` (\$FF19) → [`AUD1HIGH`](<Audio_Registers.md#ff14--aud1high-channel-1-period-high--control>)

## 사운드 채널 3 — 웨이브 출력 {#sound-channel-3--wave-output}

다른 채널은 생성하는 파형을 제한적으로만 제어할 수 있지만, 이 채널은 어떤 파형이든 출력할 수 있습니다.
그래서 “임의 파형”(voluntary wave) 채널이라고 부르기도 합니다.

파형의 “길이”는 각각 4비트인 “샘플” 32개로 고정되어 있지만, 읽는 속도는 조절할 수 있습니다.
반복되는 패턴을 넣거나, 각 샘플을 두 번씩 넣고 읽는 속도를 두 배로 해서 파형을 “짧게” 만들 수 있습니다.
버퍼 전체를 읽자마자 새 파형을 로드해서 파형의 길이를 인위적으로 “늘리는” 것도 가능하며, 이 방법은 본격적인 샘플 재생에 쓰이기도 합니다.

### FF1A — `AUD3ENA`: 채널 3 DAC 활성화 {#ff1a--aud3ena-channel-3-dac-enable}

*과거에는 `NR30`으로 알려져 있었습니다.*

이 레지스터는 CH3의 [DAC](<Audio_details.md#dacs>)를 제어합니다.
다른 채널과 마찬가지로 DAC를 끄면 채널도 즉시 꺼집니다.

{{#bits 8 >
	"AUD3ENA" 7:"DAC 켜기/끄기"
}}

[웨이브 RAM](<Audio_Registers.md#ff30ff3f--wave-pattern-ram>)에 접근할 때 생기는 문제를 피하기 위해, 쓰기 직전에 DAC를 끄는 경우가 많습니다. 자세한 내용은 아래를 참조하세요.

DAC를 끄면 [팝 노이즈가 발생할 수 있습니다](<Audio_details.md#mixer>).

### FF1B — `AUD3LEN`: 채널 3 길이 타이머 \[쓰기 전용\] {#ff1b--aud3len-channel-3-length-timer-write-only}

*과거에는 `NR31`로 알려져 있었습니다.*

이 레지스터는 채널의 [길이 타이머](<Audio.md#length-timer>)를 제어합니다.

{{#bits 8 >
	"AUD3LEN" 7-0:"초기 길이 타이머"
}}

[길이 타이머](<Audio.md#length-timer>)의 값이 클수록 채널이 끊기기까지의 시간이 짧아집니다.

### FF1C — `AUD3LEVEL`: 채널 3 출력 레벨 {#ff1c--aud3level-channel-3-output-level}

*과거에는 `NR32`로 알려져 있었습니다.*

이 채널에는 다른 세 채널에 있는 엔벌로프 기능이 없으며, 볼륨 제어도 훨씬 거칩니다.

{{#bits 8 >
	"AUD3LEVEL" 6-5:"출력 레벨"
}}

- **출력 레벨**: 채널의 볼륨을 다음과 같이 제어합니다.

  비트 6-5 (이진수) | 출력 레벨
  -----------------:|--------------
     00             | 음소거 (소리 없음)
     01             | 볼륨 100% (웨이브 RAM에서 읽은 샘플을 그대로 사용)
     10             |  볼륨 50% (웨이브 RAM에서 읽은 샘플을 오른쪽으로 한 번 시프트)
     11             |  볼륨 25% (웨이브 RAM에서 읽은 샘플을 오른쪽으로 두 번 시프트)

### FF1D — `AUD3LOW`: 채널 3 주기 하위 \[쓰기 전용\] {#ff1d--aud3low-channel-3-period-low-write-only}

*과거에는 `NR33`으로 알려져 있었습니다.*

이 레지스터는 채널의 11비트 “[주기 값](<Audio.md#frequency>)” 중 하위 8비트를 저장합니다.
상위 3비트는 `AUD3HIGH`의 하위 3비트에 저장됩니다.

웨이브 채널의 주기 디바이더는 2097152 Hz, 즉 2도트마다 한 번 클럭되며, 파형의 길이는 32샘플입니다.
따라서 샘플 레이트는 <math><mfrac><mn>2097152</mn><mrow><mn>2048</mn><mo>-</mo><mi>주기_값</mi></mrow></mfrac></math> Hz이고,
그 결과 음의 주파수는 <math><mfrac><mn>65536</mn><mrow><mn>2048</mn><mo>-</mo><mi>주기_값</mi></mrow></mfrac></math> Hz가 됩니다.

- 주기 값 $500은 -$300, 즉 입력 768사이클당 샘플 1개  
  즉 (2097152 ÷ 768) = 2730.7 Hz 샘플 레이트  
  즉 (2097152 ÷ 768 ÷ 32) = 85.333 Hz 음 주파수
- 주기 값 $740은 -$C0, 즉 입력 192사이클당 샘플 1개  
  즉 (2097152 ÷ 192) = 10923 Hz 샘플 레이트  
  즉 (2097152 ÷ 192 ÷ 32) = 341.33 Hz 음 주파수

주기 값이 같으면 웨이브 채널의 음 주파수는 일반적으로 펄스 채널의 절반, 즉 한 옥타브 낮습니다.

:::warning 지연

(`AUD3LOW`나 `AUD3HIGH`에 써서) 주기를 바꾸면 다음번에 웨이브 RAM을 읽은 후에야 적용됩니다.
([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_freq_change_delay.asm))

:::

### FF1E — `AUD3HIGH`: 채널 3 주기 상위 및 제어 {#ff1e--aud3high-channel-3-period-high--control}

*과거에는 `NR34`로 알려져 있었습니다.*

{{#bits 8 >
	"AUD3HIGH" 7:"트리거" 6:"길이 활성화" 2-0:"주기"
}}

- **트리거** (*쓰기 전용*): 이 비트가 1인 값을 `AUD3HIGH`에 쓰면 채널이 [트리거](<Audio.md#triggering>)되어
  다음과 같은 일이 일어납니다.
  * Ch3이 활성화됩니다.
  * 길이 타이머가 만료되었다면 리셋됩니다.
  * 주기 디바이더가 `AUD3LOW`와 `AUD3HIGH`의 내용으로 설정됩니다.
  * 볼륨이 `AUD3LEVEL`의 초기 볼륨으로 설정됩니다.
  * 웨이브 RAM 인덱스가 리셋되지만, 버퍼가 다시 채워지지는 *않습니다*.

    :::warning 재트리거 주의

    흑백 기종에서만, CH3이 웨이브 RAM에서 바이트를 읽으려는 순간에 다시 트리거하면 웨이브 RAM이 대체로 예측할 수 없는 방식으로 손상됩니다.

    :::

    :::warning 재생 지연

    웨이브 채널을 트리거해도 웨이브 RAM이 바로 재생되기 시작하지는 않습니다. 대신 채널이 다음 샘플을 읽을 때까지 *마지막으로* 읽은 샘플(APU가 꺼져 있으면 0으로 리셋됨)이 출력됩니다.
    ([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_delay.asm))

    :::

- **[길이](<Audio.md#length-timer>) 활성화** (*읽기/쓰기*): 이 레지스터에 쓰는 즉시 적용됩니다.
- **주기** (*쓰기 전용*): 주기 값의 상위 3비트. 하위 8비트는 [`AUD3LOW`](<Audio_Registers.md#ff1d--aud3low-channel-3-period-low-write-only>)에 저장됩니다.

### FF30–FF3F — 웨이브 패턴 RAM {#ff30ff3f--wave-pattern-ram}

웨이브 RAM은 16바이트이며, 각 바이트에는 4비트 “샘플”이 두 개씩 들어 있습니다.

CH3은 재생하면서 웨이브 RAM을 왼쪽에서 오른쪽으로, 상위 니블부터 읽습니다.
즉 $FF30의 상위 니블, $FF30의 하위 니블, $FF31의 상위 니블 순서입니다.

:::warning 접근 순서

CH3을 시작하면 처음 읽는 샘플은 상위 니블이 아니라 인덱스 *1*, 즉 첫 번째 바이트의 하위 니블입니다.
([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_first_sample.asm))

:::

CH3이 **활성** 상태일 때(즉 재생 중일 때) 웨이브 RAM에 접근하면 오동작합니다.

- AGB에서는 읽기가 $FF를 반환하고 쓰기는 무시됩니다. ([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_wave_ram_locked_write.asm))
- 흑백 기종에서는 CH3이 접근하는 것과 같은 사이클에만 웨이브 RAM에 접근할 수 있습니다.
  그 외에는 읽기가 $FF를 반환하고 쓰기는 무시됩니다.
- 다른 기종에서는 CH3이 현재 읽고 있는 바이트에 접근하게 됩니다[^wave_access]. 즉 CH3이 처음 두 샘플 중 하나를 읽고 있으면, 어떤 주소를 사용하든 CPU는 실제로 $FF30에 접근합니다. ([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_wave_ram_locked_write.asm))

채널이 활성 상태가 아니라면 DAC가 켜져 있어도 웨이브 RAM에 정상적으로 접근*할 수 있습니다*. ([출처](https://github.com/LIJI32/SameSuite/blob/master/apu/channel_3/channel_3_wave_ram_dac_on_rw.asm))
이는 [믹서가 DAC가 항상 활성화된 것처럼 동작하는](<Audio_details.md#game-boy-advance-audio>) GBA에서 특히 중요합니다.

[^wave_access]: 원리는 이렇습니다. 웨이브 RAM은 16바이트 메모리 버퍼이며, 재생 중에는 이 16바이트 중 어느 것에 접근할지 고를 때 CH3이 CPU보다 우선합니다.
                그래서 CPU 입장에서는 주소와 관계없이 웨이브 RAM에서 같은 바이트가 읽힙니다.

## 사운드 채널 4 — 노이즈 {#sound-channel-4--noise}

이 채널은 백색 잡음[^not_white]을 출력하는 데 사용하며, 두 레벨 사이에서 진폭을 꽤 빠르게 무작위로 전환하는 방식으로 만듭니다.

주파수를 조정해 노이즈가 더 “거칠게”(낮은 주파수) 또는 더 “부드럽게”(높은 주파수) 들리게 할 수 있습니다.

출력 레벨을 전환하는 무작위 함수도 조작할 수 있습니다.
특정 설정에서는 파형이 더 규칙적이 되어 노이즈보다 펄스에 가깝게 들립니다.

[^not_white]: 기본적으로 백색 잡음에 가깝게 들리지만, 조작해서 다르게 들리게 할 수 있습니다.

### FF20 — `AUD4LEN`: 채널 4 길이 타이머 \[쓰기 전용\] {#ff20--aud4len-channel-4-length-timer-write-only}

*과거에는 `NR41`로 알려져 있었습니다.*

이 레지스터는 채널의 [길이 타이머](<Audio.md#length-timer>)를 제어합니다.

{{#bits 8 >
	"AUD4LEN" 5-0:"초기 길이 타이머"
}}

[길이 타이머](<Audio.md#length-timer>)의 값이 클수록 채널이 끊기기까지의 시간이 짧아집니다.

### FF21 — `AUD4ENV`: 채널 4 볼륨 및 엔벌로프 {#ff21--aud4env-channel-4-volume--envelope}

*과거에는 `NR42`로 알려져 있었습니다.*

이 레지스터는 [`AUD1ENV`](<Audio_Registers.md#ff12--aud1env-channel-1-volume--envelope>)와 똑같이 동작하므로 그 설명을 참조하세요.

### FF22 — `AUD4POLY`: 채널 4 주파수 및 무작위성 {#ff22--aud4poly-channel-4-frequency--randomness}

*과거에는 `NR43`으로 알려져 있었습니다.*

이 레지스터로 진폭이 무작위로 전환되는 방식을 제어할 수 있습니다.

{{#bits 8 >
	"AUD4POLY" 7-4:"클럭 시프트" 3:"LFSR 폭" 2-0:"클럭 디바이더"
}}

- **클럭 시프트**: 아래의 주파수 공식을 참조하세요.
- **[LFSR](<Audio_details.md#noise-channel-ch4>) 폭**: `0` = 15비트, `1` = 7비트(더 규칙적인 출력, 일부 주파수는 노이즈보다 펄스에 가깝게 들림).

  :::warning LFSR 잠김 현상

  LFSR이 [특정한 상태](<Audio_details.md#noise-channel-ch4>)에 있을 때 15비트 모드에서 7비트 모드로 전환하면 LFSR이 “잠겨” CH4가 사실상 무음이 될 수 있습니다. CH4를 다시 트리거하면 LFSR이 리셋되므로 이를 피할 수 있습니다.

  :::
- **클럭 디바이더**: 아래의 주파수 공식을 참조하세요.
  <var>디바이더</var> = 0은 <var>디바이더</var> = 0.5로 취급된다는 점에 주의하세요.

LFSR이 클럭되는 주파수는 <math><mfrac><mn>262144</mn><mrow><mi>디바이더</mi><mo>×</mo><msup><mn>2</mn><mi>시프트</mi></msup></mrow></mfrac></math> Hz입니다. 단, <var>시프트</var>가 14나 15이면 채널이 전혀 클럭되지 않습니다.

밀려 나온 비트가 0이면 채널은 0을 내보내고, 그렇지 않으면 `AUD4ENV`에서 선택한 볼륨을 내보냅니다.

### FF23 — `AUD4GO`: 채널 4 제어 {#ff23--aud4go-channel-4-control}

*과거에는 `NR44`로 알려져 있었습니다.*

{{#bits 8 >
	"AUD4GO" 7:"트리거" 6:"길이 활성화"
}}

- **트리거** (*쓰기 전용*): 이 비트가 1인 값을 `AUD4GO`에 쓰면 채널이 [트리거](<Audio.md#triggering>)되어
  다음과 같은 일이 일어납니다.
  * Ch4가 활성화됩니다.
  * 길이 타이머가 만료되었다면 리셋됩니다.
  * 엔벌로프 타이머가 리셋됩니다.
  * 볼륨이 `AUD4ENV`의 초기 볼륨으로 설정됩니다.
  * [LFSR 비트](<Audio_details.md#noise-channel-ch4>)가 리셋됩니다.

- **[길이](<Audio.md#length-timer>) 활성화** (*읽기/쓰기*): 이 레지스터에 쓰는 즉시 적용됩니다.
