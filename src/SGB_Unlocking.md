# SGB 기능 잠금 해제와 감지 {#unlocking-and-detecting-sgb-functions}

## 카트리지 헤더 {#cartridge-header}

SGB 게임도 일반 게임보이 게임과 마찬가지로 닌텐도 로고와 올바른 체크섬이 있는
카트리지 헤더가 있어야 합니다. 또한 SGB 기능의 잠금을 해제하려면
다음 두 가지 특별한 항목을 설정해야 합니다.

- [SGB 플래그](<The_Cartridge_Header.md#0146--sgb-flag>): SGB 게임은 $03으로 설정해야 함
- [구 라이선시 코드](<The_Cartridge_Header.md#014b--old-licensee-code>): SGB 게임은 $33으로 설정해야 함

이 항목들이 설정되지 않아도 게임은 다른 모든 “흑백” 게임보이 게임처럼 동작하지만,
SGB의 특수 기능은 전혀 사용할 수 없습니다.

## SGB 하드웨어 감지 {#detecting-sgb-hardware}

SGB 하드웨어는 시작 직후 CPU의 `c` 레지스터에 들어 있는 [부팅 시 값](<Power_Up_Sequence.md#cpu-registers>)을 확인해 감지할 수 있습니다. 값이 $14이면 SGB 또는 SGB2 하드웨어입니다.
그다음 `a` 레지스터로 SGB와 SGB2를 구별할 수 있습니다.

게임기 | A 레지스터 | C 레지스터
--------|------------|------------
DMG     | $01        | $13
SGB     | $01        | $14
MGB     | $FF        | $13
SGB2    | $FF        | $14
CGB     | $11        | $00
AGB     | $11        | $00

이 방법은 SGB *하드웨어*에서 실행 중인지(따라서 예를 들어 마스터 클럭이 더 빠른지)를 감지하는 것이지, SGB 확장 기능이 *활성화*되어 있는지를 감지하는 것이 아닙니다!
드물지만 SGB 확장 게임이 확장 기능이 꺼진 채로 SGB에서 실행되는 경우가 있습니다. 특히 SGB2는 <kbd>L</kbd>+<kbd>Left</kbd>를 누른 채로 부팅하면 “DMG 모드”로 시작할 수 있는데([일본어 설명서][sgb2pamphlet]), 이때 SGB 확장 기능은 강제로 비활성화됩니다.

이런 경우까지 지원하고 싶다면, GB 쪽으로 피드백을 주는 확장 기능을 사용해 보는 방식으로 확인할 수 있습니다. 전통적으로는 [`MLT_REQ` 명령](<SGB_Command_Multiplayer.md#sgb-command-11--mlt_req>)을 사용합니다.
`MLT_REQ` 명령은 두 개(또는 네 개)의 조이패드를 활성화합니다. 일반 휴대용 게임보이는 이 명령을 무시하지만, SGB는
SNES에 실제로 연결된 컨트롤러 수와 관계없이, 키패드 선의 선택을 해제할 때마다 증가하는 조이패드 ID를 반환합니다([`MLT_REQ` 설명 참조](<SGB_Command_Multiplayer.md#reading-multiple-controllers-joypads>)).
그러므로 조이패드 상태/ID를 여러 번 읽어서 ID가 바뀌면 SGB입니다(일반 게임보이는 보통 ID로 항상 $0F를 반환합니다).

마지막으로, 둘 이상의 조이패드를 사용할 생각이 없다면 `MLT_REQ` 명령을 한 번 더 보내 멀티 컨트롤러 모드를 비활성화하세요.

SGB2에는 별도의 SGB2 감지가 필요할 만한 추가 기능이 없지만, 게임에서 멋을 부려 볼 수는 있습니다. 예를 들어 *Tetris DX*는 SGB2에서 다른 SGB 테두리를 표시합니다.
링크 포트는 SGB2에만 있지만, SGB에서 [링크 케이블 통신][link cable communication]을 시도해도 케이블이 연결되지 않은 것처럼 동작할 뿐이므로 특별히 처리하지 않아도 괜찮습니다.

[sgb2pamphlet]: imgs/sgb2_dmg_mode_pamphlet.png
[link cable communication]: <Serial_Data_Transfer_(Link_Cable).md#serial-data-transfer-link-cable>
