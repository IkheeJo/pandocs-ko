# VRAM으로의 DMA 전송 {#dma-transfers-to-vram}

GBC에는 CPU보다 훨씬 빠르게 16바이트 단위로 데이터를 VRAM에 복사할 수 있는 시스템이 추가되었습니다.
이 전송은 한꺼번에 하거나(“GDMA”), HBlank마다 16바이트씩 할 수 있습니다(“HDMA”).

## 원본과 대상 {#source-and-destination}

GBC는 내부에 16비트 주소 두 개(원본과 대상)를 가지고 있으며, 이 레지스터들로 주소 하나의 절반씩을 갱신할 수 있습니다.
특히 내부 주소는 전송 중에 갱신되며(중간 갱신은 HDMA 중에만 관찰할 수 있음), 전송이 완료된 후에도 유지됩니다([테스트 ROM][gdma_cont]).

### FF51–FF52 — `VDMA_SRC_HIGH`, `VDMA_SRC_LOW` (CGB 모드 전용): VRAM DMA 원본 주소 \[쓰기 전용\] {#ff51ff52--vdma_src_high-vdma_src_low-cgb-mode-only-vram-dma-source-address-write-only}

*과거에는 각각 `HDMA1`과 `HDMA2`로 알려져 있었습니다.*

ROM, SRAM 또는 WRAM을 가리켜야 합니다. 즉 $0000–7FF0 또는 $A000–DFF0 범위여야 합니다.
\[참고: 에코 RAM, OAM, FEXX, IO, HRAM에서는 아직 테스트되지 않았습니다\].
VRAM에 있는 원본 주소를 지정하려고 하면 쓰레기 데이터가 복사됩니다.

이 주소의 하위 4비트는 무시되며 0으로 취급됩니다.

:::warning 뱅크 전환 주의

원본 주소가 뱅크로 전환되는 영역(예: $D000-DFFF)에 있으면, 그 영역의 활성 뱅크에서 데이터를 읽습니다.
따라서 HDMA가 읽고 있는 영역의 활성 뱅크를 바꾸는 것은 위험합니다!

:::

### FF53–FF54 — `VDMA_DEST_HIGH`, `VDMA_DEST_LOW` (CGB 모드 전용): VRAM DMA 대상 주소 \[쓰기 전용\] {#ff53ff54--vdma_dest_high-vdma_dest_low-cgb-mode-only-vram-dma-destination-address-write-only}

*과거에는 각각 `HDMA3`과 `HDMA4`로 알려져 있었습니다.*

이 두 레지스터는 데이터를 복사할 8000-9FF0 안의 주소를 지정합니다.
이 주소의 하위 4비트는 무시되며 0으로 취급됩니다.
상위 4비트는 전송 중에 무시되지만 계속 증가하며, 오버플로되면 전송이 중단됩니다(이 경우 레지스터의 상태는 아직 [조사가 필요합니다](https://github.com/gbdev/pandocs/issues/364)).

:::warning 뱅크 전환 주의

데이터는 바이트가 복사되는 시점에 [`VBK`]로 선택된 VRAM 뱅크에 써집니다.
따라서 HDMA가 실행되는 동안 `VBK`에 쓰는 것은 위험합니다!

:::

## FF55 — `VDMA_LEN` (CGB 모드 전용): VRAM DMA 길이/모드/시작 {#ff55--vdma_len-cgb-mode-only-vram-dma-lengthmodestart}

*과거에는 `HDMA5`로 알려져 있었습니다.*

(비 CGB 모드에서 이 레지스터는 항상 \$FF로 읽힙니다.)

{{#bits 8 >
  "VDMA_LEN (읽기)" 7:"활성" 6-0:"남은 길이";
	"VDMA_LEN (쓰기)" 7:"모드" 6-0:"길이"
}}

- **활성**: HDMA가 진행 중인지 나타냅니다. `0` = 예, `1` = 아니요.
- **모드**: GDMA(`0`)와 HDMA(`1`) 중에서 선택합니다. 아래 참조.
- **길이**: 16바이트 블록 수에서 1을 뺀 값(따라서 `$00` = 16바이트부터 `$7F` = 128 × 16바이트까지).

이 레지스터에 쓰면 즉시 전송이 시작됩니다.

### 비트 7 = 0: 범용 DMA {#bit-7--0-general-purpose-dma}

이 모드는 모든 것을 한꺼번에 전송합니다. 따라서 CPU와 똑같은 접근 제한(특히 VRAM)을 받으므로, LCD가 꺼져 있거나 VBlank일 때, 또는 충분히 짧은 전송이라면 HBlank / OAM 스캔일 때만 사용하기에 적합합니다(아래의 [타이밍 정보](<VDMA.md#transfer-timings>) 참조).

전송 중에는(즉 `VDMA_LEN`에 쓰는 즉시) CPU가 일시 정지됩니다.
완료된 후 `VDMA_LEN`을 읽으면 $FF가 반환됩니다.

### 비트 7 = 1: HBlank DMA {#bit-7--1-hblank-dma}

이 모드는 HBlank가 시작될 때마다 16바이트 블록 하나를 복사합니다. 따라서 지정한 모든 블록을 쓰고 전송이 자동으로 끝날 때까지, 스캔라인 0부터 143까지 각각 16바이트씩 복사되고 VBlank 중에는 복사되지 않습니다.
각 복사가 진행되는 동안 CPU는 일시 정지됩니다.

특이한 동작:

- HBlank 중에 HDMA를 시작하면 첫 번째 복사가 즉시 수행됩니다.
- LCD가 꺼져 있을 때 HDMA를 시작하면 복사가 한 번 즉시 수행되고, LCD가 다시 켜질 때까지 더 이상 수행되지 않습니다.
- CPU가 [halt 상태][halted]인 동안에는 전송이 일어날 수 없으며, CPU가 실행을 재개해야만 다시 진행됩니다([테스트 ROM][hdma_halt] 및 [관련 테스트][gambatte_hdma]).

마지막 복사가 끝난 후 `VDMA_LEN`을 읽으면 \$FF가 반환됩니다.
하지만 전송이 진행 중일 때 `VDMA_LEN`을 읽으면 남은 길이(16으로 나누고 1을 뺀 값)가 비트 7이 0인 상태로 반환됩니다.
비트 7이 0인 값을 `VDMA_LEN`에 쓰면 HDMA가 취소되며, `VDMA_LEN`은 복사하지 못하고 남은 블록 수를 (평소의 형식으로) 하위 7비트에 보고하지만 비트 7은 1이 됩니다.

## 전송 타이밍 {#transfer-timings}

각 16바이트 복사는 [현재 CPU 속도][current CPU speed]와 관계없이 8 µs가 걸립니다. 즉 일반 속도 모드에서는 8 M-사이클[\[1\]](imgs/hdma_normal_speed.png), 2배속 모드에서는 16 M-사이클[\[2\]](imgs/hdma_double_speed.png)입니다.
따라서 한 번의 VBlank 동안 최대 2280바이트(타일 142.5개)를 전송할 수 있습니다.

VDMA는 2배속 모드만큼 빠르게 ROM에 접근하므로, 공식 문서에서는 MBC5가 아닌 MBC를 VDMA와 함께 사용하지 말라고 했습니다. 실제로는 현대의 칩이면 응답 시간이 충분히 빠릅니다.

## 요령 {#tricks}

- 전송이 완료된 후 `VDMA_LEN`에 다시 쓰면 128개보다 많은 타일을 전송할 수 있습니다. 다른 레지스터에 다시 쓸 필요는 없습니다.
- 전송을 한 번 수행한 뒤 원본 주소만 리셋하고($F0이 아니었다면 `VDMA_SRC_LOW`만으로 충분) 반복하면, 반복되는 16바이트 패턴으로 VRAM 전체를 채울 수 있습니다.
- 두 HDMA 쓰기 사이에 원본 및/또는 대상을 바꾸거나, 심지어 `VBK`를 바꿔 양쪽 VRAM 뱅크에 쓰는 것도 가능합니다. 하지만 이렇게 하려면 타이밍을 세심하게 맞춰야 하며, 하필 안 좋은 때에 [인터럽트][interrupt]가 발생하면 어긋날 수 있습니다.

## 부팅 시 상태 {#boot-up-state}

TODO: 부트 ROM은 이 레지스터들을 어떤 상태로 남겨 두는가?

[gdma_cont]: https://github.com/LIJI32/SameSuite/blob/f15645fb049a47ea235f6d2c9a033e72d8087901/dma/gbc_dma_cont.asm
[`VBK`]: <CGB_Registers.md#ff4f--vbk-cgb-mode-only-vram-bank>
[halted]: <Reducing_Power_Consumption.md#using-the-halt-instruction>
[hdma_halt]: https://github.com/alloncm/MagenTests#vram-dma-hblank-mode
[gambatte_hdma]: https://github.com/sinamas/gambatte/commit/35d2db5be3a1407194ee163e16a512f31d8828ef#diff-530ad7fa26029a1e58b19f71ef67adb65bd3d402108fe967cf7d87f92f8f4048
[current CPU speed]: <CGB_Registers.md#ff4d--spd-cgb-mode-only-prepare-speed-switch>
[interrupt]: <Interrupts.md#interrupts>
