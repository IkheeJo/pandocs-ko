# 카트리지 헤더 {#the-cartridge-header}

모든 카트리지에는 주소 범위 `$0100`—`$014F`에 헤더가 있습니다.
카트리지 헤더는 게임 자체와 게임이 실행될 하드웨어에 대해 다음 정보를 제공합니다.

## 0100-0103 — 진입점 {#0100-0103--entry-point}

내장된 [부트 ROM](<Power_Up_Sequence.md#power-up-sequence>)은 닌텐도 로고를 표시한 후 주소 `$0100`으로 점프하며, 여기서 다시 카트리지의 실제 메인 프로그램으로 점프해야 합니다.
대부분의 상용 게임은 이 4바이트 영역을 [`nop` 명령어](https://rgbds.gbdev.io/docs/gbz80.7#NOP)와 그 뒤에 이어지는 [`jp $0150`](https://rgbds.gbdev.io/docs/gbz80.7#JP_n16)으로 채웁니다.

## 0104-0133 — 닌텐도 로고 {#0104-0133--nintendo-logo}

이 영역에는 게임보이를 켤 때 표시되는 비트맵 이미지가 들어 있습니다.
다음 (16진수) 덤프와 일치해야 하며, 그렇지 않으면 [부트 ROM](<Power_Up_Sequence.md#power-up-sequence>)이 게임을 실행하지 않습니다.

```
CE ED 66 66 CC 0D 00 0B 03 73 00 83 00 0C 00 0D
00 08 11 1F 88 89 00 0E DC CC 6E E6 DD DD D9 99
BB BB 67 63 6E 0E EC CC DD DC 99 9F BB B9 33 3E
```

픽셀이 인코딩되는 방식은 다음과 같습니다. ([그림으로 된 추가 설명](https://codeberg.org/ISSOtm/gb-bootroms/src/commit/2dce25910043ce2ad1d1d3691436f2c7aabbda00/src/dmg.asm#L259-L269))

- 바이트 `$0104`—`$011B`는 로고의 위쪽 절반을, 바이트 `$011C`–`$0133`은 아래쪽 절반을 인코딩합니다.
- 각 절반에서 니블 하나가 4픽셀을 인코딩합니다(MSB가 가장 왼쪽 픽셀, LSB가 가장 오른쪽 픽셀). 해당 비트가 1이면 픽셀이 켜집니다.
- 4픽셀 “묶음”은 위에서 아래로, 왼쪽에서 오른쪽으로 배치됩니다.
- 마지막으로 흑백 모델은 전체를 2배로 확대합니다(그래서 픽셀이 다소 큼직하게 보입니다).

게임보이의 부팅 절차는 [먼저 로고를 표시한 다음](<Power_Up_Sequence.md#bypass>) 위의 덤프와 일치하는지 확인합니다.
일치하지 않으면 부트 ROM은 **스스로 멈춰 버립니다**.

CGB와 그 이후 모델은 [로고의 위쪽 절반](Power_Up_Sequence.md?highlight=half#behavior)(처음 `$18`바이트)만 확인합니다.

## 0134-0143 — 제목 {#0134-0143--title}

이 바이트들에는 게임의 제목이 대문자 ASCII로 들어 있습니다.
제목이 16자보다 짧으면 나머지 바이트를 `$00`으로 채워야 합니다.

이후의 카트리지에서는 이 영역의 일부가 다른 의미를 가지므로, 실제 제목의 크기가 15자(`$0134`–`$0142`) 또는 11자(`$0134`–`$013E`)로 줄어듭니다. 아래를 참조하세요.

## 013F-0142 — 제조사 코드 {#013f-0142--manufacturer-code}

구형 카트리지에서 이 바이트들은 제목의 일부였습니다(위 참조).
신형 카트리지에서는 (대문자 ASCII로 된) 4자리 제조사 코드가 들어 있습니다.
제조사 코드의 용도는 알려져 있지 않습니다.

## 0143 — CGB 플래그 {#0143--cgb-flag}

구형 카트리지에서 이 바이트는 제목의 일부였습니다(위 참조).
CGB와 그 이후 모델은 이 바이트를 해석해 컬러 모드(“CGB 모드”)를 활성화할지, 흑백 호환 모드(“비 CGB 모드”)로 동작할지 결정합니다.

일반적인 값은 다음과 같습니다.

값 | 의미
------|----------------------------------------------------------------------------------------------------
`$80` | CGB 확장 기능을 지원하지만 흑백 게임보이와도 하위 호환되는 게임
`$C0` | CGB에서만 동작하는 게임 (하드웨어가 비트 6을 무시하므로 실제로는 `$80`과 똑같이 동작함)

비트 7을 설정하면 이 레지스터 값이 [`SYS` 레지스터](<CGB_Registers.md#ff4c--sys-cgb-mode-only-cpu-mode-select>)에 써져 CPU 모드가 설정됩니다.

## 0144–0145 — 신 라이선시 코드 {#01440145--new-licensee-code}

이 영역에는 게임의 퍼블리셔를 나타내는 두 글자 ASCII “라이선시 코드”가 들어 있습니다.
[구 라이선시 코드](<The_Cartridge_Header.md#014b--old-licensee-code>)가 정확히 `$33`일 때만 의미가 있으며(SGB 출시 이후에 만들어진 게임은 사실상 모두 해당), 그렇지 않으면 구 코드를 봐야 합니다.

라이선시 코드의 예:

코드 | 퍼블리셔
-----|-------------------------
`00` | 없음
`01` | [Nintendo Research & Development 1](https://en.wikipedia.org/wiki/Nintendo_Research_%26_Development_1)
`08` | [Capcom](https://en.wikipedia.org/wiki/Capcom)
`13` | [EA (Electronic Arts)](https://en.wikipedia.org/wiki/Electronic_Arts)
`18` | [Hudson Soft](https://en.wikipedia.org/wiki/Hudson_Soft)
`19` | [B-AI](https://www.giantbomb.com/b-ai/3010-8160)
`20` | [KSS](https://en.wikipedia.org/wiki/KSS_(company))
`22` | [Planning Office WADA](https://www.mobygames.com/company/15869/planning-office-wada)
`24` | [PCM Complete](https://www.mobygames.com/company/9489/pcm-complete)
`25` | [San-X](https://en.wikipedia.org/wiki/San-X)
`28` | [Kemco](https://en.wikipedia.org/wiki/Kemco)
`29` | [SETA Corporation](https://en.wikipedia.org/wiki/SETA_Corporation)
`30` | [Viacom](https://en.wikipedia.org/wiki/Viacom_(1952%E2%80%932005))
`31` | [Nintendo](https://en.wikipedia.org/wiki/Nintendo)
`32` | [Bandai](https://en.wikipedia.org/wiki/Bandai)
`33` | [Ocean Software](https://en.wikipedia.org/wiki/Ocean_Software)/[Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment)
`34` | [Konami](https://en.wikipedia.org/wiki/Konami)
`35` | [HectorSoft](https://www.mobygames.com/company/12239/hectorsoft)
`37` | [Taito](https://en.wikipedia.org/wiki/Taito)
`38` | [Hudson Soft](https://en.wikipedia.org/wiki/Hudson_Soft)
`39` | [Banpresto](https://en.wikipedia.org/wiki/Banpresto)
`41` | [Ubi Soft](https://en.wikipedia.org/wiki/Ubisoft)[^ubisoft]
`42` | [Atlus](https://en.wikipedia.org/wiki/Atlus)
`44` | [Malibu Interactive](https://en.wikipedia.org/wiki/Malibu_Comics)
`46` | [Angel](https://www.mobygames.com/company/5083/angel)
`47` | [Bullet-Proof Software](https://en.wikipedia.org/wiki/Blue_Planet_Software)[^blueplanet]
`49` | [Irem](https://en.wikipedia.org/wiki/Irem)
`50` | [Absolute](https://en.wikipedia.org/wiki/Absolute_Entertainment)
`51` | [Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment)
`52` | [Activision](https://en.wikipedia.org/wiki/Activision)
`53` | [Sammy USA Corporation](https://en.wikipedia.org/wiki/Sammy_Corporation)
`54` | [Konami](https://en.wikipedia.org/wiki/Konami)
`55` | [Hi Tech Expressions](https://tvtropes.org/pmwiki/pmwiki.php/Creator/HiTechExpressions)
`56` | [LJN](https://en.wikipedia.org/wiki/LJN)
`57` | [Matchbox](https://en.wikipedia.org/wiki/Matchbox_(brand))
`58` | [Mattel](https://en.wikipedia.org/wiki/Mattel)
`59` | [Milton Bradley Company](https://en.wikipedia.org/wiki/Milton_Bradley_Company)
`60` | [Titus Interactive](https://en.wikipedia.org/wiki/Titus_Interactive)
`61` | [Virgin Games Ltd.](https://en.wikipedia.org/wiki/Virgin_Interactive_Entertainment)[^virgin]
`64` | [Lucasfilm Games](https://en.wikipedia.org/wiki/Lucasfilm_Games)[^lucasfilm]
`67` | [Ocean Software](https://en.wikipedia.org/wiki/Ocean_Software)
`69` | [EA (Electronic Arts)](https://en.wikipedia.org/wiki/Electronic_Arts)
`70` | [Infogrames](https://en.wikipedia.org/wiki/Atari_SA)[^atari]
`71` | [Interplay Entertainment](https://en.wikipedia.org/wiki/Interplay_Entertainment)
`72` | [Broderbund](https://en.wikipedia.org/wiki/Broderbund)
`73` | [Sculptured Software](https://en.wikipedia.org/wiki/Iguana_Entertainment)[^sculptured]
`75` | [The Sales Curve Limited](https://en.wikipedia.org/wiki/SCi_Games)[^sci]
`78` | [THQ](https://en.wikipedia.org/wiki/THQ)
`79` | [Accolade](https://en.wikipedia.org/wiki/Accolade,_Inc.)[^infogrames]
`80` | [Misawa Entertainment](https://www.mobygames.com/company/8225/misawa-entertainment-coltd)
`83` | [LOZC G.](https://en.wikipedia.org/wiki/Category:LOZC_G._Amusements_games)
`86` | [Tokuma Shoten](https://en.wikipedia.org/wiki/Tokuma_Shoten)
`87` | Tsukuda Original
`91` | [Chunsoft Co.](https://en.wikipedia.org/wiki/Spike_Chunsoft)[^spike]
`92` | [Video System](https://en.wikipedia.org/wiki/Category:Video_System_games)
`93` | [Ocean Software](https://en.wikipedia.org/wiki/Ocean_Software)/[Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment)
`95` | [Varie](https://en.wikipedia.org/wiki/Varie)
`96` | [Yonezawa](https://en.wikipedia.org/wiki/Sega_Fave)[^segabuy]/S'Pal
`97` | [Kaneko](https://en.wikipedia.org/wiki/Kaneko)
`99` | [Pack-In-Video](https://en.wikipedia.org/wiki/Pack-In-Video)
`9H` | Bottom Up
`A4` | [Konami](https://en.wikipedia.org/wiki/Konami) (Yu-Gi-Oh!)
`BL` | [MTO](https://en.wikipedia.org/wiki/MTO_(video_game_company))
`DK` | [Kodansha](https://en.wikipedia.org/wiki/Kodansha)

## 0146 — SGB 플래그 {#0146--sgb-flag}

이 바이트는 게임이 SGB 기능을 지원하는지 지정합니다.
이 바이트가 `$03`이 아닌 값(보통 `$00`)이면 SGB는 모든 [명령 패킷](<SGB_Command_Packet.md#command-packet-transfers>)을 무시합니다.

## 0147 — 카트리지 타입 {#0147--cartridge-type}

이 바이트는 카트리지에 어떤 하드웨어가 있는지, 특히 어떤 [매퍼](<MBCs.md#mbcs>)가 있는지 나타냅니다.

코드  | 타입
------|--------------------------------
`$00` | ROM ONLY
`$01` | MBC1
`$02` | MBC1+RAM
`$03` | MBC1+RAM+BATTERY
`$05` | MBC2
`$06` | MBC2+BATTERY
`$08` | ROM+RAM [^rom_ram]
`$09` | ROM+RAM+BATTERY [^rom_ram]
`$0B` | MMM01
`$0C` | MMM01+RAM
`$0D` | MMM01+RAM+BATTERY
`$0F` | MBC3+TIMER+BATTERY
`$10` | MBC3+TIMER+RAM+BATTERY [^mbc30]
`$11` | MBC3
`$12` | MBC3+RAM [^mbc30]
`$13` | MBC3+RAM+BATTERY [^mbc30]
`$19` | MBC5
`$1A` | MBC5+RAM
`$1B` | MBC5+RAM+BATTERY
`$1C` | MBC5+RUMBLE
`$1D` | MBC5+RUMBLE+RAM
`$1E` | MBC5+RUMBLE+RAM+BATTERY
`$20` | MBC6
`$22` | MBC7+SENSOR+RUMBLE+RAM+BATTERY
`$FC` | POCKET CAMERA
`$FD` | BANDAI TAMA5
`$FE` | HuC3
`$FF` | HuC1+RAM+BATTERY

[^rom_ram]: 이 옵션을 사용하는 정식 라이선스 카트리지는 없습니다. 정확한 동작은 알려져 있지 않습니다.

[^mbc30]: SRAM이 64 KiB인 MBC3은 MBC30을 가리키며, *Pocket Monsters: Crystal Version*(*Pokémon Crystal Version*의 일본판)에서만 사용되었습니다.

## 0148 — ROM 크기 {#0148--rom-size}

이 바이트는 카트리지에 ROM이 얼마나 있는지 나타냅니다.
대부분의 경우 ROM 크기는 `32 KiB × (1 << <value>)`로 구합니다(`<value>`는 이 바이트의 값).

값 | ROM 크기  | ROM 뱅크 수
------|-----------|----------------------
`$00` |  32 KiB   | 2 (뱅킹 없음)
`$01` |  64 KiB   | 4
`$02` | 128 KiB   | 8
`$03` | 256 KiB   | 16
`$04` | 512 KiB   | 32
`$05` |   1 MiB   | 64
`$06` |   2 MiB   | 128
`$07` |   4 MiB   | 256
`$08` |   8 MiB   | 512
`$52` | 1.1 MiB   | 72 [^weird_rom_sizes]
`$53` | 1.2 MiB   | 80 [^weird_rom_sizes]
`$54` | 1.5 MiB   | 96 [^weird_rom_sizes]

[^weird_rom_sizes]: 비공식 문서에만 나와 있습니다. 이 크기를 사용하는 카트리지나 ROM 파일은 알려져 있지 않습니다.
                    다른 ROM 크기는 모두 2의 거듭제곱이므로, 이 값들은 정확하지 않을 가능성이 높습니다.
                    이 값들의 출처는 알려져 있지 않습니다.

## 0149 — RAM 크기 {#0149--ram-size}

이 바이트는 카트리지에 RAM이 있는 경우 얼마나 있는지 나타냅니다.

[카트리지 타입](<The_Cartridge_Header.md#0147--cartridge-type>)의 이름에 “RAM”이 없으면 이 값은 0이어야 합니다.
MBC2도 여기에 해당합니다. 512 × 4비트 메모리가 매퍼에 직접 내장되어 있기 때문입니다.

코드  | SRAM 크기 | 설명
------|-----------|-----------------------
`$00` |   0       | RAM 없음
`$01` |   –       | 사용 안 함 [^2kib_sram]
`$02` |   8 KiB   |  뱅크 1개
`$03` |  32 KiB   |  각 8 KiB인 뱅크 4개
`$04` | 128 KiB   | 각 8 KiB인 뱅크 16개
`$05` |  64 KiB   |  각 8 KiB인 뱅크 8개

[^2kib_sram]: 여러 비공식 문서에는 2 KiB로 나와 있습니다.
              하지만 2 KiB RAM 칩이 카트리지에 사용된 적은 없습니다.
              이 값의 출처는 알려져 있지 않습니다.

여러 “PD” ROM(“퍼블릭 도메인” 홈브루 ROM, 보통 파일 이름에 `(PD)`가 붙음)이 RAM 크기 태그 `$01`을 사용하는 것으로 알려져 있지만, 이는 초기 홈브루 도구의 실수였던 것으로 여겨지며 PD ROM은 카트리지 RAM을 아예 사용하지 않는 경우가 많습니다.

## 014A — 판매 지역 코드 {#014a--destination-code}

이 바이트는 이 버전의 게임이 일본에서 판매하기 위한 것인지 다른 지역에서 판매하기 위한 것인지 지정합니다.

정의된 값은 두 가지뿐입니다.

코드  | 판매 지역
------|------------------------------
`$00` | 일본 (해외도 가능)
`$01` | 해외 전용

## 014B — 구 라이선시 코드 {#014b--old-licensee-code}

이 바이트는 구형(SGB 이전) 카트리지에서 게임의 퍼블리셔를 지정하는 데 사용됩니다.
하지만 값이 `$33`이면 대신 [신 라이선시 코드](<The_Cartridge_Header.md#01440145--new-licensee-code>)를 봐야 합니다.
(이 값이 `$33`이 아니면 SGB는 모든 [명령 패킷](<SGB_Command_Packet.md#command-packet-transfers>)을 무시합니다.)

다음은 알려진 구 라이선시 코드의 목록입니다([출처](https://raw.githubusercontent.com/gb-archive/salvage/master/txt-files/gbrom.txt)).

HEX   | 라이선시
------|------------
`00`  | 없음
`01`  | [Nintendo](https://en.wikipedia.org/wiki/Nintendo)
`08`  | [Capcom](https://en.wikipedia.org/wiki/Capcom)
`09`  | [HOT-B](https://en.wikipedia.org/wiki/Category:Hot_B_games)
`0A`  | [Jaleco](https://en.wikipedia.org/wiki/Jaleco)
`0B`  | [Coconuts Japan](https://en.wikipedia.org/wiki/Category:Coconuts_Japan_games)
`0C`  | [Elite Systems](https://en.wikipedia.org/wiki/Elite_Systems)
`13`  | [EA (Electronic Arts)](https://en.wikipedia.org/wiki/Electronic_Arts)
`18`  | [Hudson Soft](https://en.wikipedia.org/wiki/Hudson_Soft)
`19`  | [ITC Entertainment](https://en.wikipedia.org/wiki/ITC_Entertainment)
`1A`  | [Yanoman](https://en.wikipedia.org/wiki/Category:Yanoman_games)
`1D`  | [Japan Clary](https://www.mobygames.com/company/7639/japan-clary-business/)
`1F`  | [Virgin Games Ltd.](https://en.wikipedia.org/wiki/Virgin_Interactive_Entertainment)[^virgin]
`24`  | [PCM Complete](https://www.mobygames.com/company/9489/pcm-complete)
`25`  | [San-X](https://en.wikipedia.org/wiki/San-X)
`28`  | [Kemco](https://en.wikipedia.org/wiki/Kemco)
`29`  | [SETA Corporation](https://en.wikipedia.org/wiki/SETA_Corporation)
`30`  | [Infogrames](https://en.wikipedia.org/wiki/Atari_SA)[^atari]
`31`  | [Nintendo](https://en.wikipedia.org/wiki/Nintendo)
`32`  | [Bandai](https://en.wikipedia.org/wiki/Bandai)
`33`  | 대신 [신 라이선시 코드](<The_Cartridge_Header.md#01440145--new-licensee-code>)를 사용해야 함을 나타냄.
`34`  | [Konami](https://en.wikipedia.org/wiki/Konami)
`35`  | [HectorSoft](https://www.mobygames.com/company/12239/hectorsoft)
`38`  | [Capcom](https://en.wikipedia.org/wiki/Capcom)
`39`  | [Banpresto](https://en.wikipedia.org/wiki/Banpresto)
`3C`  | Entertainment Interactive (stub)
`3E`  | [Gremlin](https://en.wikipedia.org/wiki/Gremlin_Interactive)
`41`  | [Ubi Soft](https://en.wikipedia.org/wiki/Ubisoft)[^ubisoft]
`42`  | [Atlus](https://en.wikipedia.org/wiki/Atlus)
`44`  | [Malibu Interactive](https://en.wikipedia.org/wiki/Malibu_Comics)
`46`  | [Angel](https://www.mobygames.com/company/5083/angel)
`47`  | [Spectrum HoloByte](https://en.wikipedia.org/wiki/Spectrum_HoloByte)
`49`  | [Irem](https://en.wikipedia.org/wiki/Irem)
`4A`  | [Virgin Games Ltd.](https://en.wikipedia.org/wiki/Virgin_Interactive_Entertainment)[^virgin]
`4D`  | [Malibu Interactive](https://en.wikipedia.org/wiki/Malibu_Comics)
`4F`  | [U.S. Gold](https://en.wikipedia.org/wiki/U.S._Gold)
`50`  | [Absolute](https://en.wikipedia.org/wiki/Absolute_Entertainment)
`51`  | [Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment)
`52`  | [Activision](https://en.wikipedia.org/wiki/Activision)
`53`  | [Sammy USA Corporation](https://en.wikipedia.org/wiki/Sammy_Corporation)
`54`  | [GameTek](https://en.wikipedia.org/wiki/GameTek)
`55`  | [Park Place](https://en.wikipedia.org/wiki/Park_Place_Entertainment)[^caesars]
`56`  | [LJN](https://en.wikipedia.org/wiki/LJN)
`57`  | [Matchbox](https://en.wikipedia.org/wiki/Matchbox_(brand))
`59`  | [Milton Bradley Company](https://en.wikipedia.org/wiki/Milton_Bradley_Company)
`5A`  | [Mindscape](https://en.wikipedia.org/wiki/Mindscape_(company))
`5B`  | [Romstar](https://en.wikipedia.org/wiki/Romstar)
`5C`  | [Naxat Soft](https://en.wikipedia.org/wiki/Kaga_Create)[^kaga]
`5D`  | [Tradewest](https://en.wikipedia.org/wiki/Tradewest)
`60`  | [Titus Interactive](https://en.wikipedia.org/wiki/Titus_Interactive)
`61`  | [Virgin Games Ltd.](https://en.wikipedia.org/wiki/Virgin_Interactive_Entertainment)[^virgin]
`67`  | [Ocean Software](https://en.wikipedia.org/wiki/Ocean_Software)
`69`  | [EA (Electronic Arts)](https://en.wikipedia.org/wiki/Electronic_Arts)
`6E`  | [Elite Systems](https://en.wikipedia.org/wiki/Elite_Systems)
`6F`  | [Electro Brain](https://en.wikipedia.org/wiki/Electro_Brain)
`70`  | [Infogrames](https://en.wikipedia.org/wiki/Atari_SA)[^atari]
`71`  | [Interplay Entertainment](https://en.wikipedia.org/wiki/Interplay_Entertainment)
`72`  | [Broderbund](https://en.wikipedia.org/wiki/Broderbund)
`73`  | [Sculptured Software](https://en.wikipedia.org/wiki/Iguana_Entertainment)[^sculptured]
`75`  | [The Sales Curve Limited](https://en.wikipedia.org/wiki/SCi_Games)[^sci]
`78`  | [THQ](https://en.wikipedia.org/wiki/THQ)
`79`  | [Accolade](https://en.wikipedia.org/wiki/Accolade,_Inc.)[^infogrames]
`7A`  | [Triffix Entertainment](https://www.mobygames.com/company/4307/triffix-entertainment-inc)
`7C`  | [MicroProse](https://en.wikipedia.org/wiki/MicroProse)
`7F`  | [Kemco](https://en.wikipedia.org/wiki/Kemco)
`80`  | [Misawa Entertainment](https://www.mobygames.com/company/8225/misawa-entertainment-coltd)
`83`  | [LOZC G.](https://en.wikipedia.org/wiki/Category:LOZC_G._Amusements_games)
`86`  | [Tokuma Shoten](https://en.wikipedia.org/wiki/Tokuma_Shoten)
`8B`  | [Bullet-Proof Software](https://en.wikipedia.org/wiki/Blue_Planet_Software)[^blueplanet]
`8C`  | [Vic Tokai Corp.](https://en.wikipedia.org/wiki/Tokai_Communications)[^tokaicomm]
`8E`  | [Ape Inc.](https://en.wikipedia.org/wiki/Creatures_Inc.)[^creatures]
`8F`  | [I'Max](https://en.wikipedia.org/wiki/I%27MAX)[^imax]
`91`  | [Chunsoft Co.](https://en.wikipedia.org/wiki/Spike_Chunsoft)[^spike]
`92`  | [Video System](https://en.wikipedia.org/wiki/Category:Video_System_games)
`93`  | [Tsubaraya Productions](https://en.wikipedia.org/wiki/Tsuburaya_Productions)
`95`  | [Varie](https://en.wikipedia.org/wiki/Varie)
`96`  | [Yonezawa](https://en.wikipedia.org/wiki/Sega_Fave)[^segabuy]/S'Pal
`97`  | [Kemco](https://en.wikipedia.org/wiki/Kemco)
`99`  | Arc
`9A`  | [Nihon Bussan](https://en.wikipedia.org/wiki/Nihon_Bussan)
`9B`  | [Tecmo](https://en.wikipedia.org/wiki/Tecmo)
`9C`  | [Imagineer](https://en.wikipedia.org/wiki/Imagineer_(Japanese_company))
`9D`  | [Banpresto](https://en.wikipedia.org/wiki/Banpresto)
`9F`  | Nova
`A1`  | [Hori Electric](https://www.mobygames.com/company/8959/hori-electric-co-ltd/)
`A2`  | [Bandai](https://en.wikipedia.org/wiki/Bandai)
`A4`  | [Konami](https://en.wikipedia.org/wiki/Konami)
`A6`  | Kawada
`A7`  | [Takara](https://en.wikipedia.org/wiki/Takara)
`A9`  | [Technos Japan](https://en.wikipedia.org/wiki/Techn%C5%8Ds_Japan)
`AA`  | [Broderbund](https://en.wikipedia.org/wiki/Broderbund)
`AC`  | [Toei Animation](https://en.wikipedia.org/wiki/Toei_Animation)
`AD`  | [Toho](https://en.wikipedia.org/wiki/Toho)
`AF`  | [Namco](https://en.wikipedia.org/wiki/Namco)
`B0`  | [Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment)
`B1`  | [ASCII Corporation](https://en.wikipedia.org/wiki/ASCII_Corporation) 또는 Nexsoft
`B2`  | [Bandai](https://en.wikipedia.org/wiki/Bandai)
`B4`  | [Square Enix](https://en.wikipedia.org/wiki/Square_Enix)
`B6`  | [HAL Laboratory](https://en.wikipedia.org/wiki/HAL_Laboratory)
`B7`  | [SNK](https://en.wikipedia.org/wiki/SNK)
`B9`  | [Pony Canyon](https://en.wikipedia.org/wiki/Pony_Canyon)
`BA`  | [Culture Brain](https://en.wikipedia.org/wiki/Culture_Brain)
`BB`  | [Sunsoft](https://en.wikipedia.org/wiki/Sunsoft)
`BD`  | [Sony Imagesoft](https://en.wikipedia.org/wiki/Sony_Imagesoft)
`BF`  | [Sammy Corporation](https://en.wikipedia.org/wiki/Sammy_Corporation)
`C0`  | [Taito](https://en.wikipedia.org/wiki/Taito)
`C2`  | [Kemco](https://en.wikipedia.org/wiki/Kemco)
`C3`  | [Square](https://en.wikipedia.org/wiki/Square_(video_game_company))
`C4`  | [Tokuma Shoten](https://en.wikipedia.org/wiki/Tokuma_Shoten)
`C5`  | [Data East](https://en.wikipedia.org/wiki/Data_East)
`C6`  | [Tonkin House](https://en.wikipedia.org/wiki/Tonkin_House)
`C8`  | [Koei](https://en.wikipedia.org/wiki/Koei)
`C9`  | UFL
`CA`  | [Ultra Games](https://en.wikipedia.org/wiki/Ultra_Games)
`CB`  | [VAP, Inc.](https://en.wikipedia.org/wiki/VAP,_Inc.)
`CC`  | [Use Corporation](https://en.wikipedia.org/wiki/Category:Use_Corporation_games)
`CD`  | [Meldac](https://en.wikipedia.org/wiki/Meldac)
`CE`  | [Pony Canyon](https://en.wikipedia.org/wiki/Pony_Canyon)
`CF`  | [Angel](https://www.mobygames.com/company/5083/angel)
`D0`  | [Taito](https://en.wikipedia.org/wiki/Taito)
`D1`  | [SOFEL (Software Engineering Lab)](https://en.wikipedia.org/wiki/SOFEL)
`D2`  | [Quest](https://en.wikipedia.org/wiki/Quest_Corporation)
`D3`  | [Sigma Enterprises](https://www.mobygames.com/company/5001/sigma-enterprises-inc)
`D4`  | [ASK Kodansha Co.](https://www.mobygames.com/company/5166/ask-co-ltd/)
`D6`  | [Naxat Soft](https://en.wikipedia.org/wiki/Kaga_Create)[^kaga]
`D7`  | [Copya System](https://en.wikipedia.org/wiki/Category:Copya_Systems_games)
`D9`  | [Banpresto](https://en.wikipedia.org/wiki/Banpresto)
`DA`  | [Tomy](https://en.wikipedia.org/wiki/Tomy)
`DB`  | [LJN](https://en.wikipedia.org/wiki/LJN)
`DD`  | [Nippon Computer Systems](https://www.ncsx.co.jp/)
`DE`  | [Human Ent.](https://en.wikipedia.org/wiki/Human_Entertainment)
`DF`  | [Altron](https://en.wikipedia.org/wiki/Category:Altron_games)
`E0`  | [Jaleco](https://en.wikipedia.org/wiki/Jaleco)
`E1`  | [Towa Chiki](https://en.wikipedia.org/wiki/Towa_Chiki)
`E2`  | [Yutaka](https://en.wikipedia.org/wiki/Yutaka_(video_game_company)) # 추가 정보 필요
`E3`  | [Varie](https://en.wikipedia.org/wiki/Varie)
`E5`  | [Epoch](https://en.wikipedia.org/wiki/Epoch_Co.)
`E7`  | [Athena](https://en.wikipedia.org/wiki/Athena_(game_developer))
`E8`  | [Asmik Ace Entertainment](https://en.wikipedia.org/wiki/Asmik_Ace)
`E9`  | [Natsume](https://en.wikipedia.org/wiki/Natsume_Inc.)
`EA`  | [King Records](https://en.wikipedia.org/wiki/King_Records_(Japan))
`EB`  | [Atlus](https://en.wikipedia.org/wiki/Atlus)
`EC`  | Epic/[Sony Records](https://en.wikipedia.org/wiki/Sony_Music)
`EE`  | [IGS](https://web.archive.org/web/20240825224157/https://igs-entertainment.co/)
`F0`  | [A Wave](https://www.mobygames.com/company/9123/a-wave-inc/)
`F3`  | [Extreme Entertainment](https://www.mobygames.com/company/4221/extreme-entertainment-group-inc)
`FF`  | [LJN](https://en.wikipedia.org/wiki/LJN)

[^ubisoft]: 이후 [Ubisoft](https://en.wikipedia.org/wiki/Ubisoft)로 알려짐.

[^blueplanet]: 이후 [Blue Planet Software](https://en.wikipedia.org/wiki/Blue_Planet_Software)로 이어졌으며, 2020년에 [The Tetris Company](https://en.wikipedia.org/wiki/The_Tetris_Company)에 인수됨.

[^virgin]: 이후 [Virgin Mastertronic Ltd., Virgin Interactive Entertainment, Avalon Interactive Group, Ltd.](https://en.wikipedia.org/wiki/Virgin_Interactive_Entertainment)로 차례로 알려짐.

[^lucasfilm]: 이후 1990-2021년에는 [LucasArts](https://en.wikipedia.org/wiki/Lucasfilm_Games)로 알려짐.

[^atari]: 이후 [Atari SA](https://en.wikipedia.org/wiki/Atari_SA)로 알려짐.

[^sculptured]: 이후 1995년에 [Iguana Entertainment](https://en.wikipedia.org/wiki/Iguana_Entertainment)에 인수됨.
               모회사는 [Acclaim Entertainment](https://en.wikipedia.org/wiki/Acclaim_Entertainment) 소유.

[^sci]: 이후 [SCi (Sales Curve Interactive), SCi Entertainment Group plc, Eidos](https://en.wikipedia.org/wiki/SCi_Games)로 차례로 알려졌으며, 2009년에 [Square Enix](https://en.wikipedia.org/wiki/Square_Enix)에 인수됨.

[^spike]: 이후 [Spike Chunsoft Co., Ltd.](https://en.wikipedia.org/wiki/Spike_Chunsoft)로 알려짐.

[^kaga]: 이후 [Kaga Create](https://en.wikipedia.org/wiki/Kaga_Create)로 알려짐.

[^tokaicomm]: 2011년에 Tokai Communications로 이름을 바꾸기 전까지 Vic Tokai Corporation으로 알려짐.

[^infogrames]: 이후 Infogrames North America, Inc.

[^caesars]: 이후 Caesars Entertainment, Inc.로 이름을 바꿈.

[^creatures]: 현재는 Creatures, Inc.로 알려짐.

[^imax]: IMAX 영화 필름 형식과 혼동하지 말 것.

[^segabuy]: Sega에 합병되어 Sega-Yonezawa가 되었고, 이후 Sega Toys를 거쳐 최종적으로 Sega Fave가 됨.

## 014C — 마스크 ROM 버전 번호 {#014c--mask-rom-version-number}

이 바이트는 게임의 버전 번호를 지정합니다.
보통 `$00`입니다.

## 014D — 헤더 체크섬 {#014d--header-checksum}

이 바이트에는 카트리지 헤더 바이트 $0134–014C로 계산한 8비트 체크섬이 들어 있습니다.
부트 ROM은 체크섬을 다음과 같이 계산합니다.

```c
uint8_t checksum = 0;
for (uint16_t address = 0x0134; address <= 0x014C; address++) {
    checksum = checksum - rom[address] - 1;
}
```

부트 ROM은 이 체크섬을 검증합니다.
`$014D`의 바이트가 `checksum`의 하위 8비트와 일치하지 않으면 부트 ROM이 멈춰 버리고
카트리지의 프로그램은 **실행되지 않습니다**.

## 014E-014F — 전역 체크섬 {#014e-014f--global-checksum}

이 바이트들에는 (이 두 체크섬 바이트를 제외한) 카트리지 ROM의 모든 바이트를
단순히 더해서 계산한 16비트(빅 엔디언) 체크섬이 들어 있습니다.

이 체크섬은 Pokémon Stadium의 “GB Tower” 에뮬레이터를 제외하면 검증되지 않습니다(아마도 트랜스퍼 팩의 오류를 감지하기 위한 것으로 보입니다).
