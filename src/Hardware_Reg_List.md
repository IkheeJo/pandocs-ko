
# 하드웨어 레지스터 {#hardware-registers}

주소    | 이름               | 설명                                                       | 읽기(R) / 쓰기(W) | 모델
-----------|--------------------|-------------------------------------------------------------------|---------------------|-------
$FF00      | [`JOYP`]           | 조이패드                                                            | 혼합               | 전체
$FF01      | [`SB`]             | 시리얼 전송 데이터                                              | R/W                 | 전체
$FF02      | [`SC`]             | 시리얼 전송 제어                                           | R/W                 | 혼합
$FF04      | [`DIV`]            | 디바이더 레지스터                                                  | R/W                 | 전체
$FF05      | [`TIMA`]           | 타이머 카운터                                                     | R/W                 | 전체
$FF06      | [`TMA`]            | 타이머 모듈로                                                      | R/W                 | 전체
$FF07      | [`TAC`]            | 타이머 제어                                                     | R/W                 | 전체
$FF0F      | [`IF`]             | 인터럽트 플래그                                                    | R/W                 | 전체
$FF10      | [`AUD1SWEEP`]      | 사운드 채널 1 스위프                                             | R/W                 | 전체
$FF11      | [`AUD1LEN`]        | 사운드 채널 1 길이 타이머 및 듀티 사이클                         | 혼합               | 전체
$FF12      | [`AUD1ENV`]        | 사운드 채널 1 볼륨 및 엔벌로프                                 | R/W                 | 전체
$FF13      | [`AUD1LOW`]        | 사운드 채널 1 주기 하위                                        | W                   | 전체
$FF14      | [`AUD1HIGH`]       | 사운드 채널 1 주기 상위 및 제어                             | 혼합               | 전체
$FF16      | [`AUD2LEN`]        | 사운드 채널 2 길이 타이머 및 듀티 사이클                         | 혼합               | 전체
$FF17      | [`AUD2ENV`]        | 사운드 채널 2 볼륨 및 엔벌로프                                 | R/W                 | 전체
$FF18      | [`AUD2LOW`]        | 사운드 채널 2 주기 하위                                        | W                   | 전체
$FF19      | [`AUD2HIGH`]       | 사운드 채널 2 주기 상위 및 제어                             | 혼합               | 전체
$FF1A      | [`AUD3ENA`]        | 사운드 채널 3 DAC 활성화                                        | R/W                 | 전체
$FF1B      | [`AUD3LEN`]        | 사운드 채널 3 길이 타이머                                      | W                   | 전체
$FF1C      | [`AUD3LEVEL`]      | 사운드 채널 3 출력 레벨                                      | R/W                 | 전체
$FF1D      | [`AUD3LOW`]        | 사운드 채널 3 주기 하위                                        | W                   | 전체
$FF1E      | [`AUD3HIGH`]       | 사운드 채널 3 주기 상위 및 제어                             | 혼합               | 전체
$FF20      | [`AUD4LEN`]        | 사운드 채널 4 길이 타이머                                      | W                   | 전체
$FF21      | [`AUD4ENV`]        | 사운드 채널 4 볼륨 및 엔벌로프                                 | R/W                 | 전체
$FF22      | [`AUD4POLY`]       | 사운드 채널 4 주파수 및 무작위성                            | R/W                 | 전체
$FF23      | [`AUD4GO`]         | 사운드 채널 4 제어                                           | 혼합               | 전체
$FF24      | [`AUDVOL`]         | 마스터 볼륨 및 VIN 패닝                                       | R/W                 | 전체
$FF25      | [`AUDTERM`]        | 사운드 패닝                                                     | R/W                 | 전체
$FF26      | [`AUDENA`]         | 사운드 켜기/끄기                                                      | 혼합               | 전체
$FF30-FF3F | [웨이브 RAM][Wave RAM]         | 사운드 채널 하나의 파형 저장소                   | R/W                 | 전체
$FF40      | [`LCDC`]           | LCD 제어                                                       | R/W                 | 전체
$FF41      | [`STAT`]           | LCD 상태                                                        | 혼합               | 전체
$FF42      | [`SCY`]            | 뷰포트 Y 위치                                               | R/W                 | 전체
$FF43      | [`SCX`]            | 뷰포트 X 위치                                               | R/W                 | 전체
$FF44      | [`LY`]             | LCD Y 좌표                                                  | R                   | 전체
$FF45      | [`LYC`]            | LY 비교                                                        | R/W                 | 전체
$FF46      | [`DMA`]            | OAM DMA 원본 주소 및 시작                                    | R/W                 | 전체
$FF47      | [`BGP`]            | BG 팔레트 데이터                                                   | R/W                 | DMG
$FF48      | [`OBP0`]           | OBJ 팔레트 0 데이터                                                | R/W                 | DMG
$FF49      | [`OBP1`]           | OBJ 팔레트 1 데이터                                                | R/W                 | DMG
$FF4A      | [`WY`]             | 윈도우 Y 위치                                                 | R/W                 | 전체
$FF4B      | [`WX`]             | 윈도우 X 위치 더하기 7                                          | R/W                 | 전체
$FF4C      | [`SYS`]            | CPU 모드 선택                                                   | 혼합               | CGB
$FF4D      | [`SPD`]            | 속도 전환 준비                                              | 혼합               | CGB
$FF4F      | [`VBK`]            | VRAM 뱅크                                                         | R/W                 | CGB
$FF50      | [`BANK`]           | 부트 ROM 매핑 제어                                          | W                   | 전체
$FF51      | [`VDMA_SRC_HIGH`]  | VRAM DMA 원본 상위                                              | W                   | CGB
$FF52      | [`VDMA_SRC_LOW`]   | VRAM DMA 원본 하위                                               | W                   | CGB
$FF53      | [`VDMA_DEST_HIGH`] | VRAM DMA 대상 상위                                         | W                   | CGB
$FF54      | [`VDMA_DEST_LOW`]  | VRAM DMA 대상 하위                                          | W                   | CGB
$FF55      | [`VDMA_LEN`]       | VRAM DMA 길이/모드/시작                                        | R/W                 | CGB
$FF56      | [`RP`]             | 적외선 통신 포트                                      | 혼합               | CGB
$FF68      | [`BGPI`]      | 배경 색상 팔레트 지정 / 배경 팔레트 인덱스 | R/W                 | CGB
$FF69      | [`BGPD`]      | 배경 색상 팔레트 데이터 / 배경 팔레트 데이터           | R/W                 | CGB
$FF6A      | [`OBPI`]      | OBJ 색상 팔레트 지정 / OBJ 팔레트 인덱스               | R/W                 | CGB
$FF6B      | [`OBPD`]      | OBJ 색상 팔레트 데이터 / OBJ 팔레트 데이터                         | R/W                 | CGB
$FF6C      | [`OPRI`]           | 오브젝트 우선순위 모드                                              | R/W                 | CGB
$FF70      | [`WBK`]            | WRAM 뱅크                                                         | R/W                 | CGB
$FF76      | [`PCM12`]          | 오디오 디지털 출력 1, 2                                       | R                   | CGB
$FF77      | [`PCM34`]          | 오디오 디지털 출력 3, 4                                       | R                   | CGB
$FFFF      | [`IE`]             | 인터럽트 활성화                                                  | R/W                 | 전체

[`JOYP`]: <Joypad_Input.md#ff00--joyp-joypad>
[`SB`]: <Serial_Data_Transfer_(Link_Cable).md#ff01--sb-serial-transfer-data>
[`SC`]: <Serial_Data_Transfer_(Link_Cable).md#ff02--sc-serial-transfer-control>
[`DIV`]: <Timer_and_Divider_Registers.md#ff04--div-divider-register>
[`TIMA`]: <Timer_and_Divider_Registers.md#ff05--tima-timer-counter>
[`TMA`]: <Timer_and_Divider_Registers.md#ff06--tma-timer-modulo>
[`TAC`]: <Timer_and_Divider_Registers.md#ff07--tac-timer-control>
[`IF`]: <Interrupts.md#ff0f--if-interrupt-flag>
[`AUD1SWEEP`]: <Audio_Registers.md#ff10--aud1sweep-channel-1-sweep>
[`AUD1LEN`]: <Audio_Registers.md#ff11--aud1len-channel-1-length-timer--duty-cycle>
[`AUD1ENV`]: <Audio_Registers.md#ff12--aud1env-channel-1-volume--envelope>
[`AUD1LOW`]: <Audio_Registers.md#ff13--aud1low-channel-1-period-low-write-only>
[`AUD1HIGH`]: <Audio_Registers.md#ff14--aud1high-channel-1-period-high--control>
[`AUD2LEN`]: <Audio_Registers.md#sound-channel-2--pulse>
[`AUD2ENV`]: <Audio_Registers.md#sound-channel-2--pulse>
[`AUD2LOW`]: <Audio_Registers.md#sound-channel-2--pulse>
[`AUD2HIGH`]: <Audio_Registers.md#sound-channel-2--pulse>
[`AUD3ENA`]: <Audio_Registers.md#ff1a--aud3ena-channel-3-dac-enable>
[`AUD3LEN`]: <Audio_Registers.md#ff1b--aud3len-channel-3-length-timer-write-only>
[`AUD3LEVEL`]: <Audio_Registers.md#ff1c--aud3level-channel-3-output-level>
[`AUD3LOW`]: <Audio_Registers.md#ff1d--aud3low-channel-3-period-low-write-only>
[`AUD3HIGH`]: <Audio_Registers.md#ff1e--aud3high-channel-3-period-high--control>
[`AUD4LEN`]: <Audio_Registers.md#ff20--aud4len-channel-4-length-timer-write-only>
[`AUD4ENV`]: <Audio_Registers.md#ff21--aud4env-channel-4-volume--envelope>
[`AUD4POLY`]: <Audio_Registers.md#ff22--aud4poly-channel-4-frequency--randomness>
[`AUD4GO`]: <Audio_Registers.md#ff23--aud4go-channel-4-control>
[`AUDVOL`]: <Audio_Registers.md#ff24--audvol-master-volume--vin-panning>
[`AUDTERM`]: <Audio_Registers.md#ff25--audterm-sound-panning>
[`AUDENA`]: <Audio_Registers.md#ff26--audena-audio-master-control>
[Wave RAM]: <Audio_Registers.md#ff30ff3f--wave-pattern-ram>
[`LCDC`]: <LCDC.md#ff40--lcdc-lcd-control>
[`STAT`]: <STAT.md#ff41--stat-lcd-status>
[`SCY`]: <Scrolling.md#ff42ff43--scy-scx-background-viewport-y-position-x-position>
[`SCX`]: <Scrolling.md#ff42ff43--scy-scx-background-viewport-y-position-x-position>
[`LY`]: <STAT.md#ff44--ly-lcd-y-coordinate-read-only>
[`LYC`]: <STAT.md#ff45--lyc-ly-compare>
[`DMA`]: <OAM_DMA_Transfer.md#ff46--dma-oam-dma-source-address--start>
[`BGP`]: <Palettes.md#ff47--bgp-non-cgb-mode-only-bg-palette-data>
[`OBP0`]: <Palettes.md#ff48ff49--obp0-obp1-non-cgb-mode-only-obj-palette-0-1-data>
[`OBP1`]: <Palettes.md#ff48ff49--obp0-obp1-non-cgb-mode-only-obj-palette-0-1-data>
[`WY`]: <Window.md#ff4aff4b--wy-wx-window-y-position-x-position-plus-7>
[`WX`]: <Window.md#ff4aff4b--wy-wx-window-y-position-x-position-plus-7>
[`SYS`]: <CGB_Registers.md#ff4c--sys-cgb-mode-only-cpu-mode-select>
[`SPD`]: <CGB_Registers.md#ff4d--spd-cgb-mode-only-prepare-speed-switch>
[`VBK`]: <CGB_Registers.md#ff4f--vbk-cgb-mode-only-vram-bank>
[`BANK`]: <Power_Up_Sequence.md#power-up-sequence>
[`VDMA_SRC_HIGH`]: <VDMA.md#ff51ff52--vdma_src_high-vdma_src_low-cgb-mode-only-vram-dma-source-address-write-only>
[`VDMA_SRC_LOW`]: <VDMA.md#ff51ff52--vdma_src_high-vdma_src_low-cgb-mode-only-vram-dma-source-address-write-only>
[`VDMA_DEST_HIGH`]: <VDMA.md#ff53ff54--vdma_dest_high-vdma_dest_low-cgb-mode-only-vram-dma-destination-address-write-only>
[`VDMA_DEST_LOW`]: <VDMA.md#ff53ff54--vdma_dest_high-vdma_dest_low-cgb-mode-only-vram-dma-destination-address-write-only>
[`VDMA_LEN`]: <VDMA.md#ff55--vdma_len-cgb-mode-only-vram-dma-lengthmodestart>
[`RP`]: <CGB_Registers.md#ff56--rp-cgb-mode-only-infrared-communications-port>
[`BGPI`]: <Palettes.md#ff68--bgpi-cgb-mode-only-background-palette-index>
[`BGPD`]: <Palettes.md#ff69--bgpd-cgb-mode-only-background-palette-data>
[`OBPI`]: <Palettes.md#ff6aff6b--obpi-obpd-cgb-mode-only-obj-palette-index-obj-palette-data>
[`OBPD`]: <Palettes.md#ff6aff6b--obpi-obpd-cgb-mode-only-obj-palette-index-obj-palette-data>
[`OPRI`]: <CGB_Registers.md#ff6c--opri-cgb-mode-only-object-priority-mode>
[`WBK`]: <CGB_Registers.md#ff70--wbk-cgb-mode-only-wram-bank>
[`PCM12`]: <Audio_details.md#ff76--pcm12-cgb-only-digital-outputs-1--2-read-only>
[`PCM34`]: <Audio_details.md#ff77--pcm34-cgb-only-digital-outputs-3--4-read-only>
[`IE`]: <Interrupts.md#ffff--ie-interrupt-enable>
