# Z80과의 CPU 비교 {#cpu-comparison-with-z80}

## 8080과의 비교 {#comparison-with-8080}

게임보이 CPU는 더 강력한 자일로그 Z80 CPU보다는 더 오래된 인텔 8080 CPU와
공통점이 조금 더 많습니다. 8080 명령어 몇 개가 빠져 있지만,
JR과 거의 모든 CB 접두사 명령어를 지원합니다.
또한 알려진 모든 게임보이 어셈블러는 난잡한 8080 스타일 문법 대신
더 직관적인 Z80 스타일 문법을 사용합니다.

8080이나 Z80과 달리, 게임보이에는 전용 I/O 버스와 IN/OUT 오피코드가 없습니다.
대신 I/O 포트는 일반 LD 명령어나 새로운 LD (FF00+n) 오피코드로
직접 접근합니다.

부호 플래그와 패리티/오버플로 플래그가 제거되었고, 이를 조건으로 하는
RET, CALL, JP 명령어 12개도 제거되었습니다. EX (SP),HL(XTHL)과
EX DE,HL(XCHG)도 없습니다.

## Z80과의 비교 {#comparison-with-z80}

제거된 8080 명령어 외에, 나머지 교환(exchange) 명령어도 모두 제거되었습니다
(두 번째 레지스터 세트도 아예 없습니다).

DD 및 FD 접두사 명령어가 모두 없습니다. 즉 IX, IY 레지스터가 없습니다.

ED 접두사 명령어가 모두 없습니다. 즉 16비트 메모리 접근은 대부분 없고,
16비트 산술 기능은 크게 축소되었으며, 그 밖의 몇몇 명령어도 없습니다.
IN/OUT (C)는 새로운 LD (\$FF00+C) 오피코드로 대체되었습니다.
블록 명령어는 사라졌지만, 자동으로 증가하는 HL 접근이 추가되었습니다.

게임보이는 대략 4 MHz Z80(CGB 2배속 모드에서는 8 MHz)과 비슷한 속도로 동작하며,
모든 명령어의 실행 시간은 4사이클의 배수로 올림되어 있습니다.

## 이동, 제거, 추가된 오피코드 {#moved-removed-and-added-opcodes}


 오피코드 | Z80            | GB CPU
--------|----------------|-------------
 08     | EX   AF,AF     | LD   (nn),SP
 10     | DJNZ PC+dd     | STOP
 22     | LD   (nn),HL   | LDI  (HL),A
 2A     | LD   HL,(nn)   | LDI  A,(HL)
 32     | LD   (nn),A    | LDD  (HL),A
 3A     | LD   A,(nn)    | LDD  A,(HL)
 D3     | OUT  (n),A     | -
 D9     | EXX            | RETI
 DB     | IN   A,(n)     | -
 DD     | \<IX\> 접두사  | -
 E0     | RET  PO        | LD   (FF00+n),A
 E2     | JP   PO,nn     | LD   (FF00+C),A
 E3     | EX   (SP),HL   | -
 E4     | CALL P0,nn     | -
 E8     | RET  PE        | ADD  SP,dd
 EA     | JP   PE,nn     | LD   (nn),A
 EB     | EX   DE,HL     | -
 EC     | CALL PE,nn     | -
 ED     | \<접두사\>     | -
 F0     | RET  P         | LD   A,(FF00+n)
 F2     | JP   P,nn      | LD   A,(FF00+C)
 F4     | CALL P,nn      | -
 F8     | RET  M         | LD   HL,SP+dd
 FA     | JP   M,nn      | LD   A,(nn)
 FC     | CALL M,nn      | -
 FD     | \<IY\> 접두사  | -
 CB 3X  | SLL  r/(HL)    | SWAP r/(HL)

참고: 사용되지 않는(-) 오피코드를 실행하면 게임보이 CPU가 멈춰 버립니다.

