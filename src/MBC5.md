# MBC5 {#mbc5}

최대 64 Mbit(8 MiB)의 ROM을 매핑할 수 있습니다.

MBC5(Memory Bank Controller 5)는 5세대 MBC입니다(MBC4는 출시된 어떤 카트리지에도 사용되지 않았습니다).
GBC의 2배속 모드에서 제대로 동작하는 것이 보장된 최초의 MBC입니다.

## 메모리 {#memory}

### 0000-3FFF - ROM 뱅크 00 (읽기 전용) {#0000-3fff---rom-bank-00-read-only}

ROM의 처음 16 KiB가 들어 있습니다.

### 4000-7FFF - ROM 뱅크 00-1FF (읽기 전용) {#4000-7fff---rom-bank-00-1ff-read-only}

MBC1과 같지만, 이제 뱅크 $1FF까지 접근할 수 있습니다.
또한 뱅크 0은 실제로 뱅크 0입니다.

### A000-BFFF - RAM 뱅크 00-0F, 있는 경우 (읽기/쓰기) {#a000-bfff---ram-bank-00-0f-if-any-readwrite}

MBC1과 같지만, RAM 크기는 8 KiB, 32 KiB, 128 KiB입니다.

## 레지스터 {#registers}

### 0000-1FFF - RAM 활성화 (쓰기 전용) {#0000-1fff---ram-enable-write-only}

MBC1과 거의 같습니다. $0A를 쓰면 외부 RAM의 읽기와 쓰기가
활성화되고, $00을 쓰면 비활성화됩니다.

실제 MBC는 하위 4비트가 $A인 값($0A, $1A 등)을 쓰면 모두 RAM을 활성화하고, 그 외의 값을 쓰면 비활성화합니다.
호환성을 위해 이 동작에 의존하는 것은 권장하지 않습니다.

### 2000-2FFF - ROM 뱅크 번호의 하위 8비트 (쓰기 전용) {#2000-2fff---8-least-significant-bits-of-rom-bank-number-write-only}

ROM 뱅크 번호의 하위 8비트를 여기에 씁니다. 다른 MBC와 달리
MBC5에서는 0을 쓰면 정말로 뱅크 0이 선택됩니다.

### 3000-3FFF - ROM 뱅크 번호의 9번째 비트 (쓰기 전용) {#3000-3fff---9th-bit-of-rom-bank-number-write-only}

ROM 뱅크 번호의 9번째 비트를 여기에 씁니다.

### 4000-5FFF - RAM 뱅크 번호 (쓰기 전용) {#4000-5fff---ram-bank-number-write-only}

MBC1의 RAM 뱅킹 모드와 마찬가지로, $00-$0F 범위의 값을 쓰면
해당하는 외부 RAM 뱅크(있는 경우)가 A000-BFFF의
메모리 영역에 매핑됩니다.

<img class="pixelated" src="imgs/MBC5.png">

### 진동 {#rumble}

진동 모터가 있는 카트리지에서는 RAM 뱅크 레지스터의 비트 3이
RAM 칩 대신 진동 회로에 연결되어 있습니다. 이 비트를 1로 설정하면
진동 모터가 켜지고, 비트를 다시 리셋할 때까지 계속 켜져 있습니다.

진동의 세기를 조절하려면, 포켓몬 핀볼에서 가져온 다음 두 예처럼
모터를 반복해서 켜고 꺼야 합니다.

{{#include ../generated/MBC5_Rumble_Mild.svg:2}}

{{#include ../generated/MBC5_Rumble_Strong.svg:2}}
