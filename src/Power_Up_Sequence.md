# 전원 켜기 시퀀스 {#power-up-sequence}

게임보이의 전원을 켜면 CPU는 사실 $0100이 아니라 $0000부터 명령어를 실행하기 시작합니다.
CPU 안에 구워진 *부트 ROM*이라는 프로그램이 처음에는 카트리지 ROM “위에” 매핑되어 있습니다.
이 프로그램은 카트리지의 ROM으로 제어를 넘기기 전에 재생되는 부팅 애니메이션을 담당합니다.
부트 ROM은 주소 $0100에서 게임 ROM으로 제어를 넘기고, 개발자는 보통 부트 ROM에 신경 쓸 필요가 없으므로, “시작 주소”는 보통 $0000이 아니라 $0100이라고 문서화됩니다.

알려진 공식 부트 ROM은 9가지입니다.

이름 | 크기 (바이트) | 비고
-----|--------------|------------------------------------------------------------
DMG0 | 256          | 검사에 실패하면 깜빡임, ® 없음
DMG  | 256          | |
MGB  | 256          | DMG와 1바이트 차이
SGB  | 256          | 로고를 SGB BIOS로 전달만 하고 검사하지 않음
SGB2 | 256          | SGB와의 차이가 MGB와 DMG의 차이와 같음
CGB0 | 256 + 1792   | 초기화하지 않음: [웨이브 RAM](<Audio_Registers.md#ff30ff3f--wave-pattern-ram>)
CGB  | 256 + 1792   | 두 부분으로 나뉘며 가운데에 카트리지 헤더가 있음
AGB0 | 256 + 1792   | GBA 식별을 위해 B 레지스터를 증가시킴
AGB  | 256 + 1792   | [“로고 TOCTTOU”](<Power_Up_Sequence.md#bypass>) 수정

[이 모든 부트 ROM의 디스어셈블리를 온라인에서 볼 수 있습니다.](https://codeberg.org/ISSOtm/gb-bootroms)

## 흑백 모델 (DMG0, DMG, MGB) {#monochrome-models-dmg0-dmg-mgb}

흑백 모델의 부트 ROM은 [헤더의 로고](<The_Cartridge_Header.md#0104-0133--nintendo-logo>)를 읽어 VRAM에 풀어 놓은 다음, 아래로 천천히 스크롤하기 시작합니다.
카트리지가 없을 때의 읽기는 보통 $FF를 반환하므로, 카트리지 없이 전원을 켜면 검은 상자가 스크롤되는 것입니다.
또한 접촉이 불량하거나 접점이 더러우면 읽은 데이터가 손상되어 로고가 뒤죽박죽이 될 수 있습니다.

*로고의 스크롤이 끝나면* 부트 ROM은 그 유명한 “바딩!” 소리를 재생하고, 로고를 **다시** 읽어 이번에는 자신이 저장하고 있는 사본과 비교합니다.
그런 다음 헤더 체크섬도 계산해 [헤더에 저장된 체크섬](<The_Cartridge_Header.md#014d--header-checksum>)과 비교합니다.
이 두 검사 중 하나라도 실패하면 부트 ROM은 **멈춰 버리고**, 제어가 카트리지 ROM으로 넘어가지 않습니다.

마지막으로 부트 ROM은 $FF50의 `BANK` 레지스터에 써서 자신의 매핑을 해제합니다.
`ldh [$FF50], a` 명령어가 $00FE에 있고 2바이트이므로, [카트리지 ROM에서 처음 실행되는 명령어는 $0100에 있습니다](<The_Cartridge_Header.md#0100-0103--entry-point>).

$FF50에 쓸 때 A 레지스터를 사용하므로 그 값이 카트리지 ROM으로 전달됩니다. DMG와 MGB 부트 ROM의 유일한 차이는 전자가 $01을, 후자가 $FF를 쓴다는 것입니다.

### DMG0 {#dmg0}

DMG0은 일부 초기 DMG에만 들어 있는, DMG 부트 ROM의 희귀한 “초기” 변형입니다.
부트 ROM의 동작은 전반적으로 같지만, 코드의 상당 부분이 재배치되어 있습니다.

흥미롭게도 DMG0 부트 ROM은 무언가를 표시하기 전에 로고 검사와 체크섬 검사를 모두 수행합니다.
어느 하나라도 실패하면 부트 ROM이 멈춘 채 화면이 완전한 흰색과 완전한 검은색을 오가며 깜빡입니다.

또한 DMG0 부트 ROM에는 닌텐도 로고 옆에 ® 기호가 없습니다.

## 슈퍼 게임보이 (SGB, SGB2) {#super-game-boy-sgb-sgb2}

이 부트 ROM들은 헤더 검사를 수행하지 *않는다*는 점에서 상당히 독특합니다.
대신 흑백 모델의 부트 ROM처럼 헤더의 닌텐도 로고를 VRAM에 준비하지만, 그다음 [표준 패킷 전송 절차](<SGB_Command_Packet.md#command-packet-transfers>)를 통해 헤더 전체를 SGB BIOS로 보냅니다. 이때 패킷 헤더 바이트로 $F1, $F3, $F5, $F7, $F9, $FB를 순서대로 사용합니다.
(이 패킷 ID들은 원래 유효하지 않으며 일반적인 SGB 동작에서는 사용되지 않습니다. 다만 모든 SGB BIOS 리비전이 이를 걸러 내는 것은 아닌 듯합니다.)

그런 다음 부트 ROM은 아무 검사도 하지 않고 자신의 매핑을 해제하고 카트리지 ROM으로 실행을 넘깁니다.
닌텐도 로고와 헤더 체크섬은 SNES에서 실행되는 프로그램인 SGB BIOS가 직접 검증합니다.
어느 하나라도 검증에 실패하면 BIOS가 멈추면서 카트리지 안의 SGB CPU를 반복해서 리셋합니다.

DMG와 MGB 부트 ROM처럼, SGB와 SGB2 부트 ROM은 $FF50에 각각 $01과 $FF를 쓰며, 이것이 두 부트 ROM의 유일한 차이이기도 합니다.

패킷 전송 루틴의 구조상 1인 비트를 전송하는 것이 0인 비트를 전송하는 것보다 *한 사이클* 빠릅니다. 즉 SGB 부트 ROM이 걸리는 시간은 *카트리지의 헤더에 따라 달라집니다*.
부트 ROM이 각 패킷을 전송한 후 VBlank를 4번 기다리기 때문에 헤더와 소요 시간의 관계는 더 복잡해지며, 타이밍이 완전히는 아니지만 대체로 몇 그룹으로 묶입니다.

## 컬러 모델 (CGB0, CGB, AGB0, AGB) {#color-models-cgb0-cgb-agb0-agb}

컬러 모델의 부트 ROM은 특히 호환성 관련 동작 때문에 훨씬 더 복잡합니다.

### 크기 {#size}

맨 위의 표에 나와 있듯이 부트 ROM이 더 커서 총 2048바이트입니다.
CPU가 $0000에서 시작하므로 여전히 $0000부터 매핑되어야 하지만, $0100-014F의 카트리지 헤더에도 접근해야 합니다.
그래서 부트 ROM은 실제로 $0000-00FF와 $0200-08FF의 두 부분으로 나뉘어 있습니다.

### 동작 {#behavior}

먼저 부트 ROM은 아마도 호환성을 위해 흑백 모델처럼 닌텐도 로고를 VRAM에 풀어 놓고, 동시에 로고를 HRAM의 버퍼에 복사합니다.
(WRAM과 달리 HRAM은 CPU 안에 내장되어 있어 조작할 수 없으므로 HRAM을 사용한 것으로 추측됩니다.)

그런 다음 로고를 *다시* 읽어 압축을 풀지만 이번에는 크기를 조절하지 않으므로, 큰 “GAME BOY” 로고 아래에 놓이는 훨씬 작은 로고가 됩니다.
이어서 부트 ROM은 아래에서 설명할 호환 팔레트를 설정하고, “바딩!” 소리와 함께 로고 애니메이션을 재생합니다.

로고 애니메이션이 재생되는 동안, [CGB 호환성 바이트](<The_Cartridge_Header.md#0143--cgb-flag>)의 비트 7이 0이면(흑백 전용 게임임을 나타냄) 사용자는 호환용으로 선택된 팔레트 대신 사용할 팔레트를 고를 수 있습니다.
새로 선택할 때마다 애니메이션이 30프레임 동안 끝나지 않으므로, 검사와 페이드아웃이 지연될 수 있습니다.

그다음 흑백 모델의 부트 ROM처럼 *HRAM의 버퍼에 있는* 헤더 로고를 검사하고 헤더 체크섬을 검증합니다.
하지만 알 수 없는 이유로, HRAM 버퍼에 로고 전체가 있는데도 로고의 앞쪽 절반만 검사합니다.

마지막으로 부트 ROM은 모든 BG 팔레트를 흰색으로 페이드하고 하드웨어를 호환 모드로 설정합니다.
[CGB 호환성 바이트](<The_Cartridge_Header.md#0143--cgb-flag>)가 CGB 호환을 나타내면, 그 바이트가 [`SYS`]에 그대로 써지며 [“PGB 모드”가 활성화](<CGB_Registers.md#pgb-mode>)될 수도 있습니다.
그렇지 않으면 [`SYS`]에 $04를 쓰고(CPU의 DMG 호환 모드 활성화),
[`OPRI`]에 $01을 쓰며([DMG 방식의 OBJ 우선순위](<OAM.md#object-priority-and-conflicts>) 활성화), [호환 팔레트](<Power_Up_Sequence.md#compatibility-palettes>)를 씁니다.
또한 [호환 처리에서 요청하면](<Power_Up_Sequence.md#compatibility-palettes>) DMG 로고 타일맵도 씁니다.

다른 모든 부트 ROM과 마찬가지로 컬러 모델의 부트 ROM이 마지막으로 하는 일은 자신의 매핑을 해제하는 동시에 실행을 넘기는 것이며, $01이나 $FF 대신 $11을 씁니다.

### CGB0 {#cgb0}

DMG0 부트 ROM처럼, 일부 초기 CGB에는 다른 부트 ROM이 들어 있습니다.
DMG0과 DMG의 관계와 달리 CGB0과 CGB 부트 ROM의 차이는 아주 작으며, ROM의 배치도 바뀌지 않았습니다.

가장 눈에 띄는 차이는 CGB0 부트 ROM이 [웨이브 RAM](<Audio_Registers.md#ff30ff3f--wave-pattern-ram>)을 초기화하지 *않는다*는 것입니다.
예를 들어 이 때문에 *R-Type* 게임의 타이틀 화면 음악이 달라지는 것으로 알려져 있습니다.

또한 CGB0 부트 ROM은 다른 변수들의 사본을 WRAM의 몇몇 위치에 쓰는데, 이 위치들은 다른 어디에서도 읽지 않습니다.
디버그의 흔적일 것으로 추측됩니다.

### 호환 팔레트 {#compatibility-palettes}

흑백 전용 게임을 GBC에서 실행할 때 자동으로 색을 입히는 것은 부트 ROM의 역할입니다.

DMG 호환 모드에서도 [CGB 팔레트](<Palettes.md#lcd-color-palettes-cgb-only>)는 여전히 사용됩니다. 배경은 BG 팔레트 0을 사용하고(아마도 [속성 맵](<Tile_Maps.md#bg-map-attributes-cgb-mode-only>) 전체가 0으로 설정되어 있기 때문), 오브젝트는 [속성](<OAM.md#byte-3--attributesflags>)의 비트 4에 따라 OBJ 팔레트 0 또는 1을 사용합니다.
[`BGP`, `OBP0`, `OBP1`](<Palettes.md#lcd-monochrome-palettes>)은 실제로 DMG의 회색 음영 대신 CGB 팔레트의 색을 가리킵니다.

부트 ROM은 다음 알고리즘으로 계산한 ID를 사용해 호환 팔레트를 고릅니다.
1. [구 라이선시 코드](<The_Cartridge_Header.md#014b--old-licensee-code>)가 $33인지 확인합니다.
   * 그렇다면 [신 라이선시 코드](<The_Cartridge_Header.md#01440145--new-licensee-code>)를 사용해야 합니다. 그것이 ASCII 문자열 `"01"`과 같은지 확인합니다.
   * 아니라면 $01과 같은지 확인합니다.

   <p>사실상 헤더의 라이선시가 닌텐도인지 확인하는 것입니다.</p>

   * 이 확인에 실패하면 팔레트 ID $00을 사용합니다.
   * 그렇지 않으면 알고리즘을 계속 진행합니다.
1. [게임 제목](<The_Cartridge_Header.md#0134-0143--title>) 16바이트를 모두 더해 “제목 체크섬”으로 저장합니다.
1. [표에서](https://codeberg.org/ISSOtm/gb-bootroms/src/commit/443d7f057ae06e8d1d76fa8083650cf0be2cd0ae/src/cgb.asm#L1221-L1230) 제목 체크섬을 찾아 표 안에서의 인덱스를 기록합니다.

   각 체크섬에 해당하는 거의 완전한 제목 목록은 [Liji의 자유 CGB 부트 ROM 재구현](https://github.com/LIJI32/SameBoy/blob/1d7692cff5552e296be5e1ab075c4f187f57132c/BootROMs/cgb_boot.asm#L230-L328)에서 볼 수 있습니다.
   * 찾지 못하면 팔레트 ID $00을 사용합니다.
   * 인덱스가 64 이하이면 인덱스를 그대로 팔레트 ID로 사용하고 알고리즘을 끝냅니다.
   * 그렇지 않으면 제목의 네 번째 글자를 바탕으로 추가 보정해야 합니다. 아래 단계로 진행합니다.
1. [또 다른 표](https://codeberg.org/ISSOtm/gb-bootroms/src/commit/443d7f057ae06e8d1d76fa8083650cf0be2cd0ae/src/cgb.asm#L1232-L1240)에서 네 번째 글자를 찾습니다.
   * 글자를 찾지 못하면 팔레트 ID $00을 사용합니다.
   * 글자를 찾으면, 이전 단계에서 구한 인덱스에 행 인덱스의 14배를 더해 팔레트 ID를 구합니다.
     (즉 글자가 첫 번째 행에 있으면 인덱스는 그대로이고, 두 번째 행에 있으면 14가 더해지는 식입니다.)

이렇게 구한 팔레트 ID로 상당히 복잡한 메커니즘을 거쳐 표에서 팔레트 3개를 고릅니다.
사용자는 로고 애니메이션 중에 특정 버튼 조합을 눌러 이 선택을 바꿀 수 있습니다. 직접 선택하는 팔레트 중 일부는 자동 채색과 같지만, [나머지는 고유합니다](https://tcrf.net/Notes:Game_Boy_Color_Bootstrap_ROM#Manual_Select_Palette_Configurations).

:::tip 사용 가능한 팔레트

체크섬(과 필요한 경우 구별에 쓰이는 네 번째 글자) 및 해당 팔레트의 표는 [TCRF](https://tcrf.net/Notes:Game_Boy_Color_Bootstrap_ROM#Assigned_Palette_Configurations)에서 볼 수 있습니다.

:::

ID가 $43 또는 $58이면 닌텐도 로고의 타일맵이 VRAM에 써집니다.
이는 닌텐도 로고로 어떤 애니메이션을 보여 주는 게임을 위한 것입니다. 다만 로고가 화면 한가운데에 갑자기 나타나므로, 홈브루에서는 이 메커니즘을 사용하지 않는 편이 더 보기 좋을 수 있습니다.

### 폐기된 팔레트 전환 메뉴 {#scrapped-palette-switching-menu}

CGB CPU에는 게임이 실행되는 동안 CGB 팔레트를 전환할 수 있도록 설계된 기능의 흔적이 남아 있습니다.

## Stadium 2 {#stadium-2}

Pokémon Stadium 2의 “GB Tower” 에뮬레이터에는 아주 독특한 부트 ROM이 들어 있습니다.
미국판에서는 오프셋 $015995F0에 있으며, 길이가 1008바이트밖에 되지 않습니다.
그 목적은 알려져 있지 않습니다.

이 부트 ROM은 일반 CGB 부트 ROM과 거의 같은 설정을 수행하지만, 아주 일찍 $FF50에 쓰고 그 뒤에는 멈춤 루프가 이어집니다.
또한 이 부트 ROM에는 유효한 헤더가 들어 있는데, 로고, 호환성 플래그(양쪽 호환을 나타냄), 헤더 체크섬을 제외하면 대부분 비어 있습니다.

## 로고 검사 {#logo-check}

부트 ROM이 헤더 검사로 ROM의 무결성을 적어도 일부 검증하는 것은 이해할 수 있지만, 왜 로고를 더 엄격하게 검사하는지 궁금할 수 있습니다.

### 법적 의미 {#legal-implications}

:::caution 주의

다음 내용은 참고용이며 **법률 자문이 아닙니다**.
필요하다면(예: 상자에 로고가 있는 상업적 출시) 변호사와 상담하세요.

:::

로고 검사는 상표법을 이용해 불법 복제를 막기 위한 것이었습니다.
지금과 달리 게임보이의 기술로는 게임을 실행하는 데 닌텐도의 승인을 받도록 강제할 수 없었으며, 닌텐도는 아마도 비용 및/또는 전력 소비 때문에 NES의 [락아웃 칩](https://wiki.nesdev.org/w/index.php/CIC_lockout_chip) 같은 하드웨어 보호를 채택하지 않기로 했습니다.

대신 부트 ROM의 로고 검사는 이 시스템에서 실행하려는 모든 ROM에 닌텐도 로고의 (인코딩된) 사본을 넣도록 강제하며, 이 로고는 시작할 때 표시됩니다.
닌텐도의 전략은 불법 개발자를 상표권 침해로 고소하겠다고 위협하는 것이었습니다.

다행히 [*Sega v. Accolade*](https://en.wikipedia.org/wiki/Sega_v._Accolade) 판결은 (미국에서) 게임기에서 프로그램을 실행하는 데 *필요하다면* 상표 등록된 로고를 사용해도 괜찮다고 보았으므로, 홈브루 개발자에게는 위험이 없습니다.

그래도 닌텐도의 라이선스를 받지 않았음을 명시하고 싶다면, 부트 ROM이 제어를 넘긴 후 로고 화면에 문구를 추가할 수 있습니다. 예를 들면 다음과 같습니다.

<img class="pixelated" src="imgs/not_licensed.png" alt="공식 승인을 받지 않았음을 밝히는 화면의 예시 스크린샷">

### 우회 {#bypass}

닌텐도 로고 검사는 닌텐도의 법적 조치를 피하기 위해서든 멋을 부리기 위해서든 [여러 번 우회되어 왔으며](http://fuji.drillspirits.net/?post=87), 방법은 기본적으로 두 가지입니다.

하나는 본체가 로고를 읽는 방식(한 번은 그리기 위해, 또 한 번은 검사하기 위해 읽음)의 [TOCTTOU](https://en.wikipedia.org/wiki/TOCTTOU) 취약점을 이용하는 것입니다. 다만 이 취약점은 AGB의 이후 리비전에서 수정되었습니다.
이 방법은 카트리지에 맞춤 하드웨어가 필요하며, 읽기의 타이밍과 순서가 부트 ROM마다 크게 달라서 어렵습니다.
어떤 구현은 맞춤 매퍼를 사용하고, 어떤 구현은 커패시터로 일부 주소선을 붙잡아 수정된 로고가 있는 ROM의 다른 영역으로 읽기를 돌립니다.

다른 방법은 게임보이 컬러(와 어드밴스)에서만 가능합니다. 어떤 이유에서인지 부트 ROM은 로고 전체를 HRAM에 복사하지만 앞쪽 절반만 비교합니다.
따라서 위쪽 절반은 올바르고 아래쪽 절반은 그렇지 않은 로고도 CGB 부트 ROM을 통과합니다.
이상하게도 CGB-AGB 부트 ROM은 이후 리비전에서 TOCTTOU 취약점을 수정하고도 이 실수는 고치지 *않았습니다*.

## 부트 ROM이 제어를 넘긴 후의 본체 상태 {#console-state-after-boot-rom-hand-off}

게임을 어떤 기종에서 실행하려고 하든, 실행 중인 시스템을 감지하기 위해 이 문서의 다른 곳에서 언급한 것을 제외하면 다음 내용에는 가능한 한 적게 의존하는 것이 현명합니다.
이렇게 하면 기종과 카트리지 양쪽에서 호환성이 최대한 보장되고(특히 플래시 카트는 보통 게임보다 먼저 자체 메뉴 코드를 실행합니다), 신뢰성이 높아지며, 일반적으로도 좋은 관행으로 여겨집니다.

:::warning 사용에 따른 책임은 본인에게 있습니다

일부 부트 ROM의 동작이 복잡하기 때문에 아래 정보 중 일부는 매우 유동적이며, 오류가 있을 수 있습니다.
의존할 때는 스스로 위험을 감수해야 합니다.

:::

### 공통 사항 {#common-remarks}

본체의 WRAM과 HRAM은 전원을 켤 때 무작위 값입니다.
[모델마다 다른 패턴을 보이는 경향이 있지만](https://web.archive.org/web/20220131221108/https://twitter.com/CasualPkPlayer/status/1409752977812852736), 그래도 무작위이며 심지어 주변 온도 같은 요인에도 영향을 받습니다.
게다가 시스템을 껐다가 다시 켜면 [한 게임의 RAM 내용을 다른 게임으로 가져갈 수 있을](https://www.youtube.com/watch?v=xayxmTLljr8) 정도로 내용이 잘 남아 있으므로, 여기에는 전혀 의존하지 않는 것이 좋습니다.

초기화되지 않은 RAM의 에뮬레이션은 일관되지 않습니다. 어떤 에뮬레이터는 시작할 때 RAM을 상수(보통 $00이나 $FF)로 채우고, 어떤 에뮬레이터는 RAM을 완전히 무작위로 만들며, 또 어떤 에뮬레이터는 하드웨어에서 관찰된 패턴을 재현하려고 합니다.
즐겨 쓰는 에뮬레이터의 “초기화되지 않은 RAM을 읽으면 중단” 예외를 켜 두는 것이 좋습니다(그런 기능이 없다면 있는 에뮬레이터를 고려해 보세요).

엄밀히는 전원 켜기와 관련이 없지만, 카트리지에 외부 RAM이 있는 경우 처음 전원을 켜면 보통 무작위 쓰레기 데이터가 들어 있다는 점도 알아 둘 만합니다.
게임에서 충분히 긴 알려진 바이트열을 SRAM의 고정된 위치에 써 두고, 저장된 데이터에 접근하기 전에 그것이 있는지 확인할 것을 강력히 권장합니다.

### CPU 레지스터 {#cpu-registers}

레지스터 | DMG0            | DMG                     | MGB                     | SGB             | SGB2
--------:|:---------------:|:-----------------------:|:-----------------------:|:---------------:|:---------------:
**A**    | $01             | $01                     | $FF                     | $01             | $FF
**F**    | Z=0 N=0 H=0 C=0 | Z=1 N=0 H=? C=?[^dmg_c] | Z=1 N=0 H=? C=?[^dmg_c] | Z=0 N=0 H=0 C=0 | Z=0 N=0 H=0 C=0
**B**    | $FF             | $00                     | $00                     | $00             | $00
**C**    | $13             | $13                     | $13                     | $14             | $14
**D**    | $00             | $00                     | $00                     | $00             | $00
**E**    | $C1             | $D8                     | $D8                     | $00             | $00
**H**    | $84             | $01                     | $01                     | $C0             | $C0
**L**    | $03             | $4D                     | $4D                     | $60             | $60
**PC**   | $0100           | $0100                   | $0100                   | $0100           | $0100
**SP**   | $FFFE           | $FFFE                   | $FFFE                   | $FFFE           | $FFFE

[^dmg_c]: [헤더 체크섬](<The_Cartridge_Header.md#014d--header-checksum>)이 $00이면 캐리 플래그와 하프 캐리 플래그가 0이고, 그렇지 않으면 둘 다 1입니다.

레지스터 | CGB (DMG 모드)  | AGB (DMG 모드)             | CGB             | AGB
--------:|:---------------:|:--------------------------:|:---------------:|:---------------:
**A**    | $11             | $11                        | $11             | $11
**F**    | Z=1 N=0 H=0 C=0 | Z=? N=0 H=? C=0[^agbdmg_f] | Z=1 N=0 H=0 C=0 | Z=0 N=0 H=0 C=0
**B**    | ??[^cgbdmg_b]   | ??[^cgbdmg_b] + 1          | $00             | $01
**C**    | $00             | $00                        | $00             | $00
**D**    | $00             | $00                        | $FF             | $FF
**E**    | $08             | $08                        | $56             | $56
**H**    | $??[^cgbdmg_hl] | $??[^cgbdmg_hl]            | $00             | $00
**L**    | $??[^cgbdmg_hl] | $??[^cgbdmg_hl]            | $0D             | $0D
**PC**   | $0100           | $0100                      | $0100           | $0100
**SP**   | $FFFE           | $FFFE                      | $FFFE           | $FFFE

[^agbdmg_f]: 플래그를 알아내려면 CGB에서 얻었을 B 레지스터 값[^cgbdmg_b]에 `inc`를 적용하세요.
             (정확히 말하면 `inc b`가 플래그를 건드리는 마지막 연산입니다.)
             다만 캐리 플래그와 방향 플래그는 항상 0입니다.

[^cgbdmg_b]: [구 라이선시 코드](<The_Cartridge_Header.md#014b--old-licensee-code>)가 $01이거나, 구 라이선시 코드가 $33이고 [신 라이선시 코드](<The_Cartridge_Header.md#01440145--new-licensee-code>)가 `"01"`($30 $31)이면, B는 [제목](<The_Cartridge_Header.md#0134-0143--title>) 16바이트를 모두 더한 값입니다.
             그렇지 않으면 B는 $00입니다.
             “AGB (DMG 모드)” 열의 “+ 1”이 나타내듯이, AGB에서는 이 값이 1 증가합니다[^agbdmg_f].

[^cgbdmg_hl]: 두 가지 경우가 있습니다.
              - **B 레지스터가 (CGB에서) $43 또는 $58 / (AGB에서) $44 또는 $59인 경우**: HL = $991A
              - **둘 다 아닌 경우**: HL = $007C

<!-- How else do I prevent the footnote definition from being too greedy? >_< -->

위의 표들은 [부트 ROM의 디스어셈블리](https://codeberg.org/ISSOtm/gb-bootroms)를 분석해 얻은 것이며, Mooneye-GB 테스트 [`acceptance/boot_regs-dmg0`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_regs-dmg0.s), [`acceptance/boot_regs-dmgABC`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_regs-dmgABC.s), [`acceptance/boot_regs-mgb`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_regs-mgb.s), [`acceptance/boot_regs-sgb`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_regs-sgb.s), [`acceptance/boot_regs-sgb2`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_regs-sgb2.s), [`misc/boot_regs-cgb`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/misc/boot_regs-cgb.s), [`misc/boot_regs-A`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/misc/boot_regs-A.s)와 몇 가지 추가 테스트로 확인했습니다.

## 하드웨어 레지스터 {#hardware-registers}

타이밍에 민감한 값은 PC = $0100인 시점에 기록한 것입니다.

이름               | 주소 | DMG0     | DMG / MGB | SGB / SGB2 | CGB / AGB
------------------:|:-------:|:--------:|:---------:|:----------:|:-----------:
[`JOYP`]           | $FF00   | $CF      | $CF       | $C7 또는 $CF | $C7 또는 $CF
[`SB`]             | $FF01   | $00      | $00       | $00        | $00
[`SC`]             | $FF02   | $7E      | $7E       | $7E        | $7F
[`DIV`]            | $FF04   | $18      | $AB       | ??[^unk]   | ??[^unk_pad]
[`TIMA`]           | $FF05   | $00      | $00       | $00        | $00
[`TMA`]            | $FF06   | $00      | $00       | $00        | $00
[`TAC`]            | $FF07   | $F8      | $F8       | $F8        | $F8
[`IF`]             | $FF0F   | $E1      | $E1       | $E1        | $E1
[`AUD1SWEEP`]      | $FF10   | $80      | $80       | $80        | $80
[`AUD1LEN`]        | $FF11   | $BF      | $BF       | $BF        | $BF
[`AUD1ENV`]        | $FF12   | $F3      | $F3       | $F3        | $F3
[`AUD1LOW`]        | $FF13   | $FF      | $FF       | $FF        | $FF
[`AUD1HIGH`]       | $FF14   | $BF      | $BF       | $BF        | $BF
[`AUD2LEN`]        | $FF16   | $3F      | $3F       | $3F        | $3F
[`AUD2ENV`]        | $FF17   | $00      | $00       | $00        | $00
[`AUD2LOW`]        | $FF18   | $FF      | $FF       | $FF        | $FF
[`AUD2HIGH`]       | $FF19   | $BF      | $BF       | $BF        | $BF
[`AUD3ENA`]        | $FF1A   | $7F      | $7F       | $7F        | $7F
[`AUD3LEN`]        | $FF1B   | $FF      | $FF       | $FF        | $FF
[`AUD3LEVEL`]      | $FF1C   | $9F      | $9F       | $9F        | $9F
[`AUD3LOW`]        | $FF1D   | $FF      | $FF       | $FF        | $FF
[`AUD3HIGH`]       | $FF1E   | $BF      | $BF       | $BF        | $BF
[`AUD4LEN`]        | $FF20   | $FF      | $FF       | $FF        | $FF
[`AUD4ENV`]        | $FF21   | $00      | $00       | $00        | $00
[`AUD4POLY`]       | $FF22   | $00      | $00       | $00        | $00
[`AUD4GO`]         | $FF23   | $BF      | $BF       | $BF        | $BF
[`AUDVOL`]         | $FF24   | $77      | $77       | $77        | $77
[`AUDTERM`]        | $FF25   | $F3      | $F3       | $F3        | $F3
[`AUDENA`]         | $FF26   | $F1      | $F1       | $F0        | $F1
[`LCDC`]           | $FF40   | $91      | $91       | $91        | $91
[`STAT`]           | $FF41   | $81      | $85       | ??[^unk]   | ??[^unk_pad]
[`SCY`]            | $FF42   | $00      | $00       | $00        | $00
[`SCX`]            | $FF43   | $00      | $00       | $00        | $00
[`LY`]             | $FF44   | $91      | $00       | ??[^unk]   | ??[^unk_pad]
[`LYC`]            | $FF45   | $00      | $00       | $00        | $00
[`DMA`]            | $FF46   | $FF      | $FF       | $FF        | $00
[`BGP`]            | $FF47   | $FC      | $FC       | $FC        | $FC
[`OBP0`]           | $FF48   | ??[^obp] | ??[^obp]  | ??[^obp]   | ??[^obp]
[`OBP1`]           | $FF49   | ??[^obp] | ??[^obp]  | ??[^obp]   | ??[^obp]
[`WY`]             | $FF4A   | $00      | $00       | $00        | $00
[`WX`]             | $FF4B   | $00      | $00       | $00        | $00
[`SYS`]            | $FF4C   | ---      | ---       | ---        | ??[^unk]
[`SPD`]            | $FF4D   | ---      | ---       | ---        | $7E[^cgb_only]
[`VBK`]            | $FF4F   | ---      | ---       | ---        | $FE[^cgb_only]
[`BANK`]           | $FF50   | ---      | ---       | ---        | ---
[`VDMA_SRC_HIGH`]  | $FF51   | ---      | ---       | ---        | $FF[^cgb_only]
[`VDMA_SRC_LOW`]   | $FF52   | ---      | ---       | ---        | $FF[^cgb_only]
[`VDMA_DEST_HIGH`] | $FF53   | ---      | ---       | ---        | $FF[^cgb_only]
[`VDMA_DEST_LOW`]  | $FF54   | ---      | ---       | ---        | $FF[^cgb_only]
[`VDMA_LEN`]       | $FF55   | ---      | ---       | ---        | $FF[^cgb_only]
[`RP`]             | $FF56   | ---      | ---       | ---        | $3E[^cgb_only]
[`BGPI`]           | $FF68   | ---      | ---       | ---        | ??[^compat]
[`BGPD`]           | $FF69   | ---      | ---       | ---        | ??[^compat]
[`OBPI`]           | $FF6A   | ---      | ---       | ---        | ??[^compat]
[`OBPD`]           | $FF6B   | ---      | ---       | ---        | ??[^compat]
[`WBK`]            | $FF70   | ---      | ---       | ---        | $F8[^cgb_only]
[`IE`]             | $FFFF   | $00      | $00       | $00        | $00

[^unk]: 이 부트 ROM의 소요 시간은 헤더의 내용에 따라 달라지므로 일반적인 답을 줄 수 없습니다.
        다만 헤더가 같으면 값도 일정할 것입니다.

[^unk_pad]: 이 부트 ROM의 소요 시간은 헤더의 내용(과 호환 모드에서는 플레이어의 입력)에 따라 달라지므로 답을 줄 수 없습니다.
            이 값들에는 의존하지 마세요.

[^obp]: 이 레지스터들은 전혀 초기화되지 않은 채로 남습니다.
        값은 대개 $00이나 $FF이지만, 특히 플래시 카트나 멀티 카트의 선택 메뉴 다음에 소프트웨어가 실행되는 경우에는 믿을 수 없습니다.
        오브젝트를 처음 표시하기 전에 반드시 이 레지스터들을 설정하세요.

[^compat]: 호환 모드가 활성화되어 있는지에 따라 다릅니다.

[^cgb_only]: 이 레지스터들은 CGB 모드에서만 사용할 수 있으며, 비 CGB 모드에서는 \$FF로 읽힙니다.

위의 표는 Mooneye-GB 테스트 [`acceptance/boot_hwio-dmg0`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_hwio-dmg0.s), [`acceptance/boot_hwio-dmgABCmgb`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_hwio-dmgABCmgb.s), [`acceptance/boot_hwio-S`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/acceptance/boot_hwio-S.s), [`misc/boot_hwio-C`](https://github.com/Gekkio/mooneye-gb/blob/ca7ff30b52fd3de4f1527397f27a729ffd848dfa/tests/misc/boot_hwio-C.s)와 몇 가지 추가 테스트로 얻은 것입니다.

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
[`IE`]: <Interrupts.md#ffff--ie-interrupt-enable>
