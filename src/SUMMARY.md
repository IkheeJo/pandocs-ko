<!-- 이름이 "서문"인 장(대소문자 구분)의 끝에 커밋 정보가 추가된다 -->
[서문](./About.md)
[감사의 말](./Authors.md)
[역사](./History.md)

---

# 개요

- [사양](./Specifications.md)
- [메모리 맵](./Memory_Map.md)

# I/O 포트

- [요약](./Hardware_Reg_List.md)
- [그래픽](./Graphics.md)
  - [타일 데이터](./Tile_Data.md)
  - [타일맵](./Tile_Maps.md)
  - [OAM](./OAM.md)
    - [OAM DMA 전송](./OAM_DMA_Transfer.md)
  - [윈도우](./Window.md)
  - [LCD 제어](./LCDC.md)
  - [LCD 상태 레지스터](./STAT.md)
  - [스크롤](./Scrolling.md)
  - [팔레트](./Palettes.md)
  - [렌더링](./Rendering.md)
    - [픽셀 FIFO](./pixel_fifo.md)
- [오디오](./Audio.md)
  - [오디오 레지스터](./Audio_Registers.md)
  - [오디오 세부 사항](./Audio_details.md)
- [조이패드 입력](./Joypad_Input.md)
- [시리얼 데이터 전송](./Serial_Data_Transfer_(Link_Cable).md)
- [타이머와 디바이더 레지스터](./Timer_and_Divider_Registers.md)
  - [타이머의 잘 알려지지 않은 동작](./Timer_Obscure_Behaviour.md)
- [인터럽트](./Interrupts.md)
  - [인터럽트 소스](./Interrupt_Sources.md)
  - [HALT](./halt.md)
- [GBC 확장 기능](./CGB_Registers.md)
  - [VRAM DMA 전송](./VDMA.md)
  - [적외선 통신](./IR.md)

# 슈퍼 게임보이

- [요약](./SGB_Functions.md)
- [SGB 기능 잠금 해제와 감지](./SGB_Unlocking.md)
- [명령 패킷 전송](./SGB_Command_Packet.md)
- [VRAM 전송](./SGB_VRAM_Transfer.md)
- [색상 팔레트 개요](./SGB_Color_Palettes.md)
- [명령 요약](./SGB_Command_Summary.md)
  - [팔레트 명령](./SGB_Command_Palettes.md)
  - [색상 속성 명령](./SGB_Command_Attribute.md)
  - [사운드 기능](./SGB_Command_Sound.md)
  - [시스템 제어 명령](./SGB_Command_System.md)
  - [멀티플레이어 명령](./SGB_Command_Multiplayer.md)
  - [테두리 및 OBJ 명령](./SGB_Command_Border.md)
  - [제거된 SGB 명령](./SGB_Command_Prototype.md)
  - [문서화되지 않은 SGB 명령](./SGB_Command_Undocumented.md)

# CPU 사양

- [CPU 레지스터와 플래그](./CPU_Registers_and_Flags.md)
- [CPU 명령어 세트](./CPU_Instruction_Set.md)
- [Z80과의 CPU 비교](./CPU_Comparison_with_Z80.md)

# 카트리지

- [카트리지 헤더](./The_Cartridge_Header.md)
- [MBC](./MBCs.md)
  - [MBC 없음](./nombc.md)
  - [MBC1](./MBC1.md)
  - [MBC2](./MBC2.md)
  - [MBC3](./MBC3.md)
  - [MBC5](./MBC5.md)
  - [MBC6](./MBC6.md)
  - [MBC7](./MBC7.md)
  - [MMM01](./MMM01.md)
  - [M161](./M161.md)
  - [HuC1](./HuC1.md)
  - [HuC-3](./HuC3.md)
  - [기타 MBC](./othermbc.md)

# 액세서리

- [게임보이 프린터](./Gameboy_Printer.md)
- [게임보이 카메라](./Gameboy_Camera.md)
- [4인용 어댑터](./Four_Player_Adapter.md)
- [Game Genie/Shark 치트](./Shark_Cheats.md)

# 기타

- [전원 켜기 시퀀스](./Power_Up_Sequence.md)
- [전력 소비 줄이기](./Reducing_Power_Consumption.md)
- [VRAM과 OAM에 접근하기](./Accessing_VRAM_and_OAM.md)
- [OAM 손상 버그](./OAM_Corruption_Bug.md)
- [외부 커넥터](./External_Connectors.md)
- [GBC 승인 절차](./GBC_Approval_Process.md)

---

[참고 자료](./References.md)
[한 페이지 버전](./single.md)
