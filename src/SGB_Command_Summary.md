# 명령 요약 {#command-summary}

## SGB 시스템 명령 표 {#sgb-system-command-table}

코드 | 이름                                      | 설명
-----|-------------------------------------------|--------------
 $00 | [PAL01](<SGB_Command_Palettes.md#sgb-command-00--pal01>)       | SGB 팔레트 0과 1 설정
 $01 | [PAL23](<SGB_Command_Palettes.md#sgb-command-01--pal23>)       | SGB 팔레트 2와 3 설정
 $02 | [PAL03](<SGB_Command_Palettes.md#sgb-command-02--pal03>)       | SGB 팔레트 0과 3 설정
 $03 | [PAL12](<SGB_Command_Palettes.md#sgb-command-03--pal12>)       | SGB 팔레트 1과 2 설정
 $04 | [ATTR_BLK](<SGB_Command_Attribute.md#sgb-command-04--attr_blk>) | “블록” 영역 지정 모드
 $05 | [ATTR_LIN](<SGB_Command_Attribute.md#sgb-command-05--attr_lin>) | “라인” 영역 지정 모드
 $06 | [ATTR_DIV](<SGB_Command_Attribute.md#sgb-command-06--attr_div>) | “분할” 영역 지정 모드
 $07 | [ATTR_CHR](<SGB_Command_Attribute.md#sgb-command-07--attr_chr>) | “1CHR”(문자 단위) 영역 지정 모드
 $08 | [SOUND](<SGB_Command_Sound.md#sgb-command-08--sound>)       | 사운드 켜기/끄기
 $09 | [SOU_TRN](<SGB_Command_Sound.md#sgb-command-09--sou_trn>)   | 사운드 프로그램/데이터 전송
 $0A | [PAL_SET](<SGB_Command_Palettes.md#sgb-command-0a--pal_set>)   | SGB 팔레트 간접 설정
 $0B | [PAL_TRN](<SGB_Command_Palettes.md#sgb-command-0b--pal_trn>)   | 시스템 색상 팔레트 데이터 설정
 $0C | [ATRC_EN](<SGB_Command_System.md#sgb-command-0c--atrc_en>)   | 어트랙션 모드 활성화/비활성화
 $0D | [TEST_EN](<SGB_Command_Prototype.md#sgb-command-0d--test_en>)   | 속도 기능
 $0E | [ICON_EN](<SGB_Command_System.md#sgb-command-0e--icon_en>)   | SGB 기능
 $0F | [DATA_SND](<SGB_Command_System.md#sgb-command-0f--data_snd>) | SUPER NES WRAM 전송 1
 $10 | [DATA_TRN](<SGB_Command_System.md#sgb-command-10--data_trn>) | SUPER NES WRAM 전송 2
 $11 | [MLT_REQ](<SGB_Command_Multiplayer.md#sgb-command-11--mlt_req>)   | 여러 컨트롤러 요청
 $12 | [JUMP](<SGB_Command_System.md#sgb-command-12--jump>)         | SNES 프로그램 카운터 설정
 $13 | [CHR_TRN](<SGB_Command_Border.md#sgb-command-13--chr_trn>)   | 문자 폰트 데이터 전송
 $14 | [PCT_TRN](<SGB_Command_Border.md#sgb-command-14--pct_trn>)   | 화면 데이터 색상 데이터 설정
 $15 | [ATTR_TRN](<SGB_Command_Attribute.md#sgb-command-15--attr_trn>) | ATF에서 속성 설정
 $16 | [ATTR_SET](<SGB_Command_Attribute.md#sgb-command-16--attr_set>) | ATF에 데이터 설정
 $17 | [MASK_EN](<SGB_Command_System.md#sgb-command-17--mask_en>)   | 게임보이 화면 창 마스크
 $18 | [OBJ_TRN](<SGB_Command_Prototype.md#sgb-command-18--obj_trn>)   | Super NES OBJ 모드
 $19 | [PAL_PRI](<SGB_Command_Palettes.md#sgb-command-19--pal_pri>)   | 시스템 팔레트 우선순위
 